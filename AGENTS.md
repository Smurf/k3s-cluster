# AGENTS.md

Homelab K3s cluster automation using Ansible (`ansible-pull` on localhost) and Jinja2-templated Kubernetes manifests. Target OS is RHEL-like 9+ (Rocky/AlmaLinux) with `firewalld`, `dnf`, and `systemd`.

## Repository Layout

- `ansible/`
  - `local.yaml`: Primary node provisioning playbook (`hosts: localhost`). Runs `firewalld-init`, `le-staging-init`, `nodes-init`, and `bootstrap`.
  - `bootstrap.yaml`: Second-stage cluster configuration playbook (`hosts: localhost`). Runs `cluster-config`.
  - `firewall.yaml`: Standalone playbook to apply only `firewalld-init`.
  - `serial_update.yaml`: Rolling `dnf` update + reboot (`serial: 1`, `hosts: all`), waiting for port `6443`.
  - `reset.yaml`: Uninstalls K3s on `localhost` and cleans `~/.bashrc` on `server` group.
  - `host_vars/localhost.example`: Template for cluster configuration variables.
  - `roles/`:
    - `assert`: Variable assertions (`node_role`, `vip_ip`, `metallb_*`). Currently not included in `local.yaml`.
    - `firewalld-init`: Enables IPv4 forwarding and opens K3s/flannel/wireguard/metrics ports in `internal` zone, adds pod (`10.42.0.0/16`) and service (`10.43.0.0/16`) CIDRs to `trusted` zone, and optionally allows `control_cidr`.
    - `le-staging-init`: Installs `le-staging-x1.pem` into `/etc/pki/ca-trust/source/anchors/` and runs `update-ca-trust`.
    - `nodes-init`: Installs `k3s-selinux`, `container-selinux`, `rsync`, then installs K3s via `get.k3s.io` in HA (`ha-cluster.yml`) or basic (`basic-cluster.yml`) mode.
    - `bootstrap`: Master-only. Saves `hostvars[inventory_hostname]` to `/opt/k3s-values.json`, installs `k3s-bootstrap.service` (which runs `ansible-pull` on `ansible/bootstrap.yaml` and then masks itself), and either enables it for first boot (`kickstart=true`) or starts it immediately (`kickstart=false`).
    - `cluster-config`: Master-only. Installs SOPS and applies `*.enc.yaml` secrets, kube-vip (v1.2.0), the pinned ArgoCD seed (v3.4.4), renders ArgoCD Applications from `gitops/apps/*.yaml.j2` + `host_vars` (`tasks/gitops-render.yaml`, AppProject from `templates/project.yaml.j2`) and installs the master-only `k3s-gitops-sync` systemd timer (`tasks/gitops-timer.yaml`). There is no Ansible-applied platform mode anymore. `ansible/gitops-sync.yaml` is the timer's lightweight playbook (secrets + render only). `nodes-init` always passes `--disable=traefik` on servers (ArgoCD owns Traefik) and `--disable=servicelb` (MetalLB owns LB).
- `gitops/`: Fork-based ArgoCD handoff (see `gitops/README.md` — read it before editing). `apps/*.yaml.j2` are Jinja Application templates rendered by Ansible from `host_vars` (single source; there is no static copy); `charts/platform-config/` is the local Helm chart holding the glue manifests (MetalLB pool, IngressRoutes, SUC Plans) fed by the rendered Application's values. ArgoCD self-management Application ships with automated sync disabled. `manifests/` was deleted in the rendered-Applications refactor (still in pre-refactor git history for rollback).
  - `argocd/`: `IngressRoute` and `ServersTransport` (`insecureSkipVerify: true`).
  - `metallb/`: `IPAddressPool` and `L2Advertisement`.
  - `monitoring/`: `HelmChart` (single values source, pinned chart version) and Grafana `IngressRoute`s. (A former `HelmChartConfig` in `values.yaml` conflicted with it and was removed; Grafana admin creds come from the `grafana-admin` Secret, see `secret/grafana.yaml.example`.)
  - `suc/`: Server and agent `Plan` resources for `system-upgrade-controller`.
  - `traefik/`: PVC, `HelmChartConfig` (with Cloudflare DNS-01 `cf_le` resolver pointing at Let's Encrypt **staging** CA), and dashboard `IngressRoute`/`Middleware`.
- `secret/`: SOPS-encrypted Kubernetes secrets (`*.enc.yaml`). See `secret/cloudflare.yaml.example` for format.
- `haproxy/`: Optional external load balancer setup using `podman` (`start.sh`, `conf/haproxy.cfg.example`).
- `examples/hello-world/`: Sample HTTP and HTTPS (Cloudflare/LE) test apps.

## Provisioning Flow

All node provisioning runs via `ansible-pull` on the target node:

```bash
ansible-pull -d /etc/local/ansible -C '<branch>' -U <repo-url> -e "node_role=master" ansible/local.yaml
```

- `node_role`: Required. One of `master`, `server`, or `agent`.
- `kickstart`: Boolean expected by `roles/bootstrap/tasks/bootstrap.yaml` (not defaulted in the role). Set `true` for first-boot execution during kickstart, `false` to run immediately.
- `k3s-bootstrap.service` installs `ansible.utils` and `ansible.posix` collections before running `ansible/bootstrap.yaml`.
- Application templates live in `gitops/apps/*.yaml.j2` and are found via `{{ playbook_dir }}/../gitops/apps` in `gitops-render.yaml`; rendering happens on the master at bootstrap/timer ticks, writing to `/opt/k3s-master/applications/`.

## Configuration & Secrets

- Do **not** read, modify, or commit `*.live`, `*.live.*`, `ansible/host_vars/localhost`, or `haproxy/conf/haproxy.cfg` (local/live configs and secrets are gitignored).
- Update `ansible/host_vars/localhost.example` when adding or renaming host variables, and keep `README.md` in sync.
- Secrets in `secret/*.enc.yaml` are encrypted with SOPS and decrypted on the master node at bootstrap time (`sops -d "$1" | kubectl apply -f -`). Keep `!*enc.yaml` intact in `.gitignore`.
- The Traefik Application template (`gitops/apps/traefik.yaml.j2`) uses the Let's Encrypt **staging** ACME endpoint by default (`acme-staging-v02.api.letsencrypt.org`), paired with `roles/le-staging-init`. Do not switch to production ACME unless explicitly asked.

## Conventions & Known Quirks

Keep these in mind when editing existing files (avoid unrelated drive-by refactors):

- **Traefik CRD API version**: `gitops/charts/platform-config/` and `examples/hello-world/tls/hello-world.yaml` use `traefik.io/v1alpha1`. `examples/hello-world/hello-world.yaml` still uses legacy `traefik.containo.us/v1alpha1`.
- **Fixed bugs/quirks (do not reintroduce)**:
  - Upstream installs are pinned, not floating: ArgoCD `v3.4.4`, SUC `v0.14.0`, SOPS `v3.13.3`, kube-prometheus-stack chart `96.7.0` (MetalLB `v0.14.9`, kube-vip `v1.2.0` were already pinned). Bump deliberately.
  - Monitoring chart values live only in the rendered monitoring Application (`gitops/apps/monitoring.yaml.j2` valuesObject; no HelmChartConfig).
  - `ha-cluster.yml`: `tls_san` facts append (no duplicate-key reset); `--disable=servicelb` is server-only and must not be passed to `k3s agent`.
  - `basic-cluster.yml` joins via the `k3s_server` host_var (see `host_vars/localhost.example`), not an inventory group.
  - Traefik chart values use `additionalArguments` (was `additonalArguments` in the deleted manifests/ values.yaml).
  - `cluster-config/tasks/traefik.yaml` delegates `tempfile`/`find`/`template` to localhost like the other tasks.

## Verification

Playbooks execute against `hosts: localhost` and mutate firewall rules, CA trust, systemd units, and K3s state—do **not** run them directly to test edits.

When validating changes, prefer static checks:

- Ansible syntax check: `ansible-playbook --syntax-check ansible/local.yaml ansible/bootstrap.yaml ansible/firewall.yaml ansible/serial_update.yaml ansible/reset.yaml` (if `ansible-playbook` is available).
- YAML validity checks on edited manifests/tasks (e.g., `yamllint` or `python3 -c` with `yaml.safe_load_all`, noting Jinja2 blocks `{% ... %}` / `{{ ... }}` in `gitops/apps/*.yaml.j2` templates and Helm actions in `gitops/charts/platform-config/`).
