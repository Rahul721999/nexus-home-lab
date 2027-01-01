# Shared PostgreSQL

Postgres runs in the `postgres` namespace (not in `apps`). One server, many app databases.

**DNS (in-cluster):** `postgres.postgres.svc.cluster.local:5432`  
**Short name from** `apps`**:** `postgres.postgres:5432`

## 1. One-time server secret

Bootstrap the **Postgres pod** only (superuser). Never commit real values. Committed skeleton: `secret.example.yaml`.

### What `kubectl create secret generic` does

It creates a Kubernetes **Secret** object named `postgres-credentials` in namespace `postgres`. Each `--from-literal=KEY=value` becomes one key in the Secret (stored encoded in the cluster, not in Git).

The Postgres Deployment uses `envFrom: secretRef: name: postgres-credentials`, so the container receives **environment variables** `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB`. The official `postgres` image reads those on **first start** to initialize the data directory on the PVC. Changing the Secret later does not rename an existing database; pick passwords once.

This Secret is the **server superuser**, not an app user. Per-app roles (e.g. `career_intel`) are created later in §3.

### Option A — literals (no YAML file)

```powershell
kubectl apply -f infrastructure/kubernetes/namespaces/postgres.yaml

kubectl -n postgres create secret generic postgres-credentials `
  --from-literal=POSTGRES_USER=nexus_apps `
  --from-literal=POSTGRES_PASSWORD='CHANGE_ME_SUPERUSER' `
  --from-literal=POSTGRES_DB=postgres
```

To update after the Secret exists, delete and recreate, or use `kubectl create secret ... --dry-run=client -o yaml | kubectl apply -f -`.

### Option B — local YAML (gitignored)

```powershell
Copy-Item .\shared-services\postgres\secret.example.yaml .\shared-services\postgres\secret.local.yaml
# Edit secret.local.yaml, then:
kubectl apply -f .\shared-services\postgres\secret.local.yaml
```

`secret.local.yaml` is in `.gitignore`.

## 2. Deploy Postgres

```bash
kubectl apply -k shared-services/postgres/
kubectl -n postgres rollout status deployment/postgres
```

## 3. Per-application database (once per app)

Use a **separate role + database per app** (e.g. `career_intel`, future `password_manager`).

PostgreSQL folds unquoted names to lowercase, so prefer `career_intel`, not `CareerIntel`, to match `DATABASE_URL` and this repo.

Do **not** hardcode the app password in Git. Generate once, use the **same** value in SQL and in `careerintel-secret`:

```bash
$APP_DB_PASSWORD = openssl rand -base64 24
echo "Save this in your password manager: $APP_DB_PASSWORD"

@"
CREATE ROLE career_intel LOGIN PASSWORD '$APP_DB_PASSWORD';
CREATE DATABASE career_intel OWNER career_intel;
"@ | kubectl -n postgres exec -i deployment/postgres -- psql -U nexus_apps -d postgres -v ON_ERROR_STOP=1

kubectl -n apps create secret generic careerintel-secret \
  --from-literal=DATABASE_URL="postgres://career_intel:${APP_DB_PASSWORD}@postgres.postgres:5432/career_intel" \
  ... # add CLERK_*, CORS_*, etc. (see CareerIntel deploy/k8s/README.md)
```

See `migrations/README.md` for the optional `.sql.example` file (templates only).

## 4. Application schema (CareerIntel / sqlx)

Not SQL in this folder. After the database exists and `careerintel-secret` is set, run from the CareerIntel repo:

```bash
kubectl apply -k deploy/k8s/overlays/main   # creates Job careerintel-migrate
kubectl -n apps logs -f job/careerintel-migrate
```

On schema changes, delete the job and apply again:

```bash
kubectl -n apps delete job careerintel-migrate --ignore-not-found
kubectl apply -k deploy/k8s/overlays/main
```