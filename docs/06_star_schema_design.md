# 06 Star schema design

Constellation schema with conformed dimensions. In Power BI it has **21 tables, 27 relationships** (all many-to-one, fact → dimension, single direction), fact-side keys are hidden, and all measures live in a `_Measures` table.

## Facts

| Fact | Grain | Dimensions |
|---|---|---|
| `fact_trip_daily` (865,684 rows) | In-service vehicle × day | date, vehicle, depot, driver |
| `fact_exception` (355,561) | Alert | date, rule, vehicle, depot, driver, location, DTC |
| `fact_queue_daily` (66,909) | Date × rule × depot | date, rule, depot |
| `fact_fault` (5,151) | DTC event | date, vehicle, depot, DTC |
| `fact_dq_issue` (114,373) | DQ issue | date, vehicle, depot |
| `fact_maintenance` (3,051) | Vehicle × inspection type (snapshot) | vehicle, depot |
| `fact_weather_daily` | Depot × day | date, depot |
| `fact_rule_whatif` (15,168) | Rule × month × ratio bucket × genuine × noise source | rule |

## Dimensions
`dim_date` (Calendar hierarchy Year > Quarter > Month > Day; `is_working_day`; `rule_period` with sort order), `dim_depot` (pilot flag, lat/long), `dim_vehicle` (class, group, powertrain, firmware), `dim_driver` (pseudonymised key, employment, tenure; plus UNASSIGNED), `dim_rule`, `dim_rule_version`, `dim_location` (lat/long, type, known hotspot; plus L-PRIVATE), `dim_dtc`.

## Helper tables
* `Threshold Multiplier`: 0.50–2.00 in 0.05 steps, a disconnected what-if slicer.
* `_Stage_Triage`: 5 funnel stages, evaluated with `SWITCH` in `[Triage Stage Count]`.
* `ref_kpi_targets`, `ref_privacy_controls`: scorecard and governance register.

## Design choices
* Trips are stored for every in-service vehicle-day (zeros when parked), so utilisation has a true denominator.
* Rule versions are a slowly changing dimension keyed by effective dates, and every alert carries the version that fired it.
* The what-if is a pre-computed replay table, so the Power BI slicer is instant and needs no row-level recomputation (Tableau reads the same replay at fixed 80/100/120% thresholds).
* Tableau uses 20 flat, pre-aggregated extracts (`scripts/bi/build_tableau_data.py`) with shared field names (Month, Depot, Vehicle Class, Rule), so quick filters and actions work without blending.
