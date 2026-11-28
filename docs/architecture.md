# Nexus Home Lab — Architecture

## 1. Overview

Nexus Home Lab is a personal self-hosted infrastructure platform designed to host experimental projects, personal applications and backend services.

The platform is managed remotely from a Mac development workstation, with a Windows machine acting as the application host.

## 2. Infrastructure

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Development | macOS | Application development and infrastructure management |
| Host | Windows 11 Pro | Runs Docker Desktop and Kubernetes |
| Container Runtime | Docker Desktop | Container execution |
| Orchestration | Kubernetes | Application lifecycle and networking |
| Ingress | Traefik | Internal HTTP traffic routing |
| Public Connectivity | Cloudflare Tunnel | External application access |
| Private Connectivity | Tailscale | Remote administration |
| Registry | Docker Hub | Container image distribution |
| Source Control | GitHub | Infrastructure and application version control |

## 3. Network Architecture

```text
                 Internet
                    |
               Cloudflare
                    |
             Cloudflare Tunnel
                    |
               Traefik
                    |
             Kubernetes Service
                    |
              Application Pod


Mac
 |
 +---- Tailscale / SSH
              |
         Windows Host
              |
         Kubernetes
```

## 4. Kubernetes Organisation

The initial cluster uses three namespaces:

- `apps`: Experimental and personal applications.
- `traefik`: Ingress controller.
- `cloudflare`: Cloudflare Tunnel connector.

Applications initially share the `apps` namespace.

## 5. Deployment Strategy

Initial deployment is manual:

1. Develop application.
2. Push source code to GitHub.
3. Build Docker image.
4. Push image to Docker Hub.
5. Deploy or update Kubernetes resources remotely.
6. Configure application routing through Traefik.

GitHub Actions automation may be introduced later.

## 6. Public Access

Cloudflare Quick Tunnel provides temporary public access during experimentation.

A named Cloudflare Tunnel and custom domain may be introduced later.

## 7. Security Principles

- SSH and Kubernetes administration remain private.
- Credentials are never committed to GitHub.
- Administrative applications should not be publicly exposed without authentication.
- Stateful applications require persistent storage and backups.
