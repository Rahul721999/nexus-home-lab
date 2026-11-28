# CareerIntel

Manifests and kustomize overlay live in the **CareerIntel** repo:

```bash
kubectl apply -k /path/to/CareerIntel/deploy/k8s/overlays/main
```

## Dependencies

| Prerequisite | Where |
|--------------|--------|
| Namespace `apps` | `infrastructure/kubernetes/namespaces/app.yaml` |
| Shared Postgres | `shared-services/postgres/` in namespace `postgres` + `postgres-credentials` |
| App secret | `careerintel-secret` in `apps` (all frontend + backend keys) |
| GHCR pull | `ghcr-credentials` in `apps` if needed |

Details: CareerIntel `deploy/k8s/README.md`.

## Ingress

Edit `patch-ingress-host.yaml` in CareerIntel `deploy/k8s/overlays/main/` for your public hostname (Traefik / Cloudflare Tunnel).