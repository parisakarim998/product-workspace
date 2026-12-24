`Status: Draft | Owner: Parisa Karim | Primary Metric: Verified graduates shortlisted | Guardrail: Employer satisfaction stays at 4/5 or higher | Last Updated: 2026-12-24`

# 05 Launch Playbook

## TL;DR
- **What:** A step-by-step plan to launch a feature safely.
- **For whom:** Product, engineering, design, support and founders.
- **Why:** We release in small steps and can roll back fast if something goes wrong.

*All numbers are synthetic training scenarios, not real company data.*

## Before Launch
- [ ] Acceptance criteria verified
- [ ] Analytics and dashboards live
- [ ] Support and sales briefed
- [ ] Rollback plan and decision owner named

## Phased Rollout
| Stage | Audience | Move forward when |
|---|---|---|
| Internal | Our team | No blocking bugs |
| Beta | 10% of users | Guardrails hold for 1 week |
| General | All users | Beta goals met |

## Rollback Rule
Roll back right away if employer satisfaction drops below 4/5 or the pass bar is weakened. The decision owner makes the call and records it in the [Decision Log](../decision-log.md).

## Weekly Business Review (WBR)
Every week, review these in 15 minutes:
- MVGS this week vs. target
- The 3 candidate levers and 3 employer levers
- Guardrail status
- Decisions needed

## After Launch
- [ ] Day 1: check errors and guardrails
- [ ] Week 1: review user feedback
- [ ] Week 4: compare results with the PRD targets
