# GitOps handoff: Ansible renders, ArgoCD reconciles

This repo is a **template people fork**. There is exactly one platform mode:

1. **Kickstart (day 0):** `ansible-pull` from your fork installs OS deps, K3s
   (HA + kube-vip, bundled Traefik disabled), SOPS secrets, the pinned ArgoCD
   seed, then *renders* ArgoCD Application CRs from `host_vars` and applies
   them. Ansible never applies platform manifests directly after this point.
2. **Day 1+:** ArgoCD reconciles MetalLB, Traefik, kube-prometheus-stack, SUC
   and (last, manually enabled) itself from those Applications. A systemd
   timer on the master (`k3s-gitops-sync.timer`, every ~5 min) re-runs
   `ansible/gitops-sync.yaml` — secrets + Application re-render only — so
   commits to your fork reach the cluster with no manual pull and no inbound
   webhook port.

`host_vars` is the single source of truth for platform values (FQDNs, IP
ranges, retention/storage). There is no second, static copy of the platform
manifests: `gitops/apps/*.yaml.j2` are the Applications, and
`gitops/charts/platform-config/` is the one local Helm chart holding the
glue manifests (MetalLB pool, IngressRoutes, ServersTransport, dashboard,
SUC Plans) whose values the rendered platform-config Application supplies.

## Layout

```
gitops/
  apps/*.yaml.j2         # Application templates rendered by Ansible (host_vars)
  charts/platform-config/# Helm chart for glue manifests (values via Application)
ansible/
  gitops-sync.yaml       # timer playbook: secrets + render only
  roles/cluster-config/
    tasks/gitops-render.yaml  # render+apply AppProject & Applications
    tasks/gitops-timer.yaml   # install k3s-gitops-sync.{service,timer} (master)
    templates/project.yaml.j2 # platform AppProject
```

Versions in the Application templates are pins (matching the previously
Ansible-deployed stack). Because ArgoCD reconciles continuously you *can*
switch a template's `targetRevision` to a branch/semver-range channel in
your fork and let ArgoCD follow it.

## Fork customization checklist

1. **Host vars:** copy `ansible/host_vars/localhost.example` to
   `ansible/host_vars/localhost` and fill in your values (token, VIP, LB
   range, FQDNs, `gitops_repo_url` = your fork). This live file is gitignored
   on purpose (it holds the K3s token): it lives in the `ansible-pull`
   checkout on each node. Note both pull services use `ansible-pull
   --clean`, so tracked files in the checkout are reset to your fork on
   every tick — day-2 value changes must be committed to the fork (this
   file and/or tracked templates), not only edited on the node.
2. **SOPS:** update the PGP fingerprint(s) in `.sops.yaml` to your key, fill
   in `secret/cloudflare.yaml.example` and `secret/grafana.yaml.example`,
   encrypt them to `*.enc.yaml`. Never commit plaintext secrets.
3. **Kickstart from your fork:**
   `ansible-pull -C '<branch>' -U <your-fork-url> -e "node_role=master" ansible/local.yaml`
4. **Verify:** `kubectl get applications -n argocd` shows the child
   Applications turning Healthy in sync-wave order (MetalLB → CRDs →
   Traefik/SUC → platform-config → monitoring). The `argocd` self-management
   Application ships with automated sync **disabled** — enable it only after
   everything else is Healthy. Check `systemctl list-timers | grep gitops`.

If your fork is private, give `ansible-pull` credentials in its URL at
kickstart and create an ArgoCD repo Secret for the same fork (UI/CLI:
`argocd repo add <fork-url>`).

## Switching an existing cluster

1. Push your fork branch; align `host_vars` with the live values already in
   use (LB pool range must match — check `kubectl get IPAddressPool -A`).
2. Delete the K3s-bundled Traefik (`kubectl -n kube-system delete
   helmchart traefik traefik-crd helmchartconfig/traefik`) — `--disable=traefik`
   only affects fresh installs. The `traefik` PVC (ACME storage) is retained
   and referenced by ArgoCD's chart via `existingClaim`. Leave the monitoring
   HelmChart object alone (deleting it would uninstall against its PVCs);
   ArgoCD adopts the objects by server-side apply. If monitoring later shows
   `ComparisonError: … field not declared in schema`, apply the chart's
   updated CRDs (`kubectl apply --server-side --force-conflicts`) first.
3. Delete the old native MetalLB workloads (`kubectl -n metallb-system delete
   daemonset speaker deployment/controller`) — ArgoCD never owned them so it
   won't prune them, and the old speakers hold the hostNetwork ports
   (7472/7946) the new Helm speakers need. Brief LB announcement gap expected.
4. Re-run bootstrap: `ansible-pull … -e "node_role=master" ansible/bootstrap.yaml`.
   It re-applies the pinned seed (idempotent), secrets, then renders and
   applies the Applications and installs the sync timer.
5. Watch `kubectl get applications -n argocd` until all children are
   Healthy/Synced with empty diffs.


Rollback: stop the timer (`systemctl disable --now k3s-gitops-sync.timer`),
delete the Applications (objects remain, unmanaged), and re-run bootstrap
from the last pre-GitOps revision in git history (`manifests/` still exists
there).

## What stays in Ansible forever

Node provisioning (firewalld, SELinux, K3s HA/etcd, VIP SANs), SOPS secrets
(applied before ArgoCD syncs; referenced by name), the pinned ArgoCD seed,
the Application rendering, and the sync timer itself. kube-vip is seeded by
Ansible on fresh installs (VIP before ArgoCD exists) and thereafter owned
by the platform-config chart (`templates/kube-vip.yaml`, gated by the
rendered `kubeVipEnabled` value) — adoption is spec-identical, no rollout.

## Updates after handoff

- **Values:** edit `host_vars/localhost` on the master — timer renders in ~5 min.
- **Templates/charts/versions:** commit to your fork — timer pulls, renders,
  ArgoCD syncs (channel/range `targetRevision`s auto-follow between renders).
- **Upstream improvements:** merge upstream into your fork (rare conflicts if
  you only touched host_vars/secrets).
- **K3s upgrades:** SUC Plans follow the K3s `stable` channel, as before.

Other repos deploy *their own* Applications into this cluster under the
`platform` AppProject; non-core packages do not belong in this repo.
