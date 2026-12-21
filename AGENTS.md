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
    - `cluster-config`: Master-only. Installs SOPS and applies `*.enc.yaml` secrets, then configures `kube-vip` (v1.2.0), MetalLB (v0.14.9), Traefik, monitoring (`kube-prometheus-stack`), ArgoCD, and System Upgrade Controller (SUC). Finally runs `find /opt/k3s-master/ -name '*.yaml' -exec kubectl apply -f {} \;` (secret dir pruned). With `gitops_manage_platform: true` (role default false in `defaults/main.yml`) it instead skips the component staging tasks + final sweep, keeps only kube-vip/secrets/pinned-ArgoCD-seed, and applies the rendered root Application (`templates/root-application.yaml.j2`: `platform` AppProject + app-of-apps from `gitops_repo_url`/`gitops_revision`). `nodes-init` adds `--disable=traefik` in GitOps mode so bundled Traefik cannot collide with ArgoCD's chart.
- `manifests/`: Kubernetes YAML files rendered as Ansible Jinja2 templates (except `suc/`, which is synced directly). Ansible-managed mode only; GitOps mode uses `gitops/` instead.
- `gitops/`: Fork-based ArgoCD handoff (see `gitops/README.md` — read it before editing). `apps/*.yaml` are plain Application CRs (adopter-owned values in `valuesObject`); `charts/platform-config/` is the local Helm chart porting the glue manifests (MetalLB pool, IngressRoutes, SUC Plans). Child Applications pull this chart from the adopter fork URL, which must be replaced per-fork. ArgoCD self-management Application ships with automated sync disabled.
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
- When adding or modifying manifests under `manifests/{metallb,traefik,monitoring,argocd}/`, note that `cluster-config` tasks expect relative paths from `ansible/` (e.g., `../manifests/traefik`) because they slice path segments with `(item.path | split('/'))[2:]` when rendering templates into a temp dir.

## Configuration & Secrets

- Do **not** read, modify, or commit `*.live`, `*.live.*`, `ansible/host_vars/localhost`, or `haproxy/conf/haproxy.cfg` (local/live configs and secrets are gitignored).
- Update `ansible/host_vars/localhost.example` when adding or renaming host variables, and keep `README.md` in sync.
- Secrets in `secret/*.enc.yaml` are encrypted with SOPS and decrypted on the master node at bootstrap time (`sops -d "$1" | kubectl apply -f -`). Keep `!*enc.yaml` intact in `.gitignore`.
- `manifests/traefik/values.yaml` uses the Let's Encrypt **staging** ACME endpoint by default (`acme-staging-v02.api.letsencrypt.org`), paired with `roles/le-staging-init`. Do not switch to production ACME unless explicitly asked.

## Conventions & Known Quirks

Keep these in mind when editing existing files (avoid unrelated drive-by refactors):

- **Relative manifest paths**: `host_vars/localhost.example` uses `argocd_manifest_path` (note: `README.md` spells it `argocd_manifests_path`). Always verify variable names against `ansible/roles/cluster-config/tasks/*.yaml`.
- **Traefik CRD API version**: `manifests/` and `examples/hello-world/tls/hello-world.yaml` use `traefik.io/v1alpha1`. `examples/hello-world/hello-world.yaml` still uses legacy `traefik.containo.us/v1alpha1`.
- **Fixed bugs/quirks (do not reintroduce)**:
  - Upstream installs are pinned, not floating: ArgoCD `v3.4.4`, SUC `v0.14.0`, SOPS `v3.13.3`, kube-prometheus-stack chart `96.7.0` (MetalLB `v0.14.9`, kube-vip `v1.2.0` were already pinned). Bump deliberately.
  - `argocd/` manifests are applied once by the final sweep in `cluster-config/tasks/main.yaml`; `argocd.yaml` must not apply them itself.
  - Monitoring chart values live only in `manifests/monitoring/helm-chart.yaml` (no `HelmChartConfig`).
  - `ha-cluster.yml`: `tls_san` facts append (no duplicate-key reset); `--disable=servicelb` is server-only and must not be passed to `k3s agent`.
  - `basic-cluster.yml` joins via the `k3s_server` host_var (see `host_vars/localhost.example`), not an inventory group.
  - `manifests/traefik/values.yaml`: `additionalArguments` (was `additonalArguments`).
  - `cluster-config/tasks/traefik.yaml` delegates `tempfile`/`find`/`template` to localhost like the other tasks.

## Verification

Playbooks execute against `hosts: localhost` and mutate firewall rules, CA trust, systemd units, and K3s state—do **not** run them directly to test edits.

When validating changes, prefer static checks:

- Ansible syntax check: `ansible-playbook --syntax-check ansible/local.yaml ansible/bootstrap.yaml ansible/firewall.yaml ansible/serial_update.yaml ansible/reset.yaml` (if `ansible-playbook` is available).
- YAML validity checks on edited manifests/tasks (e.g., `yamllint` or `python3 -c` with `yaml.safe_load_all`, noting Jinja2 blocks `{% ... %}` / `{{ ... }}` in `manifests/` templates).
