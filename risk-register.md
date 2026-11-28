# Risk Register: Montani Style DOMS

**Scoring:** Probability (1–3) × Impact (1–3) = Risk Score (1–9). Scores of 6 or more are high priority.

| ID | Risk Description | Category | Probability (1-3) | Impact (1-3) | Risk Score | Response Strategy | Mitigation Plan | Owner | Status | Last Update |
|---|---|---|---|---|---|---|---|---|---|---|
| R-01 | Inventory data may be inaccurate, causing orders for unavailable items. | Technical | 2 | 3 | 6 | Mitigate | Test inventory synchronization and monitor discrepancies. Nightly reconciliation (#20) delivered. | Development Team | Closed – mitigated | 2026-12-04 |
| R-02 | Orders may be routed to the wrong store, causing fulfillment delays. | Technical | 2 | 3 | 6 | Mitigate | Test routing rules with sample orders from multiple stores. Routing stories (#14, #21, #22) delivered. | Technical Lead | Closed – mitigated | 2026-12-04 |
| R-03 | Integration issues may cause missing or delayed order information. | Technical | 2 | 3 | 6 | Mitigate | Test system integrations and validate transferred data. Continue monitoring after handoff (see HANDOFF.md runbook). | Development Team | Transferred to Operations | 2026-12-04 |
| R-04 | The system may slow down during peak shopping periods. | Operational | 2 | 3 | 6 | Mitigate | Perform load testing and monitor system performance. Monitoring and alerts (#15) delivered; ownership moves to IT Operations. | Technical Lead | Transferred to Operations | 2026-12-04 |
| R-05 | Testing may miss critical defects before the system is released. | Quality | 2 | 3 | 6 | Mitigate | Test key workflows and fix critical defects before release. Pilot store UAT planned before the 45-store rollout. | QA Team | Transferred to Operations | 2026-12-04 |
| R-06 | Adding extra features to the current scope may delay the December 4 deliverable. | Schedule | 2 | 3 | 6 | Control | Keep deferred features out of current sprint commitments. Curbside request deferred by CCB; Dec 4 delivery met. | Project Manager | Closed – mitigated | 2026-12-04 |

## Closeout Notes

- No risk turned into an issue that delayed the December 4 delivery.
- Risks that continue after the project (R-03, R-04, R-05) are **transferred** to IT Operations and the legacy system owners as part of the [Handoff Documentation](HANDOFF.md).
