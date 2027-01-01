# CareerIntel

Manifests and kustomize overlay live in the **CareerIntel** repo:

```bash
kubectl apply -k /path/to/CareerIntel/deploy/k8s/overlays/main
```

## Dependencies

| Prerequisite | Where |
| -------------- | -------- |
| Namespace `apps` | `infrastructure/kubernetes/namespaces/app.yaml` |
| Shared Postgres | `shared-services/postgres/` in namespace `postgres` + `postgres-credentials` |
| App secret | `careerintel-secret` in `apps` — copy `secret.example.yaml` → `create-secrets.yaml` (gitignored), fill, `kubectl apply -f` |
| GHCR pull | `ghcr-credentials` in `apps` if needed |

Details: CareerIntel `deploy/k8s/README.md`.

## Ingress

Edit `patch-ingress-host.yaml` in CareerIntel `deploy/k8s/overlays/main/` for your public hostname (Traefik / Cloudflare Tunnel).

```bash
PUBLIC_ORIGIN='https://careerintel.therustdev.online'
kubectl -n apps create secret generic careerintel-secret \
  --from-literal=DATABASE_URL="postgres://career_intel:${APP_DB_PASSWORD}@postgres.postgres:5432/career_intel" \
  --from-literal=CLERK_ISSUER='https://clerk.therustdev.online' \
  --from-literal=CLERK_AUTHORIZED_PARTIES="${PUBLIC_ORIGIN}" \
  --from-literal=CORS_ALLOWED_ORIGINS="${PUBLIC_ORIGIN}" \
  --from-literal=CLERK_SECRET_KEY='sk_...' \
  --from-literal=NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY='pk_...' \
  --from-literal=NEXT_PUBLIC_API_BASE_URL="${PUBLIC_ORIGIN}" \
  --from-literal=PUBLIC_APP_ORIGIN="${PUBLIC_ORIGIN}"
```
