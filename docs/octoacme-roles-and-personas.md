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

## UX/Product Designer

### Role Summary
UX/Product Designers lead discovery, interaction design, and usability validation. They turn customer and product problems into usable experiences and communicate design intent to delivery teams.

### Responsibilities and Decision Scope
- Conduct or support discovery, user research, and usability validation
- Define information architecture, workflows, wireframes, and interaction patterns
- Establish usability and design acceptance criteria
- Make design decisions within agreed product, brand, accessibility, and technical constraints
- Document design assumptions and open experience risks

### Goals
- Improve task success, usability, accessibility, and customer satisfaction
- Reduce rework by resolving experience questions early
- Validate proposed solutions before and after delivery

### Typical Communication
- Discovery and design reviews
- Prototype feedback and usability test sessions
- Design specifications, critiques, and handoff notes

### Interactions with Existing Personas
- **Product Managers:** Partner on problem framing, customer evidence, success criteria, and scope trade-offs.
- **Developers:** Collaborate on feasibility, interaction details, accessibility, and implementation review.
- **Project Managers:** Coordinate design milestones, dependencies, review cycles, and usability risks without transferring delivery coordination or product prioritization.

Assign this role when a project introduces or changes user workflows, interfaces, or accessibility requirements. Consult it for design, research, or usability decisions.

---

## Quality Assurance Engineer

### Role Summary
Quality Assurance Engineers define test strategy and validate requirements, quality risks, and release readiness. They maintain confidence that changes meet agreed functional and non-functional expectations.

### Responsibilities and Decision Scope
- Define test strategy, coverage, environments, and quality gates
- Review requirements and acceptance criteria for testability
- Plan and execute automated or exploratory testing
- Report defects, quality trends, and release risks
- Coordinate defect triage and sign-off within approved quality criteria

### Goals
- Prevent defects and detect risks early
- Maintain reliable, repeatable release validation
- Improve test coverage and shorten feedback loops

### Typical Communication
- Sprint planning and backlog refinement
- Defect triage and release readiness reviews
- Test plans, quality reports, and acceptance evidence

### Interactions with Existing Personas
- **Developers:** Collaborate on testability, test automation, reproducibility, and defect resolution.
- **Product Managers:** Help refine acceptance criteria and clarify risk or behavior trade-offs.
- **Project Managers:** Surface quality gates, unresolved defects, and schedule impacts for planning and escalation.

Assign this role for projects with significant behavioral, integration, regulatory, or release-risk needs. Consult it when acceptance criteria or test coverage are uncertain.

---

## DevOps/Release Engineer

### Role Summary
DevOps/Release Engineers own deployment automation, environments, operational readiness, and release execution. They make delivery repeatable and observable across stages.

### Responsibilities and Decision Scope
- Operate and improve build, deployment, and environment automation
- Define release procedures, rollback plans, and operational checks
- Coordinate infrastructure, secrets, observability, and environment readiness
- Evaluate technical and operational release readiness
- Facilitate release execution and post-deployment validation

### Goals
- Reduce deployment risk and recovery time
- Improve repeatability, visibility, and environment consistency
- Increase delivery flow while preserving operational controls

### Typical Communication
- Release planning and readiness reviews
- Deployment runbooks and change coordination
- Environment, pipeline, and incident status updates

### Interactions with Existing Personas
- **Developers:** Coordinate build, configuration, telemetry, deployment, and rollback needs.
- **Product Managers:** Confirm release expectations, rollout constraints, and customer impact.
- **Project Managers:** Maintain release dependencies and timelines while the Project Manager continues to coordinate the overall plan.

Assign this role for deployments that require specialized automation, environment coordination, or operational controls. Consult it for build, pipeline, hosting, rollout, or rollback decisions.

---

## Security/Compliance Lead

### Role Summary
Security/Compliance Leads establish security and compliance requirements and help teams identify and resolve relevant risks. They provide independent guidance while delivery ownership remains with the team.

### Responsibilities and Decision Scope
- Define applicable security and compliance requirements
- Coordinate threat modeling, assessments, and control validation
- Triage and track findings, exceptions, and remediation obligations
- Advise on risk acceptability and required approvals
- Escalate unresolved obligations that block policy or regulatory readiness

### Goals
- Reduce security and compliance exposure
- Resolve findings proportionately and on time
- Increase assurance without preventing responsible delivery

### Typical Communication
- Threat modeling and security review sessions
- Compliance checks and remediation tracking
- Risk decisions and escalation updates

### Interactions with Existing Personas
- **Developers:** Advise on secure design and implementation and confirm remediation approach.
- **Product Managers:** Explain risk trade-offs and help prioritize required controls or mitigation work.
- **Project Managers:** Provide visibility into review gates, unresolved obligations, and schedule or scope impacts.

Assign this role when a project handles sensitive data, external integrations, regulated obligations, or elevated security risk. Consult it for threat models, control requirements, and unresolved findings.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define measurement plans and turn instrumentation and outcome data into actionable insight. They ensure teams can evaluate whether delivered work creates value.

### Responsibilities and Decision Scope
- Define measures, event specifications, baselines, and reporting needs
- Validate instrumentation and data quality
- Analyze adoption, behavior, and outcome signals
- Recommend experiment or measurement approaches
- Communicate evidence, uncertainty, and interpretation limits

### Goals
- Establish reliable, decision-ready measurements
- Connect delivered changes to customer and business outcomes
- Detect data quality issues and unintended consequences early

### Typical Communication
- Metrics and instrumentation reviews
- Experiment or analysis readouts
- Dashboards and outcome reporting

### Interactions with Existing Personas
- **Product Managers:** Collaborate on success metrics, experiments, prioritization evidence, and outcome interpretation.
- **Developers:** Define event and telemetry requirements and validate implementation.
- **Project Managers:** Coordinate reporting milestones, data dependencies, and timing of evidence-based checkpoints.

Assign this role when outcomes depend on instrumentation, experiments, or substantial analysis. Consult it for metric definitions or before interpreting ambiguous data.

---

## Customer/Support Liaison

### Role Summary
Customer/Support Liaisons aggregate customer feedback, escalations, and support patterns. They bring operational and customer evidence into planning and readiness decisions.

### Responsibilities and Decision Scope
- Collect and summarize recurring issues, feedback, and escalation themes
- Validate whether proposed solutions address customer and support needs
- Communicate known customer impacts and external commitments
- Coordinate handoff, communication, and readiness for support teams
- Escalate urgent or widespread customer issues through agreed channels

### Goals
- Improve responsiveness to customer needs
- Reduce recurring support volume and escalation surprises
- Prepare support teams for launches and changed behavior

### Typical Communication
- Customer feedback and support trend reviews
- Release readiness and escalation briefings
- Known-issues, FAQ, and support handoff documentation

### Interactions with Existing Personas
- **Product Managers:** Share customer needs, usage patterns, and feedback that inform product priorities.
- **Developers:** Provide reproducible cases and recurring issue patterns, then verify fixes or usability changes.
- **Project Managers:** Highlight external commitments, launch dependencies, and escalation impacts that affect delivery plans.

Assign this role when customer impact, support readiness, or recurring escalations are material. Consult it for launch communications, known issues, and prioritization informed by support evidence.

---

## Role assignment and decision ownership

At project kickoff, the Project Manager should document which additional personas are:

- **Mandatory:** directly accountable for required outcomes, gates, or approvals on this project.
- **Shared:** staffed by a person or team that contributes across multiple projects or workstreams.
- **Consultative:** involved at identified checkpoints or when a specific decision or risk arises.

Decision ownership should be explicit in the project charter or RACI-style plan. For example, Product Managers retain ownership of product outcomes and prioritization, Developers own implementation decisions within approved designs and constraints, and Project Managers coordinate delivery without absorbing technical, product, quality, security, or support accountability. Named role owners should make or delegate decisions and document exceptions or escalations when authority crosses role boundaries.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

