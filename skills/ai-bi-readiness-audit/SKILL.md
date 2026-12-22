---
name: ai-bi-readiness-audit
description: Audit a repo, SQL folder, dbt project, or Power BI project for AI and BI readiness using a 15-point pass/fail checklist. Use when the user asks if their data, warehouse, semantic layer, or metrics are ready for Claude, ChatGPT, Copilot, or MCP access, or asks for an AI readiness score, launch blockers, or a pre-flight review before connecting an agent to company data. Produces a 0-100 score, the top 3 blockers, and concrete next steps.
---

# AI-BI readiness audit

Run a 15-point audit against files the user points you at. Report evidence for
every item. Do not guess: if you cannot find evidence, mark the item Fail (or
Unknown, see below) and say what you looked for.

## Scope and inputs

Ask for, or locate, the following. Skip what does not exist and record it as
missing evidence.

- Metric definitions (YAML, dbt `schema.yml` / `metrics`, docs, wiki exports).
- SQL: views, models, migrations, grants.
- Power BI project files (TMDL, `model.bim`, DAX measures) if present.
- Agent configuration: system prompts, MCP server config, role or connection
  settings.
- Any query log or test fixtures.

Work read-only. Never run queries against a live warehouse unless the user
explicitly asks and supplies a read-only connection.

## The 15 checks

Items 1 to 9 are launch blockers. Items 10 to 15 can launch with a dated fix plan.

| # | Area | Check | Where to look |
| --- | --- | --- | --- |
| 1 | Definitions | Every metric leadership quotes has one written definition, grain, and date basis. | Metric YAML, dbt docs, measure descriptions |
| 2 | Definitions | Each metric names one source of truth and lists inclusions and exclusions (refunds, credit notes, tax, intercompany, test accounts). | Metric YAML, view SQL `WHERE` clauses |
| 3 | Definitions | Each metric has a named owner who signs off definition changes. | `owner` fields, CODEOWNERS |
| 4 | Definitions | Currency conversion and timezone rules are explicit, including which rate applies to closed months. | Metric YAML, FX joins in SQL |
| 5 | Definitions | Each certified metric matched the report finance already trusts for at least one closed month, and the date is recorded. | `last_reconciled` or equivalent |
| 6 | Access | The AI connects through certified views or a semantic layer, not raw ERP, CRM, or billing tables. | MCP / connector config, connection strings |
| 7 | Access | The AI's database role is read-only and can SELECT only from the certified schema. | `GRANT` / `REVOKE` statements, role definitions |
| 8 | Access | Row-level access is enforced in the database and tested with at least two users who should see different data. | RLS policies, Power BI roles, tests |
| 9 | Access | Sensitive fields (salaries, payroll, personal data, customer contact details) are not exposed to the AI. | Column lists of exposed views, model perspectives |
| 10 | Data quality | Loads are checked for freshness, missing FX rates, duplicates, and broken joins before figures are quoted. | dbt tests, freshness checks, gap views |
| 11 | Data quality | Customer and account records are deduplicated to one canonical ID across ERP, CRM, and billing. | Customer dimension, mapping tables |
| 12 | Agent behavior | The AI answers only from certified metrics and refuses and asks when a metric is undefined or ambiguous. | System prompt, skill files |
| 13 | Agent behavior | Every answer cites metric name, version, source of truth, period, and data freshness. | System prompt, response templates |
| 14 | Audit | Every question, compiled query, user, and timestamp is logged and can be reviewed. | Logging config, MCP server settings |
| 15 | Drift | A fixed set of known-answer questions (start with 20 to 30) runs before each release and after each definition change, and the metric owner reviews failures. | Test files, CI config |

## Workflow

1. **Inventory.** List the files found per category above. State what is missing.
2. **Score each item.** For each of the 15 checks assign one of:
   - **Pass**: clear evidence in files, cited as `path:line` where possible.
   - **Partial**: true for some metrics, views, or models but not all. Name which.
   - **Fail**: evidence contradicts the check, or nothing supports it.
   - **Unknown**: needs information outside the files (for example a live
     database grant). Treat as Fail for scoring, and list it under "Verify manually".
3. **Compute the score** (0-100):
   - Items 1 to 9 are worth 8 points each (72 total).
   - Items 10 to 15 are worth 4.67 points each (28 total, round at the end).
   - Pass = full points, Partial = half, Fail or Unknown = 0.
   - Cap the score at 59 if any of items 6, 7, 8, or 9 is Fail or Unknown,
     because those expose data or produce wrong access regardless of definitions.
4. **Pick the top 3 blockers.** Rank by: (a) items 1 to 9 that Fail, access items
   (6 to 9) first, then definition items; (b) breadth of impact (how many
   metrics or views); (c) effort, cheapest first as a tie-break. If fewer than
   3 blockers exist, fill with the highest-impact items from 10 to 15.
5. **Write next steps.** One concrete action per blocker, naming the file to
   create or change and what goes in it. Examples:
   - Item 7 Fail: "Create a read-only role with `GRANT SELECT` on the `certified`
     schema only and revoke access to `staging`. Point the MCP connection at it."
   - Item 1 Fail: "Add a contract for `net_revenue` with owner, grain, date basis,
     source of truth, inclusions, and exclusions."
   - Item 15 Fail: "Add 20 known-answer questions with expected values from the
     finance report, and run them in CI."
6. **Offer a known-answer test starter** if item 15 failed: a table with columns
   Question, Metric, Period, Filters, Expected answer, Source of expected answer.
   Expected answers come from the trusted report, never from the AI.

## Output format

```
# AI-BI readiness audit: <project name>

Score: NN / 100   (capped: yes/no, reason)

## Top 3 blockers
1. <item #, title>: <evidence> -> <fix>
2. ...
3. ...

## Item results
| # | Check | Result | Evidence |
| ... 15 rows ... |

## Verify manually
- <Unknown items and who can confirm them>

## Next steps (ordered)
1. ...
```

## Rules

- Cite evidence for every Pass. A Pass without a file reference is a Fail.
- Do not invent metric definitions to make an item pass. Propose drafts and mark
  them `draft` until the owner signs off.
- Do not claim a certified badge or approved query proves data is complete or
  reconciled. Item 5 requires a recorded reconciliation against a trusted report.
- Prompts do not enforce access. Items 6 to 9 pass on database or model
  configuration, not on prompt text.
- The score is a triage tool, not a certification. Say so in the report.

## Companion resources

- Starter kit: https://github.com/srivastavakumarpratik/agent-ready-metrics-starter
- Interactive grader: https://cleverpilot.io/calculators/ai-data-readiness-grader/
