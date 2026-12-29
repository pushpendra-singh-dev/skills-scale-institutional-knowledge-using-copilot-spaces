# OctoAcme Project Management Documentation

This directory contains the shared guidance OctoAcme uses to initiate, plan, deliver, release, and improve cross-functional projects. The process is customer-first and iterative: teams prioritize customer value, deliver small testable increments, make decisions from evidence, and maintain clear ownership and psychological safety. The Project Manager (PM) coordinates delivery, schedules, risks, dependencies, and communications; the Product Manager (PdM) defines outcomes, prioritizes the backlog, and measures success. Developers implement and test the solution, QA validates quality and acceptance criteria, and stakeholders provide inputs and approvals.

OctoAcme projects begin with initiation, when teams confirm the problem, measurable outcome, stakeholders, initial timeline, risks, and resource needs in a project one-pager. After sponsor and stakeholder alignment, approved work moves into planning, where the team creates a prioritized backlog with acceptance criteria and estimates, identifies dependencies and constraints, documents the Definition of Done, and agrees on milestones and a release plan. The risk register tracks each risk's impact, likelihood, owner, mitigation, and status throughout delivery.

During execution, work is tracked on a project board and progressed through regular standups, weekly delivery and PM-PdM syncs, sprint or milestone reviews, demos, and stakeholder updates. The team keeps plans, backlog items, acceptance criteria, risk information, and release details current while escalating blockers through team triage, PM and dependent-team coordination, and sponsor escalation when necessary. Pull requests should be small and linked to requirements, run automated tests and linting, pass security checks, and receive the team-required review before merging.

Before release, OctoAcme verifies that acceptance criteria and pull requests are complete, CI and security checks pass, rollback or mitigation plans are ready, and smoke testing is prepared. Releases are deployed through controlled, preferably automated pipelines, followed by post-deployment verification and stakeholder or support communication. After a sprint, release, milestone, or incident, the team holds a blameless retrospective, identifies 2–3 prioritized improvements, assigns owners and due dates, and tracks those actions through the backlog and weekly follow-up.

## Process documentation

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risks and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
