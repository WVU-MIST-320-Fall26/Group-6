# Final Lessons Learned: Montani Style DOMS (Group 6)

**Team:** Sophia Shaw (Project Manager / Scrum Master), Noah Witzleb (Lead Business Analyst), Kenley Elmore (Systems Architect)
**Project window:** September 21 – December 4, 2026 · **Outcome:** 98 of 98 baseline story points delivered across 3 sprints; one change request deferred to Phase 2

This reflection covers what we learned about project management methods, how well GitHub Projects worked as our tool, and what we would tell a future team. The themes in the summary table carry into our final presentation.

## Presentation Themes at a Glance

| Theme | One-line takeaway |
|---|---|
| Agile delivery | Short sprints and honest retrospectives made us faster: velocity went from 29 to 51 points. |
| Estimation & tracking | Story points plus EVM turned "we're doing fine" into numbers (SPI 1.22, CPI 1.22). |
| Change control | Saying "defer" to a good idea protected the Dec 4 delivery. |
| Tool discipline | GitHub Projects only works if the structure is clean and the board is updated the same day. |
| Documentation | A charter, scope, and acceptance criteria written early save rework later. |

---

## 1. Project Management Methodologies

### What worked

- **Scrum-style sprints.** Three two-week sprints gave us regular checkpoints. Planning, a mid-sprint check, and a review kept everyone aligned even with busy schedules.
- **Retrospectives drove real change.** Our Sprint 1 retrospective (#23) found that the ledger service was underestimated and that dependencies made work sequential. In Sprint 2 we planned around those dependencies, and velocity rose from **29 to 51 story points**.
- **Fibonacci story points.** Estimating in 1, 2, 3, 5, 8, 13 forced conversations about complexity instead of hours, and it gave us a velocity we could forecast with.
- **Earned Value Management.** Computing PV, EV, AC, SPI, and CPI showed the sponsor that we were ahead of schedule and under budget (SPI 1.22, CPI 1.22, EAC $714,583 vs. $875,000) instead of just saying it.
- **Change Control Board process.** The Curbside Geo-Arrival request was valuable but would have added 34 – 45 story points to a full Sprint 3. Writing an impact statement and recommending **Defer** kept the baseline safe and gave the idea a real path to Phase 2.
- **Kanban with WIP limits.** Adding queues and WIP limits mid-project made it easier to see where work was piling up.

### What we would do differently

- **Set a single budget number at the start.** We carried a $750,000 – $1,000,000 range for too long, which made every EVM figure a range. Picking a baseline BAC ($875,000) on day one would have made reporting simpler.
- **Write acceptance criteria with every story.** Feedback on Assignment 2 showed many issues lacked them. Defining "done" up front makes testing and sign-off much easier.
- **Treat milestones as points in time.** Our first milestones were really bodies of work (closer to epics). Milestones should mark an approval or delivery date.
- **Balance sprints.** Sprint 1 was planned with too much compared to Sprints 2 and 3. Using velocity to load each sprint keeps the work even.
- **Show real flow mid-sprint.** At the Sprint 2 midpoint every item still sat in "Committed/Assigned". Moving cards into WIP and QA as work starts gives a truer picture.

## 2. GitHub Projects Tool Efficiency

### Where the tool helped

- **One place for everything.** Issues, labels, story points, sprints, milestones, and the charter all lived in one repository and project.
- **Multiple views of the same data.** The Table view was best for grooming, the Board for daily flow, and the Roadmap for showing the timeline to stakeholders.
- **Iteration fields and Insights.** The sprint (iteration) field and the burn-up chart in Insights gave us velocity and progress without a separate spreadsheet.
- **Markdown documents.** Keeping the charter, RACI, risk register, and reports as Markdown made them version-controlled and easy to link from issues.

### Where we lost time

- **Starting with only one view.** We were marked down on Assignments 1 and 2 for having only one project view. Creating Table, Board, and Roadmap views takes a couple of clicks and should happen on day one.
- **Epics as parent issues.** Making epics into issues with sub-issues complicated grouping, filtering, and sprint assignment. Labels or a single "Epic" field would have been cleaner.
- **Duplicate fields.** We ended up with more than one sprint field and a text "Sprint" field, so the Roadmap's start and target dates did not always use the same field. One iteration field, used consistently, avoids this.
- **Stray issues.** A few early placeholder issues (for example empty "Epic:Inventory" duplicates) stayed open long after they were replaced. Closing or converting them right away keeps the board trustworthy.
- **Board column order.** Kanban queues should run left to right in the order work actually flows (Backlog → Committed → WIP → QA → Done).

## 3. Advice for Future Teams

1. **Set up the board fully on day one:** Table, Board, and Roadmap views; one Status field with columns in flow order; one iteration field; story points as a single-select field.
2. **Write the charter like it is going to a real steering committee:** stakeholders, a single budget number, dated milestones, and role descriptions in tables.
3. **Every story gets acceptance criteria before it enters a sprint.**
4. **Update the board the same day work starts or finishes.** A stale board is worse than no board.
5. **Use your retrospective action items.** Ours directly raised our velocity.
6. **Run every change request through impact analysis.** "Defer" is a legitimate, professional answer.
7. **Use AI and templates carefully, and proofread.** Our professor allowed AI with citation, but unfinished placeholders slipped into one report. A final read-through by a second teammate catches these.
8. **Close out properly:** move everything to Done, tag a release, and write handoff documentation so the next team or the operations staff can pick it up.

---
*AI assistance: Claude (Anthropic) was used to help organize this reflection from the team's Sprint 1 retrospective, project data, and instructor feedback. Team members reviewed and edited it to reflect our experience.*
