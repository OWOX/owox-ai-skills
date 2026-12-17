---
name: dashboard-design
description: Design, build or review a business dashboard as one HTML page, so every number can be traced to its source and the page reads clearly in dark and light themes. Use when someone asks Claude to "build a dashboard", "make a KPI page", "design a dashboard", "turn this data into a dashboard", "review this dashboard", or wants a report page from a CSV, a spreadsheet, a SQL result or a data warehouse. Covers truth rules (named sources, source metrics vs numbers computed in the dashboard, reconciliation, freshness), the words to use, layout, design tokens, charts, and a review checklist. Works with any data; ships a starter page in assets/starter.html.
---

# Dashboard design

A dashboard that looks good but cannot show where a number came from argues against itself. The rules below put truth first and looks second.

**Primary goal:** a reader can trace every number on the page to its source and knows which numbers the source computed and which the dashboard computed on top.
**Supporting goal:** the page reads like a finished product, not a chart dump: one question per view, a short "what this means" on top, consistent type and colour.

The starter page is `assets/starter.html`. It has the header, tabs, the block anatomy, KPI tiles, one chart with a no-script fallback, source chips, the snapshot banner and the footer, filled with sample data. Replace its `DATA` object and its views; keep the anatomy.

---

## 1. Truth rules: a dashboard that breaks one is not done

1. **Name the source.** The header or banner says which data model, warehouse, file or report the dashboard reads. Every block names the tables or data sets it uses, as small chips under the block.
2. **Label source numbers apart from computed ones.** A metric the source defines and computes (revenue, sessions, conversion rate) is shown as it is. Anything the dashboard computes on top of it (growth rates, shares, forecasts, bridges, rankings, recommendations) says so in the block's caption: "computed in the dashboard". The footer explains the labelling once.
3. **Use the source's metric, never a rebuilt one.** If the source defines conversion rate or margin, read that field. Do not re-divide its inputs: a rebuilt metric drifts from the one the business already agreed on.
4. **Say what cannot be computed** instead of inventing it. No plan or target in the data? Compare with last year and say why. Where there is a plan, compare plan and actual **over the same days** (cut the plan where the actual ends), and compute a period's planned ratio as summed numerator over summed denominator, never as an average of daily ratios.
5. **A recommendation is a published rule.** If a table says Scale, Hold or Cut, print the rule that decides it under the table (for example: Cut when profit after ad spend is below zero; Scale when return per $1 of spend is at or above plan and profit is positive; Hold otherwise).
6. **Pass on the source's caveats.** A metric read through a join carries a note. Numbers an ad platform claims are shown next to what the store or CRM recorded, never instead of it.
7. **Reconcile before anyone sees it.** Run at least two checks while building: segments sum to the total; a count in one table matches the same count taken from another. Fix the dashboard if one fails. The checks do not need to be on the page.
8. **State freshness the way the source states it.** "Source tables last updated <time>", never "data is fresh". If the source reports no time for a table, say so.
9. **A static copy says it is a snapshot.** If the page holds numbers rather than querying on open, the banner says when the copy was taken. Never write "live" for a snapshot.
10. **No one else's data on a shared page.** Build public examples on demo or synthetic data. A customer's dashboard is a reference to rebuild from, never a file to scrub: logos, product names and project IDs leak.

## 2. Words

- Plain business words: "net sales", "profit after ad spend", "return per $1 of spend". Prefer them to acronyms such as ROAS on a page a CEO reads.
- "Snapshot" or "extract" for a frozen copy; "live" only for a page that re-reads its source on open.
- No control explainers: a Refresh button stands on its own. The only freshness line in a header is a plain "Data as of <date>".
- Every caption says how to read the chart and what is computed in the dashboard, in one or two sentences.

## 3. Layout

Top to bottom, at a 1200px max width with 16px side gutters:

1. **Header.** The title, then one mono line with the source, the period and the currency. A Light/Dark toggle that sets the page's **own** attribute (`html[data-dash-theme]`). Never key the theme to a host attribute such as `data-theme` or to `prefers-color-scheme`: a host page or chat app may set those from the viewer's theme and flip your dashboard unasked.
2. **Tabs**, one per view, sticky. A view answers one business question. A typical set: Summary, Forecast, Acquisition, Customers, Products, Conversion.
3. **"What this means" opens the first view.** Four or five ranked findings, each tagged (Making money / Losing money / Opportunity / Read with care). Each answers a question the reader actually has, in plain words. A finding with detail elsewhere ends in a button that opens that tab. **Every figure in it is computed from the page's data, never typed**: a typed number goes stale on the next rebuild.
4. **Blocks.** Each block is a card with a short uppercase mono head and a body. Inside the body: a one-sentence lead that states the finding, the chart or table, a caption, then the source chips.
5. **Snapshot banner** (rule 9) at the very bottom, after the last view.
6. **Footer** sentence that explains source numbers vs "computed in the dashboard".

Embedded in another page (for example with `?embed` on the URL), the dashboard drops its header and side padding and reports its height to the parent on every tab change, so the host can size the frame.

## 4. Style tokens

The defaults below are a dark-first, square, line-based look. Swap in a brand's colours and fonts if the user gives a design system or a website; keep the roles.

| Role | Dark (default) | Light |
|---|---|---|
| Page / card / nested | `#1a1f2e` / `#242a3b` / `#2b3346` | `#f5f7fb` / `#ffffff` / `#edf1f8` |
| Text / secondary / muted | `#e9ecf2` / `#9ba4b6` / `#828ea5` | `#1a1f2e` / `#42506b` / `#5e6b85` |
| Key number, links | `#459ce9` | `#0b63b8` |
| Border / quiet border | `#3a4358` / `#2e374b` | `#d1d9e6` / `#e2e8f1` |
| Up / down | `#4cbb7c` / `#ed7475` | `#14713c` / `#c60e0e` |

- **Fonts.** A sans for language (Roboto 300/400/500: body 16.5px/1.62, h1 36px, lead 19px) and a mono for every number, label and status (Space Mono: 12.5px in tables, 11px uppercase labels, 24px bold key figures, tabular numerals). Load Google Fonts with `@import` inside a `<style>`.
- **Shape.** Radius 0, 1px borders, no shadows. Spacing on a 4·8·12·16·24·32·40·56 scale.
- **Colour means something.** Blue for metrics, green for up or valid, red for down or exceptions, purple for dimensions, yellow for focus. Yellow on at most one object per screen.
- **Contrast.** Body text at least 4.5:1 against its background, numbers and labels at least 3:1, in both themes.

## 5. Charts and tables

- **Bars for absolute values, lines for ratios.** One dimension per chart. This year in the accent colour; last year muted, dashed or a nested-tone bar.
- **Numbers.** Axis ticks abbreviated (`$2.4M`, `$96.0K`), tooltips in full (`$2,401,388`).
- **Chart.js 4** from a CDN, loaded with its SRI `integrity` hash and `crossorigin`. If the script is blocked, every chart becomes a one-line note and the text and tables still render.
- **Tables** use fixed widths with a wider first column, so two tables with the same columns line up when stacked.
- **Saved tab.** Store the open tab under a key of the dashboard's own (`tab-<slug>`) and fall back to the first view when the saved index is past the last. With a shared key, removing a tab leaves returning visitors on a blank page.

## 6. How to build one

1. **Find the question and the source.** Ask who reads it and what they decide with it. Confirm the fields and the metrics the source already defines.
2. **Pull each view's data into files, not into the conversation.** Aggregate in the query. Sort before you limit: an unsorted limit returns arbitrary rows.
3. **Shape one `DATA` object.** Keep this period and the comparison period side by side, over the same dates.
4. **Fill `assets/starter.html`.** Replace `DATA`, change the views to fit the question, keep the header, block anatomy, source chips, banner and footer.
5. **Verify before showing anyone.** Open every tab: no console errors, no `NaN`, `undefined` or empty charts; the reconciliation checks pass; a bridge's parts add to its total.

## 7. Review checklist

- [ ] Source named in the header or banner; every block has its source chips.
- [ ] Source metrics vs "computed in the dashboard" labelled correctly; no source metric rebuilt by hand.
- [ ] Reconciliation checks pass.
- [ ] Freshness stated as the source states it; a snapshot says so and is dated; no "live" on a static copy.
- [ ] No customer name, logo, catalogue, project ID or private link on a shared page.
- [ ] "What this means" opens the first view; every figure in it is computed from the data and matches its table.
- [ ] Every recommendation prints its rule.
- [ ] Chart.js loads with its SRI hash; with the script blocked, the text and tables still render.
- [ ] Both themes readable; theme set on the page's own attribute; mobile at 375px has no horizontal scroll.
- [ ] Every caption says how to read the chart in one or two sentences.

## Live data instead of a snapshot

This skill builds a page that holds its numbers. If the data lives in [OWOX Data Marts](https://www.owox.com), the `owox` plugin in this same repository builds dashboards that re-read governed Data Marts through the viewer's own connector on every open: see [`owox-dashboard`](https://github.com/OWOX/owox-ai-skills/tree/main/claude/plugins/owox/skills/owox-dashboard).
