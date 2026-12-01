# 02 Scenario & data generation

All data is produced by `scripts/generate_data.py` (seed `20241101`, about 25 s). The engine is shared; fleet-specific settings, rules and hooks live in `scripts/profiles/logistics.py` (Power BI pages in `logistics_report.py`, Tableau sheets in `logistics_tableau.py`), selected by `scripts/config.py`.

## Fleet (profile `logistics`, Option B)

* **1,240 vehicles** with 1.15 drivers per vehicle (agency and employed, four tenure bands).
* **12 depots.** Day operations: Newbury HQ, Hayes, Birmingham, Manchester, Leeds, Glasgow, Southampton and Cardiff. 24/7 trunking: Daventry DIRFT, Avonmouth, Thurrock and Doncaster iPort. Glasgow and Cardiff have weaker cellular signal (1.6× and 1.5× gap factor).
* **Vehicle classes:** small van 18%, large van 3.5 t 52%, electric van 10%, 7.5 t rigid 10%, 18 t rigid 7%, 44 t artic 3%.
* **Period:** 1 Nov 2024 – 31 Oct 2026. Pilot from 1 Dec 2025 (NBY, SOU), fleet-wide rule change on 2 Feb 2026, firmware 41.2 → 43.1 campaign from 18 May to 10 Jul 2026.
* **Option C:** `FLEET_PROFILE=mixed` (or a folder name ending `-mixed`) swaps in `scripts/profiles/mixed.py`, a mixed fleet of company cars, pool cars, vans and HGVs with its own company, rules and story. It is published as the separate `fleet-telematics-mixed` project.

## Raw exports (`data/raw/*.csv.gz`, Geotab-shaped)

| File | Shape |
|---|---|
| `geotab_device`, `geotab_user`, `hr_driver_roster` | Device register (serial, firmware), driver users (key presented in the cab), HR roster held separately |
| `geotab_rule` | 30 rule-version rows (v1.0, pilot v2.0, fleet v2.0) with change tickets |
| `geotab_trip_daily` | Daily trip summary per device: km, drive / idle / after-hours durations as `hh:mm:ss`, fuel, kWh, private-mode trips |
| `geotab_logrecord_quality` | Expected vs received GPS LogRecords, gap minutes, duplicate and late records |
| `geotab_exception_event` | Exception events (UTC ISO `Z` timestamps, km/h, lat/long, metric value, rule version) |
| `triage_case_log` | Analyst triage outcome, timestamps, line-manager closure |
| `geotab_fault_data`, `ref_dtc_catalogue` | DTC events with MIL flag; 22-code catalogue |
| `ref_locations`, `ref_depots`, `weather_daily` | 237 places (depot gates, 20 named noise hotspots, delivery-area cells, motorway corridors); depot reference; daily min temperature and rain |
| `maintenance_schedule`, `device_issue_log`, `rule_replay_candidates` | Statutory inspections; device issues; threshold replay candidates |

## Injected data problems (found and fixed by `clean_transform.py`)

0.4% duplicate trip rows, 120 events from unregistered `bTEST` devices, null-island (0,0) coordinates (0.25%), swapped latitude/longitude (0.15%), unassigned drivers (2%), private-mode events with GPS withheld, late-arriving records, and GPS gaps that depend on firmware and depot signal. See [05 Data quality report](05_data_quality_report.md).

## Alert simulation

For each candidate event the generator draws a metric ratio *r = metric / v2.0 threshold* that depends on context (vehicle class, powertrain, temperature, location type, shift, PTO and workshop status).

* **v1.0 fires** when *r ≥ v1/v2 threshold ratio*.
* **v2.0 fires** when *r ≥ 1* (or, for ENG, any High/Critical fault) **and** no context exemption applies. The exemptions are mis-mapped segments, speed humps at depot gates, de-icing below 3 °C, PTO/tail-lift, the shift calendar, multi-drop yard moves, workshop work orders and eVan torque.

| Rule | v1.0 | v2.0 |
|---|---|---|
| SPD Speeding | +3 mph for 10 s | +6 mph for 20 s; corrected speed map |
| HBR Harsh braking | 0.30 g | LCV 0.40 g, rigid/artic 0.30 g; speed-hump geofences exempt |
| HAC Harsh acceleration | 0.28 g | Diesel 0.33 g, eVan 0.40 g |
| HCO Harsh cornering | 0.30 g | 0.35 g |
| SBT Seatbelt | 5 s at any speed | 30 s above 10 mph |
| COL Possible collision | 1.8 g | 2.5 g with ≥ 10 mph speed drop |
| IDL Idling | 3 min | 5 min; PTO and first 10 min below 3 °C exempt |
| AFH After hours | Any movement outside 06:00–19:00 Mon–Fri | ≥ 15 min outside the depot shift calendar |
| UNP Device unplugged | 1 min | 10 min; suppressed with an open workshop order |
| ENG Engine fault | Any MIL-on | ≥ 2 in 24 h or any High/Critical |

**Triage queue.** A priority queue (High > Medium > Low, then oldest first). Analysts work 08:00–17:30 on weekdays with capacity for 880 reviews a day, 18% lower in August and December. There is no weekend cover. Duplicates are auto-closed: 17% of alerts under v1.0, 3.5% under v2.0. SLA: High 4 h, Medium 24 h, Low 72 h. Genuine breaches are escalated to the line manager or logged.

**Safety score** = 100 − 12 × weighted *validated* events per 1,000 miles (weights: speeding 1, harsh braking 0.8, harsh acceleration 0.5, cornering 0.6, seatbelt 1.2, collision 3).

**Reference factors:** DESNZ 2024 GHG factors (diesel 2.51279 kg CO2e/L, UK grid 0.20705 kg/kWh), bunkered diesel £1.20/L ex-VAT, 2.5 analyst minutes per review.
