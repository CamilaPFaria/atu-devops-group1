# Studio Ghibli's Movie Maker: Architecture & Design

15 Dec 2026 · Mohamed · proposal for team review

This is a proposal for the team to review: a small three-tier web application, built once and deployed to two separate environments, the ATU course environment and production. Tool and hosting choices are open until the team agrees them (see Open decisions).

## Design goals

Each requirement in the brief becomes a design driver.

| Requirement in the brief | Design driver | How the design meets it |
| --- | --- | --- |
| Online booking for movie-making courses | Simple web front end, one booking form | Server-rendered pages or a light single-page app over one API |
| Map customer details to course modules | Relational link between booking and modules | A Booking holds many BookingModule rows |
| One box for 'nice to have' requests | Bounded free text | One text field, 1,000 characters max, escaped on display |
| Admin can view and edit everything | Role-based access | Admin role behind login; every change is audit-logged |
| Applicant cannot change details after submitting | Immutability for the applicant | No applicant edit route; booking status set to Submitted on save |
| Standard security requirements | Secure by default | OWASP Top 10 controls; see [Security Design](security-design.md) |
| Clean and straightforward | Minimal surface | Two roles, four screens, one database |
| Customer changes their mind | Change-friendly | Features behind small, reviewed changes; configuration in the database, not code |

## Logical architecture

Logically, the booking app is one codebase behind an HTTPS edge that talks to one database. The ATU prototype runs it as a single container to keep the pipeline simple and cheap; production runs its front end and API as separate tiers (see Environments).

![Logical architecture: applicant and admin browsers, HTTPS edge, booking web app, admin identity, secrets and logs, database](images/logical-architecture.png)

The app holds no session state of its own, so production can run two or more copies behind a load balancer. The applicant side has no edit or delete route at all, so the lock on submitted bookings does not depend on the user interface.

## Data model

Six entities. A booking links one customer to one course and one or more of its modules.

| Entity | Key fields | Notes |
| --- | --- | --- |
| Customer | id, full name, email, phone, consent given at | Personal data: minimum fields only |
| Course | id, name, start date, capacity | Moving Castle Creations is the first record |
| Module | id, course id, name | Module list still to be confirmed with the customer |
| Booking | id, customer id, course id, nice-to-have text, status, submitted at | Status: Submitted, Confirmed or Cancelled; applicants can only create |
| BookingModule | booking id, module id | Maps a booking to its chosen modules |
| AuditLog | id, admin id, booking id, field, old value, new value, changed at | Written on every admin change; never edited |

## Key flows

**Applicant books a course**

1. Applicant opens the booking page and picks Moving Castle Creations.
2. Applicant enters details, ticks modules, adds an optional request and accepts the privacy notice.
3. The server validates every field again, then saves the Customer, Booking and BookingModule rows in one transaction with status Submitted.
4. The applicant sees a confirmation with a booking reference. No edit link is ever shown or served.

**Admin changes a booking**

1. Admin signs in with password and MFA.
2. Admin opens the booking list, then one booking.
3. Admin edits or cancels it; the server checks the admin role on every request.
4. Each changed field is written to the AuditLog with old and new values.

## Environments

The ATU environment proves the pipeline cheaply; production is how the live system would run for Studio Ghibli. Both run the same container image, so what passed in staging is exactly what ships.

![ATU environment vs production: the same image is promoted from staging to production](images/environments.png)

| Concern | ATU environment | Production |
| --- | --- | --- |
| Purpose | Course prototype and demo | Live bookings for real customers |
| Hosting | Free tiers (provider to be agreed) | AWS across two availability zones, database on Amazon RDS |
| Data | Fake test data only | Real personal data, GDPR applies |
| Availability | Best effort | Two zones per tier, RDS Multi-AZ with automatic failover; backups restored and tested |
| Disaster recovery | Redeploy from GitHub | Multi-AZ failover; backups copied to a second region; targets to agree with the customer |
| Release | Automatic on merge to main | Same image, after manual approval |
| Access | Team and lecturer | Studio Ghibli admins; engineers by least privilege |

Production is a three-tier design with high availability: web tier in public subnets, app tier in private subnets, data tier on Amazon RDS Multi-AZ in isolated subnets, each across two availability zones, with TLS on every hop including app to database. Load balancers sit in front of both the web tier and the app tier, and RDS backups are copied to a second AWS region. A standby database in that second region is an option if the budget allows. [Security Design](security-design.md) sets out the network rules.

## Delivery pipeline

GitHub Actions moves every change through the same seven stages, from a Jira ticket to production. Nothing reaches main without a reviewed pull request and green checks.

![Delivery pipeline: Jira ticket, feature branch, pull request, CI checks, deploy to staging, DAST scan, release to production](images/delivery-pipeline.png)

A failed check sends the change back to its branch. Staging runs in the ATU environment; production gets the exact image that passed staging and the ZAP scan, after the Product Owner approves the release.

## Testing at every step

Every stage has a test that must pass before work moves on; a failure sends the change back to its author.

| Stage | What is tested | How | Gate |
| --- | --- | --- | --- |
| Story (Jira) | Acceptance criteria written as testable checks | Reviewed in backlog refinement | Definition of Ready |
| Design | Data model and flows against the brief | Peer review of this doc | Team sign-off |
| Coding | Units: validation, booking lock, role checks | Unit tests run locally | Tests pass before push |
| Pull request | Code quality, coverage, vulnerabilities | CI: unit tests, SonarQube, CodeQL, Dependabot | All checks green + one review |
| Staging | Whole flows and attacks on the running app | Integration and end-to-end tests, OWASP ZAP | No high findings |
| Release | Customer acceptance | Product Owner demo against acceptance criteria | Approval to promote |
| Production | Live health | Smoke tests after deploy, monitoring and alerts | Rollback if smoke tests fail |

## Open decisions

- [ ] Product Owner: who represents Studio Ghibli and approves releases
- [ ] Tech stack: language and framework (the repo's .gitignore suggests Python; Manal is drafting the stack doc)
- [ ] Database: MongoDB, as the README template says, or a relational database, which fits the booking-to-module mapping more naturally
- [ ] ATU hosting: which free tier runs staging
- [ ] Production: AWS with Amazon RDS proposed; cross-region standby database only if the budget allows
- [ ] Course modules list, confirmed with the customer
- [ ] Map this design to Alesia's Jira epics SGMM-6 (architecture and data model), SGMM-12 (environments) and SGMM-11 (testing)
