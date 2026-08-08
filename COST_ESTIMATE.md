# Monthly AWS Cost Estimate - MPA Nielsen Radio Campaign Planner

> **Estimate date:** 8 August 2026  
> **Region:** Asia Pacific (Singapore), `ap-southeast-1`  
> **Currency:** USD, excluding tax and AWS Support  
> **Pricing model:** public on-demand rates, 730 hours/month, no free-tier credits,
> reservations, Savings Plans, or negotiated discounts

This is a planning estimate for the architecture in `ARCHITECTURE.md` and `DEPLOYMENT.md`.
It is not an AWS quote. Validate the selected sizes in the
[AWS Pricing Calculator](https://calculator.aws/) before budget approval and replace assumptions
with Cost Explorer data after the first full month. Displayed line items are rounded to cents;
totals use the unrounded calculations and can differ from the visible line-item sum by one cent.

## 1. Executive Summary

| Environment | Estimated monthly cost | With 15% planning buffer |
|---|---:|---:|
| Staging, bare minimum | **$161** | **$185** |
| Production, normal scale | **$522** | **$601** |
| Shared account services | **$2** | **$3** |
| **Combined** | **$685/month** | **$788/month** |

The primary estimate includes public egress through NAT because the application architecture
references a third-party Nielsen API. If the deployed application needs no public outbound access,
remove NAT and reduce the estimate to approximately **$114 staging**, **$426 production**, and
**$542 combined**.

The largest fixed costs are production RDS, private VPC endpoints, NAT gateways, and the ALBs.
CloudFront, S3, and Secrets Manager remain relatively small at the assumed business workload.

## 2. Workload Assumptions

### Staging: bare minimum

| Area | Assumption |
|---|---|
| Availability | Cost-optimised; service interruption is acceptable |
| ECS | 1 Fargate Linux/x86 task, 0.5 vCPU and 1 GB RAM, always on |
| RDS | PostgreSQL 16, Single-AZ `db.t4g.micro`, 20 GB gp3 |
| ALB | 1 ALB, light traffic averaging 0.1 LCU |
| Private endpoints | ECR API, ECR Docker, Logs, and Secrets Manager in 1 AZ; S3 gateway endpoint is free |
| NAT | 1 NAT gateway, 10 GB processed/month |
| CloudFront | 5 GB viewer egress, 100,000 HTTPS requests/month |
| S3 | 15 GB total across frontend and application buckets; light requests |
| Logs | 2 GB ingested/month, 1 GB-month retained, 5 alarms |
| Secrets | 3 Secrets Manager secrets |

One interface endpoint AZ is intentionally a staging cost compromise. Tasks must be placed in that
AZ when they need endpoint access, or accept cross-AZ dependency and data-transfer behavior. A
fully two-AZ staging endpoint deployment adds approximately **$38/month**.

### Production: normal scale

| Area | Assumption |
|---|---|
| Availability | Multi-AZ baseline for application and database |
| ECS | 2 baseline Fargate Linux/x86 tasks, each 1 vCPU and 2 GB RAM |
| Autoscaling | Average task count 2.2 for the month, allowing modest peaks above the two-task baseline |
| RDS | PostgreSQL 16, Multi-AZ `db.t4g.medium`, 100 GB gp3 |
| ALB | 1 ALB averaging 0.5 LCU |
| Private endpoints | 4 interface endpoint services in 2 AZs; S3 gateway endpoint is free |
| NAT | 2 NAT gateways, one per AZ, processing 50 GB/month in total |
| CloudFront | 100 GB viewer egress, 2 million HTTPS requests/month |
| S3 | 105 GB total across frontend and application buckets; moderate requests |
| Logs | 20 GB ingested/month, 30 GB-month retained, 10 alarms |
| Secrets | 3 Secrets Manager secrets |

This is a small business application baseline, not a high-volume media platform. Traffic growth,
large exports, unusually verbose logs, or sustained CPU use can materially increase the bill.

## 3. Staging Monthly Estimate

| Service | Monthly calculation | Cost |
|---|---|---:|
| ECS Fargate | `730 x (0.5 x $0.05056 + 1 x $0.00553)` | $22.49 |
| Application Load Balancer | `730 x ($0.0252 + 0.1 x $0.008)` | $18.98 |
| Public IPv4 for ALB | `2 addresses x 730 x $0.005` | $7.30 |
| RDS PostgreSQL | `730 x $0.025` plus `20 GB x $0.138` | $21.01 |
| VPC interface endpoints | `4 services x 1 AZ x 730 x $0.013` plus light processing | $38.01 |
| NAT gateway | `730 x $0.059` plus `10 GB x $0.059` plus 1 public IPv4 | $47.31 |
| CloudFront | 5 GB APAC egress, 100k HTTPS requests, light function use | $0.73 |
| S3 | 15 GB Standard storage, requests, and 5 GB presigned-download egress allowance | $1.07 |
| CloudWatch | 2 GB logs, retained logs, 5 alarms | $1.93 |
| Secrets Manager | `3 x $0.40`, API calls negligible | $1.20 |
| Other data transfer | Small cross-AZ/API allowance | $1.00 |
| **Staging total** | | **$161.04** |
| **Staging budget with 15% buffer** | | **$185.20** |

### Lower-cost staging option

Stopping the staging ECS task outside business hours saves compute, but the ALB, RDS storage,
endpoints, NAT, and other provisioned resources continue billing. RDS can be stopped temporarily,
but AWS automatically restarts a stopped RDS instance after seven days, so scheduled weekly
handling is required and storage still costs money.

The most effective staging reductions are:

1. Remove NAT if no public API egress is required: save about **$47.31/month** including its IPv4 address.
2. Delete/recreate the staging NAT and interface endpoints on a schedule only if startup delay and
   Terraform operational complexity are acceptable.
3. Schedule the ECS task for business hours: save up to about **$15/month** at 50 hours/week.
4. Stop RDS on nights/weekends with automation: compute savings vary, while storage remains billed.

## 4. Production Monthly Estimate

| Service | Monthly calculation | Cost |
|---|---|---:|
| ECS Fargate | `2.2 average tasks x 730 x (1 x $0.05056 + 2 x $0.00553)` | $98.96 |
| Application Load Balancer | `730 x ($0.0252 + 0.5 x $0.008)` | $21.32 |
| Public IPv4 for ALB | `2 addresses x 730 x $0.005` | $7.30 |
| RDS PostgreSQL | `730 x $0.203` plus `100 GB x $0.276` | $175.79 |
| VPC interface endpoints | `4 services x 2 AZs x 730 x $0.013` plus 30 GB processing | $76.22 |
| NAT gateways | `2 x 730 x $0.059` plus `50 GB x $0.059` plus 2 public IPv4 addresses | $96.39 |
| CloudFront | 100 GB APAC egress, 2m HTTPS requests, light function use | $14.60 |
| S3 | 105 GB Standard storage, requests, and 50 GB presigned-download egress allowance | $9.63 |
| CloudWatch | 20 GB logs, retained logs, 10 alarms | $15.90 |
| Secrets Manager | `3 x $0.40`, API calls negligible | $1.20 |
| Other data transfer | Cross-AZ/RDS/API allowance | $5.00 |
| **Production total** | | **$522.30** |
| **Production budget with 15% buffer** | | **$600.65** |

## 5. Shared Account Costs

These resources serve both environments and should not be counted twice.

| Service | Assumption | Cost |
|---|---|---:|
| Route 53 | 1 delegated public hosted zone; ALIAS queries to CloudFront/ALB are free | $0.50 |
| ECR | 10 GB of retained private images at `$0.10/GB-month` | $1.00 |
| Terraform state | S3 storage/requests below 1 GB | $0.10 |
| SNS/EventBridge | Low alarm and secret-rotation event volume | $0.00 |
| ACM | Non-exportable public certificates used by CloudFront/ALB | $0.00 |
| ECS control plane, IAM, OIDC | No separate service charge | $0.00 |
| **Shared estimate, rounded** | Allowance for small request variation | **$2.00** |

GitHub Actions pricing is not included because it depends on repository visibility, GitHub plan,
runner minutes, and artifact retention. Domain registration remains billed by Hostinger and is
also excluded.

## 6. Traffic-Sensitive Costs

Use these marginal rates to adjust the estimate when actual traffic is known.

| Driver | Planning rate | Approximate impact |
|---|---:|---:|
| Fargate, 1 vCPU + 2 GB | `$0.06162/task-hour` | `$44.98/month` for one task running 24/7 |
| CloudFront APAC egress | `$0.120/GB` in first 10 TB tier | `$12 per additional 100 GB` |
| CloudFront APAC HTTPS requests | `$0.012/10,000` | `$1.20 per additional 1m requests` |
| NAT processing | `$0.059/GB` | `$5.90 per additional 100 GB`, plus normal transfer charges |
| Interface endpoint processing | `$0.01/GB` in first tier | `$1 per additional 100 GB` |
| S3 Standard storage | `$0.025/GB-month` | `$2.50 per additional 100 GB` |
| CloudWatch log ingestion | `$0.70/GB` | `$7 per additional 10 GB of logs` |
| RDS backup above free allocation | `$0.095/GB-month` | `$9.50 per additional 100 GB` |
| Cross-AZ regional transfer | `$0.01/GB` per charged direction | Workload-dependent |

CloudFront's account-level free allowances, if applicable, could lower the first bill. They are
deliberately excluded so this document remains a conservative steady-state estimate.

## 7. Optional Costs Not Included

| Optional item | Why excluded |
|---|---|
| AWS WAF | Architecture is WAF-ready but WAF is not currently required |
| AWS Support plan | Account-level commercial choice, not an environment resource |
| GuardDuty, Security Hub, Config | Recommended governance services but not specified in the current architecture |
| KMS customer-managed keys | Estimate assumes AWS-managed keys/SSE-S3 where documented |
| ECS Exec endpoints and transcript storage | Enable only when ECS Exec is required |
| RDS Performance Insights paid retention | Basic monitoring assumption only |
| Cross-region disaster recovery | No secondary region or replication is specified |
| Third-party Nielsen/API fees | Vendor cost, not AWS infrastructure |
| GitHub Actions | Depends on GitHub plan and build minutes |
| Hostinger registration | Paid outside AWS |

Adding WAF, enterprise security services, cross-region DR, or a paid support plan can materially
change the total and should be estimated as a separate scope decision.

## 8. Cost Controls

1. Apply mandatory tags: `Application=mpa`, `Environment=non-prod|prod`, `Owner`, and `CostCenter`.
2. Activate cost-allocation tags before deployment; activation is not retroactive.
3. Create monthly AWS Budgets at **$185 for staging**, **$601 for prod**, and **$788 account-wide**,
   with alerts at 50%, 80%, and 100%.
4. Add Cost Anomaly Detection monitors for RDS, Fargate, NAT, CloudWatch, and data transfer.
5. Set finite CloudWatch log retention and alert on unexpected ingestion growth.
6. Keep ECR lifecycle rules so old images do not accumulate indefinitely, while retaining the
   rollback window.
7. Review RDS CPU, memory, connections, and storage after 30 days before buying reservations.
8. After usage stabilises, evaluate a one-year RDS Reserved Instance and Compute Savings Plan for
   production. Do not commit based only on this pre-production estimate.

## 9. Pricing Sources

Rates were checked on 8 August 2026. The detailed Singapore rates for Fargate, RDS, ALB,
PrivateLink, NAT, S3, and CloudWatch were taken from the AWS public Price List API; service rules
were cross-checked against official pricing pages.

- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [Amazon RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/)
- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
- [Amazon CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/)
- [Amazon ECR pricing](https://aws.amazon.com/ecr/pricing/)
- [Amazon Route 53 pricing](https://aws.amazon.com/route53/pricing/)
- [AWS Certificate Manager pricing](https://aws.amazon.com/certificate-manager/pricing/)

Recalculate before procurement because AWS rates, taxes, traffic, and application sizing can
change independently of this architecture.
