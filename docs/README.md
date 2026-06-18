# OctoAcme Project Management Docs

This README provides a brief summary of OctoAcme's project management processes and links to the full process documents in the docs/ folder.

## Overview of OctoAcme Project Management Processes

OctoAcme follows a structured, customer-first approach to project delivery organized around five distinct lifecycle phases: Initiation, Planning, Execution, Release, and Close & Retrospective. The **Initiation** phase validates business need and secures stakeholder alignment through a lightweight Project One-pager that defines the problem statement, success metrics, and resource needs. Once approved, the **Planning** phase transforms the initiative into an actionable backlog by breaking work into shippable increments, establishing acceptance criteria, defining a clear Definition of Done, and identifying dependencies and risks. This foundation enables the team to move into **Execution**, where day-to-day work is coordinated through daily standups, weekly delivery syncs, and a structured GitHub Projects board with columns for Backlog, Ready, In Progress, In Review, QA, and Done.

Quality and rigor are embedded throughout OctoAcme's execution model. Teams are expected to follow small PR disciplines (≤400 lines), include issue links and acceptance criteria in descriptions, run automated tests and security scanning in CI, and require at least one approval before merging. The organization combines unit tests, integration tests, and end-to-end smoke tests for critical flows, with manual QA for feature acceptance when needed. Metrics tracking—including velocity, burndown, and success indicators from the Project One-pager—provides visibility into progress, while a formal escalation ladder (Level 1: team triage → Level 2: PM escalation → Level 3: sponsor-level) ensures blockers are surfaced and resolved systematically.

OctoAcme's success relies on clearly defined personas and structured communication. The core roles include **Developers** (who design, build, test, and maintain code while identifying technical risks), **Product Managers** (who prioritize the roadmap and validate solutions against success metrics), and **Project Managers** (who coordinate schedules, manage risks, and maintain transparency across stakeholders). Communication cadences are consistent—weekly syncs between PM and Product Manager, twice-weekly standups for the delivery team, and monthly stakeholder updates—with a single source of truth maintained in the project repository. Risk management is ongoing: teams maintain a Risk Register capturing ID, description, impact, likelihood, owner, and mitigation status, reviewed at weekly syncs to monitor evolving conditions.

Finally, OctoAcme emphasizes continuous learning and improvement. After each sprint, release, or significant milestone, the team conducts a retrospective (45–75 minutes) to capture what went well, what could improve, and to prioritize 2–3 actionable improvements with clear owners and due dates. Release processes are equally rigorous, with pre-release requirements including passing CI/security scans, drafted release notes, and documented rollback plans. This combination of structured workflows, clear accountability, embedded quality practices, and a culture of blameless learning enables OctoAcme teams to deliver incremental customer value reliably while maintaining flexibility to adapt based on evidence and feedback.

## Process Documents

### Core Overview
- **[Project Management Overview](octoacme-project-management-overview.md)** — Introduction to OctoAcme's approach, core roles, key artifacts, and high-level lifecycle

### Lifecycle Phases
- **[Project Initiation](octoacme-project-initiation.md)** — How projects are proposed, intake criteria, and approval checkpoints
- **[Project Planning](octoacme-project-planning.md)** — Scope definition, backlog creation, resource planning, and scheduling
- **[Execution and Tracking](octoacme-execution-and-tracking.md)** — Day-to-day execution practices, progress tracking, status reporting, and task management
- **[Release and Deployment](octoacme-release-and-deployment.md)** — Release checklists, deployment procedures, and rollback plans
- **[Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Post-release retrospectives, action items, and process updates

### Cross-Cutting Concerns
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — How risks are identified, tracked, and escalated; communication plans and stakeholder updates
- **[Roles and Personas](octoacme-roles-and-personas.md)** — Defined roles, responsibilities, and decision authorities

## How to Use These Docs

- **New team members:** Start with the [Project Management Overview](octoacme-project-management-overview.md) to understand the big picture, then review the [Roles and Personas](octoacme-roles-and-personas.md) to understand your role.
- **Starting a new project:** Follow the [Project Initiation](octoacme-project-initiation.md) and [Project Planning](octoacme-project-planning.md) guides in sequence.
- **During execution:** Reference [Execution and Tracking](octoacme-execution-and-tracking.md) for daily workflows and [Risk Management & Communication](octoacme-risks-and-communication.md) for handling blockers and updates.
- **Preparing for release:** Use the [Release and Deployment](octoacme-release-and-deployment.md) checklist and procedures.
- **After a milestone or release:** Run a [Retrospective](octoacme-retrospective-and-continuous-improvement.md) to capture learnings and drive improvements.

## Adding or Updating Process Docs

If you'd like to propose changes to these process documents, use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template to request updates.
