# CleverPilot Agent Skills

A cross-agent `SKILL.md` pack that makes AI coding and data agents safer around
company metrics and BI models. Works with Claude Code, Cursor, Codex, and
OpenClaw. MIT licensed. Maintained by [CleverPilot](https://cleverpilot.io).

Each skill is a plain `SKILL.md` file with YAML frontmatter (`name`,
`description`) and a step-by-step workflow. No runtime, no dependencies, no
network calls.

## Skills

| Skill | Use it when | Output |
| --- | --- | --- |
| [`ai-bi-readiness-audit`](skills/ai-bi-readiness-audit/SKILL.md) | You want to know if a repo, SQL folder, or dbt / Power BI project is safe to expose to an AI assistant. | 0-100 score, top 3 blockers, concrete next steps. |
| [`sql-metric-guardrails`](skills/sql-metric-guardrails/SKILL.md) | An agent is writing or reviewing analytics SQL. | Certified-view enforcement, grain, NULL and denominator checks, metric-registry lookups. |
| [`powerbi-semantic-layer-linter`](skills/powerbi-semantic-layer-linter/SKILL.md) | A Power BI semantic model (TMDL, BIM, DAX, SQL views) is about to be opened to Power BI Copilot or MCP access. | Findings by severity: ambiguous names, duplicate measures, missing descriptions and synonyms, uncertified relationships, RLS gaps. |

## Install

Pick one.

```bash
# All skills, via the skills CLI
npx skills add srivastavakumarpratik/cleverpilot-agent-skills
```

```bash
# One skill, via the GitHub CLI
gh skill install srivastavakumarpratik/cleverpilot-agent-skills ai-bi-readiness-audit
gh skill install srivastavakumarpratik/cleverpilot-agent-skills sql-metric-guardrails
gh skill install srivastavakumarpratik/cleverpilot-agent-skills powerbi-semantic-layer-linter
```

Manual copy:

```bash
git clone https://github.com/srivastavakumarpratik/cleverpilot-agent-skills
# Copy the skill folders into your agent's skills directory, for example:
cp -r cleverpilot-agent-skills/skills/* <your-agent-skills-dir>/
```

The skills directory differs per agent. Check your agent's documentation for the
exact path. Each skill folder is self-contained.

## How the skills fit together

1. Run `ai-bi-readiness-audit` to find what blocks AI access to your data.
2. Fix blockers with the contracts, certified views, and guardrails in the
   companion starter repo.
3. Keep `sql-metric-guardrails` active while agents write or review SQL.
4. Run `powerbi-semantic-layer-linter` before enabling Power BI Copilot or MCP
   access on a semantic model.

## Companion resources

- Starter kit (metric contracts, certified views, guardrail prompt, 15-point audit):
  https://github.com/srivastavakumarpratik/agent-ready-metrics-starter
- Interactive AI data readiness grader:
  https://cleverpilot.io/calculators/ai-data-readiness-grader/
- AI data cost calculator:
  https://cleverpilot.io/calculators/ai-data-cost-calculator/

## Limits

- Skills guide agent behavior. They do not enforce access. Database grants and
  row-level security do that.
- The audit score is a triage tool, not a certification.
- Skills read files you point them at. They do not connect to your warehouse
  unless your agent already has that access.

## Contributing

Issues and pull requests are welcome, especially for additional dialects, model
formats, and failure cases. Keep rule changes tied to a written reason.

## License

MIT. See [LICENSE](LICENSE).
