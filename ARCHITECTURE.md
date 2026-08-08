# Media Prima Audio — Nielsen Radio Campaign Planner

## Updated Solution Architecture (AWS)

> This document supersedes the original "EC2 + Docker + Nginx + SSM" compute design.
> The frontend, data, storage, security, and CI/CD source model from the original
> architecture are **kept as-is** (they were sound). The primary material change is the
> **compute tier**: we replace the self-managed EC2 host with **ECS Fargate**, and we
> **remove the in-container Nginx** reverse proxy. This revision also makes the private service
> access, CloudFront-to-ALB TLS, DNS, and release ownership explicit.

---

## 1. What changed and why

| Layer | Original design | Updated design | Reason |
|---|---|---|---|
| React frontend | S3 + CloudFront (OAC) | **Unchanged** — S3 + CloudFront (OAC) | Correct pattern for an SPA; cheap, edge-cached, nothing to patch |
| API compute | EC2 + Docker + `docker compose` deployed via SSM `send-command` | **ECS Fargate** service behind the same ALB | No OS/Docker daemon to patch, native rolling deploys + automatic rollback, no bespoke deploy script |
| Reverse proxy | Nginx inside the container | **Removed** | ALB already does TLS + routing; CloudFront already serves static assets. Uvicorn/Gunicorn binds `:8000` directly |
| Database | RDS PostgreSQL 16 Multi-AZ | **Unchanged** | Correct |
| Object storage | S3 + VPC gateway endpoint | **Unchanged** | Correct |
| Secrets | Secrets Manager at boot | **Unchanged** (injected as ECS task secrets) | Correct |
| Registry | ECR, immutable SHA tags | **Unchanged** | Correct |
| CI/CD source | GitHub Actions + OIDC (no static keys) | **Unchanged** source model; deploy target becomes ECS | Correct |

### Why ECS Fargate over EC2 for this app
- **No servers to own.** No OS patching, no Docker daemon, no disk management, no SSM deploy choreography.
- **Deployments are a built-in primitive.** ECS does rolling deploys, waits on ALB health checks, and rolls back automatically if the new tasks fail to become healthy (via deployment circuit breaker).
- **Scales trivially.** Change `desiredCount` or attach target-tracking autoscaling; no AMI baking.
- **Same everything else.** Same Docker image, same ECR, same ALB, same OIDC-based CI/CD. You lose nothing from the original security model.

### Why not App Runner
App Runner is even simpler (point at ECR and go), but gives less networking control and a less "standard enterprise" shape. Given there is an RDS in a private subnet and a strict trust-boundary story, **ECS Fargate in private subnets** is the better fit. App Runner remains a valid fallback if the team wants maximum simplicity.

---

## 2. High-level architecture

```
                            Internet (Media Planners)
                                     │  HTTPS 443
                                     ▼
                             ┌───────────────┐
                             │   Route 53    │  ALIAS → CloudFront
                             └───────┬───────┘
                                     ▼
                          ┌────────────────────┐
                          │     CloudFront      │
                          │  default /*  → S3    │  (React SPA, OAC, cached)
                          │  /api/*      → ALB   │  (caching disabled)
                          └─────┬─────────┬──────┘
                                │         │
              ┌─────────────────┘         └───────────────────┐
              ▼                                                ▼
     ┌─────────────────┐                          ┌──────────────────────────┐
     │ S3 (frontend)   │                          │  Application Load Balancer │  PUBLIC
     │ React build     │                          │  HTTPS 443 → HTTP 8000     │
     │ Private (OAC)   │                          │  ACM cert · /api/health    │
     └─────────────────┘                          └────────────┬─────────────┘
                                                                │ target group :8000
     ══════════════════ VPC 10.0.0.0/16 (2 AZs) ═══════════════╪══════════════════
                                                                ▼
                                             ┌───────────────────────────────────┐
                                             │        ECS Fargate Service         │  PRIVATE SUBNETS
                                             │  Task: FastAPI (Gunicorn/Uvicorn)  │  no public IP
                                             │  Port 8000 · N tasks across AZs    │
                                             │  Secrets from Secrets Manager      │
                                             └───────┬──────────────────┬─────────┘
                                                     │ :5432            │ S3 API (SDK)
                                                     ▼                  ▼
                                          ┌────────────────┐   ┌─────────────────────┐
                                          │ RDS PostgreSQL │   │ VPC Gateway Endpoint │→ S3 (app storage)
                                          │ 16 · Multi-AZ  │   │ com.amazonaws.…s3     │  CSVs, exports
                                          │ private only   │   └─────────────────────┘
                                          └────────────────┘

     Private service access: S3 gateway endpoint · ECR/Logs/Secrets Manager interface endpoints
     Supporting managed services: ECR · Secrets Manager · CloudWatch (logs/metrics/alarms) ·
     ACM (us-east-1 cert for CloudFront, ap-southeast-1 cert for ALB) · IAM (OIDC + task roles)
```

**Region:** `ap-southeast-1` (Singapore)
**VPC:** `10.0.0.0/16`, subnets across 2 AZs (`1a` / `1b`)

---

## 3. Component detail

### Edge & content delivery
- **Route 53** — public hosted zone; ALIAS record → CloudFront distribution.
- **CloudFront** — single distribution, two behaviors:
  - `default (/*)` → **S3 frontend origin** via **OAC** (Origin Access Control). Cached at edge.
  - `/api/*` → **ALB origin**. Caching disabled, all methods and `Authorization` forwarded,
    but the viewer `Host` header is not forwarded; CloudFront sends the dedicated origin hostname.
  - TLS via ACM cert in **us-east-1** (CloudFront requirement).
- **CloudFront ALB origin DNS** — each ALB has a dedicated Route 53 hostname such as
  `origin.planner.company.com` / `origin.staging.planner.company.com`. Those records point
  directly to the corresponding ALB and are included on the ALB's regional ACM certificate.
  CloudFront uses that hostname as its HTTPS origin; it must not use the public site hostname,
  which points back to CloudFront and would create an origin loop.
- **S3 (frontend bucket)** — holds the React build (HTML/CSS/JS). **Block Public Access ON**;
  readable only by CloudFront via OAC. Hashed assets are append-only during releases and expire
  through lifecycle only after the rollback window; `index.html` is uploaded last with no-cache
  metadata so active clients never reference assets deleted mid-release.

### Compute (changed)
- **ECS Fargate service** in the **private subnets**, no public IP.
  - **Task definition** runs one container: the FastAPI app served by **Gunicorn + Uvicorn workers** on port **8000**.
  - **No Nginx.** The ALB terminates TLS and routes; static assets never touch this container.
  - **Desired count ≥ 2** (one per AZ) for availability; optional target-tracking autoscaling on CPU/requests.
  - **Task role** (application identity) → S3 app bucket and only APIs called directly by the
    application. Signed with temporary creds — **no static AWS keys** in the image or task.
  - **Execution role** → pull image from ECR, read the specific secrets at task start, write logs to CloudWatch.
- **ALB** (public subnets, internet-facing):
  - Listener 443 (ACM cert, ap-southeast-1) forwards to target group `:8000` only when the
    CloudFront origin header matches; the default action returns 403.
  - Health check: `GET /api/health`.
  - Target type: **IP** (required for Fargate).
  - `ALB-SG` permits 443 only from the AWS-managed CloudFront origin-facing prefix list, which
    prevents users bypassing CloudFront and reaching the API origin directly.
  - CloudFront adds a secret custom origin header. The ALB forwards `/api/*` only when that
    header matches and returns 403 by default. The prefix list limits source networks; the header
    limits access to this distribution.

### Data & storage
- **RDS PostgreSQL 16**, Multi-AZ, KMS at rest, automated backups, `Publicly accessible = false`. Inbound `5432` only from the ECS task security group.
- **S3 (application bucket)** — uploaded Nielsen CSVs, reports, and exports. SSE-S3, versioning, Block Public Access ON, lifecycle → Standard-IA at 90 days, presigned URLs for download.
- **Private AWS service endpoints** — an S3 gateway endpoint plus interface endpoints for
  ECR API, ECR Docker, CloudWatch Logs, and Secrets Manager. Add SSM Messages endpoints when
  ECS Exec is enabled. This lets tasks pull images, fetch secrets, and publish logs without a
  public IP or NAT gateway. Endpoint security groups allow HTTPS from `ECS-SG` only. If the
  application calls public third-party APIs, add controlled NAT egress; VPC endpoints cover only
  the listed AWS services.

### Supporting managed services
- **ECR** — private registry, image scanning on push, immutable tags
  `mpa/fastapi-planner:<git-sha>`, and lifecycle retention. CI resolves the pushed tag to its
  digest and both environments deploy the same digest-qualified image URI.
- **Secrets Manager** — RDS credentials (rotated), JWT signing secret, third-party API keys.
  Injected into the task as ECS `secrets` (never baked into the image). Rotation must trigger a
  controlled ECS force-new-deployment because injected values are read only when a task starts;
  alternatively, the application must fetch and refresh the secret at runtime.
- **CloudWatch** — container stdout/stderr via the `awslogs` driver; alarms on 5xx, task CPU/memory, RDS connections → SNS on-call.
- **ACM** — TLS certs (us-east-1 for CloudFront, ap-southeast-1 for ALB), auto-renew.
- **IAM** — OIDC federation for GitHub Actions (deploy), least-privilege ECS task & execution roles.

---

## 4. Security / trust boundaries (unchanged model)

```
INTERNET   Browser — HTTPS 443 only
   │
DNS        Route 53 — resolves, terminates nothing
   │
EDGE       CloudFront — TLS, WAF-ready, OAC to S3
   │
PUBLIC     ALB — the only public compute-facing component; TLS terminates here
   │
PRIVATE    ECS Fargate / FastAPI — no public IP, inbound 8000 from ALB-SG only
   │
PRIVATE    RDS PostgreSQL — no public access, inbound 5432 from ECS task SG only
```

**Security groups**
- `ALB-SG`: inbound 443 from the AWS-managed CloudFront origin-facing prefix list only.
- `ECS-SG`: inbound 8000 from `ALB-SG` only.
- `RDS-SG`: inbound 5432 from `ECS-SG` only.
- `VPCE-SG`: inbound 443 from `ECS-SG` only.

**Never reachable from the internet:** ECS tasks, the RDS endpoint, both S3 buckets, the container registry.
**No SSH, no bastion.** With Fargate there is no host to SSH into at all; use ECS Exec (SSM-backed) for interactive debugging when needed.

| Layer | Control | Exposure |
|---|---|---|
| CloudFront | ACM cert, TLS 1.2+, OAC to S3, HTTP→HTTPS redirect | PUBLIC |
| S3 frontend | Block Public Access on; readable only by the distribution | PRIVATE |
| ALB | 443 from CloudFront origin-facing addresses; ACM cert; access logs to S3 | PUBLIC |
| ECS task | 8000 from ALB-SG only; task role; ECS Exec for debug | PRIVATE |
| RDS | 5432 from ECS-SG only; KMS at rest; no public access | PRIVATE |
| S3 app | Gateway endpoint + endpoint policy; SSE-S3; presigned downloads | PRIVATE |
| AWS APIs | VPC endpoints for ECR, Logs, Secrets Manager, and optional ECS Exec | PRIVATE |
| Secrets | Injected at task start by execution role; rotation enabled | PRIVATE |
| CI/CD | GitHub OIDC → short-lived role; no static AWS keys anywhere | FEDERATED |

---

## 5. Request & upload flows

### User request flow
1. User opens `https://planner.company.com` → DNS lookup.
2. Route 53 ALIAS → CloudFront distribution.
3. CloudFront serves the React build from S3 (edge cache, OAC).
4. React boots; JWT read from storage; unauthenticated users get login.
5. User navigates (client-side route, no full reload).
6. React calls `/api/...` (same origin, JWT in `Authorization`).
7. CloudFront forwards `/api/*` to the ALB (caching disabled).
8. ALB terminates HTTPS (ACM, TLS 1.2+).
9. ALB forwards HTTP to an ECS task on `:8000`.
10. FastAPI reads/writes RDS.
11. FastAPI reads/writes S3 via the gateway endpoint.
12. JSON returns along the same path.
13. React renders the dashboard.

### Nielsen CSV upload flow
1. User selects a Nielsen CSV.
2. React POSTs `multipart/form-data` to `/api/uploads`.
3. ALB → ECS task receives the upload; size/MIME/extension validated first.
4. Original CSV stored in S3 first (versioned key `raw/{campaign}/{ts}.csv`) — source always recoverable.
5. FastAPI parses with Pandas (column mapping, daypart normalisation, station/market resolution).
6. Metrics computed (Cume, AQH, Frequency, Gross Impressions, GRP, Effective Reach, CPL).
7. Processed records written to PostgreSQL in one transaction (parse failure → full rollback).
8. Success returned; dashboard refetches and re-renders.

---

## 6. Environments

Two environments, identical shape, and separate AWS resources (ideally separate AWS accounts;
at minimum separate VPC/stacks). In the selected single-account deployment, only the account-level
GitHub OIDC provider and immutable ECR repository are shared deliberately for artifact promotion.

| | Non-prod (staging) | Prod |
|---|---|---|
| Purpose | Business-user validation before release | Live |
| Domain | `staging.planner.company.com` | `planner.company.com` |
| ECS | Fargate service (smaller desired count) | Fargate service (≥2 tasks, autoscaling) |
| RDS | Single-AZ acceptable | Multi-AZ |
| Deploy trigger | Auto on merge to `main` | Manual approval gate after non-prod succeeds |

The CI/CD promotion model deploys the same immutable API image and frontend build artifact to
non-prod, waits for business approval, then promotes those exact artifacts to prod. Workflow
concurrency serializes releases, so staging cannot move on while an older release is awaiting
its production decision.
The complete model is detailed in **DEPLOYMENT.md**.

---

## 7. Can we manage this in Terraform?

**Yes — and you should.** Every component above (VPC, subnets, security groups, ALB, ECS cluster/service/task def, ECR, RDS, S3, CloudFront, Route 53, ACM, IAM roles, Secrets Manager entries, CloudWatch alarms) is fully supported by the AWS Terraform provider. Recommended approach:

- One reusable module set, instantiated per environment (`non-prod`, `prod`) with different variables.
- Remote state in a versioned, encrypted **S3 backend with native lockfiles** (`use_lockfile = true`),
  or Terraform Cloud, with one state key per environment. DynamoDB locking is deprecated for new
  Terraform configurations.
- Terraform is applied by CI using the **same GitHub OIDC** mechanism (no static keys).
- Terraform owns the ECS service and bootstraps its first task definition. Application releases
  subsequently own the environment-specific task-definition templates, register revisions, and
  update the service. Terraform ignores the service's release-managed `task_definition` pointer
  so an infrastructure apply cannot roll the application back; all other service settings remain
  Terraform-managed. CPU, memory, roles, secrets, and container settings therefore change through
  the release templates, not through two competing definitions.

Terraform code is intentionally **not** written yet (per request). DEPLOYMENT.md describes the layout and workflow so it can be added cleanly later.
