# Dashboard design skill for Claude

A skill that teaches Claude to design, build and review a business dashboard as one HTML page, so a reader can trace every number to its source.

It works with any data: a CSV, a spreadsheet, a SQL result, a data warehouse. It needs no connector and no account.

## What it includes

- **[`skills/dashboard-design/SKILL.md`](skills/dashboard-design/SKILL.md)**, the rules Claude follows:
  - **Truth rules.** Name the source on the page and under every block. Label the numbers the source computed apart from the ones the dashboard computed on top (growth, shares, forecasts, rankings). Use the source's own metric instead of rebuilding it. Reconcile totals before anyone sees the page. State freshness as the source states it, and call a static copy a snapshot.
  - **Layout.** One question per tab, a short "What this means" with ranked findings computed from the data, and the same anatomy in every block: lead sentence, chart or table, caption, sources.
  - **Design tokens** for dark and light themes, fonts, spacing and colour roles. Swap in your brand; keep the roles.
  - **Charts and tables**: bars for absolute values, lines for ratios, abbreviated axes, full tooltips, a no-script fallback.
  - **A review checklist** to run on any dashboard, built by Claude or not.
- **[`skills/dashboard-design/assets/starter.html`](skills/dashboard-design/assets/starter.html)**, a working starter page with sample data: header, theme toggle, tabs, KPI tiles, a chart, a table, source chips, the snapshot banner and the footer. Claude replaces its `DATA` object and its views.

## Install

**Claude Code**, as a plugin:

```bash
/plugin marketplace add OWOX/owox-ai-skills
/plugin install dashboard-design@owox
```

**Claude Code**, as a plain skill: copy the `skills/dashboard-design` folder to `~/.claude/skills/dashboard-design` (for you) or to `.claude/skills/dashboard-design` in a project (for everyone working in it).

```bash
git clone https://github.com/OWOX/owox-ai-skills.git
cp -r owox-ai-skills/claude/plugins/dashboard-design/skills/dashboard-design ~/.claude/skills/
```

**claude.ai and the Claude desktop app:** zip the `dashboard-design` folder (the one that holds `SKILL.md`), then upload it as a skill in Claude (Customize → Skills). Skills need code execution turned on. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use it

Ask for a dashboard the way you would ask a colleague:

> Build a dashboard from `orders.csv` for our weekly sales review. Compare with the same weeks last year.

> Review this dashboard against the dashboard-design checklist.

Claude picks the skill up from its description; you can also name it ("use the dashboard-design skill").

## Live data

This skill builds a page that holds its numbers, so it says it is a snapshot. To build dashboards that re-read governed data on every open, use the [`owox`](../owox/) plugin in this repository with [OWOX Data Marts](https://www.owox.com).

## License

[MIT](LICENSE)
