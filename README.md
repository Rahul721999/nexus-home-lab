# Nexus Home Lab

Personal self-hosted infrastructure platform for experimenting with applications, container orchestration, networking, and deployment automation.

## Objectives

- Host experimental projects and personal applications.
- Manage infrastructure through Git.
- Deploy containerized applications using Kubernetes.
- Provide public access through Cloudflare Tunnel.
- Manage internal traffic through Traefik.
- Support manual and automated deployment workflows.
- Maintain persistent storage, backups, and recovery procedures.

## Infrastructure

| Component | Technology |
| --- | --- |
| Host OS | Windows 11 Pro |
| Container Runtime | Docker Desktop |
| Orchestration | Kubernetes |
| Ingress Controller | Traefik |
| Public Connectivity | Cloudflare Tunnel |
| Private Connectivity | Tailscale |
| Container Registry | Docker Hub |
| Source Control | GitHub |
| Deployment | Helm and kubectl |
| Automation | PowerShell and GitHub Actions |

## Repository Structure

- `infrastructure/` — Ingress, tunnel, namespaces.
- `shared-services/` — Cluster-wide backing services (Postgres, MinIO, Redis, …).
- `applications/` — Application manifests only; apps connect to shared services via in-cluster DNS.
- `docs/` — Architecture and operational documentation.
- `.github/` — CI/CD workflows (if present).

## Deployment Strategy

Infrastructure and applications are initially deployed manually using Helm and kubectl.

GitHub Actions and GitOps workflows may be introduced later.

Full detail: [docs/deployment-order.md](docs/deployment-order.md).

## Deployment order

Apply manifests in dependency order. Run commands from the repo root on the host (`D:\nexus-home-lab`).

```text
Cluster ready → namespaces → Traefik → Cloudflared → shared services → DB bootstrap → app secrets → apps → Cloudflare DNS
```

### 1. Host preparation

Kubernetes (Docker Desktop), `kubectl`, and Helm must work against your kubeconfig before applying anything.

### 2. Namespaces

```powershell
kubectl apply -f .\infrastructure\kubernetes\namespaces\
```

Creates `apps`, `traefik`, `cloudflare`, `postgres`, and any other namespace manifests in that folder.

### 3. Platform

**Traefik** (Helm):

```powershell
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik `
  --version 42.2.0 `
  --namespace traefik `
  --values .\infrastructure\kubernetes\platform\values.yaml

kubectl rollout status deployment/traefik -n traefik
```

**Cloudflared** (named tunnel): create the token secret first, then the Deployment.

```powershell
kubectl -n cloudflare create secret generic cloudflared-token `
  --from-literal=TUNNEL_TOKEN='<token-from-cloudflare-zero-trust>'

kubectl apply -f .\infrastructure\kubernetes\platform\cloudflared.yaml
```

In Cloudflare Zero Trust, add a **public hostname** for each app (for example `careerintel.therustdev.online`) pointing at `http://traefik.traefik.svc.cluster.local:80`. See `config/home-server.yaml` for the lab domain reference (not applied with kubectl).

### 4. Shared services

**Postgres** — credentials secret, then kustomize:

```powershell
# Literals: shared-services/postgres/README.md
kubectl -n postgres create secret generic postgres-credentials ...

kubectl apply -k .\shared-services\postgres\
```

After Postgres is ready, run per-app `CREATE ROLE` / `CREATE DATABASE` once (SQL steps in the same README).

Other folders under `shared-services/` (MinIO, Redis) ship when manifests exist.

### 5. Applications

Create app secrets locally (never commit values), then deploy workloads.

**Hello-world** (manifests in this repo):

```powershell
kubectl apply -f .\applications\hello-world\
```

**CareerIntel** (kustomize in the CareerIntel repo):

```powershell
kubectl apply -f .\applications\careerintel\create-secrets.yaml
kubectl apply -k <path-to-CareerIntel>\deploy\k8s\overlays\main
```

Ingress `host` and app secrets (`CORS_*`, Clerk, `NEXT_PUBLIC_*`) must match the Cloudflare tunnel hostname.

### 6. Verification

```powershell
kubectl get pods -n traefik
kubectl get pods -n cloudflare
kubectl get pods -n postgres
kubectl get pods,ingress -n apps
```

### Dependency summary

| Step | Component | Depends on |
| --- | --- | --- |
| 2 | Namespaces | Cluster |
| 3 | Traefik | `traefik` namespace |
| 3 | Cloudflared | Traefik Service, `cloudflared-token` secret |
| 4 | Shared Postgres | `postgres` namespace, `postgres-credentials` |
| 5 | Applications | `apps` namespace, reachable shared services, Traefik for Ingress |
| — | Tunnel DNS | Named tunnel + public hostname in Cloudflare |

## Security

- Never commit credentials, API tokens, or private keys.
- Keep administrative services private.
- Use persistent storage for stateful applications.
- Maintain backups outside the host machine.


## Repo Structure

```

nexus-home-lab/
│
├── README.md
├── .gitignore
│
├── infrastructure/
│   │
│   ├── kubernetes/
│   │   ├── namespaces/
│   │   │   └── apps.yaml
│   │   │
│   │   └── traefik/ ----- (Internal traffic manager)
│   │       ├── values.yaml
│   │       └── README.md
│   │
│   ├── cloudflare/ ----- (External traffic manager)
│   │   ├── deployment.yaml
│   │   └── README.md
│   │
│   └── storage/
│       └── README.md
│
├── applications/
│   └── hello-service/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
│
├── scripts/
│   ├── deploy.ps1
│   ├── status.ps1
│   └── rollback.ps1
│
└── docs/
    ├── architecture.md
    ├── deployment-guide.md
    └── recovery-guide.md
```