# Complete example: digital logging of start-up scrap

> ⚠️ **Fictional case for teaching purposes.** The company, people and all numbers are invented to show how to fill in the [`lightweight-manufacturing-prd.md`](lightweight-manufacturing-prd.md) template. They do not represent any real organization.

## 0. Header

| Field | Value |
|---|---|
| Initiative | Digital Start-up Scrap Log (DSL) |
| Owner (PM) | Lucía Ferrer (fictional) |
| Team | Product, 1 developer, plant manager, quality referent, 2 reference operators |
| Version / date | v0.3 · 2026-12-17 |
| Status | In review |
| Reviewers | Plant manager, Quality, IT |
| Approver | Operations manager |

## 1. Problem

At Example Print Co., the two offset presses discard on average **8.5% of the sheets** in each order, and most of the loss happens at start-up, while color and registration are being adjusted. Today scrap is written by hand on a paper sheet at the end of the shift, so supervision and quality find out about problems the next day and nobody knows which reasons weigh the most.

**Cost of not solving it:** about 36,000 sheets per month above the proposed target (≈ USD 1,440 per month at USD 0.04 per sheet, plus machine time) and complaints about delayed deliveries when reprints are needed.

**Evidence:**
- Paper sheets from the last 3 months (entered by hand for the analysis): 8.5% average scrap; 31% of the sheets with no scrap reason.
- 7 interviews (3 operators, 2 supervisors, 1 quality, 1 planning) and 4 hours of observation on the morning and night shifts.
- Pattern repeated in 6 of 7 interviews: "we don't know whether the problem is the paper, the ink or the setup until the order is finished".

## 2. Affected plant and process

| Dimension | Detail |
|---|---|
| Plant / area / line | Offset printing, presses M1 and M2 |
| Process | From the release of the production order to the closing of the printed batch |
| Equipment | 2 four-color offset presses |
| Shifts and volume | 3 shifts; ≈ 1,200,000 sheets printed per month across both |
| Current systems | Paper order, paper scrap sheet, quality Excel file filled in by hand |
| Environment constraints | High noise, inky hands and gloves, one shared tablet per press, patchy wifi in the area, 2 shifts with staff who rarely use their phones at work |

## 3. Users and stakeholders

| Role | What they do today | What they need | How they are affected |
|---|---|---|---|
| Press operator | Writes scrap on paper at the end | Log quickly, without much writing | The timing and medium of logging change |
| Shift supervision | Reviews sheets the next day | See scrap during the shift | Starts making decisions in the moment |
| Quality | Enters data in Excel | Reliable data with a reason | Stops transcribing |
| Maintenance | Learns of failures by word of mouth | Alerts about repeated reasons | Receives information to prevent issues |
| Planning | Receives closings late | Know the actual figure per order | Replanning improves |
| Operations management | Sees monthly reports | Weekly indicators | Gains visibility |

## 4. Goal and metrics

**Goal:** reduce start-up scrap on presses M1 and M2 from 8.5% to 5.5% within 90 days of the pilot start, by making scrap and its reasons visible during the shift.

| Metric | Definition | Baseline | Target | Date | Source and frequency |
|---|---|---|---|---|---|
| Scrap (%) | sheets discarded ÷ sheets processed × 100 | 8.5% | 5.5% | 90 days from pilot start | Digital log; weekly |
| OEE (%) | Availability × Performance × Quality | 60.7% (78% × 85% × 91.5%) | 62.7% (if Availability and Performance don't change and Quality rises to 94.5%) | 90 days | Quality; monthly |
| Setup time (min) | Last good piece of the previous order → first good piece of the new one | 45 min | ≤ 45 min (don't get worse); secondary target 35 min | 90 days | Digital log; weekly |
| Scrap records with a reason | Records with a reason ÷ total records | 69% | ≥ 95% | 30 days | Digital log; weekly |

**Guardrail metrics:** output per hour (must not drop), safety incidents (0), logging time per record (≤ 60 s) and operator satisfaction (3-question survey at the end of the pilot).

## 5. Scope

| In (pilot, M1, morning and afternoon shifts) | Out (for now) | Why |
|---|---|---|
| Scrap logging on a tablet with a mandatory reason | Automatic reading from the press (sensors) | Requires an integration that isn't available today |
| Running total per order visible on screen | ERP integration | To be evaluated after the pilot |
| Shift summary for supervision | Full automatic OEE calculation | Data quality is validated first |
| Offline operation with synchronization | Night shift and M2 | Added after evaluating the pilot |

## 6. Proposed solution

A simple screen on each press's tablet: the operator picks the active order, taps the scrap reason from a list of large icons, enters the quantity with number buttons and confirms. Supervision sees a summary by order and by reason on their tablet, updated during the shift.

### Prioritized user stories

| Priority | Story | Acceptance criteria (summary) |
|---|---|---|
| Must | As an operator, I want to log scrap in under 1 minute, so that I don't hold up the press. | Max. 4 taps; reason is mandatory; works offline; an inexperienced operator completes it in < 60 s after a single demonstration. |
| Must | As a supervisor, I want to see accumulated scrap per order during the shift, so that I can decide whether to stop and adjust. | Updates within ≤ 5 s after each record; shows % and quantity; difference of 0 from the sum of the records. |
| Should | As quality, I want to see the most frequent scrap reasons of the week, so that I can prioritize actions. | Ranking by reason; filter by press and shift; exportable to CSV. |
| Could | As maintenance, I want to receive an alert when the same reason repeats 3 times in a shift, so that I can check the press. | Alert on the supervision screen; configurable threshold. |

**Example criteria (story 1, Given/When/Then format):**
- **Given** the operator has selected the active order on M1, **when** they log 120 sheets with the reason "Color registration", **then** the order total increases by 120 and the screen shows the new value in under 2 seconds.
- **Given** there is no connection, **when** the operator confirms a record, **then** it is saved on the tablet with a "pending" flag and synchronizes on reconnection without being duplicated.

## 7. Risks, assumptions and dependencies

| Type | Description | Prob. | Impact | Mitigation / plan B | Owner |
|---|---|---|---|---|---|
| Risk | Low adoption: operators feel "monitored" | M | H | Co-design with 2 reference operators; make clear the data belongs to the process, not the person; don't show scrap per person | PM + plant manager |
| Risk | Reasons don't reflect the real causes | M | M | Reason list validated with quality and operators; biweekly review; "other" option with free text | Quality |
| Risk | Patchy wifi causes data loss | H | M | Offline mode with local queue and synchronization | Development |
| Assumption | The current tablet supports the application and has battery for a shift | M | M | Prior test; plan B with a new tablet | IT |
| Dependency | IT enables the tablets on the network and grants access | — | H | Formal request 3 weeks in advance | PM |
| Dependency | Quality defines the reason catalog | — | M | 1-hour workshop in week 1 | Quality |

**Safety, quality and regulation:** tablets are used only when the press is in a safe condition and according to plant procedures. Records do not include sensitive personal data; the shift and press are recorded, not the operator's name, unless the plant explicitly decides otherwise.

## 8. Plan and launch

| Milestone | Date | Owner | Criterion to move to the next |
|---|---|---|---|
| Discovery (interviews and observation) | Completed | PM | Baseline and problems validated |
| Reason catalog and paper/Figma prototype | Week 1-2 | PM + Quality | 2 operators complete the task without help |
| Pilot version on M1 (morning and afternoon) | Week 3-4 | Development | Acceptance criteria of the Must stories met |
| Pilot | Week 5-12 | PM + Plant manager | Records with a reason ≥ 95%; no drop in production |
| Evaluation | Week 13 | PM | Scrap ≤ 5.5% or a clear trend; decision to scale |
| Rollout to M2 and night shift | After the evaluation | PM | Management approval |

**Training and communication:** 15 minutes at the workstation, during the shift, with a reference operator as guide; one-page poster at each press; weekly board with the line's scrap.
**Rollback plan:** if production drops or there is marked rejection, we return to the paper sheet and review the findings before trying again.

## 9. How we will measure and decide
- Metrics review **weekly** with the plant manager and quality.
- **Pilot success:** scrap ≤ 5.5% (or a sustained drop of at least 2 points), reasons logged ≥ 95%, logging time ≤ 60 s and no negative impact on output per hour.
- **Final decision:** scale to M2 and the night shift, adjust and repeat the pilot, or stop.

## 10. Open questions

| Question | Owner | Deadline |
|---|---|---|
| Who maintains the reason catalog after the pilot? | Quality | Week 2 |
| Is an agreement with staff representatives needed before the pilot? | Human Resources | Week 1 |
| Can the current tablet last a full shift? | IT | Week 2 |
