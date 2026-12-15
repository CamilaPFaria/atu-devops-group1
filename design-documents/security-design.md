# Studio Ghibli's Movie Maker: Security Design

15 Dec 2026 · Mohamed · proposal for team review

This is a proposal for the team to review. It covers the security of the booking system and the pipeline that delivers it, with controls proportionate to a small system holding personal data.

## Assets and data

| Asset | Why it matters | Classification |
| --- | --- | --- |
| Customer details (name, email, phone) | Personal data under GDPR | Confidential |
| Bookings and module choices | Must not change after submission | Integrity-critical |
| Nice-to-have free text | Untrusted input, possible injection vector | Confidential |
| Admin accounts | Full read and edit access | Highly sensitive |
| Audit log | Proof of who changed what | Integrity-critical |
| Secrets (database password, keys) | Give access to everything above | Highly sensitive |
| Source code and pipeline | A compromise ships malicious code | Integrity-critical |

## Threat model (STRIDE)

| Threat | Example against this system | Response |
| --- | --- | --- |
| Spoofing | Attacker guesses or phishes an admin password | MFA for admins, lockout after failed attempts |
| Tampering | Applicant changes a submitted booking, or edits the request in transit | No applicant edit route; server-side validation; HTTPS only |
| Repudiation | An admin denies changing a booking | Append-only audit log of every admin change |
| Information disclosure | SQL or NoSQL injection dumps customer data | Parameterised queries, least-privilege database user, encryption at rest |
| Denial of service | Bots flood the booking form | Rate limiting per IP address, WAF |
| Elevation of privilege | Applicant reaches an admin page by URL | Role check on every admin request, deny by default |

## Controls by layer

- **Identity:** admin accounts only; hashed passwords (bcrypt or Argon2), MFA, session timeout, no shared accounts
- **Application:** server-side validation with allow-lists and regex, output escaping, CSRF tokens, secure cookie flags, security headers (CSP, HSTS)
- **Data:** collect the minimum fields, encrypt in transit (TLS on every hop, including app to database, except the private CloudFront to load balancer hop until we have a domain) and at rest, retention period agreed with the customer, consent recorded
- **Infrastructure:** CloudFront HTTPS edge with WAF, no public load balancer or servers, private network for the database, secrets in a secret store never in Git, least-privilege cloud roles
- **Supply chain:** protected main branch, required review, pinned dependencies, Dependabot updates

## Network segmentation

Production runs as three tiers, each in its own subnet, and every hop between them is encrypted with TLS. An attacker who reaches one tier cannot jump straight to the data. Nothing but the NAT gateways for outbound traffic sits in a public subnet: the web tier is private and reachable only through CloudFront. Full AWS detail is in [AWS Infrastructure Design](aws-infrastructure-design.md).

![Production network: users via CloudFront and WAF, private web load balancer, web servers in two zones, internal load balancer, API containers in two zones, RDS primary and standby, backups copied to a second region](images/production-network.png)

| From | To | Allowed traffic | Encryption |
| --- | --- | --- | --- |
| Internet, through CloudFront and WAF | Web load balancer (web tier, private) | HTTPS to CloudFront only; CloudFront reaches the load balancer through a private VPC origin | TLS 1.2 or higher to CloudFront, with its free certificate; the private CloudFront to load balancer hop is unencrypted until we have a domain |
| Web load balancer | Web servers (web tier) | Web port, from the web load balancer only | TLS |
| Web servers | Internal load balancer (app tier) | API port, from the web tier only | TLS |
| Internal load balancer | API containers (app tier) | API port, from the internal load balancer only | TLS |
| API containers | RDS database (data tier) | Database port, from the app tier only | TLS required by RDS; plain connections refused |
| API containers | Secret store and logging | Through private endpoints | TLS |
| Engineers | App tier | Systems Manager sessions, logged; no SSH, no public database endpoint | TLS |
| Anything else | Any tier | Denied by default | n/a |

**High availability.** Every tier runs in two availability zones. The web load balancer spreads traffic across the web servers and the internal load balancer across the API containers; each stops sending traffic to an unhealthy zone. Amazon RDS Multi-AZ keeps a synchronous standby and fails over automatically.

**Backups and disaster recovery.** RDS automated backups are encrypted and copied to a second AWS region, so the database can be restored there if the whole primary region is lost.

**Option if the budget allows: a standby database in a second region.** A cross-region RDS read replica could be promoted in minutes instead of restoring from backup, but it runs a second database all the time, roughly doubling the database cost.

| | Recommended | Budget option |
| --- | --- | --- |
| Inside the region | RDS Multi-AZ, automatic failover | RDS Multi-AZ, automatic failover |
| Second region | Backup copies only | Standby read replica, kept in sync |
| Recovery after losing a region | Restore from backup: slower | Promote the replica: faster |
| Cost | Backup storage only | A second database running full time |

> **Constraint: no budget for a domain or certificate.** Production design assumes TLS with a public certificate, but the team cannot buy a domain or certificate for the course. For the ATU environment we use the HTTPS address the hosting provider gives for free (for example an Azure App Service or Render subdomain), so traffic is still encrypted. In production, users reach the site at CloudFront's free cloudfront.net address over trusted HTTPS. Behind it, the CloudFront to load balancer hop stays on AWS's private network but is unencrypted, and the inner hops use our own certificates. A domain (about EUR 10 to 15 a year) would give trusted TLS on every hop through a free AWS Certificate Manager certificate.

## Security in the pipeline

Security checks run automatically, and some of them block a merge or a release.

| Check | Tool (proposed) | When it runs | Blocks on |
| --- | --- | --- | --- |
| Secret scanning | GitHub secret scanning and push protection | Every push | Any secret found |
| SAST | CodeQL | Every pull request | High or critical finding |
| Code quality | SonarQube or SonarCloud quality gate | Every pull request | Gate failed |
| Dependency scanning | Dependabot | Daily and on pull requests | Critical vulnerability unpatched |
| Container scanning | Trivy | Image build | Critical vulnerability |
| DAST | OWASP ZAP baseline scan | After deploy to staging | High finding |

## Security testing at every step

| Stage | Security check |
| --- | --- |
| Story | Security acceptance criteria added (e.g. 'applicant cannot edit after submit') |
| Design | Threat model reviewed for each new feature |
| Coding | Unit tests for validation, role checks and the booking lock |
| Pull request | Peer review with a security checklist; SAST, secrets and dependency scans |
| Staging | ZAP scan; manual tests of access control and injection |
| UAT | Product Owner checks the booking lock and admin access as a user would; fake data only, no real personal data |
| Release | No open high findings; UAT sign-off |
| Production | Monitoring, alerting on failed admin logins, monthly dependency review |

## Incident response and contingency

1. **Detect:** an alert, a scan finding or a report reaches the team in Slack.
2. **Contain:** roll back to the last good release, or rotate any exposed secret at once.
3. **Fix:** a Jira bug ticket, a branch and a reviewed pull request, as for any change.
4. **Notify:** if personal data was exposed, the customer must report it to the Data Protection Commission within 72 hours (GDPR).
5. **Learn:** a blameless review at the next retrospective, with actions added to the backlog.

## Open decisions

- [ ] Security engineer role: owner of this doc and the pipeline gates
- [ ] SonarQube self-hosted or SonarCloud (free for public repos)
- [ ] Turn on branch protection for main: required review and passing checks
- [ ] Data retention period for bookings, agreed with the customer
- [ ] Domain and certificate: no budget, so confirm which free HTTPS address the ATU environment uses
- [ ] Map these controls to Jira epic SGMM-7 (application security controls)
