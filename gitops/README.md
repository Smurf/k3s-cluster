# GitOps handoff: from kickstart to ArgoCD

This repo is a **template people fork**. Two lifecycles exist:

1. **Kickstart (day 0):** `ansible-pull` on a bare node installs the OS deps,
   K3s (HA + kube-vip), SOPS secrets, a pinned ArgoCD, and — when
   `gitops_manage_platform: true` — a single root ArgoCD `Application`.
   Nothing else is applied by Ansible in this mode.
2. **GitOps (day 1+):** ArgoCD reconciles the core platform from your fork:
   MetalLB, Traefik, kube-prometheus-stack, System Upgrade Controller (SUC),
   and (last, manually enabled) ArgoCD itself. Changes ship by committing to
   your fork and letting ArgoCD sync — no `ansible-pull` re-run needed.

With `gitops_manage_platform: false` (the default) the previous behaviour is
unchanged: Ansible renders `manifests/` Jinja templates and applies everything
itself. The two modes share node provisioning, kube-vip and secrets; they
differ only in who owns the platform manifests afterwards.

## Layout

```
gitops/
  apps/                  # ArgoCD Application CRs, one per core component (plain YAML)
  charts/platform-config/# Helm chart for the non-chart glue manifests:
                         #   MetalLB pool, Traefik/ArgoCD/Grafana IngressRoutes,
                         #   ServersTransport, Traefik dashboard, SUC Plans
  bootstrap/             # (rendered by Ansible at kickstart; see roles/cluster-config)
```

`apps/*.yaml` files are plain YAML meant to be edited in your fork. Versions
in them are pins (matching what the Ansible path deployed); because ArgoCD
reconciles continuously you *can* use a branch/semver-range `targetRevision`
for a component and let ArgoCD follow it — that decision is per-Application
and per-fork.

## Fork customization checklist

In order, before first kickstart:

1. **Replace the upstream repo URL** in `gitops/apps/*.yaml`
   (`repoURL: https://github.com/Smurf/k3s-cluster.git` → your fork) and set
   `gitops_repo_url` in `ansible/host_vars/localhost` to the same fork.
   Child Applications pull the local `platform-config` chart from your fork,
   so this must point at your repo, not upstream.
2. **Edit the values** — every `example.com`, IP range and storage size in
   `gitops/apps/*.yaml` (`valuesObject` blocks) and
   `gitops/charts/platform-config/values.yaml` defaults. ArgoCD will happily
   deploy `*.example.com` if you forget.
3. **SOPS:** update the PGP fingerprint(s) in `.sops.yaml` to your key, fill
   in `secret/cloudflare.yaml.example` and `secret/grafana.yaml.example`,
   encrypt them to `*.enc.yaml`. Never commit plaintext secrets.
4. **Point the kickstart at your fork:**
   `ansible-pull -C ''<your-branch>' -U <your-fork-url> -e "node_role=master" ansible/local.yaml`
   (set `gitops_manage_platform: true` in host_vars). On later boots the
   `k3s-bootstrap.service` runs `ansible/bootstrap.yaml` from the same fork.
5. **Verify the handoff:** `kubectl get applications -n argocd` should show
   `platform` (app-of-apps) with child Applications turning Healthy in sync
   wave order. The `argocd` self-management Application ships with automated
   sync **disabled** — enable it only after everything else is Healthy.

If your fork is private, give `ansible-pull` credentials in its URL at
kickstart, and create an ArgoCD repo Secret for the same fork (UI/CLI:
`argocd repo add <fork-url>`) — this repo does not automate that, by design
to avoid storing git credentials in SOPS/host_vars.

## Switching an existing (Ansible-managed) cluster to GitOps mode

1. Delete the K3s-bundled Traefik HelmChart if present
   (`kubectl -n kube-system delete helmchart traefik traefik-crd`) — GitOps
   mode disables bundled Traefik at K3s install time on fresh nodes; on an
   existing cluster the bundled release would collide with ArgoCD's chart.
2. Set `gitops_manage_platform: true`, push, re-run `ansible/bootstrap.yaml`.
3. The root Application adopts existing objects. Child Applications ship
   with auto-sync on, but their values are ports of the Ansible-rendered
   manifests, so the first sync should show empty diffs. If it doesn't,
   pause sync on that Application (`argocd app set <name> --auto-sync off`
   equivalent via UI/API) and reconcile values before proceeding.

Rollback is the reverse: set `gitops_manage_platform: false`, delete the
child Applications (or leave them paused — ArgoCD left alone will keep
re-syncing), and re-run the bootstrap pull. Note ArgoCD-owned objects keep
ArgoCD's field ownership; Ansible `kubectl apply` afterwards is fine.

## What stays in Ansible forever

- Node provisioning: firewalld, SELinux deps, K3s install (HA/etcd, VIP SANs).
  In GitOps mode K3s additionally gets `--disable=traefik` (ArgoCD owns
  Traefik then) — see `ansible/roles/nodes-init/tasks/ha-cluster.yml`.
- kube-vip (host-tied DaemonSet; the VIP must exist before nodes join).
- SOPS secrets (Cloudflare token, `grafana-admin`): applied by Ansible
  before ArgoCD syncs, referenced by name from chart values.
- The pinned ArgoCD seed install. ArgoCD self-management is opt-in last.

## Updates after handoff

- **Component bumps:** edit the pin/range in `gitops/apps/<component>.yaml`,
  commit, ArgoCD syncs. Or set a channel/range `targetRevision` and let
  ArgoCD follow it continuously.
- **Upstream template improvements:** merge upstream into your fork, resolve
  conflicts (should be rare if you only touched the checklist files), push.
- **Node/K3s upgrades:** unchanged — SUC Plans (now ArgoCD-managed via
  `platform-config`) follow the K3s `stable` channel.

Other repos deploy *their own* Applications into this cluster (the `platform`
AppProject allows any namespace/repo declared in your fork's root rendering);
non-core packages do not belong in this repo.
