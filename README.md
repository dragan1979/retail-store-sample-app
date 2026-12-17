# Retail Store Sample App — DevOps & Infrastructure Architecture

This repository contains a microservices reference e-commerce application structured specifically for modern cloud-native deployment patterns, CI/CD automation, and GitOps-driven delivery to Azure Kubernetes Service (AKS).

## DevOps & Infrastructure Overview

```text
                                      Git Commit / PR
                                            │
                                            ▼
                      ┌───────────────────────────────────────────┐
                      │  Azure DevOps Pipelines (.azure-pipelines)│
                      │         (ubuntu-24.04 runners)            │
                      └─────────────────────┬─────────────────────┘
                                            │
                        ┌───────────────────┼───────────────────┐
                        ▼                   ▼                   ▼
                   Lint & Test         Multi-Stage        Security & Compliance
                   - Go test           Docker Build       - Gitleaks / Secret Scan
                   - Maven/JUnit                          - Trivy / Vulnerability Scan
                   - Yarn / Jest
                                            │
                                            ▼
                             Azure Container Registry (ACR)
                             (my2026registry.azurecr.io)
                                            │
                                            ▼
                           templates/update-gitops-tag.yml
                      (bumps imageTag in retail-gitops with rebase retry)
                                            │
                                            ▼
                              Argo CD ──► Private AKS Cluster
```

From an infrastructure and DevOps perspective, the repository functions as a modular monorepo:

- **Decoupled Workflows**: Each microservice maintains its own build runtime, dependency definitions, path-filtered CI pipeline, and container lifecycle.
- **GitOps Image Promotion**: CI pipelines never run `kubectl` or `helm upgrade` against AKS directly. Instead, `templates/update-gitops-tag.yml` updates `services.<service>.imageTag` in `retail-gitops` (`apps/retail-store/values.yaml`), letting Argo CD reconcile the rollout.
- **Local Development**: Docker Compose (`docker-compose.yml`) and the local Helm chart (`retail-store/`) support fast local testing with containerized databases.

## Docker & Containerization Patterns

Each service under `src/` packages an optimized multi-stage Dockerfile tailored to its language ecosystem:

### Service Container Matrix

| Service | Path | Build Strategy | Runtime / Stack | Port |
|---|---|---|---|---|
| Catalog | `src/catalog/` | Multi-stage Go build | Go / MariaDB | 8080 |
| Cart | `src/cart/` | Multi-stage Maven build | Java / Spring Boot / DynamoDB | 8080 |
| Orders | `src/orders/` | Multi-stage Maven build | Java / Spring Boot / PostgreSQL + RabbitMQ | 8080 |
| Checkout | `src/checkout/` | Multi-stage Node.js build | TypeScript / Node.js / Redis | 8080 |
| UI | `src/ui/` | Multi-stage Maven build | Java 21 / Spring Boot WebFlux | 8080 |

## CI/CD Pipeline Architecture (`.azure-pipelines/`)

The repository uses Azure DevOps Pipelines (`ubuntu-24.04`) for modular testing, vulnerability scanning, ACR image publishing, and GitOps tag promotion.

### Pipeline Structure

```text
.azure-pipelines/
├── cart-ci.yml                 # Java / Spring Boot CI Workflow
├── catalog-ci.yml              # Go CI Workflow
├── checkout-ci.yml             # TypeScript / Node.js CI Workflow
├── orders-ci.yml               # Java / Spring Boot CI Workflow
├── ui-ci.yml                   # Java 21 / Spring Boot UI CI Workflow
└── templates/
    ├── deploy-step.yml         # Shared ACR build & push step template
    └── update-gitops-tag.yml   # Updates imageTag in retail-gitops (with git pull --rebase retry)
```

### Pipeline Breakdown

#### `catalog-ci.yml` (Go)
- **Trigger**: Path-filtered to `src/catalog/**` and `.azure-pipelines/catalog-ci.yml`.
- **Execution**: Runs `go test`, builds and pushes the container image to ACR via `deploy-step.yml`, and updates `catalog.imageTag` in `retail-gitops` via `update-gitops-tag.yml`.

#### `cart-ci.yml`, `orders-ci.yml` & `ui-ci.yml` (Java / Spring Boot)
- **Trigger**: Path-filtered to `src/cart/**`, `src/orders/**`, and `src/ui/**`.
- **Execution**:
  - Configures JDK 21 and caches `~/.m2/repository` via `Cache@2` to avoid Maven Central rate limits.
  - Runs `./mvnw clean test` (with Testcontainers/Postgres integration tests where Docker is available).
  - Builds and pushes the image to ACR via `deploy-step.yml` and promotes the Git commit SHA tag to `retail-gitops` via `update-gitops-tag.yml`.

#### `checkout-ci.yml` (TypeScript / Node.js)
- **Trigger**: Path-filtered to `src/checkout/**` and `.azure-pipelines/checkout-ci.yml`.
- **Execution**: Installs dependencies, runs lint/tests, builds the production container image via `deploy-step.yml`, and updates `checkout.imageTag` in `retail-gitops` via `update-gitops-tag.yml`.

#### `templates/update-gitops-tag.yml` (GitOps Tag Promotion)
- Clones `retail-gitops` using a scoped Azure DevOps PAT (`AZURE_PAT`).
- Updates `services.<serviceName>.imageTag` in `apps/retail-store/values.yaml` to the built Git SHA (`$(Build.SourceVersion)`).
- Uses a `git pull --rebase origin main` retry loop so concurrent CI runs for different microservices never overwrite each other's tag bumps.

### Bring up Full Stack Locally via Docker Compose

```powershell
# Export Azure Artifacts PAT (Windows PowerShell)
$env:AZURE_PAT = [System.Environment]::GetEnvironmentVariable('AZURE_PAT', 'User')

# Build a single service locally
docker build --secret id=AZURE_PAT,env=AZURE_PAT -t my-cart-service:latest .

# Start the local stack with databases
docker compose up -d
```