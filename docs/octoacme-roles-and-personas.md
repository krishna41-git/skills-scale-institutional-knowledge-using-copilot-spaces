# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Engineering Leads

### Role Summary
Engineering Leads provide technical direction, guide architecture and implementation decisions, and help the team deliver secure, maintainable software.

### Responsibilities
- Set technical direction and evaluate design trade-offs
- Assess implementation feasibility and delivery risks
- Review major technical changes and resolve cross-team dependencies
- Mentor developers and promote engineering standards
- Coordinate technical readiness with quality, security, and release work

### Goals
- Build reliable, maintainable systems
- Make technology decisions explicit and reversible where practical
- Reduce technical risk and implementation surprises

### Typical Communication
- Technical design reviews and architecture discussions
- Planning estimates and dependency reviews
- Engineering status, risk, and trade-off updates

### Interactions with Other Roles
- With Developers: define standards, review design, and remove technical blockers.
- With Product Managers: assess feasibility and explain technical trade-offs without changing outcome ownership.
- With Project Managers: provide estimates, identify dependencies, and escalate delivery risks.
- With QA/Test Leads and Security Leads: agree on quality and security approaches.

---

## UX and Design Leads

### Role Summary
UX and Design Leads own the user experience, ensuring that solutions are understandable, accessible, consistent, and aligned with customer needs.

### Responsibilities
- Conduct or synthesize user research
- Define interaction flows, prototypes, and visual specifications
- Define usability and accessibility requirements
- Maintain design systems and interaction patterns
- Validate designs with users and delivery teams

### Goals
- Improve usability, accessibility, and customer satisfaction
- Keep user needs central to product decisions
- Deliver designs that are feasible and consistent

### Typical Communication
- Design reviews and usability sessions
- Design specifications and research findings
- Collaboration in planning and acceptance-criteria reviews

### Interactions with Other Roles
- With Product Managers: translate customer needs and outcomes into clear experience requirements.
- With Developers and Engineering Leads: align design intent with technical feasibility and implementation details.
- With QA/Test Leads: agree on usability and accessibility acceptance criteria.
- With stakeholders: communicate research findings, gather feedback, and identify approval needs.

---

## QA and Test Leads

### Role Summary
QA and Test Leads define and coordinate quality strategy across the project, from test planning through defect management and release readiness.

### Responsibilities
- Define test scope, strategy, environments, and quality gates
- Coordinate unit, integration, end-to-end, accessibility, and regression testing
- Manage defect triage and communicate quality risks
- Validate that acceptance criteria are observable and testable
- Assess quality readiness for release

### Goals
- Prevent defects from reaching customers
- Make quality risks visible and measurable
- Improve test coverage and confidence

### Typical Communication
- Test plans and defect reports
- Sprint and release quality reviews
- Acceptance-criteria and readiness discussions

### Interactions with Other Roles
- With Developers: support testability, review defects, and verify fixes.
- With Engineering Leads: agree on quality risks and technical test approaches.
- With Product Managers: clarify acceptance criteria and customer-facing behavior.
- With Project Managers: report quality status, blockers, and schedule impacts.
- With Release/DevOps and Security Leads: coordinate environments, smoke tests, and security validation.

---

## Release and DevOps Leads

### Role Summary
Release and DevOps Leads make delivery to each environment repeatable, observable, and reversible. They coordinate operational readiness and release execution.

### Responsibilities
- Plan deployment steps and release windows
- Maintain deployment automation and environment readiness
- Define rollback and mitigation procedures
- Establish monitoring and post-deployment verification
- Coordinate operational handoff and incident readiness

### Goals
- Deliver changes safely and predictably
- Reduce manual effort and deployment risk
- Improve recovery and operational visibility

### Typical Communication
- Release plans and deployment runbooks
- Environment and change-readiness reviews
- Post-deployment verification reports

### Interactions with Other Roles
- With Developers and Engineering Leads: ensure changes are deployable and operationally maintainable.
- With QA/Test Leads: prepare environments and coordinate smoke and verification testing.
- With Project Managers: confirm release timing, communications, and dependencies.
- With Security Leads: address secure deployment, secrets, and access controls.

---

## Security Leads

### Role Summary
Security Leads protect customer and organizational assets by defining security requirements, identifying threats, and coordinating vulnerability response.

### Responsibilities
- Assess threats and prioritize security risks
- Define secure-design and implementation requirements
- Coordinate vulnerability triage and remediation
- Review security scans and validate critical controls
- Guide security incident escalation and post-incident learning

### Goals
- Reduce the likelihood and impact of security events
- Embed security requirements early in delivery
- Maintain a clear, accountable remediation process

### Typical Communication
- Security assessments and threat models
- Vulnerability triage and remediation updates
- Incident notifications and escalation reviews

### Interactions with Other Roles
- With Engineering Leads and Developers: guide secure architecture and implementation.
- With QA/Test Leads: integrate security testing and verification.
- With Product Managers: explain security trade-offs and prioritize risk mitigation.
- With Project Managers: communicate compliance, remediation, and schedule risks.

---

## Support and Customer Operations Leads

### Role Summary
Support and Customer Operations Leads ensure that teams can support customers after launch and that customer feedback informs future work.

### Responsibilities
- Define support readiness and escalation routes
- Create or maintain customer-facing runbooks and known-issue documentation
- Collect and summarize recurring customer feedback
- Coordinate defect diagnosis and customer communication
- Capture operational learning for backlog and improvement planning

### Goals
- Resolve customer issues quickly and consistently
- Reduce avoidable support demand
- Connect customer evidence to product decisions

### Typical Communication
- Launch-readiness and known-issue reviews
- Customer feedback summaries and escalation updates
- Post-release operational retrospectives

### Interactions with Other Roles
- With Product Managers: provide customer evidence for prioritization and outcome measurement.
- With Developers: investigate defects and clarify operational behavior.
- With QA/Test Leads: maintain known-issue and verification information.
- With Project Managers: report launch impacts, escalations, and communication needs.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and ensure that teams have reliable evidence to evaluate impact.

### Responsibilities
- Define success metrics and instrumentation requirements
- Specify metric definitions and expected baselines
- Validate data quality and measurement coverage
- Analyze outcomes and communicate findings
- Identify limitations and follow-up questions

### Goals
- Make outcomes measurable and comparable
- Increase confidence in product and delivery decisions
- Turn project data into actionable learning

### Typical Communication
- Measurement plans and metric dictionaries
- Dashboard reviews and experiment analyses
- Outcome and benefit tracking updates

### Interactions with Other Roles
- With Product Managers: align measures with product outcomes and success criteria.
- With Developers and Engineering Leads: specify instrumentation and validate data capture.
- With QA/Test Leads: verify data quality and reporting acceptance criteria.
- With stakeholders: explain results, confidence, and evidence limitations.

---

## Decision and Accountability Boundaries

The following ownership patterns reduce ambiguity when responsibilities overlap:

- **Scope and outcome:** The Product Manager owns outcome and backlog prioritization.
- **Delivery plan and coordination:** The Project Manager owns schedules, dependencies, risk tracking, and status coordination.
- **Technical direction:** The Engineering Lead owns technical decisions and recommends trade-offs; Developers provide implementation expertise.
- **User experience:** The UX and Design Lead owns experience and design quality; the Product Manager retains outcome ownership.
- **Quality:** The QA and Test Lead owns test strategy and quality-readiness advice; Developers remain responsible for testable, supported implementations.
- **Release:** The Release and DevOps Lead owns deployment execution and operational readiness within the approved plan.
- **Security:** The Security Lead owns security risk guidance and escalation; delivery teams remain responsible for addressing agreed remediations.
- **Customer feedback:** Support and Customer Operations Leads own feedback collection and operational escalation; Product Managers prioritize resulting product decisions.
- **Measurement:** The Data and Analytics Lead owns metric definitions and analysis quality; the Product Manager owns which outcomes the project is intended to achieve.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

