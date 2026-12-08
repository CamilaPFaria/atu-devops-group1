# Studio Ghibli's Movie Maker: Project One-Pager

ATU DevOps Project Management CA · Group 1 · 8 Dec 2026 · Mohamed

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

- **Access:** admin pages behind login with hashed passwords; applicants get no edit route at all, so locking is enforced on the server
- **Input:** server-side validation, parameterised queries, output escaping, CSRF tokens on forms
- **Data:** HTTPS only, secrets in GitHub Secrets (never in the repo), personal data kept to what the form needs
- **Automated checks:** unit tests and SonarQube (or SonarCloud) quality gate, SAST with CodeQL, dependency scanning with Dependabot, DAST with OWASP ZAP against the staging build

## Delivery pipeline and tools

GitHub holds the code and runs the pipeline in GitHub Actions, Jira holds the backlog and sprint board, and Slack carries stand-ups and build alerts.

![Delivery pipeline: Jira ticket, feature branch, pull request, CI checks, deploy to staging, DAST scan, release; a failed check loops back to the branch](images/delivery-pipeline.png)

No change reaches main without a reviewed pull request and passing checks. Jira tickets link to their branches and pull requests, so every change can be traced from request to release.

## Team and ways of working

Six members work in weekly Scrum sprints with a rotating Scrum Master: Camila, Manal, Ronald, Sasikala, Mirza and Mohamed. Stand-ups run twice a week (one in class, one async in Slack), with a sprint retro of 15 minutes at each sprint end.

Open decisions for the kick-off meeting:

- [ ] Kick-off date: Wed 9 Dec, 6:30 PM leads Manal's poll
- [ ] Product Owner and the Scrum Master rota
- [ ] Tech stack and hosting (Manal is drafting the stack doc)
- [ ] Course modules and any extra fields, confirmed with the customer
- [ ] Definition of Ready, Definition of Done and the story point scale
- [ ] Everyone confirms access to GitHub and Jira
