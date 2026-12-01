# 08 Dashboard specs

Both tools have the same six pages in the same order, theme ("Plum & Sky": background #F0F9FF, white cards with #E2E8F0 borders, plum #351049, sky #5CCBF5, pale blue #BDEAFB, lavender #D3A8EC, violet #A751D9) and headline numbers. Power BI is built by `scripts/bi/build_report.py` with pages from `scripts/profiles/logistics_report.py`; Tableau by `scripts/bi/build_tableau.py` with sheets from `scripts/profiles/logistics_tableau.py`.

## Interactivity

| | Power BI | Tableau |
|---|---|---|
| Global filters | Synced slicers: Rule period, Year, Depot, Vehicle class (plus page slicers: Rule, Severity, Employment, DTC severity, What-if threshold) | Quick filters on each page's primary data source: Month range, Depot, Vehicle class, Rule (where present) |
| Click-to-filter | Default cross-filter / cross-highlight between all visuals | 8 dashboard filter actions matched by field name (Depot, Rule, System); they also reach sheets the quick filters do not |
| Drill-down | Monthly trends: Year > Quarter > Month (weekly visuals add Week) | Year > Quarter headers with + to Month; drill paths System > Fault and Rule Category > Rule |
| What-if | `Threshold Multiplier` single-select slicer (50–200%) drives What-if alerts, FP rate, capture and vs-live cards | No parameter: *What-if by rule* bars at 0.8x / 1.0x / 1.2x of live plus a fleet summary table (alerts / month, FP rate, genuine capture, vs live), pre-computed from the replay |
| Map | Scatter chart on location longitude/latitude (no Azure Maps dependency) | Map on Latitude/Longitude geographic roles, circles sized by alerts, coloured by FP rate |

`tableau/interactivity_report.txt` lists exactly which sheets each quick filter and action reaches.

## Pages

**1 Executive overview.** KPIs: vehicles in service, utilisation, miles (with CO2e), safety score, alerts per day, FP rate (with deltas vs target or vs pre-change). Visuals: alerts by outcome per month; KPI scorecard vs target (Power BI, colour-coded status); utilisation trend; safety by depot; WHAT CHANGED / WHY IT MATTERS / ACTION narrative.

**2 Alert triage control room.** KPIs: alerts raised, open backlog, SLA met, hours to triage (median in Power BI, mean in Tableau), genuine per day, escalated to LM. Visuals: alert map; queue by rule (weekly in Power BI, monthly in Tableau); triage funnel; backlog vs SLA breaches; SLA by day raised; top-locations worklist (high FP = tune, low FP = investigate drivers).

**3 False positives & rule tuning.** KPIs: FP rate before and after, genuine detection retained, hours saved (plus alerts/day after in Power BI). Visuals: FP rate by rule (before vs after); depot × rule FP heatmap; noise sources; pilot vs other depots; what-if cards (Power BI slicer) or what-if summary table at 80/100/120% (Tableau); replay curve (genuine vs false positive at or above each threshold); rule version log (Power BI) or what-if by rule at 80/100/120% (Tableau).

**4 Driver safety.** KPIs: safety score, genuine events / 1k mi, speeding, harsh braking, seatbelt (Power BI) or high-risk if raw (Tableau), high-risk drivers. Visuals: events per 1k mi by type; depot scorecard; validated vs raw score by depot; driver scorecard (Power BI table) or risk bands + lowest 20 drivers (Tableau); tenure × employment.

**5 Data quality & governance.** KPIs: DQ score, GPS completeness, gap hours, duplicates, devices with issues or unassigned driver days, pseudonymised coverage or issues logged. Visuals: completeness by firmware; issues by type; gap per 100 drive hours by depot; device worklist; UK GDPR control register.

**6 Vehicle health & operations.** KPIs: DTC events, high/critical DTCs per 100 vehicle-years, overdue inspections, compliance, idle cost, diesel mpg. Visuals: DTC heatmap system × quarter; top fault codes; inspection status by type; idle cost by month and vehicle group; utilisation by class; overdue by depot.

## Label and layout rules
Top-N or sorted bars instead of crowded labels; compact £ formats; no data labels on dense scatter or heatmap visuals; field-label headers hidden in Tableau; legends only where colour carries a category; no dimensions on the Tableau tooltip shelf.
