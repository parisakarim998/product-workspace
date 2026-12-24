`Status: Draft | Owner: Parisa Karim | Primary Metric: _metric being tested_ | Guardrail: _what must not get worse_ | Last Updated: 2026-12-24`

# Experiment Brief: _Name_

## TL;DR
- **What:** _the change we are testing_
- **For whom:** _which users_
- **Why:** _the result we expect_

## Hypothesis
If we _change_, for _users_, then _metric_ will move by _amount_, because _reason_.

**Control:** · **Variant:**

## Primary Metric
_One metric, its exact definition, and the current baseline._

## Guardrail Metric
_What must not get worse, and the maximum acceptable change._

## Sample Size / Duration
- **Minimum detectable effect:**
- **Significance / power:** 5% (two-sided) / 80%
- **Sample size per variant:**
- **Duration:** _at least 1–2 full weeks; end date fixed before launch_

## Ship / Hold / Reject Criteria
| Decision | Rule (agreed before launch) |
|---|---|
| **Ship** | Primary metric improves significantly and meaningfully; guardrail within limit |
| **Hold** | Inconclusive, or primary improves but guardrail needs a closer look |
| **Reject** | Primary is flat or worse with enough sample, or guardrail is clearly breached |

## Results & Decision
_Result, decision, date, and what we learned._
