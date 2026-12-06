# hlb

GitOps source for the `hlb` Argo CD setup. `bootstrap/` installs Argo CD
plus the root `hlb` Application; that Application renders the
`applications/` Helm chart, which emits one `Application` per workload.

## Variants (home / mac)

**Goal: every application eventually runs in both variants.** Today only
`variant=home` (mustard k3s) exists; `variant=mac` is planned. Conventions
until mac lands:

- Application templates render unconditionally — do **not** add
  `{{ if eq .Values.variant "..." }}` guards. A variant being unimplemented
  is a missing overlay/values problem, not a template problem.
- Per-cluster differences belong in:
  1. `applications-content/<app>/overlays/<variant>/` (kustomize overlays,
     sealed-secrets, cluster-specific resources), and
  2. chart values (`.Values.variant` and friends) for parameters embedded
     in Application specs (hostnames, nodeSelectors, hostPaths, IPs).
- **Sealed secrets are per-cluster**: the same secret must be re-sealed
  with each cluster's controller key (`kubeseal --cert <cluster-cert>`),
  once per overlay. Values that differ per cluster (e.g. tailscale oauth)
  get one SealedSecret file per overlay.
- `values.yaml` default is `mac`; the mustard root app
  (`bootstrap/hlb-app.yaml`) passes `variant=home` explicitly.

Known gaps blocking `variant=mac`: every `applications-content/*` overlay
except argocd, tailscale and zalando, plus mustard-specific parameters
currently inlined in templates (haproxy-ingress-do / traefik-do droplet IPs
and nodeSelectors, jellyfin hostPath + /dev/dri, authentik DB host and
sealed secret).

## mustard cluster networking (tailscale-only k3s underlay — 2026-12-06)

Two real nodes, different networks, **tailscale is the only interconnect**:
`mustard` (control-plane, home LAN, behind a consumer router) and `droplet`
(agent, public v4 + v6). Key facts, all verified live 2026-12-06:

- **Single tailscale stack.** k3s VPN mode (`--vpn-auth`) *never engaged*
  (no `vpn-monitor` namespace exists); the host `tailscaled` is the underlay
  and the node's tailnet identity. The flag and the shared joinKey are dead
  config — do not reintroduce them; join keys should be ephemeral and never
  committed.
- **Dual-stack, IPv6-preferred** everywhere: `cluster-cidr
  fd6d:fe92:42::/56,10.234.0.0/16`, `service-cidr
  fd6d:fe92:43::/112,10.123.0.0/16`, `flannel-ipv6-masq`. First family listed
  = primary for pods, services and node registration.
- **Node identity is pinned**, not inferred: `--node-ip`/`--node-external-ip`
  = tailnet addresses, **v6 first then v4** (e.g. mustard
  `fd7a:115c:a1e0::b701:cf3f,100.123.207.58`). Both register as InternalIP +
  ExternalIP. NB: `kubectl get nodes -o wide` shows only the *primary*
  address — check `.status.addresses` to verify the pair.
- **Home router NAT**: WAN IP equals our public IP (not CGNAT) but mapping is
  **symmetric** (`MappingVariesByDestIP: true`), so tailscale hole-punching
  cannot bring inbound connections *to mustard* — those flows fall back to
  DERP (Chicago). One-time fix, still TODO: forward **UDP 41641 → 172.28.0.3**.
  droplet is always direct (its public endpoints punch fine; mustard→droplet
  verified direct over droplet's public v6, ~26 ms).
- **Tailscale ingress proxies run here in ns `hlb`, hand-installed** (no Argo
  CD Application owns the operator). Known issue: userspace-netstack TLS
  handshake tax of ~0.4–0.6 s per *new* proxy connection (tailscale issue
  #20196 family; re-test on every tailscale/operator version bump). WAN
  clients additionally reach the proxies **via DERP** until ProxyGroup +
  ProxyClass `spec.staticEndpoints.nodePort` is applied — operator v1.104.x
  has **no** host-network proxy flag; static NodePort endpoints advertising
  the nodes' ExternalIPs (their tailnet addresses) is the supported fix.
  Keep `tailscale.com/proxy-group: home` migration notes with the operator,
  not this chart, until we decide to Git-ify the operator itself.

## Cluster cruft register (audit 2026-12-06, see ~/pa-audit-mustard-2026-12-06.md)

- `acid-minimal-cluster2` (authentik + forgejo DBs) — NOW IN GIT:
  `applications-content/zalando/overlays/home/postgres-cluster2.yaml`.
  The older hand-applied `acid-minimal-cluster` was deleted 2026-12-06.
- metallb-test stack (orphaned helm remnants in ns `hlb`) and dead
  `envoy-do` ns + gateway-api CRDs — deletion approved 2026-12-06, run
  `mustard-cleanup.sh`; secrets salvaged to `pa-salvage-2026-12-06.tar.gz`.
- cert-manager: live issuer is `digitalocean-issuer` (still untracked);
  the stale `cert-manager/` cloudflare experiment has been removed from
  this repo.
- Hand-applied Ingresses (authentik ×3, forgejo, jellyfin) — git-ified
  2026-12-06 into their apps' `overlays/home/`. `digitalocean-issuer`
  remains the one dependency not yet in git.

## Ownership

The child `interlink` Application is owned by
[interlink-gitops](https://github.com/PerilousApricot/interlink-gitops)
(`apps-mustard/`) — this repo deploys only the `interlink-platform`
app-of-apps pointer. Don't template `interlink` here or it gets
dual-parented.
