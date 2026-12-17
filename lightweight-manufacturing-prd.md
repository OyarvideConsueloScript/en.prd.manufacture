# Lightweight PRD for manufacturing (template)

Designed for product or improvement initiatives in a plant, workshop or production process. Fits in 3-4 pages. Delete the italic guidance when you fill it in.
See a complete example in [`manufacturing-prd-example.md`](manufacturing-prd-example.md) and the [PRD checklist](https://github.com/OyarvideConsueloScript/product-checklists-en/blob/main/prd.md).

---

## 0. Header

| Field | Value |
|---|---|
| Initiative | |
| Owner (PM) | |
| Team | |
| Version / date | |
| Status | draft / in review / approved |
| Reviewers | |
| Approver | |

## 1. Problem
*2-4 lines. What is happening, to whom, where and with what evidence. Without mentioning the solution.*

**Cost of not solving it:** *money, time, scrap, complaints, safety risk.*

**Evidence:** *production data, interviews (number and roles), plant-floor observations.*

## 2. Affected plant and process

| Dimension | Detail |
|---|---|
| Plant / area / line | |
| Process (start → end) | |
| Machines or equipment | |
| Shifts and volume | |
| Current systems | |
| Environment constraints | *noise, gloves, dust, connectivity, allowed devices, language* |

## 3. Users and stakeholders

| Role | What they do today | What they need | How they are affected |
|---|---|---|---|
| Operator | | | |
| Supervision | | | |
| Quality | | | |
| Maintenance | | | |
| Planning / Production | | | |
| Management / Finance | | | |

## 4. Goal and metrics

**Goal (one sentence):**

| Metric | Definition / formula | Baseline | Target | Date | Source and frequency |
|---|---|---|---|---|---|
| Scrap (%) | units discarded ÷ units processed × 100 | | | | |
| OEE (%) | Availability × Performance × Quality | | | | |
| Setup / changeover time | minutes from the last good piece of the previous order to the first good piece of the new one | | | | |
| Other (FPY, downtime, complaints, rework) | | | | | |

**Guardrail metrics** *(must not get worse)*: *output per hour, safety, final quality, staff satisfaction.*

> **Quick glossary**
> - **Scrap:** discarded material or parts that don't become a good product.
> - **OEE (Overall Equipment Effectiveness):** Availability (operating time ÷ planned time) × Performance (actual speed ÷ ideal speed) × Quality (good parts ÷ total parts).
> - **FPY (First Pass Yield):** percentage of parts that are good the first time, without rework.
> - **Cycle time:** time to produce one unit. **Takt time:** the pace at which you need to produce to meet demand.

## 5. Scope

| In (version 1 / pilot) | Out (for now) | Why |
|---|---|---|
| | | |

## 6. Proposed solution
*What it does, from the perspective of whoever uses it. Main flow, screens or sketches, business rules.*

### Prioritized user stories

| Priority | Story | Acceptance criteria (summary) |
|---|---|---|
| Must | As a [role], I want [action], so that [outcome] | |
| Should | | |
| Could | | |

## 7. Risks, assumptions and dependencies

| Type | Description | Prob. (H/M/L) | Impact (H/M/L) | Mitigation / plan B | Owner |
|---|---|---|---|---|---|
| Risk | *Low adoption by night-shift staff* | | | | |
| Risk | *Incomplete data in the baseline* | | | | |
| Assumption | *There is connectivity in the area* | | | | |
| Dependency | *IT enables the tablets on the network* | | | | |

**Safety, quality and regulation:** *industrial safety procedures, quality standards (for example ISO 9001 if applicable), traceability and operators' personal data.*

## 8. Plan and launch

| Milestone | Date | Owner | Criterion to move to the next |
|---|---|---|---|
| Plant-floor discovery | | | |
| Prototype validated with operators | | | |
| Pilot (1 line, 1 shift) | | | |
| Pilot evaluation | | | |
| Gradual rollout | | | |

**Training and communication:** *who, when, in what format (at the workstation, during shifts).*
**Rollback plan:** *how we return to the previous method if it fails.*

## 9. How we will measure and decide
- Metrics review every: ___
- Pilot success criterion: ___
- Decision taken at the end (scale, adjust or stop): ___

## 10. Open questions

| Question | Owner | Deadline |
|---|---|---|
| | | |
