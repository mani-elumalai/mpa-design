# Deployment Architecture & Runbook — MPA Nielsen Radio Campaign Planner

> **Audience:** whoever sets this up (written so a fresher can follow it end-to-end).
> **Goal:** On merge of a PR to `main`, GitHub Actions automatically deploys to
> **non-prod**. A **business user validates** the non-prod app, then clicks **Approve**,
> which releases the **same image** to **prod**.
> **Compute:** ECS Fargate (see ARCHITECTURE.md). **No static AWS keys anywhere.**
>
> Assumptions: the application code lives in a GitHub repo and will be cloned into this
> folder. You do not have code access yet — that's fine, this document does not depend on
> reading the app; it assumes a Dockerfile builds the FastAPI app on port `8000` and a React
> app under `frontend/` produces `frontend/dist/`. Adjust those paths to the real repository
> once it is available. The frontend must call the API through relative `/api/*` URLs so one
> immutable build can be promoted to both environments.

---

## 0. TL;DR of the toolchain decision

| Concern | Tool | Why |
|---|---|---|
| Provision & maintain infrastructure | **Terraform** | Standard AWS IaC; per-env modules; applied via GHA + OIDC |
| Build, test, push container image | **GitHub Actions** | Native to the repo |
| Deploy app + prod approval gate | **GitHub Actions** (Environments + required reviewers) | Built-in manual approval, no extra system |
| GitOps CD controller (ArgoCD / Flux) | **Not used** | Those are Kubernetes-only; we run ECS Fargate |
| AWS credentials in CI | **GitHub OIDC → IAM role (short-lived)** | **No long-lived access keys stored anywhere** |

**Key principle:** Terraform manages *infrastructure*. GitHub Actions manages *releases* (new image tags rolled onto ECS). Do **not** run `terraform apply` on every code merge.

---

## 1. Where do AWS access keys go? (Short answer: nowhere)

You do **not** store AWS access keys in GitHub. Instead you use **OIDC federation**:

1. GitHub Actions presents a signed OIDC token to AWS STS.
2. AWS trusts GitHub's OIDC provider and lets the workflow **assume an IAM role**.
3. STS returns **temporary credentials** (valid ~1 hour) scoped to exactly what the job needs.

This means:
- No `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in GitHub secrets.
- Nothing to rotate, nothing to leak.

What you *do* store in GitHub are **non-secret identifiers** (see §6): the IAM role ARN, region, ECR repo name, ECS cluster/service names. These are configuration, not credentials.

> Application secrets (DB password, JWT signing key, third-party API keys) live in **AWS Secrets Manager**, not GitHub. ECS injects them into the container at task start.

---

## 1.5 How AWS access is set up for GitHub Actions (the full walkthrough)

This is the single procedure that gives GitHub Actions the ability to talk to AWS —
**no access keys involved.** It's referenced in pieces later (§2.3, §3, §6, §8); here it is
start-to-finish. Do this once per AWS account.

### How it works (30-second mental model)
```
GitHub Actions job
   │  1. job requests an OIDC token from GitHub
   ▼
GitHub OIDC issuer  (token.actions.githubusercontent.com)
   │  2. issues a signed JWT describing: this repo, this branch, this environment
   ▼
AWS STS  ── AssumeRoleWithWebIdentity ──►  checks the token against:
   │            • the IAM OIDC provider (is this issuer trusted?)
   │            • the role's trust policy (is this repo+environment allowed?)
   ▼
Temporary AWS credentials (valid ~1h, scoped to the role's permissions)
   │
   ▼
Job runs aws/ecr/ecs commands with those temp creds
```

### Step A — Create the IAM OIDC identity provider (once per account)
Tells AWS to trust tokens issued by GitHub.
- **Provider URL:** `https://token.actions.githubusercontent.com`
- **Audience:** `sts.amazonaws.com`

Console: *IAM → Identity providers → Add provider → OpenID Connect*.
CLI:
```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```
(Terraform should own this after bootstrap via `aws_iam_openid_connect_provider`. If it was
created with the console or CLI, import it into state before applying; do not create a duplicate.)

### Step B — Create the deploy role(s) that GitHub can assume
One role per environment: `gha-deploy-nonprod` and `gha-deploy-prod`.
Each has:
- a **trust policy** — *who* may assume it (locked to your repo + that GitHub Environment). Full JSON in **§3.1**.
- a **permissions policy** — *what* it may do (push to ECR, update ECS). Full JSON in **§3.2**.

The critical line in the trust policy is the `sub` condition, e.g.:
```
"token.actions.githubusercontent.com:sub": "repo:media-prima/audio-planner:environment:prod"
```
This means: only a workflow job **in this repo** running **in the `prod` GitHub Environment**
can assume the prod role. That single string is what stops a non-prod job from touching prod.

### Step C — Tell GitHub which role to use
Store the role ARN as a **GitHub Environment variable** (not a secret — it's just an identifier):
`AWS_DEPLOY_ROLE_ARN` per environment (see §6.2). The `non-prod` environment gets the
non-prod role ARN; the `prod` environment gets the prod role ARN.

### Step D — Grant the workflow permission to request a token
In the workflow file, at job or top level:
```yaml
permissions:
  id-token: write   # allows the job to request the GitHub OIDC token
  contents: read
```
**If you forget this line, OIDC fails** with "Not authorized to perform sts:AssumeRoleWithWebIdentity."

### Step E — Assume the role in the job
```yaml
- name: Configure AWS credentials (OIDC)
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
    aws-region: ${{ vars.AWS_REGION }}
```
Every AWS command after this step runs with the temporary credentials. Nothing to clean up;
they expire on their own.

### What this means for you (single repo)
- Your repo `media-prima/audio-planner` holds both the app and `/infra`.
- The **same repo** maps to **two GitHub Environments** (`non-prod`, `prod`), each pinned to
  its own IAM role via the `sub` condition. Same code, isolated deploy identities.
- If you also run Terraform from this repo (see §10), give it a **separate** role
  (`gha-terraform-*`) with broader permissions — don't reuse the app-deploy role.

> **Zero AWS access keys** are created or stored anywhere in this setup. If anyone suggests
> putting `AWS_ACCESS_KEY_ID` in GitHub secrets, the answer is no — that's what OIDC replaces.

---

## 2. One-time AWS foundation (bootstrap once, then manage with Terraform)

You need these to exist before the pipeline can run. Use an authorised administrator identity once
to create the Terraform state backend, GitHub OIDC provider, and narrowly trusted
`gha-terraform-*` roles. Then import or declare those bootstrap resources in Terraform so there is
one owner. All subsequent plans and applies use OIDC; no static CI keys are introduced.

### 2.1 Accounts / environments
**Decision: one AWS account**, two isolated stacks (`non-prod` and `prod`). Everything is
duplicated and name-suffixed per environment except for the explicitly shared OIDC provider and
immutable ECR repository:

- Separate **VPCs** (e.g. `10.0.0.0/16` prod, `10.1.0.0/16` non-prod) — no peering.
- Separate ECS clusters/services and task-definition families: `mpa-prod` / `mpa-nonprod` and
  `planner-api-prod` / `planner-api-nonprod`.
- Separate RDS instances, S3 buckets, secrets, security groups, log groups.
- Separate IAM deploy roles: `gha-deploy-prod` / `gha-deploy-nonprod`.
- **One** IAM OIDC provider (it's account-level, so it's shared — the isolation is enforced
  by each role's trust-policy `sub` condition, not by the provider).
- **One shared ECR repository** is the intentional exception so both environments consume the
  same image digest. Resource policies and deployment permissions still remain environment-scoped.

> Single-account is fine for this workload. The main thing you give up vs multi-account is a
> hard billing/blast-radius boundary; you compensate with separate VPCs, least-privilege
> roles, and the per-environment `sub` conditions so a non-prod deploy can never reach prod.

### 2.2 Per-environment infrastructure (from ARCHITECTURE.md)
- VPC (2 AZs), public + private subnets, route tables, S3 gateway endpoint, and interface
  endpoints for ECR API, ECR Docker, CloudWatch Logs, and Secrets Manager
- ALB (public), target group `:8000`, ACM cert (ap-southeast-1), and a 443 listener whose
  matching CloudFront-header rule forwards to the target group while its default returns 403
- ECS cluster + Fargate service + task definition (FastAPI on `:8000`)
- One shared ECR repository (the deliberate promotion exception; see §4)
- RDS PostgreSQL 16 (Multi-AZ in prod)
- S3 app bucket + S3 frontend bucket
- CloudFront distribution + ACM cert (us-east-1) + Route 53 records
- Secrets Manager secrets
- Security groups (`ALB-SG`, `ECS-SG`, `RDS-SG`, `VPCE-SG`)
- CloudWatch log group + alarms
- IAM: ECS **task role**, ECS **execution role**, and the **GitHub deploy role** (§3)

Fargate tasks have no public IP. The S3 gateway endpoint is also used when ECR downloads image
layers; the interface endpoints let the task authenticate to ECR, fetch secrets, and send logs
without NAT. Add the `ssmmessages` interface endpoint if ECS Exec is enabled (plus any endpoints
required by the chosen transcript logging and KMS configuration). If the
application must call a public third-party API, endpoints are not enough: provide controlled
internet egress (normally NAT gateways, one per AZ in prod) and restrict it as required.

### 2.3 GitHub OIDC provider in AWS (once per account)
Create the IAM OIDC identity provider:
- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

Then create the **deploy role** trusted by that provider (§3).

---

## 3. The GitHub deploy IAM role (per environment)

Create one deploy role **per environment** (`gha-deploy-nonprod`, `gha-deploy-prod`). Each trusts GitHub OIDC but is **scoped to a specific repo and environment** so a non-prod job can never touch prod.

### 3.1 Trust policy (who can assume it)
Restrict by repo and by GitHub Environment. Example for prod:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:media-prima/audio-planner:environment:prod"
      }
    }
  }]
}
```

For non-prod, use `...:environment:non-prod` and the same account-level provider.

> The `sub` condition is the important security control: it ties the role to **that repo** and **that GitHub Environment**. A workflow job running in the `non-prod` environment cannot assume the prod role, and vice-versa.

### 3.2 Permissions policy (what it can do)
Least-privilege. The example below is the **non-prod** role, which builds and pushes the image.
Replace every `<ENV_...>` placeholder with non-prod resources. The prod role uses the same
service/frontend statements with prod resources, but omits `EcrLogin` and `EcrPushPull` because
the prod deploy does not rebuild or push the image.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrLogin",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "EcrPushPull",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage",
        "ecr:DescribeImages",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "arn:aws:ecr:ap-southeast-1:<ACCOUNT_ID>:repository/mpa/fastapi-planner"
    },
    {
      "Sid": "EcsRegisterAndReadTaskDefinition",
      "Effect": "Allow",
      "Action": [
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeTaskDefinition"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DeployOnlyToEnvironmentService",
      "Effect": "Allow",
      "Action": [
        "ecs:DescribeServices",
        "ecs:UpdateService"
      ],
      "Resource": "arn:aws:ecs:ap-southeast-1:<ACCOUNT_ID>:service/<ENV_CLUSTER>/<ENV_SERVICE>"
    },
    {
      "Sid": "PassTaskRoles",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::<ACCOUNT_ID>:role/mpa-<ENV>-ecs-task-role",
        "arn:aws:iam::<ACCOUNT_ID>:role/mpa-<ENV>-ecs-execution-role"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ecs-tasks.amazonaws.com"
        }
      }
    },
    {
      "Sid": "DeployFrontend",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::<ENV_FRONTEND_BUCKET>"
    },
    {
      "Sid": "WriteFrontendObjects",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<ENV_FRONTEND_BUCKET>/*"
    },
    {
      "Sid": "InvalidateFrontendCache",
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateInvalidation",
        "cloudfront:GetInvalidation"
      ],
      "Resource": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<ENV_DISTRIBUTION_ID>"
    }
  ]
}
```

`ecr:GetAuthorizationToken` is an account-level action and must use `Resource: "*"`. Tighten
the ECS permissions with IAM condition keys and known resource ARNs during Terraform
implementation; `RegisterTaskDefinition` itself cannot be resource-scoped. Environment-specific
`iam:PassRole` resources prevent non-prod from registering a runnable task with prod identities,
and the service ARN prevents it from rolling that task onto prod. Substitute each environment's
frontend bucket and distribution in its role policy.

---

## 4. ECR strategy (one repo, promote the same image)

Use a **single ECR repository** and **promote the identical image digest** from non-prod to prod.
This guarantees "what business validated is exactly what ships."

- Repo: `mpa/fastapi-planner`
- Tag: the **git commit SHA** (immutable). Never reuse a tag.
- Build job: push `<sha>`, resolve its `sha256:...` digest from ECR, and output
  `<registry>/mpa/fastapi-planner@sha256:...`.
- Non-prod and prod: render that same digest-qualified URI into each task definition; no rebuild.

This runbook chooses one AWS account, so both services consume the exact same digest-qualified URI and
digest. If the environments later move to separate accounts, copy the image by digest and verify
the destination digest before promotion; separate registry URIs are not literally the same URI.

The React build follows the same rule. Build it once, archive it as a GitHub Actions artifact,
deploy that artifact to the non-prod frontend bucket, and reuse the same artifact after prod
approval. Do not rebuild with environment-specific values; use relative `/api/*` URLs and runtime
configuration if environment-specific browser settings become necessary.

---

## 5. The end-to-end flow

```
Developer opens PR ──► review ──► merge to main
        │
        ▼
GitHub Actions workflow triggers (on: push → main)
        │
        ├─ Job 1: BUILD, TEST & PUBLISH
        │     • checkout
        │     • run tests (pytest / npm test)
        │     • build React once and upload the build artifact
        │     • docker build, tag = <git-sha>
        │     • assume gha-deploy-nonprod via OIDC
        │     • docker push to ECR
        │
        ├─ Job 2: DEPLOY NON-PROD   (needs Job 1)
        │     • environment: non-prod   (auto, no approval)
        │     • assume gha-deploy-nonprod via OIDC
        │     • register new task def with image=<registry/repo@digest>
        │     • ecs update-service + wait for stable (health checks)
        │     • sync the same frontend artifact to non-prod S3 + invalidate CloudFront
        │
        │        ── Business user opens staging.planner.company.com,
        │           validates the release ──
        │
        └─ Job 3: DEPLOY PROD       (needs Job 2)
              • environment: prod    ⛔ REQUIRED REVIEWERS (approval gate)
              • business/release approver clicks "Approve" in GitHub
              • assume gha-deploy-prod via OIDC
              • register new task def with the SAME image digest
              • ecs update-service + wait for stable
              • sync the SAME frontend artifact to prod S3 + invalidate CloudFront
```

The **prod approval gate** is a native GitHub feature: **Settings → Environments → `prod` → Required reviewers**. The `prod` job simply declares `environment: prod`, and GitHub pauses the run until an authorised reviewer approves. Workflow-level concurrency serializes releases: a newer merge waits while the current release is validated. This guarantees that the approved artifacts are still running in non-prod, and avoids cancelling a production rollout after ECS has accepted it.

---

## 5.1 Repo strategy & workflow triggers (one repo, three workflows)

**Decision: one repo** holds both the application code and the infrastructure code (under
`/infra`). We do **not** use a separate infra repo. To keep the two concerns from interfering,
we use separate CI, release, and infrastructure workflow files. CI runs on every PR so its
required status check is always reported; release and infrastructure workflows use `paths:`
filters after merge.

### Repo layout
```
audio-planner/                 ← single GitHub repo: media-prima/audio-planner
├── app/                        ← FastAPI application code (you'll clone this in)
├── frontend/                   ← React app; build output is frontend/dist/
├── Dockerfile                  ← builds the app image on :8000
├── taskdef/
│   ├── non-prod.json           ← env-specific roles/secrets; image swapped at deploy time
│   └── prod.json
├── infra/                      ← Terraform (see §10) — infrastructure only
│   ├── modules/
│   └── envs/{non-prod,prod}/
└── .github/workflows/
    ├── ci.yml                  ← REQUIRED PR check (always runs)
    ├── deploy.yml              ← APP release pipeline   (build → non-prod → approve → prod)
    └── terraform.yml           ← INFRA pipeline         (plan on PR → apply on merge)
```

### Three workflows and their triggers

**`ci.yml` — runs on every PR:**
```yaml
on:
  pull_request:
```

Run backend and frontend tests here. Do not add a `paths:` filter to this workflow when its check
is required by branch protection: an absent path-filtered workflow can leave the required check
unreported and block unrelated PRs. Optimise later with an internal change-detection job if test
cost becomes material, but always complete the required `ci` check.

**`deploy.yml` — runs on application-release changes only** (ignores infra and docs):
```yaml
on:
  push:
    branches: [main]
    paths:
      - 'app/**'
      - 'frontend/**'
      - 'Dockerfile'
      - 'requirements.txt'
      - 'taskdef/**'
      - '.github/workflows/deploy.yml'
      # explicitly NOT infra/** — infra changes must not trigger an app deploy
```

**`terraform.yml` — runs on infra changes only:**
```yaml
on:
  pull_request:
    paths:
      - 'infra/**'
      - '.github/workflows/terraform.yml'
  push:
    branches: [main]
    paths:
      - 'infra/**'
      - '.github/workflows/terraform.yml'
```

### How it behaves in practice
| You change… | `ci.yml` on PR? | `deploy.yml` on merge? | `terraform.yml`? |
|---|---|---|---|
| App, frontend, dependencies, Dockerfile, or task templates | yes | yes | no |
| `infra/**` | yes | no | plan on PR, apply on merge |
| A README / `*.md` | yes | no | no |

> **Rule:** do not mix application and infrastructure changes that depend on each other in one
> PR. The post-merge workflows run independently and provide no ordering guarantee. Merge the
> infrastructure PR first, wait for apply to finish, then merge the application PR.

### Why not a separate infra repo?
A separate `mpa-infra` repo is also valid (stronger isolation, distinct reviewers), but for a
single small team on a single AWS account it adds a second repo, a second OIDC role wiring, and
cross-repo coordination for little benefit. **One repo + `paths:` filters gives the same
separation of pipelines with less overhead.** (The two IAM roles — `gha-deploy-*` for releases
and `gha-terraform-*` for infra — still keep AWS permissions separate regardless of repo count.)

---

## 6. GitHub configuration (secrets, variables, environments)

### 6.1 Create two GitHub Environments
`Repo → Settings → Environments → New environment`

1. **`non-prod`** — no protection rules (deploys automatically).
2. **`prod`** — enable **Required reviewers** and add the business validator(s) / release owner. Optionally add a **wait timer** and restrict to the `main` branch.

### 6.2 Environment-scoped variables (NOT secrets — these are non-sensitive)
Set these per environment (`Settings → Environments → <env> → Environment variables`):

| Name | Example (non-prod) | Example (prod) |
|---|---|---|
| `AWS_REGION` | `ap-southeast-1` | `ap-southeast-1` |
| `AWS_DEPLOY_ROLE_ARN` | `arn:aws:iam::123456789012:role/gha-deploy-nonprod` | `arn:aws:iam::123456789012:role/gha-deploy-prod` |
| `ECR_REPOSITORY` | `mpa/fastapi-planner` | `mpa/fastapi-planner` |
| `ECS_CLUSTER` | `mpa-nonprod` | `mpa-prod` |
| `ECS_SERVICE` | `planner-api` | `planner-api` |
| `CONTAINER_NAME` | `planner-api` | `planner-api` |
| `TASK_DEFINITION_FILE` | `taskdef/non-prod.json` | `taskdef/prod.json` |
| `FRONTEND_BUCKET` | `mpa-frontend-nonprod` | `mpa-frontend-prod` |
| `CLOUDFRONT_DISTRIBUTION_ID` | `E123NONPROD` | `E456PROD` |
| `APP_URL` | `https://staging.planner.company.com` | `https://planner.company.com` |

> These are **variables**, not secrets, because they're identifiers, not credentials. The IAM role ARN is safe to expose; assuming it still requires a valid OIDC token from *this* repo+environment.
> The task templates use distinct families (`planner-api-nonprod` and `planner-api-prod`) and
> environment-specific task/execution roles and secret ARNs. Task-definition families are
> regional account resources, not cluster-scoped, so reusing a family would mix revisions.

### 6.3 GitHub secrets — what (if anything) goes here
With OIDC you typically need **no AWS secrets at all**. Only add repo/environment **secrets** if a specific tool genuinely needs a token that can't be federated, e.g.:

| Possible secret | When you need it |
|---|---|
| `SONAR_TOKEN`, `SNYK_TOKEN` | If you add third-party code scanning |
| `SLACK_WEBHOOK_URL` | If you post deploy notifications |

**Do NOT put here:** AWS access keys, DB passwords, JWT signing secret, third-party API keys used by the app. Those belong in **AWS Secrets Manager** and are injected into ECS at runtime (§7).

### 6.4 Branch protection on `main`
`Settings → Branches → Add rule` for `main`:
- Require a pull request before merging + at least one approval.
- Require the always-reported `ci.yml` build/test check to pass.
- (Optional) Require linear history.

---

## 7. Where application secrets live (AWS Secrets Manager)

The app's runtime secrets are stored in **AWS Secrets Manager** (one secret set per environment) and referenced by the ECS **task definition** so they're injected as environment variables at container start:

```jsonc
// excerpt of the ECS container definition
"secrets": [
  { "name": "DATABASE_URL",    "valueFrom": "arn:aws:secretsmanager:ap-southeast-1:<ACCT>:secret:mpa/nonprod/database_url" },
  { "name": "JWT_SIGNING_KEY", "valueFrom": "arn:aws:secretsmanager:ap-southeast-1:<ACCT>:secret:mpa/nonprod/jwt_key" },
  { "name": "NIELSEN_API_KEY", "valueFrom": "arn:aws:secretsmanager:ap-southeast-1:<ACCT>:secret:mpa/nonprod/nielsen_api_key" }
]
```

- The **ECS execution role** is granted `secretsmanager:GetSecretValue` on exactly these secret ARNs.
- Secrets Manager handles rotation, but ECS-injected values are read only at task startup. Route a
  successful rotation event through EventBridge to a controlled `ecs:UpdateService` force-new-
  deployment, or have the application retrieve and refresh the value dynamically. Test database
  connection behavior during rotation before enabling it in prod.
- Secrets are **never** in the image, in Git, or in GitHub.

---

## 8. The GitHub Actions workflow (reference)

Save as `.github/workflows/deploy.yml`. The example assumes the backend dependencies are at the
repo root and the React app uses npm under `frontend/`; adapt only those build commands and paths
to the actual project. It builds each artifact once and promotes it without rebuilding.

```yaml
name: deploy

on:
  push:
    branches: [main]
    paths:
      - 'app/**'
      - 'frontend/**'
      - 'Dockerfile'
      - 'requirements.txt'
      - 'taskdef/**'
      - '.github/workflows/deploy.yml'

# Keep staging fixed while its release awaits a production decision.
concurrency:
  group: deploy-main
  cancel-in-progress: false

permissions:
  id-token: write     # REQUIRED for OIDC
  contents: read

jobs:
  # ────────────────────────────────────────────────
  build-test-publish:
    runs-on: ubuntu-latest
    environment: non-prod            # uses non-prod vars + role for the push
    outputs:
      image_uri: ${{ steps.publish.outputs.image_uri }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - name: Test API
        run: |
          pip install -r requirements.txt
          pytest

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json
      - name: Test and build frontend
        working-directory: frontend
        run: |
          npm ci
          npm test -- --run
          npm run build

      - name: Archive immutable frontend build
        uses: actions/upload-artifact@v4
        with:
          name: frontend-${{ github.sha }}
          path: frontend/dist
          if-no-files-found: error
          retention-days: 30

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Login to ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push immutable API image
        id: publish
        env:
          REGISTRY: ${{ steps.ecr.outputs.registry }}
          REPO: ${{ vars.ECR_REPOSITORY }}
        run: |
          IMAGE_URI="$REGISTRY/$REPO:$GITHUB_SHA"
          docker build -t "$IMAGE_URI" .
          docker push "$IMAGE_URI"
          DIGEST=$(aws ecr describe-images --repository-name "$REPO" \
            --image-ids imageTag="$GITHUB_SHA" \
            --query 'imageDetails[0].imageDigest' --output text)
          test "$DIGEST" != "None"
          echo "image_uri=$REGISTRY/$REPO@$DIGEST" >> "$GITHUB_OUTPUT"

  # ────────────────────────────────────────────────
  deploy-nonprod:
    needs: build-test-publish
    runs-on: ubuntu-latest
    environment: non-prod            # auto-deploy, no approval
    steps:
      - uses: actions/checkout@v4

      - uses: actions/download-artifact@v4
        with:
          name: frontend-${{ github.sha }}
          path: frontend-dist

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Render new task definition
        id: taskdef
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: ${{ vars.TASK_DEFINITION_FILE }}
          container-name: ${{ vars.CONTAINER_NAME }}
          image: ${{ needs.build-test-publish.outputs.image_uri }}

      - name: Deploy to ECS (wait for stable)
        uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.taskdef.outputs.task-definition }}
          service: ${{ vars.ECS_SERVICE }}
          cluster: ${{ vars.ECS_CLUSTER }}
          wait-for-service-stability: true

      - name: Deploy frontend artifact
        env:
          BUCKET: ${{ vars.FRONTEND_BUCKET }}
          DISTRIBUTION_ID: ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }}
        run: |
          aws s3 sync frontend-dist "s3://$BUCKET" \
            --exclude "index.html" \
            --cache-control "public,max-age=31536000,immutable"
          aws s3 cp frontend-dist/index.html "s3://$BUCKET/index.html" \
            --cache-control "no-cache,no-store,must-revalidate" \
            --content-type "text/html"
          INVALIDATION_ID=$(aws cloudfront create-invalidation \
            --distribution-id "$DISTRIBUTION_ID" --paths "/*" \
            --query 'Invalidation.Id' --output text)
          aws cloudfront wait invalidation-completed \
            --distribution-id "$DISTRIBUTION_ID" --id "$INVALIDATION_ID"

      - name: Smoke test non-prod
        env:
          APP_URL: ${{ vars.APP_URL }}
        run: curl --fail --retry 5 --retry-delay 10 "$APP_URL/api/health"

  # ────────────────────────────────────────────────
  deploy-prod:
    needs: [build-test-publish, deploy-nonprod]
    runs-on: ubuntu-latest
    environment: prod                # ⛔ REQUIRED REVIEWERS = approval gate
    steps:
      - uses: actions/checkout@v4

      - uses: actions/download-artifact@v4
        with:
          name: frontend-${{ github.sha }}
          path: frontend-dist

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}   # prod role
          aws-region: ${{ vars.AWS_REGION }}

      - name: Render new task definition (same image URI)
        id: taskdef
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: ${{ vars.TASK_DEFINITION_FILE }}
          container-name: ${{ vars.CONTAINER_NAME }}
          image: ${{ needs.build-test-publish.outputs.image_uri }}

      - name: Deploy to ECS prod (wait for stable)
        uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.taskdef.outputs.task-definition }}
          service: ${{ vars.ECS_SERVICE }}
          cluster: ${{ vars.ECS_CLUSTER }}
          wait-for-service-stability: true

      - name: Deploy same frontend artifact
        env:
          BUCKET: ${{ vars.FRONTEND_BUCKET }}
          DISTRIBUTION_ID: ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }}
        run: |
          aws s3 sync frontend-dist "s3://$BUCKET" \
            --exclude "index.html" \
            --cache-control "public,max-age=31536000,immutable"
          aws s3 cp frontend-dist/index.html "s3://$BUCKET/index.html" \
            --cache-control "no-cache,no-store,must-revalidate" \
            --content-type "text/html"
          INVALIDATION_ID=$(aws cloudfront create-invalidation \
            --distribution-id "$DISTRIBUTION_ID" --paths "/*" \
            --query 'Invalidation.Id' --output text)
          aws cloudfront wait invalidation-completed \
            --distribution-id "$DISTRIBUTION_ID" --id "$INVALIDATION_ID"

      - name: Smoke test prod
        env:
          APP_URL: ${{ vars.APP_URL }}
        run: curl --fail --retry 5 --retry-delay 10 "$APP_URL/api/health"
```

> Notes:
> - `taskdef/non-prod.json` and `taskdef/prod.json` are checked-in templates because task/execution role and secret ARNs differ by environment. The workflow changes only the image.
> - The `environment:` on each job is what wires GitHub to the correct **variables/role** and, for `prod`, the **approval gate**.
> - `wait-for-service-stability: true` makes the job fail if ECS can't reach a healthy steady state — combine with the ECS **deployment circuit breaker** for automatic rollback.
> - The frontend build must use content-hashed asset filenames. The workflow uploads assets with
>   immutable caching, uploads `index.html` last with no-cache headers, and waits for CloudFront
>   invalidation before smoke testing.
> - Do not delete old hashed assets during deployment: clients may still have an older HTML file
>   open. Expire unused asset versions later with a conservative S3 lifecycle policy that exceeds
>   the rollback window.

### 8.1 How the ECS rollout is actually triggered (important to understand)

There is **no separate deploy trigger, no webhook, and no controller watching ECR**. The
deployment is simply the **next job in the same workflow run**, chained with `needs:`. Pushing
the image to ECR does *nothing* on its own — ECS only rolls out when the workflow **explicitly
tells it to**. This is a **push-based** model (the pipeline commands the deploy), which is why
you do **not** need ArgoCD/Flux (those are pull-based and Kubernetes-only).

The exact mechanism, step by step:

```
build-test-publish job
   • docker push <registry>/mpa/fastapi-planner:<sha> → ECR, then resolve its digest
   • upload frontend-<sha> artifact                    → GitHub Actions artifact storage
   • outputs: image_uri = <registry>/<repo>@<digest>  (passed to both deploy jobs)
        │  needs:
        ▼
deploy-nonprod job
   1. amazon-ecs-render-task-definition                 → produces a NEW task-def JSON whose
      (swaps `image` to …:<sha> in taskdef/*.json)         container image = the <sha> just built
   2. amazon-ecs-deploy-task-definition                 → this is the trigger:
        • ecs:RegisterTaskDefinition   (new revision)      registers the new revision, then
        • ecs:UpdateService            (point svc at it)   calls UpdateService — ECS starts a
                                                            ROLLING deployment automatically
   3. wait-for-service-stability: true                  → job blocks until ECS reports steady
                                                            state (new tasks pass ALB health
                                                            checks, old tasks drained) or fails
```

So the single line that "kicks off" the rollout is the **`UpdateService` call** made by
`amazon-ecs-deploy-task-definition`. Once the service points at the new task-definition
revision, ECS does the rest: launch new tasks → wait for `GET /api/health` to pass on the ALB
target group → shift traffic → stop old tasks. If the new tasks never become healthy, the
**deployment circuit breaker** (§9) rolls back to the previous revision on its own.

**Prod is identical**, except the `deploy-prod` job first pauses on the `environment: prod`
approval gate; after approval it deploys the same complete image URI and downloads the same
frontend artifact. Nothing is rebuilt, so what business validated is what ships.

> Mental check: "image built" ≠ "deployed." A build with no following `UpdateService` call
> leaves the image sitting in ECR, unused. The deploy job is what makes it live.

---

## 9. Rollback

- **Automatic:** enable the ECS **deployment circuit breaker** with `rollback: true`. If new tasks fail health checks, ECS reverts to the last good task definition automatically.
- **Manual:** use a dedicated `workflow_dispatch` rollback workflow that accepts a previously
  released commit SHA. It resolves that immutable ECR image, downloads the retained frontend
  artifact (or a durable release copy in a versioned artifact bucket), deploys both, and records
  the rollback. Do not re-run only the prod job from an old run: artifacts may have expired and
  GitHub environment approval still applies.

---

## 10. Managing the infrastructure in Terraform (layout, not code yet)

Terraform owns the infrastructure in §2.2, with the release ownership exception below. Per the
repo decision in **§5.1**, this lives in the
**same repo under `/infra`** and is driven by its **own** `terraform.yml` workflow (triggered
by `infra/**` path changes), kept separate from the app `deploy.yml`. Suggested layout:

```
infra/
├── modules/
│   ├── network/        # VPC, subnets, route tables, gateway/interface endpoints, SGs
│   ├── ecr/            # ECR repo + lifecycle policy
│   ├── ecs/            # cluster, bootstrap task def, service, autoscaling
│   ├── alb/            # ALB, listeners, target group, ACM (ap-southeast-1)
│   ├── rds/            # PostgreSQL, subnet group, params
│   ├── frontend/       # S3 (frontend) + CloudFront + OAC + ACM (us-east-1)
│   ├── dns/            # Route 53 records
│   ├── secrets/        # Secrets Manager entries
│   ├── observability/  # CloudWatch log groups, alarms, SNS
│   └── iam/            # OIDC provider, gha-deploy role, ecs task/exec roles
├── envs/
│   ├── non-prod/
│   │   ├── main.tf         # instantiates modules with non-prod vars
│   │   ├── backend.tf      # remote state key: non-prod
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       ├── backend.tf      # remote state key: prod
│       └── terraform.tfvars
└── README.md
```

**State:** use a versioned, encrypted **S3 backend with native lockfiles**
(`use_lockfile = true`), one state key per environment, or Terraform Cloud. DynamoDB-based state
locking is deprecated for new Terraform configurations.
**How it runs:** a separate GitHub Actions workflow (`terraform.yml`) that:
- Runs `terraform plan` on PRs touching `infra/**` and posts the plan.
- Runs `terraform apply` on merge to `main`, **using the same OIDC pattern** (a dedicated `gha-terraform-*` role with broader permissions than the deploy role, still no static keys).
- Gate `prod` applies behind the same GitHub Environment approval mechanism.

**Division of responsibility (important):**
- **Terraform** = infrastructure lifecycle (create/modify/destroy resources). Runs occasionally.
- **deploy.yml** = application release (task-definition revisions, service image rollout, and
  frontend content). Runs on every application merge.
- Terraform creates a bootstrap task definition and the ECS service, then sets
  `lifecycle { ignore_changes = [task_definition] }` on the service. The checked-in
  `taskdef/non-prod.json` and `taskdef/prod.json` templates are thereafter the source of truth for
  release-time CPU, memory, roles, secrets, container settings, and image revisions. Do not also
  mutate those fields in Terraform; update and review the templates through the release pipeline.
Keep them in separate workflows so app releases never trigger infra applies.

---

## 11. First-time bring-up checklist (order matters)

1. [ ] Confirm the single AWS account and plan two isolated stacks (`non-prod`, `prod`) with separate VPCs (§2.1).
2. [ ] With an administrator identity, create the encrypted/versioned Terraform state bucket, GitHub OIDC provider, and environment-scoped `gha-terraform-*` roles; import bootstrap resources into Terraform state.
3. [ ] Create GitHub Environments **`non-prod`** and **`prod`**; add required reviewers and a `main` deployment-branch rule to `prod`.
4. [ ] Configure Terraform environment variables with the Terraform role ARNs and region.
5. [ ] Provision infrastructure per environment (network → rds → ecr → alb → ecs → frontend → dns → secrets → iam → observability).
6. [ ] Put real application secret values into **Secrets Manager** and configure/test the post-rotation task replacement mechanism.
7. [ ] Add the application deployment variables from §6.2 to each GitHub Environment.
8. [ ] Add `Dockerfile`, `frontend/`, both environment task templates, and all three GitHub workflows.
9. [ ] Add branch protection on `main`, requiring the always-reported `ci.yml` check.
10. [ ] Link the domain with delegated Route 53 DNS per §11A.
11. [ ] Open a test PR, merge, and confirm non-prod deploys both artifacts automatically.
12. [ ] Validate `staging.planner.company.com` as a business user.
13. [ ] Click **Approve** on the `prod` job and confirm prod deploys the same API image and frontend artifact.
14. [ ] Verify rollback for both API and frontend; test the ECS circuit breaker with a failing image.

---

## 11A. Linking the Hostinger domain to the deployed site (Route 53)

The domain remains registered at Hostinger. The safe default is to delegate only
`planner.company.com` to Route 53 and leave the parent `company.com` zone, email, and all other
records at the existing DNS provider. Replacing the entire domain's nameservers is appropriate
only after every existing record has been inventoried and migrated. A Route 53 public hosted zone
costs about $0.50/month plus query charges; Route 53 ALIAS queries to AWS resources are free.

### Important: you never point DNS at ECS directly
ECS tasks have no stable public address and live in private subnets. The public entry point is
**CloudFront** (for the SPA and `/api/*`). So "link the domain to the ECS site" really means:

```
Hostinger DNS for company.com        Route 53 delegated zone       AWS resources
─────────────────────────────         ───────────────────────       ─────────────
NS planner.company.com ───────►  Hosted zone: planner.company.com
                               │
                               ├─ planner.company.com          ─ALIAS─►  CloudFront (prod dist)
                               │                                            ├ default /* → S3 (SPA)
                               │                                            └ /api/*    → origin.planner… → ALB
                               │
                               └─ staging.planner.company.com  ─ALIAS─►  CloudFront (non-prod dist)
                                                                            ├ default /* → S3 (SPA)
                                                                            └ /api/*    → origin.staging… → ALB
```

Each environment gets **its own CloudFront distribution and its own ALB**; the only thing they
share is the delegated hosted zone. Dedicated origin records point directly to the ALBs so
CloudFront can establish TLS without using a public site hostname that loops back to CloudFront.

### Environment → hostname mapping
| Environment | Hostname | Points to |
|---|---|---|
| prod | `planner.company.com` | prod CloudFront distribution |
| non-prod | `staging.planner.company.com` | non-prod CloudFront distribution |
| prod origin | `origin.planner.company.com` | prod ALB; used only by CloudFront |
| non-prod origin | `origin.staging.planner.company.com` | non-prod ALB; used only by CloudFront |

Using a `staging.` prefix on the same domain is exactly right — one hosted zone serves both.

### Step 1 — Create the delegated Route 53 hosted zone
Create a **public hosted zone** for `planner.company.com`:

```bash
aws route53 create-hosted-zone \
  --name planner.company.com \
  --caller-reference "mpa-$(date +%s)"
```
Route 53 returns **4 nameservers** (e.g. `ns-123.awsdns-45.net`, …). Note them.

> Terraform equivalent later: `aws_route53_zone`. Read the NS set from its `name_servers` output.

### Step 2 — Delegate the planner subdomain in Hostinger (one-time, manual)
In the DNS zone editor that is authoritative for `company.com`:
1. Add four `NS` records with host/name `planner`, one for each Route 53 nameserver.
2. Remove any conflicting `A`, `AAAA`, or `CNAME` record at `planner.company.com`.
3. Do **not** replace the nameservers for `company.com`; that would move the whole DNS zone.
4. Save and retain a screenshot/change record for the handover.

Propagation typically takes minutes to a few hours (up to 48h worst case). Verify with:
```bash
dig NS planner.company.com +short   # should return the four awsdns nameservers
```

If the organization intentionally wants Route 53 to host all of `company.com`, first export and
recreate every current record (especially MX, TXT, DKIM, DMARC, verification, and service records),
validate the Route 53 zone, account for DNSSEC, lower TTLs, and only then change registrar
nameservers. That is a separate DNS migration, not required for this application.

### Step 3 — Request ACM certificates (DNS-validated)
Two certs are needed because of where they attach (see ARCHITECTURE.md):

| Cert covers | ACM region | Attaches to |
|---|---|---|
| `planner.company.com`, `staging.planner.company.com` | **us-east-1** | CloudFront (CloudFront only reads certs from us-east-1) |
| `origin.planner.company.com`, `origin.staging.planner.company.com` | **ap-southeast-1** | the ALBs and CloudFront origin TLS |

Request each cert with **DNS validation**. ACM gives you CNAME validation records; because DNS
is now in Route 53, you (or Terraform) add them automatically and the cert validates itself with
no manual copy-paste.

```bash
aws acm request-certificate \
  --region us-east-1 \
  --domain-name planner.company.com \
  --subject-alternative-names staging.planner.company.com \
  --validation-method DNS
```

> Terraform later: `aws_acm_certificate` + `aws_route53_record` (validation) +
> `aws_acm_certificate_validation`. This is the biggest reason to use Route 53 — validation is
> fully automated instead of hand-entered at Hostinger.

### Step 4 — Attach the cert to CloudFront and set the alternate domain name
For each environment's CloudFront distribution:
- Set **Alternate domain name (CNAME)** = the env hostname (`planner.company.com` /
  `staging.planner.company.com`).
- Attach the **us-east-1** ACM cert.
- Set the API origin domain to that environment's dedicated origin hostname
  (`origin.planner.company.com` / `origin.staging.planner.company.com`) and use HTTPS only.
- Do not forward the viewer `Host` header. Forward the headers the API needs, including
  `Authorization`; disable caching for `/api/*` and allow all required HTTP methods.
- Add a secret custom origin header. Configure the ALB listener to forward only requests carrying
  that value and return 403 by default. Store/generate the value as sensitive Terraform input.

The ALB listener uses the **ap-southeast-1** origin certificate. Restrict `ALB-SG` ingress on 443
to the AWS-managed CloudFront origin-facing prefix list; the secret header provides a second
control tied to this distribution.

### Step 5 — Create the Route 53 ALIAS records
Point each hostname at its CloudFront distribution with an **ALIAS A record** (ALIAS, not CNAME,
so it works on apex too and incurs no query cost):

```bash
# prod: planner.company.com  → prod CloudFront
aws route53 change-resource-record-sets \
  --hosted-zone-id <ZONE_ID> \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "planner.company.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z2FDTNDATAQYW2",
          "DNSName": "<prod-distribution>.cloudfront.net",
          "EvaluateTargetHealth": false
        }
      }
    }]
  }'
```
- Prefer the distribution's `hosted_zone_id` Terraform attribute rather than hard-coding a
  CloudFront zone ID in IaC.
- Repeat with `staging.planner.company.com` → the non-prod distribution.
- Also create `origin.planner.company.com` and `origin.staging.planner.company.com` ALIAS records
  pointing directly to their environment's ALB, using the ALB's canonical hosted-zone ID.

> Terraform later: `aws_route53_record` with an `alias { name, zone_id, evaluate_target_health }`
> block, reading `zone_id`/`domain_name` from the `aws_cloudfront_distribution` resource.

### Step 6 — Verify end to end
```bash
dig planner.company.com +short          # resolves to CloudFront
curl -I https://planner.company.com     # 200/redirect, valid TLS (us-east-1 cert)
curl -I https://planner.company.com/api/health   # reaches the ALB → ECS task
dig origin.planner.company.com +short   # resolves to the prod ALB
```
Repeat for `staging.planner.company.com`. If the API path fails but the SPA loads, check the
CloudFront `/api/*` origin/headers, ALB listener rule, and target-group health. A direct request
to an origin hostname should be blocked by the ALB security group or return 403 without the
secret CloudFront header.

### Where this lives in the pipeline
- Steps 1, 3, 4, 5 become **Terraform** in the `dns` and `frontend`/`alb` modules (§10) — run
  once per environment, changed rarely. They are **infra**, not part of the app deploy workflow.
- Step 2 (subdomain `NS` records in Hostinger DNS) is a **one-time manual action** outside
  AWS/Terraform.

---

## 12. Common pitfalls

- **Forgetting `permissions: id-token: write`** in the workflow → OIDC fails with "Not authorized to perform sts:AssumeRoleWithWebIdentity."
- **Trust policy `sub` mismatch** → double-check `repo:<org>/<repo>:environment:<env>` matches the job's `environment:`.
- **Target group type not `IP`** → Fargate requires IP target type, not instance.
- **Health check path wrong** → ALB must hit `GET /api/health` (or whatever the app exposes); otherwise tasks never go healthy and deploys hang.
- **No private AWS endpoints or NAT** → private tasks cannot pull from ECR, fetch secrets, or send logs. Add the endpoints in §2.2; add NAT only when public egress is required.
- **Running `terraform apply` on app merges** → don't; keep infra and release pipelines separate.
- **Terraform resets an ECS release** → ignore the service's `task_definition` pointer and keep release-time task settings in the checked-in environment templates (§10).
- **Putting AWS keys in GitHub secrets** → not needed; use OIDC. If you think you need them, you probably have a trust-policy bug.
- **CloudFront cert not in us-east-1** → CloudFront only reads ACM certs from `us-east-1`; a cert in `ap-southeast-1` won't attach. The ALB uses the `ap-southeast-1` cert. You need both (§11A Step 3).
- **Using the public site hostname as the ALB origin** → it resolves back to CloudFront and loops. Use the dedicated origin hostname covered by the regional ALB certificate.
- **Forwarding the viewer `Host` header to the ALB origin** → TLS/host routing can fail because it contains the public CloudFront hostname. Let CloudFront send the origin hostname.
- **Using a CNAME instead of ALIAS at the apex** → a plain CNAME can't sit on a bare apex and costs query fees; use a Route 53 **ALIAS A record** to CloudFront (hosted-zone ID `Z2FDTNDATAQYW2`).
- **Forgetting the CloudFront alternate domain name (CNAME)** → if the distribution doesn't list `planner.company.com` as an alternate domain name, you'll get a TLS/`Bad request` error even with DNS correct (§11A Step 4).
- **Delegating all of `company.com` without migrating records** → breaks existing web, mail, and verification records. Delegate only `planner.company.com` unless a complete DNS migration is planned.
- **Domain not resolving after delegation** → verify `dig NS planner.company.com +short` returns the awsdns nameservers before debugging anything else.
