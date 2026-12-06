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
except argocd and tailscale, plus mustard-specific parameters currently
inlined in templates (haproxy-ingress-do / traefik-do droplet IPs and
nodeSelectors, jellyfin hostPath + /dev/dri, authentik DB host and
sealed secret).

## Ownership

The child `interlink` Application is owned by
[interlink-gitops](https://github.com/PerilousApricot/interlink-gitops)
(`apps-mustard/`) — this repo deploys only the `interlink-platform`
app-of-apps pointer. Don't template `interlink` here or it gets
dual-parented.
