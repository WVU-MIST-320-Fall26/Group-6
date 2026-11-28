# Project Charter: Montani Style Distributed Order Management System (DOMS)

| | |
|---|---|
| **Client** | Montani Style (national apparel retailer, 45 stores + e-commerce) |
| **Project Manager** | Sophia Shaw |
| **Executive Sponsor** | Montani Style VP of Retail Operations & Store Experience |
| **Approved Budget (BAC)** | $875,000 (midpoint of the $750,000 – $1,000,000 estimate) |
| **Project Window** | September 21 – December 4, 2026 (3 two-week sprints) |
| **Status** | ✅ Closed – baseline deliverables complete (Release v1.0) |

## Project Documents

| Document | Purpose |
|---|---|
| [Project Scope Statement](Project%20Scope%20Statement.md) | In/out of scope, acceptance criteria, constraints, assumptions |
| [Epics](EPICS.md) | Epic structure and issue mapping |
| [RACI Matrix](RACI.md) | Who is Responsible, Accountable, Consulted, Informed |
| [Risk Register](risk-register.md) | Identified risks, scores, and responses |
| [CCB Impact Statement](Impact%20Statement.md) | Curbside Geo-Arrival change request (deferred) |
| [Sprint 2 Metrics & EVM Report](Sprint2_Metrics_EVM_Report.md) | Velocity, burn-up, and earned value |
| [Executive Status Report](Executive_Status_Report.md) | C-level summary with RAG status |
| [Handoff Documentation](HANDOFF.md) | Architecture, operational runbook, user manual |
| [Lessons Learned](LESSONS_LEARNED.md) | Final team reflection |

## 1. Project Overview

Montani Style runs 45 brick-and-mortar stores alongside a growing e-commerce platform. Online and in-store inventory live in disconnected legacy systems, which causes:

- Frequent online stockouts even when product is sitting in a store or warehouse
- Expensive split shipments (one order shipped in several packages)
- Slow, costly return processing that is not reflected in inventory quickly
- Store associates who cannot fulfill online orders from local shelf stock because on-hand data is not reliable in real time

**Industry context:** Omnichannel retailers increasingly treat stores as fulfillment nodes (ship-from-store and Buy Online, Pick Up In-Store). Doing this well depends on a single, real-time view of inventory across every location, which is exactly what Montani Style lacks today.

**Proposed solution:** A Distributed Order Management System (DOMS) that sits on top of the existing legacy systems, combines all inventory into one real-time record, routes each online order to the best location, and gives store associates mobile tools for stock counts, pick/pack, and returns.

## 2. Scope & Objectives

| Objective | Measure of success |
|---|---|
| One real-time source of inventory truth | Stock changes visible across all channels within 60 seconds |
| Fewer online stockouts | Orders can be promised from any store or warehouse with available stock |
| Lower shipping cost | Routing keeps orders in one package whenever possible |
| Enable BOPIS | Customers can buy online and pick up in a chosen store |
| Empower store associates | Mobile stock lookup, cycle counts, and pickup workflows |
| Protect existing systems | Integrates with legacy register, warehouse, and web systems (no replacement) |

Full in-scope and out-of-scope detail, plus acceptance criteria, are in the [Project Scope Statement](Project%20Scope%20Statement.md).

## 3. Budget

The original estimate was a range of $750,000 – $1,000,000. For performance tracking the team baselined the **midpoint, $875,000**, as the Budget at Completion (BAC).

| Cost area | Baseline | Share |
|---|---|---|
| Software development (ledger, routing, integrations, mobile tools) | $250,000 | 28.6% |
| Testing and running the project during construction | $200,000 | 22.9% |
| Rollout to 45 stores, installation, and staff training | $425,000 | 48.5% |
| **Total (BAC)** | **$875,000** | **100%** |

## 4. Milestone Schedule

Milestones mark points in time where a major deliverable is approved, not bodies of work.

| Date | Milestone | Status |
|---|---|---|
| Sep 21, 2026 | Charter, repository, and team governance approved | ✅ Complete |
| Oct 2, 2026 | Scope Statement and initial backlog baselined | ✅ Complete |
| Oct 8, 2026 | Backlog estimated, Sprint 1 configured, roadmap published | ✅ Complete |
| Oct 25, 2026 | Sprint 1 review: unified inventory foundation accepted | ✅ Complete |
| Oct 26, 2026 | CCB decision on Curbside Geo-Arrival change request (Deferred) | ✅ Complete |
| Nov 8, 2026 | Sprint 2 review: locations, BOPIS checkout, and integrations accepted | ✅ Complete |
| Nov 22, 2026 | Sprint 3 review: order routing and BOPIS pickup accepted | ✅ Complete |
| Dec 4, 2026 | Final project delivery, Release v1.0, and handoff | ✅ Complete |

## 5. Stakeholders

| Stakeholder | Interest / role in the project | Influence |
|---|---|---|
| Executive Sponsor (VP of Retail Operations & Store Experience) | Funds the project, approves scope and final sign-off | High |
| Change Control Board (CCB) | Approves, rejects, or defers change requests | High |
| Store managers (45 stores) | Daily users of BOPIS and ship-from-store workflows | Medium |
| Store associates | Use mobile stock lookup, counts, pick/pack, returns | Medium |
| E-commerce team | Owns the website checkout and online order intake | Medium |
| Warehouse & supply chain team | Fulfills orders and depends on accurate stock | Medium |
| Finance | Tracks budget, shipping cost, and return cost | Medium |
| IT, security & legacy system owners | Own the register, warehouse, and web systems the DOMS connects to | High |
| Customers (online and in-store) | Expect accurate availability and fast pickup | Low (indirect) |
| Shipping carriers & payment providers | External integrations for tracking and refunds | Low |

## 6. Team Roles & Governance

| Team member | Project role | Responsibilities |
|---|---|---|
| **Sophia Shaw** | Project Manager / Scrum Master | Owns the schedule, budget, and scope baseline; runs sprint planning, reviews, and retrospectives; maintains the GitHub Project board; removes blockers; reports status to the sponsor |
| **Noah Witzleb** | Lead Business Analyst | Gathers requirements from stakeholders; writes user stories and acceptance criteria; grooms the backlog; leads user acceptance testing and sign-off |
| **Kenley Elmore** | Systems Architect | Designs the DOMS architecture and legacy integrations; sets security and scalability standards; guides technical decisions and reviews the risk register's technical risks |

**Governance model**

- **Decision rights:** The PM decides day-to-day priorities within the approved scope. Scope, budget, or schedule changes go to the CCB, and the Executive Sponsor gives final approval.
- **Cadence:** Two-week sprints with sprint planning, mid-sprint check-ins, a sprint review, and a retrospective.
- **Tracking:** All work is tracked as GitHub Issues on the *MIST 320_Group6* Project (Table, Board, and Roadmap views). Story points use the Fibonacci scale.
- **Escalation:** Blockers are raised on the issue, then to the PM within one working day, then to the Executive Sponsor if they threaten a milestone.
- **Communication:** The Executive Status Report goes to the sponsor at each sprint close; the [RACI Matrix](RACI.md) defines who is consulted or informed.

---
*AI assistance: Claude (Anthropic) was used to help reorganize and expand this charter from the team's earlier drafts and instructor feedback. The team reviewed the final content.*
