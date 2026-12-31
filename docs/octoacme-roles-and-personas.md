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

## QA / Test Engineers

### Role Summary
QA / Test Engineers define quality practices and verify that delivered work meets functional, usability, and release requirements.

### Responsibilities
- Define test strategy, coverage, and quality gates
- Validate acceptance criteria and perform exploratory and regression testing
- Identify, document, and track defects and quality risks
- Support test automation and release smoke testing

### Goals
- Prevent defects and regressions from reaching customers
- Provide clear evidence of readiness
- Improve testability and defect feedback loops

### Typical Communication
- Test plans and defect reports
- Release readiness reviews
- Collaboration with Developers during triage and validation

### Interactions with Existing Roles
- Work with **Developers** on testability, reproducible defects, and fixes.
- Clarify acceptance expectations with **Product Managers** and raise customer-impact concerns.
- Coordinate quality gates, schedules, and release decisions with **Project Managers**.

---

## Engineering / Technical Leads

### Role Summary
Engineering / Technical Leads provide technical direction and coordinate architectural decisions across implementation work.

### Responsibilities
- Define and communicate technical approaches and standards
- Resolve architectural tradeoffs and integration dependencies
- Review significant design and implementation changes
- Identify technical risks and coach Developers

### Goals
- Maintain a reliable, maintainable technical architecture
- Reduce delivery risk from cross-team and integration dependencies
- Improve engineering consistency and decision quality

### Typical Communication
- Technical design reviews and architecture decisions
- Dependency and risk updates
- Code and implementation guidance

### Interactions with Existing Roles
- Partner with **Product Managers** on feasibility, sequencing, and technical tradeoffs.
- Work with **Project Managers** to expose technical risks and delivery dependencies.
- Guide and review work with **Developers** to align implementation with agreed standards.

---

## UX / Design Leads

### Role Summary
UX / Design Leads advocate for customer needs through research, interaction design, accessibility, and visual consistency.

### Responsibilities
- Conduct or synthesize user research and usability findings
- Create workflows, prototypes, and accessibility-conscious designs
- Maintain design patterns and interaction consistency
- Define usability acceptance criteria

### Goals
- Improve usability and accessibility
- Deliver solutions that address validated customer needs
- Minimize rework from late design or usability concerns

### Typical Communication
- User research summaries and design reviews
- Prototypes and interaction specifications
- Usability and acceptance criteria feedback

### Interactions with Existing Roles
- Partner with **Product Managers** to validate problems, priorities, and customer outcomes.
- Collaborate with **Developers** and **Engineering / Technical Leads** on implementation feasibility.
- Work with **QA / Test Engineers** to verify usability, accessibility, and acceptance scenarios.

---

## Release / Deployment Managers

### Role Summary
Release / Deployment Managers coordinate production releases and ensure that rollback and verification steps are ready.

### Responsibilities
- Plan release windows and deployment sequencing
- Coordinate pre-release checks, smoke tests, and verification
- Maintain rollback and mitigation plans
- Communicate release status and support handoffs

### Goals
- Deliver releases safely and predictably
- Reduce deployment disruption and recovery time
- Maintain clear operational readiness

### Typical Communication
- Release checklists and deployment plans
- Go/no-go reviews and status updates
- Post-deployment verification reports

### Interactions with Existing Roles
- Work with **Developers** and **Engineering / Technical Leads** on deployment readiness and technical changes.
- Coordinate release evidence and smoke-test outcomes with **QA / Test Engineers**.
- Align scheduling, stakeholder communication, and risk escalation with **Project Managers**.
- Partner with Support / Operations Leads on handoff and post-release support.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads establish security and compliance expectations and help teams address related risks.

### Responsibilities
- Define security and compliance requirements
- Review significant threats, vulnerabilities, and control gaps
- Support remediation planning and incident response
- Verify that required evidence and approvals are available

### Goals
- Reduce security and compliance risk
- Integrate controls early in delivery
- Maintain traceability for audit and incident needs

### Typical Communication
- Risk assessments and security reviews
- Remediation plans and release evidence
- Security and compliance guidance

### Interactions with Existing Roles
- Work with **Developers** and **Engineering / Technical Leads** on secure design and remediation.
- Coordinate risk status and release gates with **Project Managers**.
- Help **Product Managers** understand regulatory, customer, and prioritization implications.
- Coordinate security validation evidence and test coverage with **QA / Test Engineers**.
- Confirm required approvals and evidence for go/no-go decisions with **Release / Deployment Managers**.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent operational readiness, production supportability, and recurring customer feedback.

### Responsibilities
- Prepare support processes and documentation
- Define operational monitoring and escalation needs
- Coordinate incident response and customer communication
- Identify recurring issues and feed insights into product priorities

### Goals
- Improve supportability and recovery time
- Reduce preventable production incidents
- Create actionable feedback loops from customers and operations

### Typical Communication
- Operational readiness reviews and support runbooks
- Incident summaries and escalation updates
- Customer feedback and recurring-defect reports

### Interactions with Existing Roles
- Partner with **Product Managers** on customer issues and prioritization.
- Work with **Developers** on observability, diagnosis, and durable fixes.
- Define support scenarios and validation needs with **QA / Test Engineers**.
- Coordinate release communications and readiness with **Project Managers**.

---

## Role Assignment

Personas describe accountability patterns, not required headcount. Smaller projects may combine personas across team members, while larger or regulated projects may assign separate owners. The team should document the named accountable person for discovery, implementation, quality validation, release, operations, and security decisions at project kickoff.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

