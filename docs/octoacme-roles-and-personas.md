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

## Business / Solution Analyst

### Role Summary
Business / Solution Analysts translate stakeholder needs into clear, traceable requirements and validate that proposed solutions meet business outcomes.

### Responsibilities
- Clarify business requirements and map current and future processes
- Capture stakeholder needs and maintain traceability to outcomes and acceptance criteria
- Analyze impacts, dependencies, gaps, and options
- Support solution validation and readiness reviews

### Goals
- Reduce ambiguity between stakeholder needs and delivery work
- Ensure requirements remain aligned with success metrics
- Identify cross-functional impacts early

### Decision Authority
- Recommends requirement and process decisions; priorities and scope remain with the Product Manager and sponsors according to the project decision model.

### Typical Communication
- Requirements and process workshops during initiation and planning
- Backlog refinement and requirement clarifications during execution
- Impact assessments and readiness reviews before release
- Retrospective feedback on requirement quality and handoffs

### Interactions
- Partners with the Product Manager on problem framing, prioritization, and outcome validation
- Supports the Project Manager by documenting scope, dependencies, milestones, and change impacts
- Works with Developers and QA to keep requirements testable and implementations traceable
- Coordinates with UX / Design to ensure process and user needs are represented

---

## UX / Design

### Role Summary
UX / Design leads discovery and usability work, shaping workflows and interaction standards that make solutions useful, accessible, and feasible.

### Responsibilities
- Conduct or contribute to user and usability research
- Create workflows, wireframes, prototypes, and interaction specifications
- Define accessibility and design-system standards
- Validate that implemented experiences meet design and usability expectations

### Goals
- Improve task success and usability
- Deliver consistent, accessible experiences
- Detect usability and implementation issues before release

### Decision Authority
- Owns interaction and design-quality recommendations; significant scope or product-tradeoff decisions follow Product Manager and sponsor governance.

### Typical Communication
- Discovery and stakeholder workshops during initiation
- Design reviews and backlog refinement during planning and execution
- Implementation reviews and acceptance validation before and during release
- Usability findings and improvement actions in retrospectives

### Interactions
- Collaborates with the Product Manager on user needs, outcomes, and prioritization
- Partners with Developers on feasibility, implementation details, and design-system reuse
- Advises QA on usability, accessibility, and experience acceptance criteria
- Uses findings from Support / Customer Success to inform follow-up improvements

---

## Technical Lead / Engineering Manager

### Role Summary
Technical Leads / Engineering Managers guide architecture and engineering quality while enabling the team to deliver safely and sustainably.

### Responsibilities
- Guide architecture, technical trade-offs, and implementation standards
- Support estimates, sequencing, capacity planning, and risk identification
- Review implementation quality and coach Developers
- Identify technical dependencies and operational constraints

### Goals
- Maintain reliable, maintainable, observable systems
- Resolve technical risks early and reduce delivery uncertainty
- Improve engineering quality and team capability

### Decision Authority
- Owns technical implementation approaches within agreed scope and standards; escalates cross-system, security, capacity, or significant schedule trade-offs.

### Typical Communication
- Technical discovery and architecture reviews during initiation and planning
- Daily delivery guidance and design reviews during execution
- Readiness, operational, and rollback reviews before release
- Root-cause and technical improvement discussions in retrospectives

### Interactions
- Works with the Product Manager on feasibility, sequencing, and trade-offs
- Coordinates with the Project Manager on capacity, dependencies, and technical milestones
- Supports Developers through standards, mentoring, and code/design reviews
- Partners with QA, Security / Compliance, and Release / Operations / SRE on quality and operational readiness

---

## Scrum Master / Delivery Lead

### Role Summary
Scrum Masters / Delivery Leads facilitate team cadence, improve flow, and remove impediments while helping teams adopt repeatable delivery practices.

### Responsibilities
- Facilitate ceremonies and maintain healthy team rhythms
- Improve team flow, limit work in progress, and track process health
- Remove blockers and coordinate with dependent teams
- Coach the team on agile and continuous-improvement practices

### Goals
- Improve predictability and reduce avoidable delays
- Increase team empowerment and psychological safety
- Resolve process and cross-team impediments quickly

### Decision Authority
- Facilitates team process decisions and escalates delivery blockers; does not override Product Manager prioritization or Project Manager accountability for delivery governance.

### Typical Communication
- Kickoff, planning, refinement, standups, demos, and retrospectives
- Delivery-flow and impediment reporting during execution
- Release coordination and post-release follow-up

### Interactions
- Supports the Project Manager and delivery team with coordination and reporting
- Works with the Product Manager to keep the backlog ready and priorities understood
- Escalates dependencies and cross-team blockers through the Project Manager or established paths
- Coordinates with QA and Technical Leads on flow-impacting quality or technical risks

---

## QA / Test Lead

### Role Summary
QA / Test Leads own quality risk assessment and test strategy, and report evidence for acceptance and release readiness.

### Responsibilities
- Define automated and manual test strategy
- Coordinate test planning and quality risk assessment
- Report defects, coverage gaps, and acceptance readiness
- Advise teams on testability and Definition of Done

### Goals
- Prevent defects and detect high-impact failures early
- Maintain effective automated and exploratory coverage
- Provide clear, evidence-based quality decisions

### Decision Authority
- Recommends acceptance and release readiness based on agreed quality gates; final release authorization follows the project's defined authority model.

### Typical Communication
- Acceptance-criteria reviews during planning
- Test progress and defect trends during execution
- Release-readiness reports and smoke-test results before deployment
- Quality action-item reviews in retrospectives

### Interactions
- Advises Developers and Technical Leads on testability and automation
- Partners with the Product Manager to confirm acceptance criteria and expected outcomes
- Alerts the Project Manager to quality risks that affect scope or schedule
- Collaborates with UX / Design on usability and accessibility checks and with Release / Operations / SRE on release verification

---

## Release Manager / Operations / SRE

### Role Summary
Release Managers, Operations teams, and Site Reliability Engineers coordinate safe deployment, operational readiness, observability, and incident follow-up.

### Responsibilities
- Coordinate release readiness and deployment windows
- Define deployment, rollback, capacity, and observability plans
- Monitor system health and operational service levels
- Support incident response and operational handoff

### Goals
- Reduce deployment risk and mean time to recovery
- Ensure reliable, observable production operations
- Complete a clear operational handoff for every release

### Decision Authority
- Advises and may halt or rollback a release when technical, capacity, or operational risk exceeds agreed thresholds; emergency authority follows the incident and release runbooks.

### Typical Communication
- Capacity and operational-readiness reviews during planning
- Deployment plans and progress updates during execution and release
- Incident summaries and post-release verification
- Operational improvement actions in retrospectives

### Interactions
- Partners with Developers and QA on release packages and verification
- Coordinates with the Project Manager on release windows and stakeholders
- Works with Security / Compliance on controls and audit evidence
- Coordinates support readiness with Support / Customer Success

---

## Security / Compliance Representative

### Role Summary
Security / Compliance representatives define obligations and controls, assess risk, and support secure delivery and audit activities.

### Responsibilities
- Define security and compliance requirements and exceptions
- Conduct threat, control, and compliance reviews
- Track remediation and audit evidence
- Support incident response and escalation

### Goals
- Reduce security and compliance risk
- Maintain traceable controls and exceptions
- Enable fast, informed security decisions

### Decision Authority
- Owns security/compliance requirements and escalation recommendations; exceptions require documented approval from the designated authority.

### Typical Communication
- Risk and obligation reviews during initiation and planning
- Security findings and remediation status during execution
- Release gates and incident communication as required
- Control improvements and lessons learned in retrospectives

### Interactions
- Advises the Product Manager on obligations and trade-offs
- Guides Technical Leads and Developers on secure implementation
- Raises gate or escalation needs to the Project Manager
- Coordinates with QA on testing and Release / Operations / SRE on deployment controls

---

## Support / Customer Success

### Role Summary
Support / Customer Success representatives represent customer and operational feedback and prepare teams and customers for adoption and support.

### Responsibilities
- Gather customer feedback and recurring support themes
- Prepare enablement, support processes, and known-issue communications
- Communicate adoption signals and operational impact
- Coordinate with delivery teams on customer-facing issues

### Goals
- Improve customer outcomes and adoption
- Reduce avoidable support burden and customer impact
- Ensure the team has timely, realistic customer feedback

### Decision Authority
- Recommends prioritization based on customer and operational impact; final roadmap decisions remain with the Product Manager and sponsor governance.

### Typical Communication
- Feedback and stakeholder workshops during initiation
- Customer-impact reviews during planning and execution
- Launch enablement and known-issue updates before and after release
- Adoption and support findings in retrospectives

### Interactions
- Shares customer insights and feedback with the Product Manager
- Raises rollout and readiness risks to the Project Manager
- Provides known issues and customer impact to Developers and Release / Operations / SRE
- Collaborates with UX / Design and the Business / Solution Analyst on customer needs

---

## Stakeholder / Executive Sponsor

### Role Summary
Stakeholder / Executive Sponsors provide business authority, strategic direction, funding, and support for decisions that exceed delivery-team authority.

### Responsibilities
- Approve or sponsor major scope, priority, funding, and timeline decisions
- Represent strategic goals and affected stakeholder groups
- Resolve cross-organizational impediments and policy conflicts
- Review outcomes and ensure continued business alignment

### Goals
- Ensure the project delivers strategic and measurable value
- Maintain stakeholder alignment and timely decisions
- Support escalation of high-impact issues

### Decision Authority
- Approves major scope, funding, priority, and go/no-go decisions where delegated authority is held; Product and Project Managers retain operational decision authority for their respective domains.

### Typical Communication
- Initiation approvals and milestone decision reviews
- Periodic stakeholder updates during planning and execution
- Launch and business-readiness reviews at release
- Outcome and strategic action reviews at closure and retrospectives

### Interactions
- Aligns the Product Manager on outcomes, priorities, and trade-offs
- Supports the Project Manager with stakeholder alignment and escalations
- Receives quality, security, release, and dependency recommendations from delivery leads
- Uses feedback from Support / Customer Success and Business / Solution Analysts to assess value and adoption

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Where roles overlap or teams are small, a person may perform multiple personas, but responsibilities and decision authority should remain explicit.
