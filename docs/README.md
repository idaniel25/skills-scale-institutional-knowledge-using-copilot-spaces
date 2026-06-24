# OctoAcme Project Management Docs

This README indexes the OctoAcme project management process documents and provides a comprehensive summary of our approach. It is intended as a single entry point for contributors, new team members, and Copilot Spaces consumers.

## Overview of OctoAcme Project Management

OctoAcme follows a structured five-phase project lifecycle designed to deliver customer value iteratively while maintaining clear ownership and stakeholder alignment. Our approach emphasizes customer-first principles, iterative delivery, clear role ownership, data-informed decisions, and psychological safety.

### Key Workflows & Lifecycle

**Initiation**: New ideas are validated through a lightweight Project One-pager that captures the problem statement, success metrics, and stakeholder agreement. Once approved, projects move forward with clear authorization and resource commitment.

**Planning**: Work is broken into prioritized, estimated backlog items with clear acceptance criteria and a defined Definition of Done. The team identifies dependencies, integration points, and creates a release plan with milestone mapping.

**Execution & Tracking**: The team executes using GitHub Projects with workflow columns (Backlog → Ready → In Progress → In Review → QA → Done). Daily 15-minute standups and weekly delivery syncs surface blockers, dependencies, and progress. Pull requests follow strict conventions (≤400 lines, with issue links and acceptance criteria), and all code passes automated tests, linting, and security scanning before review and merge.

**Release & Deployment**: Projects transition through pre-release checklists, smoke testing, rollback plans, and post-release verification. Release types include patches (hotfixes), minor (incremental features), and major (significant functionality or breaking changes).

**Retrospectives & Continuous Improvement**: After each sprint, release, or milestone, the team captures learnings and converts them into actionable improvements with clear owners and due dates.

### Roles & Communication

OctoAcme operates on a clear tri-functional model:
- **Project Managers**: Coordinate delivery, manage schedules, risks, and communications
- **Product Managers**: Define what should be built, prioritize the backlog, and measure outcomes
- **Developers**: Implement features, write tests, and identify technical risks

Regular communication cadences include:
- Daily standups (15 min) focusing on progress, blockers, and dependencies
- Weekly syncs between PM and Product Manager
- Twice-weekly standups for delivery teams
- Monthly stakeholder updates
- Ad-hoc escalations as needed

Risk and dependency management follows a three-level escalation path: team-level triage in standups → PM escalation to Product Leads → sponsor-level escalation for business-impacting issues.

### Quality Assurance & Execution Standards

Quality is embedded throughout execution via:
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI
- Manual QA for feature acceptance when needed
- Pull request reviews with at least one approval required

---

## Process Documents

The following process documents provide detailed guidance for each phase:

- **[Project Management Overview](octoacme-project-management-overview.md)** — Concise introduction to our approach, core roles, and key artifacts
- **[Project Initiation Guide](octoacme-project-initiation.md)** — Initial steps to validate and authorize work, align stakeholders, and create a lightweight plan
- **[Project Planning](octoacme-project-planning.md)** — Turn an approved initiative into an actionable plan and prioritized backlog
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage day-to-day execution, track progress, and handle blockers
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Identify, manage, and communicate risks and dependencies
- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** — Standardize how we release features to production
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and convert them into actionable improvements
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Detailed definitions of typical roles and responsibilities

---

## Getting Started

- **For new projects**: Start with the [Project Initiation Guide](octoacme-project-initiation.md)
- **For ongoing delivery**: Refer to [Execution & Tracking](octoacme-execution-and-tracking.md)
- **For risk or blocker escalation**: See [Risk Management & Communication](octoacme-risks-and-communication.md)
- **For releases**: Use the [Release & Deployment Guide](octoacme-release-and-deployment.md)
- **For retrospectives**: Review [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)

## Integration with Copilot Spaces

These process documents are designed to be used as context for Copilot Spaces. Add this README and specific process docs to `.copilot/` to ground Copilot in your team's project management practices and enable context-specific assistance for planning, execution, and delivery scenarios.
