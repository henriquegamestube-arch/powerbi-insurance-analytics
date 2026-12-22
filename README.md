# Insurance Operations Analytics in Power BI

A Power BI semantic model for insurance support operations: demand volume, backlog dynamics, aging analysis and SLA tracking over a star schema with a marked date table.

## Model design

- Fact: `fct_support_demands`, one row per demand, with opened and closed dates.
- Dimensions: `dim_date` (marked date table, contiguous), `dim_team`, `dim_status`, `dim_demand_type`, `dim_priority`.
- Measures organized in display folders: volume and backlog, aging, SLA, and time intelligence.

## Advanced techniques

- **Backlog dynamics:** opened minus closed per period, so managers see whether the queue is growing or draining, not just its size.
- **Aging buckets:** open demands segmented into 0 to 7, 8 to 15, 16 to 30 and 30+ days, computed with row level date differences inside the filter context.
- **Filter context discipline:** every measure behaves correctly under slicers for team, type and priority, using CALCULATE with explicit status sets instead of visual level filters.
- **Time intelligence:** month to date, previous month and year over year comparisons anchored on the marked date table.

## Stack

Power BI · DAX · Power Query · dimensional modeling

---

**Author:** Claudio Henrique Cipriano da Silva, Data & BI Analyst. More case studies in my [portfolio](https://henriquegamestube-arch.github.io/myportifolio/) · [LinkedIn](https://www.linkedin.com/in/claudio-henrique-dev/) · henrique_dourado@outlook.com.br
