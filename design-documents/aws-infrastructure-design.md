# Studio Ghibli's Movie Maker: AWS Infrastructure Design (Production)

15 December 2026 · Mohamed Khalifa

Production runs as a three-tier, highly available design in one AWS region in the EU: CloudFront and AWS WAF at the edge, web and API containers on ECS Fargate behind two Application Load Balancers, and Amazon RDS for PostgreSQL Multi-AZ, all across two availability zones. This is a proposal for the team to review. It describes how the live system would run for Studio Ghibli; the CA itself runs only the free ATU environment, so none of this is built or paid for unless the team decides otherwise.

It turns the production parts of [Architecture & Design](architecture-and-design.md) and [Security Design](security-design.md) into named AWS services, network ranges, access rules and a cost estimate. Prices are approximate and need checking in the AWS Pricing Calculator before anyone relies on them.

## Architecture

![AWS production environment: CloudFront and WAF in front of a private web ALB, web tasks, internal ALB, API tasks and RDS Multi-AZ across two availability zones; NAT gateways for outbound traffic; ECR, Secrets Manager, CloudWatch and AWS Backup as regional services](images/aws-production.png)

Traffic enters only through CloudFront and flows down one tier at a time: web load balancer, web tasks, internal load balancer, API tasks, then RDS. The NAT gateways carry outbound traffic only, and the regional services sit outside the VPC.

## Region and availability zones

The primary region is **eu-west-1 (Ireland)**, with backups copied to **eu-central-1 (Frankfurt)**. Both regions are in the EU, so customer personal data stays inside the EU for GDPR, and Ireland is closest to ATU and to Irish customers.

Every tier runs in two availability zones, eu-west-1a and eu-west-1b. Losing one zone leaves one copy of each tier running, and RDS fails over to its standby automatically.

## Services per tier

Each tier maps to one managed AWS service, so the team runs no servers of its own.

| Tier | AWS service | Role | Runs in |
| --- | --- | --- | --- |
| Edge | Amazon CloudFront + AWS WAF | Public HTTPS address, OWASP managed rules, rate limits | Global edge locations |
| Web entry | Application Load Balancer (web) | Reached only by CloudFront through a VPC origin; spreads traffic across web tasks | Private web subnets |
| Web | Amazon ECS on AWS Fargate | Serves the booking pages and admin screens | Private web subnets |
| App entry | Application Load Balancer (internal) | Spreads web-tier calls across API tasks; no public address | Private app subnets |
| App | Amazon ECS on AWS Fargate | Booking API: validation, locking, admin changes, audit log | Private app subnets |
| Data | Amazon RDS for PostgreSQL, Multi-AZ | Customers, courses, modules, bookings, audit log | Isolated data subnets |
| Images | Amazon ECR | Holds the container images the pipeline built and tested | Regional |
| Secrets | AWS Secrets Manager + AWS KMS | Database credentials with rotation; encryption keys | Regional |
| Backups | AWS Backup | Daily RDS backup copied to eu-central-1 | Both regions |
| Operations | Amazon CloudWatch, AWS CloudTrail, Amazon GuardDuty | Logs, metrics, alarms, API audit trail, threat detection | Regional |
| Engineer access | AWS IAM Identity Center + Systems Manager | Named logins with MFA; shell access without SSH | Regional |

PostgreSQL is proposed because bookings map to modules through a link table, which a relational database handles directly. The database choice is still an open team decision.

## Network

One VPC, **10.0.0.0/16**, holds four subnet tiers, each with one /24 subnet per availability zone. Only the public subnets have a route to the internet gateway.

| Subnet tier | Zone A | Zone B | Holds | Route out |
| --- | --- | --- | --- | --- |
| Public | 10.0.0.0/24 | 10.0.1.0/24 | NAT gateways only | Internet gateway |
| Private web | 10.0.10.0/24 | 10.0.11.0/24 | Web ALB nodes, web tasks | NAT gateway in the same zone |
| Private app | 10.0.20.0/24 | 10.0.21.0/24 | Internal ALB nodes, API tasks | NAT gateway in the same zone |
| Isolated data | 10.0.30.0/24 | 10.0.31.0/24 | RDS primary and standby | None |

Only the NAT gateways sit in public subnets. The web load balancer and web servers have no public addresses, and CloudFront is the only way in. This is stricter than "web tier in public subnets" in the Security Design doc, which should be updated once the team agrees.

**Security groups** allow each tier to reach only the next one, and deny everything else by default:

| Security group | Allows in | From |
| --- | --- | --- |
| sg-alb-web | HTTP 80 | CloudFront VPC origin only |
| sg-web | App port | sg-alb-web |
| sg-alb-internal | HTTPS 443 | sg-web |
| sg-app | App port | sg-alb-internal |
| sg-db | PostgreSQL 5432 | sg-app |

**Outbound traffic** from the private subnets goes through one NAT gateway per zone, so losing a zone does not cut the other zone off. A free S3 gateway endpoint keeps container image downloads off the NAT gateways. The data subnets have no route out at all. VPC Flow Logs record accepted and rejected traffic to CloudWatch.

## Edge and TLS without a domain

With no budget for a domain, users reach the site at CloudFront's free address (`d1234abcd.cloudfront.net`), which comes with a trusted AWS certificate. AWS Certificate Manager only issues public certificates for a domain we own, so nothing behind CloudFront can carry a publicly trusted certificate.

| Hop | Protection | Note |
| --- | --- | --- |
| Browser to CloudFront | Trusted HTTPS, TLS 1.2 or later | CloudFront's own certificate; HTTP redirects to HTTPS |
| CloudFront to web ALB | CloudFront VPC origin: private AWS network, no internet path | Plain HTTP, because the ALB cannot get a trusted certificate without a domain |
| Web ALB to web tasks | TLS with our own certificate | ALBs do not check target certificates, so a self-signed one works |
| Web tasks to internal ALB | TLS with our own certificate | Our own CA certificate is imported into ACM and trusted by the web tasks |
| Internal ALB to API tasks | TLS with our own certificate | Same as the web tier |
| API tasks to RDS | TLS, verified against the AWS RDS certificate authority | `rds.force_ssl = 1` refuses unencrypted connections |

The gap is the CloudFront to web ALB hop: it never leaves AWS's private network, but it is not encrypted. A domain costs about EUR 10 to 15 a year; with one, ACM issues free trusted certificates and every hop uses trusted TLS. This stays highlighted as a budget decision.

AWS WAF sits on the CloudFront distribution with the AWS managed core rule set (OWASP Top 10 patterns), the known-bad-inputs rules and a rate limit per IP address on the booking form.

## Compute and scaling

Both tiers run as ECS services on Fargate, at least one task per zone, so there are no servers to patch.

| ECS service | Task size | Tasks (min to max) | Scales on |
| --- | --- | --- | --- |
| web | 0.25 vCPU, 0.5 GB | 2 to 4 | Average CPU above 60% |
| api | 0.5 vCPU, 1 GB | 2 to 4 | Average CPU above 60% |

Tasks hold no session state, so any copy can serve any request. Health checks on both load balancers replace a failed task automatically. Deployments are rolling, with the ECS deployment circuit breaker rolling back a release whose new tasks fail their health checks. Task sizes are starting points to tune after load testing.

## Data, backups and recovery

Amazon RDS for PostgreSQL runs Multi-AZ: a primary in zone A and a synchronous standby in zone B that takes over automatically, usually within one to two minutes.

| Setting | Value |
| --- | --- |
| Instance | db.t4g.micro to start, Multi-AZ |
| Storage | 20 GB gp3, encrypted with a KMS key, storage autoscaling on |
| Connections | TLS only (`rds.force_ssl = 1`); no public endpoint; reachable from sg-app only |
| Credentials | Managed by RDS in Secrets Manager, rotated automatically |
| Automated backups | Daily, kept 7 days, with point-in-time restore |
| Cross-region copy | AWS Backup copies the daily backup to eu-central-1, kept 35 days |
| Deletion protection | On |

If eu-west-1 is lost, the team restores the latest Frankfurt backup into a new RDS instance and redeploys the same images there. Recovery targets (how much data and time can be lost) are still to agree with the customer, and a restore is tested before go-live.

**Option if the budget allows:** a cross-region read replica in eu-central-1, promoted to primary in a disaster. It cuts recovery from hours to minutes but roughly doubles the database cost.

## Identity, secrets and access

No long-lived AWS keys exist anywhere: people sign in with MFA, and machines use short-lived role credentials.

| Who or what | How it gets access | Can do |
| --- | --- | --- |
| Engineers | IAM Identity Center login with MFA | Read-only by default; a separate admin role for changes |
| Engineers needing a shell | Systems Manager Session Manager or ECS Exec | Reach a task without SSH, open ports or bastion hosts; every session logged |
| GitHub Actions | OIDC trust with a deploy role, limited to the main branch of our repo | Push images to ECR, update ECS services, apply Terraform |
| ECS task execution role | Assumed by ECS | Pull its image, write logs, read its own secrets |
| web and api task roles | Assumed by each task | Only what that service needs; the web tasks get no database access |
| Studio Ghibli admins | The application's own login with MFA | Booking admin screens only; no AWS access |

Database credentials live in Secrets Manager and reach the API tasks as environment secrets at start-up, never in the repo or the image. KMS keys encrypt RDS, the backups, the logs and the secrets.

## Monitoring and logging

CloudWatch collects every log and metric, and alarms reach the team in Slack through Amazon SNS.

| Signal | Source | Alarm when |
| --- | --- | --- |
| Errors | Load balancer 5xx count | Above 1% of requests for 5 minutes |
| Latency | Load balancer response time | 95th percentile above 1 second |
| Capacity | ECS CPU and memory | Above 80% for 10 minutes |
| Database | RDS CPU, free storage, connections | CPU above 80%, storage below 2 GB |
| Health | Unhealthy targets | Any target unhealthy for 5 minutes |
| Security | GuardDuty findings, WAF blocks | Any high-severity finding |
| Audit | CloudTrail (all regions), VPC Flow Logs | Logged and kept 90 days |

Application logs are kept 30 days. Logs never contain personal data beyond a booking reference.

## Infrastructure as code and deployment

Terraform defines every resource in this document, kept in the same GitHub repository and changed through pull requests like the application code.

1. A pull request that touches infrastructure runs `terraform plan`, and the plan is posted on the pull request for review.
2. After merge, `terraform apply` runs only once the Product Owner approves the production release.
3. Terraform state lives in an encrypted, versioned S3 bucket with state locking.
4. The application release deploys the exact image digest that passed staging and UAT, so production never rebuilds the image.
5. Smoke tests run against the CloudFront address after each deploy; a failure rolls the ECS services back to the previous task definition.

## Cost estimate

This design costs roughly **USD 230 a month** at low booking traffic, and the NAT gateways and load balancers are half of it. Figures are approximate on-demand eu-west-1 prices from memory, before any free tier or credits: check them in the [AWS Pricing Calculator](https://calculator.aws/) before the team relies on them.

| Item | Sizing | Approx. USD a month |
| --- | --- | --- |
| NAT gateways | 2, one per zone, light traffic | 70 |
| Application Load Balancers | 2 (web and internal) | 40 |
| ECS Fargate, api | 2 tasks of 0.5 vCPU, 1 GB | 36 |
| RDS PostgreSQL Multi-AZ | db.t4g.micro, 20 GB gp3 | 31 |
| ECS Fargate, web | 2 tasks of 0.25 vCPU, 0.5 GB | 18 |
| CloudWatch logs, metrics, alarms, Flow Logs | Light use | 13 |
| AWS WAF | 1 web ACL, 3 rules | 9 |
| GuardDuty | Light use | 5 |
| AWS Backup cross-region copy | About 20 GB | 3 |
| Secrets Manager, KMS, ECR | 2 secrets, 2 keys, a few images | 4 |
| CloudFront | Within the always-free tier at this traffic | 0 |
| **Total** | | **about 230** |

Cheaper options: one shared NAT gateway saves about USD 35 but makes outbound traffic depend on one zone. The cross-region standby database would add roughly USD 15 to 30. A domain would add about USD 1 a month, plus USD 0.50 for a Route 53 hosted zone.

## Open decisions

- [ ] Domain and certificate: stay on the CloudFront address with the unencrypted CloudFront to ALB hop, or find about EUR 10 to 15 a year for a domain
- [ ] Database engine: PostgreSQL on RDS, as proposed here, or what the team picks in the tech stack decision
- [ ] NAT gateways: one per zone (proposed) or one shared, to save about USD 35 a month
- [ ] Cross-region standby database: only if the budget allows
- [ ] Recovery targets: how much data and downtime Studio Ghibli can accept
- [ ] Infrastructure as code tool: Terraform (proposed) or AWS CloudFormation
- [ ] Security Design doc: update "web tier in public subnets" to private web subnets behind CloudFront
