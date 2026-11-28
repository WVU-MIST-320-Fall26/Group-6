# Sprint 2 Metrics & EVM Report: Montani Style DOMS

**Reporting point:** End of Sprint 2 (November 8, 2026) · **Prepared by:** Sophia Shaw (PM), Noah Witzleb (BA), Kenley Elmore (Systems Architect)

## 1. Velocity & Burn-Up Performance Analysis

### Sprint results

| Sprint | Dates | Issues completed | Story points completed |
|---|---|---|---|
| Sprint 1 | Oct 12 – Oct 25, 2026 | 4 | 29 |
| Sprint 2 | Oct 26 – Nov 8, 2026 | 9 | 51 |
| **Total through Sprint 2** | | **13** | **80** |

### Velocity calculation

**Velocity = total story points completed ÷ number of sprints**

- Velocity = 80 ÷ 2 = **40 story points per sprint**
- Total estimated scope = 98 story points, so **18 story points** remain for Sprint 3.
- At a velocity of 40, the remaining 18 points need about **0.45 of a sprint**, so Sprint 3 has comfortable capacity for testing and stabilization.

### Velocity trend

Velocity rose from 29 points in Sprint 1 to 51 points in Sprint 2, a 76% increase. Sprint 1 included the single largest item (the 13-point unified inventory epic) and a learning period on the legacy data. Once the ledger service was stable in Sprint 2, the dependent location, BOPIS, and integration stories could run in parallel. Sprint 2 also completed more issues (9) than Sprint 1 (4).

### Burn-up chart

<img width="1004" height="518" alt="Burn-up chart from GitHub Projects Insights, end of Sprint 2" src="https://github.com/user-attachments/assets/6c795d16-899c-465c-8d84-f970753360b8" />

The completed-work line climbs faster than the planned line after Sprint 1, which is consistent with the velocity increase.

## 2. Earned Value Management (EVM)

### Baseline assumptions

- **Budget at Completion (BAC): $875,000.** The original estimate was a range ($750,000 – $1,000,000); the team selected the **midpoint** so every metric uses one number.
- **Total scope:** 98 story points across 3 sprints.
- **Planned Value:** 2 of 3 sprints are complete, so 2/3 of story points and of budget is planned.
- **Actual Cost:** As instructed, we assume 2/3 of the budget has been spent by the end of Sprint 2.
- **Schedule metrics use story points**, which line up with velocity. Cost metrics use dollars.

### Schedule metrics (story points)

| Metric | Formula | Calculation | Result |
|---|---|---|---|
| Planned Value (PV) | 2/3 × total points | 2/3 × 98 | **65.3 points** |
| Earned Value (EV) | Points completed | 29 + 51 | **80 points** |
| Schedule Variance (SV) | EV − PV | 80 − 65.3 | **+14.7 points** |
| Schedule Performance Index (SPI) | EV ÷ PV | 80 ÷ 65.3 | **1.22** |

**Interpretation:** An SPI of 1.22 means the team has completed 22% more work than planned at this point. The project is **ahead of schedule**.

### Cost metrics (dollars)

| Metric | Formula | Calculation | Result |
|---|---|---|---|
| Planned Value (PV) | 2/3 × BAC | 2/3 × $875,000 | **$583,333** |
| Earned Value (EV) | % complete × BAC | (80 ÷ 98) × $875,000 | **$714,286** |
| Actual Cost (AC) | Assumed 2/3 × BAC | 2/3 × $875,000 | **$583,333** |
| Cost Variance (CV) | EV − AC | $714,286 − $583,333 | **+$130,952** |
| Cost Performance Index (CPI) | EV ÷ AC | $714,286 ÷ $583,333 | **1.22** |

**Interpretation:** A CPI of 1.22 means the project earns about $1.22 of planned work for every $1.00 spent. Cost performance is **favorable**.

### Sprint 3 forecast

| Metric | Formula | Calculation | Result |
|---|---|---|---|
| Estimate at Completion (EAC) | BAC ÷ CPI | $875,000 ÷ 1.2245 | **$714,583** |
| Estimate to Complete (ETC) | EAC − AC | $714,583 − $583,333 | **$131,250** |
| Variance at Completion (VAC) | BAC − EAC | $875,000 − $714,583 | **+$160,417** |

**Interpretation:** If the current cost performance holds, the project should finish at about **$714,583**, roughly **$160,000 under** the $875,000 baseline, with about $131,250 still needed for Sprint 3.

## 3. Overall Performance Summary

Through Sprint 2 the team completed 80 of 98 story points (81.6%) against a plan of 65.3 points (66.7%). Velocity averages 40 points per sprint and is trending up. Both SPI and CPI are 1.22, so the project is ahead of schedule and under budget. Sprint 3 should finish the remaining 18 points of order-routing and BOPIS pickup work and use spare capacity for integration testing and stabilization.

> **Final update (December 4, 2026):** Sprint 3 completed the remaining 18 story points, bringing the project to 98 of 98 points (100%). Final average velocity was 98 ÷ 3 = **32.7 story points per sprint**.

---
*AI assistance: Claude (Anthropic) was used to recalculate velocity and EVM figures from the team's sprint data, using a single BAC and story points per instructor feedback. The team reviewed the calculations.*
