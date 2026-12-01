# Fleet Telematics Analytics: Veltara Logistics (UK)

A portfolio project built in the shape of a **Fleet Data Analyst** role. The role covers daily triage of Geotab alerts, working with the telematics team to cut false positives, cleaning and validating multi-source data, and reporting to stakeholders.

*Veltara Logistics* is a fictional UK parcel and pallet carrier: 1,240 vehicles, 12 depots (Newbury HQ, a DIRFT hub and 24/7 trunking sites), small vans through 44 t artics, and 2 years of data (1 Nov 2024 to 31 Oct 2026). Every record is **synthetic**. It is generated in the shape of MyGeotab exports (Device, User, Rule, Trip, ExceptionEvent, FaultData, LogRecord) and then cleaned, modelled and reported in **Power BI** and **Tableau**.

> **The story in one line:** Rule set **RS-2026.1** (piloted at Newbury and Southampton from 1 Dec 2025, fleet-wide from 2 Feb 2026) cut alerts by **65%**, from 637 to 224 a day. The false-positive rate fell from **67.3% to 20.0%** and **96.7%** of genuine breaches were still caught, which frees about **416 analyst hours a month (≈2.6 FTE)**.

![Alerts raised per month by triage outcome](reports/figures/01_alert_outcomes_monthly.png)

## Headline findings

| Area | Finding | So what |
|---|---|---|
| Alert noise | Before the change, 67.3% of reviewed alerts were false positives. Three causes made up 38% of them: multi-drop yard moves, cold-start de-icing and GPS drift. | Most of the analysts' day went on noise; the backlog peaked at **7,879** alerts (9 Mar 2025) and Low-severity alerts waited a p90 of 30 days. |
| Rule change | v2.0 thresholds plus context exemptions (speed-hump geofences, PTO/tail-lift, de-icing below 3 °C, shift calendar, workshop orders, eVan torque, corrected speed map) took the FP rate to 20.0% and triage SLA from 71.8% to **89.4%**. | Seatbelt FPs fell from 76% to 0.4%, harsh braking from 51% to 10% and speeding from 61% to 19%. |
| Pilot | During the pilot window, pilot depots ran at a 19.6% FP rate against 73.3% at the rest of the fleet. | This gave a controlled A/B before the fleet-wide rollout (change tickets CHG-2611 and CHG-2624). |
| What-if | Replaying threshold candidates: 80% of the live threshold gives 8,314 alerts/month at 35% FP; 120% gives 5,273/month at 12% FP but catches only 85.7% of genuine breaches (97.6% at 100%). | Keep 100%. Raising thresholds further starts losing real events. |
| Remaining noise | Device-unplugged alerts (UNP) are still 90% false: 7 devices raise 39% of them, and loose OBD harnesses cause 59% of post-change reviews. | This is a hardware fix, not a rule fix: book the installer. |
| Triage cover | After the change, weekday SLA is **96.5%** but weekend SLA is **28.7%**, and **0%** of weekend High-severity alerts are reviewed within 4 h. | Add a weekend on-call rota or auto-escalate High alerts. |
| Driver safety | Fleet safety score is **84.8** on validated breaches, against 67.2 if raw alerts were scored. 120 drivers fall below 70 on validated events, against 835 on raw alerts. | Scoring raw alerts would wrongly flag **715** drivers. Agency drivers score 78.5 against 85.4 for employed drivers; drivers in their first 6 months score 80.4. |
| Data quality | GPS completeness is 98.45%. Firmware 41.2 runs at 96.4% against 98.9% on 43.1 (216 vs 65 gap minutes per 100 drive hours). Glasgow and Cardiff have the worst gaps. | The May–Jul 2026 firmware campaign was the right call. 2.0% of active vehicle-days have no driver ID. |
| Vehicle health | 5,151 fault codes (60.6 high/critical per 100 vehicle-years). Aftertreatment (DPF/SCR/AdBlue) is 47% of them; DPF faults run 2.9× higher at urban multi-drop depots. 79 of 3,051 inspection items were overdue at the cut-off (9 PMIs). | Target regeneration routes for urban vans. Clear overdue items at GLA, DIR and HAY first. |
| Operations | 67.1 M miles, 36.6 kt CO2e (DESNZ 2024 factors), 87.4% utilisation (target 85%), 19.5 mpg diesel. Idling cost **£524k**, and 34% of it falls in Dec–Feb. | The de-icing exemption must not hide real idling: pair it with a winter idle-reduction campaign. |

## Dashboards (six pages in both tools)

| # | Page | Key visuals | Interactivity |
|---|---|---|---|
| 1 | Executive overview | 6 KPIs with deltas, alerts by outcome, KPI scorecard vs target, utilisation, safety by depot, narrative | Slicers (rule period, year, depot, vehicle class); click-to-filter; Year > Quarter > Month drill |
| 2 | Alert triage control room | Alert **map** (scatter on lat/long), queue by rule, triage funnel, backlog vs SLA breaches, SLA by day raised, location worklist | Rule & severity slicers; click a rule/location to filter; weekly drill |
| 3 | False positives & rule tuning | FP by rule before/after, depot × rule heatmap, noise sources, pilot vs other depots, **threshold what-if** (Power BI slicer 50–200%; Tableau at 80/100/120%), replay curve, rule change log | What-if slicer (Power BI) / fixed-threshold what-if (Tableau); cross-filtering |
| 4 | Driver safety | Events per 1,000 mi by type, depot scorecard, validated vs raw scores, driver scorecard (pseudonymised), tenure × employment | Employment slicer; click a depot to filter |
| 5 | Data quality & governance | Completeness by firmware, issues by type, gap by depot, device worklist, UK GDPR control register | Click a depot to filter |
| 6 | Vehicle health & operations | DTC heatmap (system × quarter), top fault codes, inspection status, idle cost, utilisation by class, overdue by depot | DTC severity slicer; System > Fault drill (Tableau) |

**Power BI:** PBIR/TMDL project with 21 tables, 27 single-direction relationships, 135 DAX measures and 6 pages (133 visuals). The map uses a scatter chart on longitude/latitude, so it does not depend on the Azure Maps / Bing tenant settings.
**Tableau:** 21 single-table data sources, 88 calculated fields, 68 worksheets and 6 dashboards (1600 × 900). It has quick filters (Month range, Depot, Vehicle class, Rule), 8 click-to-filter actions, drill paths, a fixed-threshold what-if (80/100/120% of live) and a map on lat/long geographic roles.

The Power BI and Tableau project files are **not published in this repository**; see [`powerbi/README.md`](powerbi/README.md) and [`tableau/README.md`](tableau/README.md) for page outlines. Screenshots will go in [`docs/screenshots/`](docs/screenshots/).

## How this maps to the Fleet Data Analyst role

| Role requirement | Where it is shown |
|---|---|
| Daily review of Geotab alerts: identify the cause and location, escalate genuine breaches to the line manager | Triage control room (map, worklist, funnel to *Escalated to LM*) and the [daily triage runbook](docs/03_daily_triage_runbook.md) |
| Work with the Geotab team to review rules and parameters, reduce false positives, support a rule change | Rule tuning page, the RS-2026.1 pilot → fleet rollout, versioned `dim_rule_version`, threshold what-if replay and [rule change case study](docs/case-study.md) |
| Collect, clean and validate data from multiple sources | `scripts/clean_transform.py`: UTC→Europe/London, km→miles, duplicates, orphan test devices, null-island and swapped coordinates, late data; [15-check DQ report](docs/05_data_quality_report.md) |
| Data governance and privacy | Pseudonymised drivers (DRV- keys, HR roster kept separate), private-mode GPS suppression, control register (UK GDPR, DPIA review due) |
| Reporting and stakeholder communication (Excel / PowerPoint) | Executive page with narrative, KPI targets scorecard, [insights & recommendations](docs/09_insights_and_recommendations.md); all tables export cleanly to Excel |
| Analytical tools | Python (pandas, numpy, matplotlib), DAX / TMDL, Tableau calcs and LOD expressions, star schema design |

## Rebuild

Requires Python 3.11+ (`pip install -r requirements.txt`). The full rebuild takes about 2 minutes.

```sh
bash scripts/run_all.sh
# Windows: powershell -ExecutionPolicy Bypass -File ".\scripts\run_all.ps1"
```

The seed is fixed (`SEED = 20241101`). The shared engine also builds the mixed-fleet companion project (Option C, `fleet-telematics-mixed`) from `scripts/profiles/mixed*.py`. Full raw/processed CSVs and the Desktop project files are git-ignored. The repository keeps a 500-row [`data/sample/`](data/sample/) of every processed table and all the Python. Checks: `scripts/bi/validate_powerbi.py`, `scripts/bi/validate_tableau.py`, `scripts/bi/audit_tableau.py`.

## Repository structure

```
fleet-telematics-logistics/
├── docs/        # case study, runbook, design notes 01-11
├── powerbi/     # README, Model.dax (all measures), queries/*.pq (Power Query); Desktop project is local
├── reports/     # findings.json and exploratory figures
├── scripts/     # generator, cleaning, EDA, Power BI and Tableau builders, validators
│   └── profiles/  # logistics.py (fleet, rules, hooks), logistics_report.py (Power BI pages), logistics_tableau.py (Tableau sheets)
├── tableau/     # README, colour palettes, interactivity report; workbooks are local
└── data/sample/ # 500-row preview of every processed table
```

## Documentation

| Doc | Content |
|---|---|
| [Case study](docs/case-study.md) | The RS-2026.1 rule change, from noise diagnosis to rollout and what is left to fix |
| [01 Business problem & stakeholders](docs/01_business_problem_and_stakeholders.md) | Users, decisions, KPIs and targets |
| [02 Scenario & data generation](docs/02_scenario_and_data_generation.md) | Fleet, Geotab-shaped entities, rule logic v1/v2, injected data issues, Option C profile |
| [03 Daily triage runbook](docs/03_daily_triage_runbook.md) | How an analyst works the queue each morning |
| [04 Data dictionary](docs/04_data_dictionary.md) | Every processed table and column (generated) |
| [05 Data quality report](docs/05_data_quality_report.md) | 15 validation checks with counts (generated) |
| [06 Star schema](docs/06_star_schema_design.md) | Facts, dimensions, relationships, helper tables |
| [07 KPI catalogue](docs/07_kpi_catalogue.md) | All DAX measures and Tableau calcs (generated) |
| [08 Dashboard specs](docs/08_dashboard_specs.md) | Page-by-page design and interactions in both tools |
| [09 Insights & recommendations](docs/09_insights_and_recommendations.md) | Findings with owners and next steps |
| [11 Windows setup](docs/11_windows_setup.md) | Opening the projects on Windows |

*Synthetic data. Veltara Logistics, its depots' data, drivers and devices are fictional. Geotab and MyGeotab are trademarks of Geotab Inc.; the record shapes are used for realism only, and this project is not affiliated with Geotab. CO2e uses UK Government (DESNZ) 2024 greenhouse-gas conversion factors.*
