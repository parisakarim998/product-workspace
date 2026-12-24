`Status: Approved | Owner: Parisa Karim | Primary Metric: Verified graduates shortlisted | Guardrail: Pass bar stays at 70% | Last Updated: 2026-12-24`

# Product Workspace

## TL;DR
- **What:** One place for all Placement.pk product documents.
- **For whom:** Product, engineering, design and founders.
- **Why:** Everyone works from the same plan, not scattered messages.

*All numbers in this workspace are synthetic training scenarios, not real company data.*

## Workspace Index
| Section | What lives here | Start with |
|---|---|---|
| [01 Strategy & Metrics](01-strategy-and-metrics/README.md) | North Star, metric tree, guardrails | Strategy one-pager |
| [02 Feature PRDs](02-feature-prds/README.md) | One PRD per feature | [PRD Template](02-feature-prds/PRD-template.md) |
| [03 Experiments](03-experiments/README.md) | Test briefs and results | [Experiment Brief Template](03-experiments/experiment-brief-template.md) |
| [04 Pricing & Economics](04-pricing-and-economics/README.md) | Employer plans and unit economics | Pricing tiers |
| [05 Launch Playbook](05-launch-playbook/README.md) | Rollout, rollback and weekly review | Launch checklist |
| [Decision Log](decision-log.md) | Every major decision in one place | Latest entry |

*Folder names use lowercase and dashes (for example `01-strategy-and-metrics`) so links work on every device.*

## Standard Document Header
Every document starts with:
`Status: Draft / In Review / Approved | Owner | Primary Metric | Guardrail | Last Updated`

## Working Rules
- Every document opens with a 3-bullet TL;DR and can be read in under 3 minutes.
- Decisions go in the [Decision Log](decision-log.md), not in chat.
- To start a document, copy a template and name it `YYYY-MM-short-name.md`.
- Every feature or test names one primary metric and one guardrail.

## Trade-offs & Edge Cases
| Choice | Trade-off | How I handled it |
|---|---|---|
| GitHub instead of Notion | Notion has richer databases and status filters; GitHub is public, free and keeps version history | Plain tables and a Status field in every header |
| Public repo | Anyone with the link can read it | Only synthetic data, no private or personal information |
| Templates are short (1 page) | Less detail up front | Link each PRD to its experiment and add depth when needed |
| Strict 70% pass bar | Fewer graduates in the short term | Guardrail: at least 90% of re-checked passes are correct |

**Edge cases covered:**
- **Private link:** I checked the link in an incognito window to make sure it opens without sign-in.
- **Long documents:** The TL;DR and 3-minute rule stop 15-page essays with no metrics.
- **Stale documents:** Every document has a "Last Updated" date and an owner.
- **Gaming the North Star:** Every document names a guardrail, and the launch playbook has a rollback rule.
- **Lost decisions:** The Decision Log records every major choice and who made it.
