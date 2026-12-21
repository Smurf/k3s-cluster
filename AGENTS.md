# AGENTS.md

Homelab K3s cluster automation: Ansible (`ansible-pull` on localhost) provisions nodes and renders ArgoCD Applications from `host_vars`; ArgoCD reconciles the core platform. This repo is a template adopters fork. Target OS is RHEL-like 9+ (Rocky/AlmaLinux) with `firewalld`, `dnf`, and `systemd`.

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
    - `cluster-config`: Master-only. Installs SOPS and applies `*.enc.yaml` secrets, seeds kube-vip (v1.2.0, generated manifest; thereafter ArgoCD-owned via platform-config), the pinned ArgoCD seed (v3.4.4), renders ArgoCD Applications from `gitops/apps/*.yaml.j2` + `host_vars` (`tasks/gitops-render.yaml`, AppProject from `templates/project.yaml.j2`) and installs the master-only `k3s-gitops-sync` systemd timer (`tasks/gitops-timer.yaml`). There is no Ansible-applied platform mode anymore. `ansible/gitops-sync.yaml` is the timer's lightweight playbook (secrets + render only). `nodes-init` always passes `--disable=traefik` on servers (ArgoCD owns Traefik) and `--disable=servicelb` (MetalLB owns LB).
- `gitops/`: Fork-based ArgoCD handoff (see `gitops/README.md` — read it before editing). `apps/*.yaml.j2` are Jinja Application templates rendered by Ansible from `host_vars` (single source; there is no static copy); `charts/platform-config/` is the local Helm chart holding the glue manifests (MetalLB pool, IngressRoutes incl. ArgoCD `ServersTransport` with `insecureSkipVerify: true`, SUC Plans, kube-vip DaemonSet/RBAC gated by `kubeVipEnabled`) fed by the rendered Application's values; `kustomize/system-upgrade-controller/` is a pinned snapshot of upstream's all-in-one manifest + RBAC with an image-tag pin. ArgoCD self-management Application ships with automated sync disabled. `manifests/` was deleted in the rendered-Applications refactor (still in pre-refactor git history for rollback). Grafana admin creds come from the `grafana-admin` Secret (see `secret/grafana.yaml.example`).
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
- After bootstrap on the master, `k3s-gitops-sync.timer` runs `ansible-pull … ansible/gitops-sync.yaml` every ~5 min (flocked; secrets + render only). Fork commits and `host_vars/localhost` edits on the master take effect on the next tick.
- Revision resolution: templates/timer use `gitops_effective_revision` = `gitops_revision` (host_var; there is no cluster-config defaults file anymore — host_vars provides it) if set, else `ansible_pull_branch`, else `HEAD`. Direct `ansible-playbook` runs have no `ansible_pull_branch` — pin `gitops_revision` in host_vars for determinism (the example does).
- `k3s-bootstrap.service` and `k3s-gitops-sync.service` both pass `ansible-pull --clean`: the checkout is reset on every pull, so checkout-local edits are discarded — values must live in the fork (committed `host_vars/localhost` or tracked templates), not hand-edited only on the node.

## Configuration & Secrets

- Do **not** read, modify, or commit `*.live`, `*.live.*`, `ansible/host_vars/localhost`, or `haproxy/conf/haproxy.cfg` (local/live configs and secrets are gitignored).
- Update `ansible/host_vars/localhost.example` when adding or renaming host variables, and keep `README.md` in sync.
- Secrets in `secret/*.enc.yaml` are encrypted with SOPS and decrypted on the master node (`sops -d <file> | kubectl apply -f -` per file, `pipefail` + Ansible loop so decrypt/apply failures fail the play — never reintroduce masked `find -exec … \;`). Keep `!*enc.yaml` intact in `.gitignore`. `secret/cloudflare.enc.yaml` must be a plain YAML Secret document (an earlier JSON string-wrapped form decrypted to a doc with no `apiVersion/kind` and silently never applied); it is currently encrypted to the single recipient whose keypair is on the master (`A970…587E1`), while `.sops.yaml` creation rules list two fingerprints for new files.
- The Traefik Application template (`gitops/apps/traefik.yaml.j2`) uses the Let's Encrypt **staging** ACME endpoint by default (`acme-staging-v02.api.letsencrypt.org`), paired with `roles/le-staging-init`. Do not switch to production ACME unless explicitly asked.

## Conventions & Known Quirks

Keep these in mind when editing existing files (avoid unrelated drive-by refactors):

- **Traefik CRD API version**: `gitops/charts/platform-config/` and `examples/hello-world/tls/hello-world.yaml` use `traefik.io/v1alpha1`. `examples/hello-world/hello-world.yaml` still uses legacy `traefik.containo.us/v1alpha1`.
- **Fixed bugs/quirks (do not reintroduce)**:
  - Upstream installs are pinned, not floating: ArgoCD seed `v3.4.4`, ArgoCD chart `10.20.12`, SUC `v0.14.0`, SOPS `v3.13.3`, kube-prometheus-stack chart `96.7.0`, MetalLB chart `0.16.2`, Traefik chart `43.3.1` (+ traefik-crds `1.18.0`), kube-vip `v1.2.0`. Bump deliberately; CRD-carrying chart bumps may need CRD schema updates first (see monitoring bullet).
  - Monitoring chart values live only in the rendered monitoring Application (`gitops/apps/monitoring.yaml.j2` valuesObject; no HelmChartConfig).
  - `ha-cluster.yml`: `tls_san` facts append (no duplicate-key reset); `--disable=servicelb` is server-only and must not be passed to `k3s agent`.
  - `basic-cluster.yml` joins via the `k3s_server` host_var (see `host_vars/localhost.example`), not an inventory group.
  - Traefik chart values use `additionalArguments` (was `additonalArguments` in the deleted manifests/ values.yaml), top-level `tolerations` (not `deployment.tolerations`), and no `logs:` key — those were Rancher-mirrored-chart values that upstream's schema rejects (ArgoCD helm template fails, nothing deploys). Validate Application values with a real `helm template` against the upstream chart, not just YAML parsing, on every bump.
  - `gitops/charts/platform-config/values.yaml` holds structural defaults only (`sucChannel`, `traefikCfLe`); adopter values (`metallbRange`, FQDNs) have no defaults and templates use `required()` — they come solely from `host_vars` via the rendered Application `valuesObject`. Never re-add example defaults there (a missing render must fail, not deploy examples). Helm `values.yaml` is never Jinja-templated; Jinja only renders the Application CRs.
  - Templates rendered by directly-imported task files (timer sync playbook) must use absolute `playbook_dir`-anchored paths; relative `src:` only resolves inside the role context.
  - SUC: never sync the split upstream `manifests/` files directly (SA subjects lack `namespace` → RBAC validation failures) and never `:latest` (tag no longer pulls). Use the local kustomize snapshot in `gitops/kustomize/system-upgrade-controller/` (namespace transformer + `v0.14.0` image pin).
  - Existing-cluster adoption: delete old native MetalLB `speaker` DaemonSet + `controller` Deployment before ArgoCD speakers can schedule (hostNetwork port conflicts 7472/7946); ArgoCD will not prune resources it never owned. Likewise delete bundled Traefik HelmCharts, and for monitoring chart bumps apply updated CRDs (`--server-side --force-conflicts`) if ArgoCD reports ComparisonErrors like `field not declared in schema` (e.g. `enableOTLPReceiver`).

## Verification

Playbooks execute against `hosts: localhost` and mutate firewall rules, CA trust, systemd units, and K3s state—do **not** run them directly to test edits.

When validating changes, prefer static checks:

- Ansible syntax check: `ansible-playbook --syntax-check ansible/local.yaml ansible/bootstrap.yaml ansible/gitops-sync.yaml ansible/firewall.yaml ansible/serial_update.yaml ansible/reset.yaml` (if `ansible-playbook` is available). Also `helm template` the `platform-config` chart and any changed upstream chart Application (schema validation catches values errors YAML parsing misses).
- YAML validity checks on edited manifests/tasks (e.g., `yamllint` or `python3 -c` with `yaml.safe_load_all`, noting Jinja2 blocks `{% ... %}` / `{{ ... }}` in `gitops/apps/*.yaml.j2` templates and Helm actions in `gitops/charts/platform-config/`).
