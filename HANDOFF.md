# Handoff Documentation: Montani Style DOMS

**Release:** v1.0 (baseline deliverables) · **Handoff date:** December 4, 2026 · **Handed off by:** Group 6 (Sophia Shaw, Noah Witzleb, Kenley Elmore) · **Receiving owners:** Montani Style IT Operations, legacy system owners, and Store Operations

This document gives the operating team what it needs to run and support the Distributed Order Management System (DOMS) after the project closes. It has three parts:

1. [System Architecture](#1-system-architecture)
2. [Operational Runbook](#2-operational-runbook)
3. [User Manual (Store Associates & Managers)](#3-user-manual-store-associates--managers)

---

## 1. System Architecture

The DOMS sits **on top of** the existing legacy systems. It does not replace them.

```mermaid
flowchart LR
    subgraph Channels
        WEB[E-commerce website<br/>online checkout & BOPIS]
        MOB[Store associate<br/>mobile tools]
    end

    subgraph DOMS[Distributed Order Management System]
        LEDGER[(Real-time inventory ledger<br/>single source of truth)]
        AVAIL[Availability service<br/>available-to-promise + safety stock]
        ROUTE[Order routing engine<br/>rules, prioritization, rerouting]
        LOC[Location service<br/>stores, warehouses, pickup prefs]
        RECON[Nightly reconciliation job]
        MON[Monitoring & alerts]
    end

    subgraph Legacy[Legacy systems - unchanged]
        POS[Store register / POS]
        WMS[Warehouse management]
        ECOM[Web order system]
    end

    CAR[Shipping carriers<br/>package tracking]

    WEB --> AVAIL
    WEB --> ROUTE
    MOB --> LEDGER
    MOB --> ROUTE
    AVAIL --> LEDGER
    ROUTE --> LOC
    ROUTE --> LEDGER
    POS -- stock events --> LEDGER
    WMS -- stock events --> LEDGER
    ECOM -- orders --> ROUTE
    ROUTE -- tracking --> CAR
    RECON -. compares .-> POS
    RECON -. compares .-> WMS
    RECON --> LEDGER
    MON -. watches .-> DOMS
```

### Components and the user stories that delivered them

| Component | What it does | Delivered by |
|---|---|---|
| Real-time inventory ledger | One record of stock for every item at every location | #5, #8, #16 |
| Stock lookup | Fast stock search for associates and the website | #17 |
| Availability service | Checks whether an order can be promised, keeping a safety stock buffer | #21 |
| Location service | Stores, warehouses, preferred pickup store, address validation | #6, #7, #10 |
| Order routing engine | Picks the best location, keeps orders in one package, reroutes, prioritizes | #14, #22 |
| BOPIS workflow | Online checkout for pickup, then hold, pick, notify, and hand off in store | #13, #19 |
| Package tracking | Carrier status for shipped orders | #9 |
| Legacy integrations | Stock events from POS and warehouse; orders from the web system | #12 |
| Monitoring & continuous operation | Health checks, alerts, uptime | #15 |
| Nightly reconciliation | Flags differences between the DOMS and legacy systems | #20 |
| Staff training | Training materials for store employees | #18 |

### Key non-functional targets

| Target | Value |
|---|---|
| Stock change visible in all channels | 60 seconds or less |
| Stock lookup / search response | 3 seconds or less |
| Legacy polling interval (if events are not available) | 5 minutes or less |
| Store staff training time | About 1 hour per person |

---

## 2. Operational Runbook

**Primary owner:** IT Operations · **Escalation:** Legacy system owners → DOMS technical lead → Executive Sponsor

### 2.1 Daily checks

| Time | Check | Expected result | If not |
|---|---|---|---|
| Start of business | Review the monitoring dashboard | All services healthy, no open critical alerts | Follow the incident steps in 2.3 |
| Start of business | Review the nightly reconciliation report | Differences under the agreed threshold | Follow 2.4 |
| Midday | Check sync lag between POS/warehouse and the ledger | Under 60 seconds | Check the legacy connector status (2.3, step 3) |
| End of day | Check the BOPIS pickup queue | No orders past their pickup window without a status | Notify the store manager |

### 2.2 Scheduled jobs

| Job | Schedule | Purpose |
|---|---|---|
| Nightly reconciliation | Daily, after stores close | Compares ledger stock to the POS and warehouse systems |
| Reconciliation report | Daily, start of business | Sends the differences report to IT Ops and Store Operations |
| Health checks | Continuous | Feeds monitoring and alerts |

### 2.3 Incident response

1. **Acknowledge** the alert and record it as a GitHub Issue (or in the IT ticketing system after transition).
2. **Classify** severity: *Critical* (orders cannot be placed or routed), *High* (stock wrong at many locations), *Normal* (single store or single feature).
3. **Check legacy connectors first.** Most stock problems come from a delayed or failed feed from the POS or warehouse system. Confirm the feed is running and its last update time.
4. If a connector is down, **switch to the fallback polling schedule** (5 minutes or less) and notify the legacy system owner.
5. If routing is failing, **pause automatic routing** for the affected region and route orders to the distribution warehouse until it is fixed.
6. **Communicate:** Critical incidents go to Store Operations and the Executive Sponsor within 1 hour.
7. **Close out** with a short root-cause note on the incident record.

### 2.4 Reconciliation differences

1. Open the nightly report and sort by size of difference.
2. For items off by more than the threshold, ask the store to run a **cycle count** from the mobile tools.
3. If the count matches the legacy system, correct the ledger and check whether a feed event was missed.
4. If the same store or item repeats 3 nights in a row, raise it with the legacy system owner.

### 2.5 Known limitations and open items

- **Deferred scope:** Curbside Geo-Arrival Tracking (issues #24 – #29) was deferred by the CCB to Phase 2. See the [Impact Statement](Impact%20Statement.md). Interim option: a manual "I'm here" button.
- **Rollout:** The 45-store rollout follows a 5-store pilot and cannot begin until after the November – December holiday freeze.
- **Ongoing risks:** R-03, R-04, and R-05 in the [Risk Register](risk-register.md) are transferred to IT Operations.

---

## 3. User Manual (Store Associates & Managers)

### 3.1 Look up stock

1. Open the DOMS mobile tool and sign in with your store account.
2. Tap **Stock Lookup** and scan the item barcode or search by name or SKU.
3. You will see on-hand quantity at your store, nearby stores, and the warehouse.
4. If the number looks wrong, use **Cycle Count** (3.2) instead of changing it by hand.

### 3.2 Run a cycle count

1. Tap **Cycle Count** and choose the item or shelf location.
2. Count the physical units and enter the number.
3. Submit. The ledger updates and the change appears online within about a minute.

### 3.3 Process a Buy Online, Pick Up In-Store (BOPIS) order

1. New pickup orders appear in **Pickup Queue**. The item is automatically **held** so it cannot be sold to someone else.
2. Tap the order, **pick** the items from the shelf, and scan each one.
3. Tap **Ready for Pickup**. The customer is notified automatically.
4. When the customer arrives, check their order number and ID, then tap **Handed Off**.
5. If an item is missing, tap **Can't Fill**. The system **reroutes** the order to another location and updates the customer.

### 3.4 Ship-from-store orders

1. Orders routed to your store appear in **Ship Queue**.
2. Pick and scan the items, pack them, and print the label.
3. Tap **Shipped**. Tracking is shared with the customer automatically.

### 3.5 Store manager tasks

- Review the **Pickup** and **Ship** queues at the start of each shift.
- Watch the store's **daily order limit** so staff are not overloaded.
- Report repeated stock differences to IT Operations.

### 3.6 Getting help

| Problem | Who to contact |
|---|---|
| Can't sign in or the app is down | IT Operations help desk |
| Stock numbers are wrong repeatedly | IT Operations (reconciliation) |
| Order or routing question | Store Operations / regional manager |

---
*AI assistance: Claude (Anthropic) was used to draft this handoff documentation from the team's scope statement, issues, and risk register. The team reviewed the final content.*
