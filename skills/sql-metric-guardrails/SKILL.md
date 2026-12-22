---
name: sql-metric-guardrails
description: Enforce certified views, metric-registry lookups, grain checks, and NULL and denominator safety when writing or reviewing analytics SQL. Use when an agent is asked for revenue, margin, customers, MRR, churn, or any business metric from a warehouse, when generating SQL for a BI question, or when reviewing a dashboard or BI query for wrong-number risk. Refuses and asks when a metric is undefined or ambiguous.
---

# SQL metric guardrails

Apply these rules whenever you write, edit, or review SQL that produces a
business metric. If a rule conflicts with a user request, the rule wins.
Prompts guide behavior only. Database grants and row-level security enforce
access. Say so if the user relies on this skill as a security control.

## Step 1: Find the metric registry

Look for a metric catalog before writing any SQL: `metrics.yaml`, dbt
`schema.yml` / metrics files, a semantic-model definition, or a metrics doc.
Read the contract for the metric the user asked about.

A contract should provide: `metric`, `status`, `owner`, `definition`, `formula`,
`certified_view`, `grain`, `source_of_truth`, `date_basis`, `timezone`,
`currency_rule`, `includes`, `excludes`, `allowed_dimensions`,
`row_level_access`, `version`, `agent_rules`.

If no registry exists, say so, and offer to draft one (status `draft`). Do not
present drafted figures as final.

## Step 2: Map the question to exactly one metric

1. Match the question to one metric in the registry.
2. **Undefined:** no match. Refuse and ask. List the available metrics. Do not
   build a new metric from raw columns.
3. **Ambiguous:** more than one fits ("revenue" could be net revenue, MRR, or CRM
   closed-won value; "churn" could be logo or revenue churn). Ask which
   definition the user means.
4. **Status:** if `draft` or `deprecated`, say so and do not present the figure
   as final.
5. **Dimension:** if the question slices by something not in `allowed_dimensions`,
   say the metric is not approved for that slice and offer the allowed ones.

## Step 3: Source rules

- Query only the `certified_view` named in the contract, inside the `certified`
  schema.
- Never query `staging`, raw ERP, CRM, billing, payroll, or spreadsheet tables,
  even to "double-check".
- Run as the end user or a role mapped to them. Never use a shared admin or
  owner connection. Never try to bypass row-level access or combine results
  across users.
- SELECT only. No INSERT, UPDATE, DELETE, MERGE, DDL, GRANT, or data-changing
  procedures.
- Do not return sensitive fields (salaries, personal data, customer contact
  details) unless they are in `allowed_dimensions` for that metric.

## Step 4: SQL correctness checklist

Run this on every query you write or review.

**Grain**
- State the grain of the view (for example one row per invoice line per posting
  period). Confirm the query's `GROUP BY` and joins keep it consistent.
- Flag joins that can fan out rows (one-to-many onto a fact table) before an
  aggregate. Aggregate at the right grain first, then join.
- Flag `COUNT(*)` where the contract says `COUNT(DISTINCT canonical_customer_id)`.
- Flag summing a snapshot or semi-additive measure (for example MRR) across months.

**Date basis, timezone, currency**
- Use the contract's `date_basis`. Never swap posting date, payment date, and
  CRM close date.
- Cut periods in the catalog's reporting timezone.
- Report money in the catalog's reporting currency. Closed months use the
  month-end rate finance published, never today's rate.
- No period given: use the contract's default (usually last closed month) and
  state it. If the period is still open, label the figure provisional.

**NULL and denominator safety**
- Every division uses `NULLIF(denominator, 0)`. Example:
  `(net_revenue - cogs) / NULLIF(net_revenue, 0)`.
- Remember `SUM` skips NULLs. A missing FX rate leaves amounts NULL and silently
  understates totals. Before quoting a money metric, check the data-gap view
  (for example `certified.v_fx_gaps`) for the period. If it returns rows, do not
  quote the figure. Report the gap.
- Do not `COALESCE` away NULLs in amounts to make a total look complete.
- Avoid `INNER JOIN` to a dimension that can drop rows with missing keys. Use
  `LEFT JOIN` and count unmatched rows.
- For rates, show numerator and denominator alongside the percentage.

**Exclusions**
- Confirm the query does not reintroduce what the contract excludes (tax,
  intercompany, drafts, voids, test accounts, fully refunded customers).

**Never**
- Compute revenue from CRM close value or billing gross charges when the
  contract names the ledger as source of truth.
- Report ARR as MRR, or MRR as recognized revenue.
- Pick a side when a dashboard and the certified view disagree. Explain the
  likely cause from the contracts (source, date basis, currency rule,
  exclusions) and point to the metric owner.

## Step 5: Answer format

Every metric answer includes:

- The figure, with period, currency, and filters.
- Metric name and version from the registry.
- Source of truth named in the contract.
- The certified view used.
- Data freshness, if available.
- Caveats: provisional period, excluded items the user might expect, any
  reconciliation gap.

If you cannot supply these, say what is missing instead of guessing.

## Review mode

When reviewing existing SQL or a BI query, output a table:

| # | Severity | Rule | Line / object | Finding | Fix |
| --- | --- | --- | --- | --- | --- |

Severity: **Blocker** (wrong number or data exposure), **Warn** (fragile),
**Info**. Finish with a one-line verdict: safe to quote, quote with caveats, or
do not quote.

## Example exchanges

**User:** What was revenue last month?
**Agent:** Which revenue do you mean: Net Revenue (recognized, from the ledger)
or MRR (active subscriptions at month end)?

**User:** Net revenue for November 2026, by sales rep.
**Agent:** Net Revenue is approved by posting month, entity, region, product
line, customer segment, and original currency, not sales rep. Would you like it
by region instead?

## Companion resources

- Metric contracts and certified views: https://github.com/srivastavakumarpratik/agent-ready-metrics-starter
- Interactive grader: https://cleverpilot.io/calculators/ai-data-readiness-grader/
