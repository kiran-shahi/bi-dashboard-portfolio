# BI Dashboard Portfolio

> Selected dashboards I've built for operators, category managers, and leadership teams — in Power BI, Tableau, and Qlik Sense.

**Stack:** Power BI (DAX, Power Query, RLS) · Tableau (LOD, parameter actions) · Qlik Sense · SQL Server · BigQuery

---

## Dashboards in this repo

### 1. Store Performance Scorecard — Power BI
Weekly scorecard used by regional managers to track store-level sales, conversion, units-per-transaction, and margin against plan.

- **Audience:** Regional Managers, VP Retail
- **Refresh:** Daily, 6 AM PT
- **Row-level security:** Each RM sees only their region
- **Key DAX patterns:** YoY same-week comparison, store-rank percentile, plan-vs-actual variance with threshold colouring

### 2. Category Contribution Monitor — Tableau
Leadership view of category-level revenue contribution, margin mix, and markdown impact.

- **Audience:** Merchandising VP, Category Managers
- **LOD tricks:** Fixed-level margin calc so filters don't distort contribution share
- **Parameter actions:** Click a category to drill from network view to store-level detail without a new sheet

### 3. Fulfilment SLA Operational Monitor — Qlik Sense
Near-real-time view of order-to-delivery SLA, exceptions, and carrier performance.

- **Audience:** Ops Director, Fulfilment Leads
- **Set analysis:** SLA breach counts isolated from in-flight orders
- **Alerting:** Traffic-light KPIs wired to a Slack webhook via Qlik Application Automation

### 4. Self-Serve BI Hub — Power BI
A templated dashboard that lets 40+ analysts build their own views without touching the data model.

- **Audience:** Internal analyst community
- **Pattern:** Field parameters + calculation groups + bookmarks → reduced "build me a dashboard" tickets by ~60%

## Design principles I follow

1. **One question per dashboard.** If a user can't say "this dashboard answers ___" in one sentence, scope creep has won.
2. **The top 5% of the screen is expensive.** KPIs live there. Filters and slicers do not.
3. **Colour = meaning, not decoration.** Red/green means *action needed*. Neutral greys everywhere else.
4. **Every number is traceable.** Right-click → "see data" → see the query. Row-level trust is how BI stays adopted.
5. **Mobile-first for ops dashboards.** The fulfilment lead is on the warehouse floor, not at a desk.

## What the files look like

| Path | Artifact |
|---|---|
| `/powerbi/*.pbix` | Power BI files (M + DAX) |
| `/tableau/*.twbx` | Packaged Tableau workbooks |
| `/qlik/*.qvf` | Qlik Sense apps |
| `/screenshots` | Redacted PNGs of each dashboard |
| `/docs/measurement-plans` | Measurement plan + KPI definitions per dashboard |

## Related work

- [`retail-sales-conversion-analytics`](https://github.com/kiran-shahi/retail-sales-conversion-analytics) — the analysis these dashboards sit on top of
- [`sql-analytics-playbook`](https://github.com/kiran-shahi/sql-analytics-playbook) — the SQL patterns that feed them
- [`ba-documentation-templates`](https://github.com/kiran-shahi/ba-documentation-templates) — BRD / FRD / measurement plan templates

## About

Built by **Kiran Shahi** — Senior Business Analyst, 8+ years across retail, fintech, and enterprise analytics. Based in Vancouver 🇨🇦.

Open to Senior BA, BI Developer, and Analytics Lead roles across Canada. [LinkedIn →](https://www.linkedin.com/in/kiran-shahi-385297104/)
