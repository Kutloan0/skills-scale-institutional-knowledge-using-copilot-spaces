# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A persona describes an area of accountability, not necessarily a separate team member; smaller teams may combine or share roles while making ownership explicit.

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

## UX / Design Leads

### Role Summary
UX / Design Leads shape the user experience and validate that proposed solutions address user needs.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create interaction flows, prototypes, and design specifications
- Identify accessibility and usability needs
- Validate designs with users and incorporate feedback

### Interactions with Existing Roles
- Partner with the Product Manager to turn user needs into product requirements and priorities
- Work with Developers and the Tech Lead to assess feasibility and resolve design trade-offs
- Coordinate with the QA / Test Lead to include usability and accessibility expectations in acceptance criteria and test plans
- Keep the Project Manager informed of design dependencies, decisions, and risks that affect milestones

### Goals
- Deliver understandable, accessible, and useful experiences
- Reduce rework by validating assumptions early

### Typical Communication
- Research summaries, design reviews, prototypes, and design specifications
- Collaboration during discovery, planning, and acceptance reviews

---

## Tech Leads / Architects

### Role Summary
Tech Leads / Architects guide technical design and engineering decisions so the solution is maintainable, secure, and feasible to deliver.

### Responsibilities
- Lead technical design and document significant architecture decisions
- Identify technical risks, dependencies, and integration needs
- Support estimation and break work into technically coherent increments
- Facilitate engineering reviews and promote maintainable implementation practices

### Interactions with Existing Roles
- Collaborate with Developers on implementation choices, reviews, and technical problem-solving
- Advise the Product Manager on feasibility and technical trade-offs without owning product priorities
- Give the Project Manager estimates, dependency information, and early notice of delivery risks
- Coordinate with the QA / Test Lead and Security / Privacy Champion on testability and technical controls

### Goals
- Enable reliable delivery with sustainable architecture
- Make technical decisions and trade-offs visible to the team

### Typical Communication
- Design proposals, architecture decision records, code reviews, and planning discussions

---

## QA / Test Leads

### Role Summary
QA / Test Leads coordinate the quality strategy and provide evidence that work meets its acceptance criteria and release quality expectations.

### Responsibilities
- Define test approach and appropriate quality gates with the team
- Ensure acceptance criteria are clear, testable, and covered
- Coordinate test coverage, defect triage, and test reporting
- Promote automation and identify gaps in unit, integration, and end-to-end testing

### Interactions with Existing Roles
- Work with the Product Manager to make acceptance criteria observable and testable
- Collaborate with Developers on test design, automation, and defect resolution
- Coordinate with UX / Design Leads on usability and accessibility checks
- Report quality risks and readiness evidence to the Project Manager and Release / Operations Lead

### Goals
- Find important defects early and prevent regressions
- Make quality and release readiness transparent

### Typical Communication
- Test plans, quality dashboards, defect reports, and release-readiness reviews

---

## Release / Operations Leads

### Role Summary
Release / Operations Leads coordinate operational readiness and the safe deployment and support of changes.

### Responsibilities
- Coordinate deployment plans, release windows, and operational checklists
- Confirm monitoring, alerting, support ownership, and rollback or mitigation plans
- Support post-deployment verification and incident response
- Capture operational risks and readiness gaps before release

### Interactions with Existing Roles
- Coordinate with Developers and the Tech Lead on build, deployment, observability, and rollback details
- Work with the QA / Test Lead to confirm verification and smoke-test plans
- Advise the Project Manager on release timing, dependencies, and operational risks
- Align with the Product Manager and stakeholders on release communications and customer impact

### Goals
- Deploy changes safely and detect issues quickly
- Ensure teams are prepared to support released changes

### Typical Communication
- Release checklists, deployment plans, monitoring dashboards, and incident updates

---

## Security / Privacy Champions

### Role Summary
Security / Privacy Champions help teams identify and address security and privacy needs throughout delivery. They coordinate with designated Security, Privacy, or compliance specialists when deeper expertise or approval is required; they do not replace those functions.

### Responsibilities
- Surface applicable security and privacy requirements during initiation and planning
- Help identify threats, sensitive data, and compliance or privacy risks
- Track agreed mitigations and verify that security and privacy work is included in delivery plans
- Escalate incidents and unresolved risks through the established security or privacy process

### Interactions with Existing Roles
- Partner with the Product Manager to include requirements and risks in product decisions and backlog priorities
- Collaborate with Developers, the Tech Lead, and QA / Test Lead on controls and verification
- Keep the Project Manager informed of risks, mitigations, dependencies, and required specialist reviews
- Coordinate with Security / Privacy specialists and stakeholders for expert guidance, approvals, or incident handling

### Goals
- Address security and privacy risks early rather than late in delivery
- Make ownership, mitigations, and escalation paths clear

### Typical Communication
- Risk register entries, review findings, security requirements, and incident escalation channels

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams may combine or share persona responsibilities; the Project Manager should document clear owners and handoffs for the project.
