# AGENTS.md

Flux2 GitOps repo for a single homelab k3s cluster. Flux reconciles the whole repo from `main` via one Kustomization (`flux-system/gotk-sync.yaml`) with SOPS decryption and `postBuild.substituteFrom` injecting the `cluster-settings` ConfigMap and `cluster-secrets` Secret (`flux-system-extra/cluster/`). Changes take effect only after commit + push.

## Agent harnesses

This file is the shared instructions file for Claude Code, OpenCode, and Codex CLI — Claude Code loads it automatically when no `CLAUDE.md` is present; OpenCode and Codex read it natively. Project-level MCP config defines only `codegraph` (on `PATH`) per harness:

- `.mcp.json` — Claude Code
- `opencode.json` — OpenCode
- `.codex/config.toml` — Codex CLI (repo must be marked a trusted project)

Flux, Kubernetes, and other MCP servers are supplied by the home-manager-generated global configs using absolute Nix store paths; do not list them in the project configs or they shadow those working entries with bare commands.

## Layout
- Top-level dirs are namespaces (`default/`, `media/`, `social/`, `kube-system/`, …), each with a `README.md` index — keep it updated when adding/removing apps.
- HelmRepository sources: `flux-system-extra/helm-chart-repositories/`.
- Core stack: Envoy Gateway (Gateway API), Rook-Ceph (`rook-ceph-block`), MetalLB, Authelia, cert-manager, SOPS, VolSync, Garage (S3, `kube-system/garage/`).

## Adding an app
Create `<namespace>/<app>/` with:
- `<app>.yaml` — HelmRelease; prefer the bjw-s `app-template` chart (HelmRepository `bjw-s-helm-charts`).
- `pvc.yaml` if persistent storage (storageClass `rook-ceph-block`).
- `volsync.yaml` if backups: per-app restic config Secret (Garage S3 repo `s3:http://garage.kube-system.svc:3900/restic/<app>`, `${SECRET_VOLSYNC_*}` creds) + `ReplicationSource`.
- `gateway-policies.yaml` only if the app must bypass Authelia (see Auth).
- Use `${SECRET_*}` / `${SVC_*}` Flux substitutions for secrets and service IPs.
- Add the app to the namespace README.

Every YAML file gets a `# yaml-language-server: $schema=...` header:
- bjw-s app-template values: `https://raw.githubusercontent.com/bjw-s-labs/helm-charts/common-5.0.0/charts/library/common/values.schema.json`
- HelmRelease: `https://raw.githubusercontent.com/fluxcd-community/flux2-schemas/main/helmrelease-helm-v2.json`
- HelmRepository: `https://kubernetes-schemas.devbu.io/helmrepository_v1beta2.json`

## Routing
Expose HTTP/S apps with an `HTTPRoute` attached to the `internal` or `external` Gateway (namespace `kube-system`, `sectionName: https`), hostname `<app>.${SECRET_DOMAIN}` (external) or `<app>.${SECRET_DOMAIN}` (internal). Gateway infra: `kube-system/envoy-gateway/`.

```yaml
spec:
  parentRefs:
    - name: internal        # or external
      namespace: kube-system
      sectionName: https
  hostnames: ["myapp.${SECRET_DOMAIN}"]
  rules:
    - matches: [{ path: { type: PathPrefix, value: / } }]
      backendRefs: [{ name: myapp, port: 8080 }]
```

- Label `error-pages: enabled` on an HTTPRoute opts into the default `BackendTrafficPolicy` (custom error pages, compression, retries).
- **Auth**: Authelia is enforced on *all* routes by default — a Gateway-scoped `SecurityPolicy` (`kube-system/envoy-gateway/policies/security-policy-authelia.yaml`) targets both Gateways. Apps with their own auth opt out via a per-app `<app>-no-authz` SecurityPolicy targeting their HTTPRoute (see any `gateway-policies.yaml`, e.g. `media/plex/`).
- **TLS** terminates at the Gateway listeners (shared `acme-crt-secret`, `letsencrypt-prod` ClusterIssuer). No per-route TLS config.
- Non-HTTP workloads (e.g. `media/plex`, `default/valheim`) use `type: LoadBalancer` with a MetalLB IP from a `${SVC_*_IP}` substitution.

## Secrets
- Kubernetes Secrets go in `*.sops.yaml`, SOPS-encrypted (`.sops.yaml` encrypts only `data`/`stringData`). Inline `${SECRET_*}` substitution is fine where a value can live in `cluster-secrets`.
- **Never create or commit real secret values.** Stub what's needed and tell the user how to create it.

## Dependencies
Renovate manages image/chart bumps (`renovate.json5` at root, extending sub-configs from `.forgejo/renovate/`); images are digest-pinned. A Claude workflow (`.forgejo/workflows/renovate-review.yml`) reviews Renovate PRs.

## CI (Forgejo)
`origin` is the self-hosted Forgejo instance; `github` is a secondary remote that Flux still watches for reconciliation. `.forgejo/workflows/repo-sync.yml` mirrors `main` from Forgejo to GitHub (and Codeberg/GitLab/SourceHut) on every push, so pushing to Forgejo is sufficient to keep Flux in sync — there is no reverse GitHub→Forgejo sync workflow.

Workflows run on external Forgejo Actions runners (NixOS hosts registered against this Forgejo instance from the `nixos-configuration` repo, label `alpine-tokyo`), not an in-cluster runner. The Renovate engine itself also runs externally as a continuous self-hosted service (`services.renovate` on the `bart` host, `platform: forgejo`, `autodiscover: true`) — this repo's `renovate.json5` supplies only the repo-level config, not the engine.

Claude PR review (`.forgejo/workflows/renovate-review.yml`) invokes `nix run github:sadjow/claude-code-nix` directly and talks to the Forgejo API via `curl`/`jq` (there is no `anthropics/claude-code-action` for Forgejo, and no `gh` CLI on the runner). It gates on PRs whose branch starts with `renovate/`.

## Working notes
- Flux, Kubernetes, and CodeGraph MCP servers are available when your harness loads them — use them for live cluster state (logs, events, resources, Flux reconciliation status) and code-graph lookups. `mcp-nixos` is disabled in the home-manager config; query Nix packages/options via `nix` CLI if needed.
- Stage changes with `git add`; do **not** commit — GPG signing needs interactive pinentry, the user commits.
- Interactive shell is fish: `(…)` not `$(…)`, `and`/`or` not `&&`/`||`, `set -gx` not `export`. Script files may be bash/POSIX sh.
- Missing utilities: run via `nix-shell -p <pkg> --run '…'`; never install globally.

## CodeGraph

If `.codegraph/` exists at the repo root, prefer CodeGraph over grep/find/Read for understanding or locating code:

- **MCP** (if your harness has it loaded): `codegraph_explore("<names or question>")` — one call returns verbatim source, call paths, and dynamic-dispatch hops grep misses.
- **Shell** (fallback, always available): `codegraph explore "<names or question>"`.

No `.codegraph/` directory → skip CodeGraph.
