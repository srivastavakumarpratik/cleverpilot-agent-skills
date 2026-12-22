---
name: powerbi-semantic-layer-linter
description: Lint a Power BI semantic model (TMDL, model.bim, DAX measures, and the SQL views behind it) before enabling Power BI Copilot or MCP access. Use when the user asks to review, audit, or prepare a Power BI model for AI, Copilot, or an agent, or mentions ambiguous column names, duplicate measures, missing descriptions or synonyms, relationship problems, or row-level security gaps. Reports findings by severity with concrete fixes.
---

# Power BI semantic layer linter

Review a semantic model as a text artifact. Work read-only on the files the user
provides. Do not publish, refresh, or change a live workspace.

## Inputs

Locate any of:

- TMDL folder (`definition/tables/*.tmdl`, `relationships.tmdl`, `roles/*.tmdl`,
  `model.tmdl`) or `model.bim`.
- DAX measure exports.
- SQL for the views or tables the model reads from.
- Any metric catalog (for example `metrics.yaml`) to compare measures against.

If only a PBIX is provided, ask for a TMDL or BIM export. Do not guess model
contents.

## Why these checks

An AI assistant answers from names, descriptions, synonyms, relationships, and
roles. Ambiguity in any of them produces a confident wrong answer or exposes
the wrong rows. Each check below targets one of those failure modes.

## Checks

### 1. Ambiguous column and measure names

- Same column name in multiple tables with different meaning (`Amount`, `Date`,
  `Status`, `Type`, `ID`, `Name`, `Value`, `Total`).
- Generic measure names (`Total`, `Sum of Amount`, `Revenue` with no basis).
- Several date columns on one fact table with no marked default
  (posting, payment, close, created).
- Abbreviations or technical names (`amt_net_lcy`, `cust_cd`) visible to users.
- Duplicate display names across tables and measures.

Fix: rename to business terms that state basis and unit (`Net Revenue (Posted)`,
`Invoice Posting Date`), hide technical columns (`isHidden`), and keep one
canonical name per concept.

### 2. Duplicate or conflicting measure definitions

- Two or more measures that compute the same concept differently (for example
  `Revenue`, `Net Sales`, `Total Revenue` over different columns or filters).
- Measures duplicated across tables or perspectives.
- Measures that differ from the metric catalog's formula, exclusions, or date
  basis.
- Divisions without `DIVIDE()` or a zero-safe pattern.
- Time intelligence on a column that is not marked as a date table key.

Fix: keep one canonical measure per metric, point others to it or delete them,
and record owner and definition in the description.

### 3. Missing descriptions and synonyms

- Tables, columns, and measures with no `description`.
- Measures with no stated grain, date basis, currency, or exclusions in the
  description.
- No synonyms / linguistic metadata for business terms users actually say
  (for example "sales" for net revenue, "customers" for active customers).
- Synonyms that collide: one term mapped to two measures.

Fix: write a one to two sentence description per measure and key column; add
synonyms only where one term maps to one measure; resolve collisions by asking
the metric owner.

### 4. Uncertified relationships

- Relationships with no documented owner or purpose.
- Many-to-many relationships, bidirectional cross-filtering, and inactive
  relationships activated through `USERELATIONSHIP` without a description.
- Ambiguous paths (more than one active route between two tables).
- Fact tables joined on non-unique keys, or dimension keys with blanks.
- Model reads from raw or staging tables instead of certified views.
- Customer or account dimension not deduplicated to one canonical ID.

Fix: route the model through certified SQL views, remove or document
bidirectional and many-to-many relationships, and state the grain of each fact
table in its description.

### 5. Row-level security gaps

- No roles defined, but the model contains entity, region, or customer-scoped data.
- Role filters on dimensions that do not propagate to every fact table (check
  filter direction and relationship activity).
- Facts reachable through a path that bypasses the filtered dimension.
- Static role filters where per-user mapping (`USERPRINCIPALNAME()` against a
  mapping table) is needed.
- Sensitive columns (salary, payroll, personal data, contact details) visible to
  the AI-facing role. Consider object-level security or removal from the model.
- No evidence of testing with at least two users who should see different data.
- Roles with `modelPermission: read` and empty filters that grant full access.

Fix: add or correct role filters, test with "View as" for two differing users,
and hide or remove sensitive columns from the AI-facing model.

## Workflow

1. List the tables, relationships, measures, and roles found. State what is missing.
2. Run the five check groups. Record each finding with: file and line or object
   name, rule, severity, and fix.
3. Severity:
   - **Blocker**: wrong numbers or data exposure (RLS gaps, sensitive columns,
     conflicting measures for one metric, ambiguous relationship paths).
   - **Warn**: likely misinterpretation (ambiguous names, missing descriptions on
     key measures, synonym collisions).
   - **Info**: hygiene.
4. Give a verdict: **Ready**, **Ready with fixes** (no Blockers, Warn items
   dated), or **Not ready** (any Blocker).
5. Offer a patch for the safest mechanical fixes (descriptions, hidden columns,
   renames). Do not apply renames that break existing reports without telling
   the user which reports may be affected.

## Output format

```
# Power BI semantic layer lint: <model name>

Verdict: Ready | Ready with fixes | Not ready
Blockers: N   Warn: N   Info: N

## Blockers
| # | Check | Object / file:line | Finding | Fix |

## Warnings
| ... |

## Info
| ... |

## Verify manually
- Items that need the live workspace (role membership, gateway, sharing settings).
```

## Rules

- Quote object names exactly as they appear in the files.
- Do not claim a model is secure from file review alone. Role membership,
  workspace permissions, and sharing settings live outside the model files, so
  list them under "Verify manually".
- Do not invent descriptions that assert business meaning. Draft them, mark
  them as drafts, and ask the metric owner to confirm.
- A model that passes this lint is not certified. Reconciling key measures to a
  trusted report is a separate step.

## Companion resources

- Metric contracts and certified views: https://github.com/srivastavakumarpratik/agent-ready-metrics-starter
- Interactive grader: https://cleverpilot.io/calculators/ai-data-readiness-grader/
