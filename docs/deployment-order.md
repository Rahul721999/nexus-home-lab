# Deployment Order

## Purpose

This document defines the order in which infrastructure components and applications must be deployed in `nexus-home-lab`.

The deployment process is divided into four phases:

1. Host preparation
2. Kubernetes bootstrap
3. Platform deployment
4. Application deployment

## Phase 1: Host Preparation

Prepare the host machine with the required infrastructure:

- Container runtime
- Kubernetes cluster
- kubectl
- Helm
- Git
- Tailscale (for private remote administration)

The host must have a functioning Kubernetes cluster and a valid kubeconfig before proceeding.

Host provisioning is platform-specific. Windows and Linux may use different installation procedures.

## Phase 2: Kubernetes Bootstrap

Apply the namespace definitions:

```bash
kubectl apply -f infrastructure/kubernetes/namespaces/
```

This creates the namespaces required by platform services, shared services, and applications.

Expected namespaces:

- apps
- postgres
- traefik
- cloudflare

## Phase 3: Platform Deployment

### 3.1 Traefik

Add and update the Helm repository:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

Install or upgrade Traefik:

```bash
helm upgrade --install traefik traefik/traefik \
  --version 42.2.0 \
  --namespace traefik \
  --values infrastructure/kubernetes/platform/values.yaml
```

Wait for Traefik to become ready:

```bash
kubectl rollout status deployment/traefik -n traefik
```

### 3.2 Cloudflared

Deploy the Cloudflare Tunnel connector:

```bash
kubectl apply -f infrastructure/kubernetes/platform/cloudflared.yaml
```

Verify its status:

```bash
kubectl get pods -n cloudflare
```

Retrieve the Quick Tunnel URL:

```bash
kubectl logs -n cloudflare deployment/cloudflared
```

## Phase 4: Shared Services

Deploy backing services before applications (databases, object storage, etc.):

```bash
kubectl apply -f infrastructure/kubernetes/namespaces/postgres.yaml
kubectl -n postgres create secret generic postgres-credentials ...  # see shared-services/postgres/README.md
kubectl apply -k shared-services/postgres/
```

Create per-app databases/roles once (see `shared-services/postgres/README.md`).

## Phase 5: Application Deployment

Deploy application manifests from `applications/<app>/` or from the application’s own repo (e.g. CareerIntel kustomize overlay into namespace `apps`).

Applications should define Deployments, Services, and Ingress where needed.

An application must have a working Kubernetes Service before Traefik can route traffic to it.

## Phase 6: Verification

Check cluster nodes:

```bash
kubectl get nodes
```

Check namespaces:

```bash
kubectl get namespaces
```

Check platform workloads:

```bash
kubectl get pods -n traefik
kubectl get pods -n cloudflare
```

Check services:

```bash
kubectl get services -n traefik
kubectl get services -n cloudflare
```

Check application workloads:

```bash
kubectl get all -n apps
```

## Deployment Dependencies

| Component | Dependency |
| --- | --- |
| Namespaces | Kubernetes cluster |
| Traefik | Kubernetes cluster, traefik namespace |
| Cloudflared | Kubernetes cluster, cloudflare namespace, Traefik Service |
| Shared Postgres | postgres namespace, PVC, postgres-credentials secret |
| Application Deployment | Kubernetes cluster, apps namespace, shared services reachable |
| Application Ingress | Traefik, application Service |

## Important Notes

- Apply namespace definitions before deploying workloads.
- Deploy Traefik before Cloudflared.
- Wait for Traefik readiness before deploying Cloudflared.
- Use Helm for chart-managed platform services.
- Use kubectl for standalone Kubernetes manifests.
- Keep credentials and secrets out of Git.
- Re-running deployment commands should be safe wherever possible.
