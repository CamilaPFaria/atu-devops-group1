# Studio Ghibli's Movie Maker: Project One-Pager

ATU DevOps Project Management CA · Group 1 · updated 15 Dec 2026 · Mohamed

## The product

Studio Ghibli's Movie Maker needs a clean, simple online booking system for its movie-making courses. The December headline course is **Moving Castle Creations**, a 3D animation workshop. Group 1 delivers the SDLC pipeline plus a small prototype booking page that proves the pipeline works end to end. The course marks process and reasoning over code, so the prototype stays deliberately small.

## Users and access

Two roles, and a booking is locked to the applicant the moment it is submitted.

| Role | Who | Can do | Cannot do |
| --- | --- | --- | --- |
| Applicant | Member of the public booking a course | Submit one booking; view a confirmation | Edit or delete a booking after submitting it |
| Administrator | Studio Ghibli staff member | Sign in; view full booking details; edit or cancel any booking | — |

## Booking form

One page captures who the customer is, which course modules they want, and one free-text request. Proposed fields:

- **Customer details:** full name, email, phone (each validated on the server, not only in the browser)
- **Course:** Moving Castle Creations first; others added later
- **Modules:** one or more modules of the chosen course, stored as a link between booking and module
- **Nice-to-have requests:** a single text box, length-limited and escaped before display
- **Consent:** a tick box accepting the privacy notice (GDPR)

The brief does not name the modules. They are an open question for the customer.

## Scope

The prototype covers the minimum that exercises the pipeline. Everything else waits in the Jira backlog, because the customer is expected to change their mind.

| In the prototype | Later, if the customer asks |
| --- | --- |
| Booking form for one course and its modules | More courses and a course catalogue |
| Booking saved and locked on submit | Payments |
| Admin login, booking list, edit and cancel | Email confirmations |
| Confirmation page for the applicant | Availability, capacity and waiting lists |

Each change request becomes a Jira ticket, gets estimated, and enters a sprint through backlog refinement.

## Security and quality

The brief asks for standard security, so the prototype follows OWASP Top 10 basics and the pipeline checks them on every change.

- **Access:** admin pages behind login with hashed passwords and MFA; applicants have no accounts and no edit route, so locking is enforced on the server
- **Input:** server-side validation, parameterised queries, output escaping, CSRF tokens on forms
- **Data:** TLS on every hop, including app to database; encryption at rest; secrets in a secret store, never in the repo; personal data kept to what the form needs
- **Automated checks:** unit tests and SonarQube quality gate, SAST with CodeQL, secret scanning, Dependabot and Trivy for dependencies and images, DAST with OWASP ZAP against staging
- **Constraint:** no budget for a domain or certificate, so the ATU environment uses the hosting provider's free HTTPS address

## Architecture

Production is a three-tier design on AWS with high availability: CloudFront and WAF in front of a private web load balancer and web servers, an internal load balancer in front of the API containers, and Amazon RDS Multi-AZ with backups copied to a second region. Each tier runs in two availability zones in its own subnet; [AWS Infrastructure Design](aws-infrastructure-design.md) names the services and costs. Details: [Architecture & Design](architecture-and-design.md) and [Security Design](security-design.md).

## Delivery pipeline and tools

GitHub holds the code and runs the pipeline in GitHub Actions, Jira holds the backlog and sprint board, the [Confluence space](https://atu-team-group1.atlassian.net/wiki/spaces/SGMM) holds a readable copy of these design documents, and Slack carries stand-ups and build alerts.

![Delivery pipeline: Jira ticket, feature branch, pull request, CI checks, deploy to staging, DAST scan, user acceptance (UAT), release to production; a failed check loops back to the branch](images/delivery-pipeline.png)

No change reaches main without a reviewed pull request and passing checks. Jira tickets link to their branches and pull requests, so every change can be traced from request to release. Before release, the Product Owner tests the build in a separate UAT environment, and only a signed-off image goes to production.

## Team and ways of working

Eight people are in #group-1: Camila, Manal, Ronald, Alesia, Sasikala, Mirza, Mohamed and Aaron (added on 8 Dec, still to confirm). The team works in weekly Scrum sprints with a rotating Scrum Master, Ronald first. Everyone meets every Wednesday at 6:30 PM on Teams before the lecture; updates in between go in Slack, where the lecturer assesses teamwork.

Decisions so far, and open items:

- [x] Kick-off held on 9 Dec; weekly Wednesday meeting set
- [x] First Scrum Master: Ronald
- [x] Jira epics created: SGMM-1 and SGMM-4 to SGMM-16
- [ ] Product Owner
- [ ] Remaining roles: security, architecture, DevOps, testing, full stack
- [ ] Tech stack, and database: MongoDB (README template) or Amazon RDS (design docs)
- [ ] Course modules and any extra fields, confirmed with the customer
- [ ] Definition of Ready, Definition of Done and the story point scale
- [ ] One team member still to join Jira
