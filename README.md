# Client Onboarding Toolkit

![License](https://img.shields.io/badge/license-MIT-green.svg) ![Maintenance](https://img.shields.io/badge/status-active-brightgreen.svg) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg)

A standardized, end-to-end framework designed to eliminate scope creep, automate client alignment, and reduce initial setup friction for independent consultants, agencies, and freelance specialists. Clear onboarding establishes professionalism before the first deliverable is drafted.

---

## Table of Contents
- [Overview](#overview)
- [The 5-Phase Onboarding Lifecycle](#the-5-phase-onboarding-lifecycle)
- [Intake Questionnaire Architecture](#intake-questionnaire-architecture)
- [Ready-to-Use Email Templates](#ready-to-use-email-templates)
- [Boundary and Scope Management](#boundary-and-scope-management)
- [Asset Handoff Matrix](#asset-handoff-matrix)
- [How to Use](#how-to-use)
- [Contributing](#contributing)

---

## Overview

Miscommunication during the kickoff phase accounts for the vast majority of project disputes, late invoice payments, and unbillable revision loops. This repository provides operational assets that establish firm project guardrails from moment zero.

Every template avoids fill-in brackets or placeholder gaps, using complete, production-ready operational prose that can be used directly or lightly tailored for specific agency setups.

---

## The 5-Phase Onboarding Lifecycle

| Phase | Target Timeline | Core Deliverable | Objective |
| :--- | :--- | :--- | :--- |
| **Phase 1: Deal Confirmation** | Hour 0 to 24 | Signed Agreement & Retainer Invoice | Lock legal terms and secure working capital. |
| **Phase 2: Administrative Setup** | Hour 24 to 48 | Dedicated Folder & Project Board | Create unified file storage and establish task trackers. |
| **Phase 3: Client Discovery** | Day 2 to Day 4 | Intake Questionnaire Submission | Collect brand assets, access credentials, and audience goals. |
| **Phase 4: Kickoff Alignment** | Day 4 to Day 6 | Kickoff Conference Call & Meeting Notes | Confirm priorities, establish milestones, and agree on milestones. |
| **Phase 5: Production Launch** | Day 7 | Milestone Zero Delivery Roadmap | Begin active sprints with complete stakeholder sign-off. |

---

## Intake Questionnaire Architecture

The intake document collects operational variables required to execute work without halting midway for missing files. Structure questionnaires across these core categories:

1. **Strategic Purpose**: Identify the direct operational or revenue outcome required for this engagement to be considered successful by leadership.
2. **Target Demographics**: Profile the core audience, primary friction points, customer expectations, and competing alternatives.
3. **Access and Permissions**: Centralize shared access for Google Analytics, Stripe, GitHub repositories, Webflow staging sites, or Figma source files.
4. **Deliverable Specifications**: Lock down file dimensions, software versions, design component systems, and style guide dependencies.
5. **Communication Cadence**: Establish the primary liaison, designate emergency notification pathways, and confirm standard review windows.

---

## Ready-to-Use Email Templates

### 1. Contract Countersigned and Retainer Notification

```text
Subject: Next steps: Project kickoff and workspace access

Hello Team,

The project agreement is fully executed, and the invoice for Milestone Zero has been logged in the shared portal. Work officially begins once the onboarding steps below are finalized.

To ensure our team launches on schedule, our primary focus this week is asset collection and workspace integration. Attached is the project onboarding checklist, along with the intake link.

Please complete the questionnaire by Thursday afternoon so we can review every specification ahead of our kickoff conference.

Best regards,
Project Operations Team
```

### 2. Request for Outstanding Project Access

```text
Subject: Pending items needed before project kickoff

Hello Team,

We are preparing the initial sprint backlog for the upcoming development milestone. A few required credentials remain outstanding from the shared onboarding board:

1. Read-only analytics tracking permissions
2. Brand SVG asset repository access
3. Primary reviewer contact confirmation

Having these confirmed by midday tomorrow ensures no engineering hours are lost to credential bottlenecks. Let us know if you need any assistance granting permissions.

Best regards,
Project Operations Team
```

### 3. Kickoff Agenda and Review Norms

```text
Subject: Agenda for tomorrow's kickoff sync

Hello Team,

We are looking forward to our kickoff session tomorrow. Below is the scheduled itinerary to ensure our discussion remains efficient and actionable:

- Scope Boundaries (10 mins): Confirmation of core outputs and excluded deliverables
- Asset Review (10 mins): Review of brand guidelines, typography, and target references
- Milestone Timeline (15 mins): Sprint handoffs, feedback cycles, and launch targets
- Communication Protocols (10 mins): Slack workspace norms and async revision turnarounds

Please ensure the primary decision-maker attends or reviews the summarized recording afterward.

Best regards,
Project Operations Team
```

---

## Boundary and Scope Management

Scope expansion is prevented through explicit definitions rather than passive resistance. Integrate these standard operational clauses into onboarding materials:

- **Feedback Turnaround Times**: Client reviews submitted within three business days protect scheduled delivery dates. Reviews delayed past five business days push milestone dates forward automatically.
- **Design Revision Rounds**: Each milestone includes two rounds of focused structural revisions. Requests outside initial criteria require a new work order estimate.
- **Communication Channels**: Official approvals, asset requests, and billing changes must be sent through project management tickets or registered email rather than direct chat channels.

---

## Asset Handoff Matrix

| Asset Group | Preferred Formats | Security Method | Recipient Role |
| :--- | :--- | :--- | :--- |
| **Vector Brand Marks** | SVG, EPS, PDF | Shared Cloud Folder | Lead Designer |
| **Brand Tone Guides** | Markdown, PDF | Shared Documentation Space | Content Strategist |
| **Hosting / Cloud Keys** | Environment Secrets | Encrypted Password Manager | Technical Lead |
| **Staging Databases** | Sanitized SQL, JSON | Restricted Private Storage | Data Engineer |

---

## How to Use

1. Clone or download this repository.
2. Open `templates/project-kickoff-questionnaire.md` and copy the prompt list into your client portal, Notion workspace, or Typeform account.
3. Import `checklists/client-onboarding-checklist.csv` into Asana, Linear, ClickUp, or Trello to instantiate onboarding task cards automatically.
4. Deploy the ready-to-use email templates directly inside your communication flow.

---

## Contributing

Contributions are welcome! If you have refined checklists, intake prompts, or communication scripts that have proven effective in professional service engagements, please submit a pull request.