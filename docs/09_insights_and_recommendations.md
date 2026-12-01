# 09 Insights & recommendations

| # | Insight (evidence) | Recommendation | Owner |
|---|---|---|---|
| 1 | RS-2026.1 cut alerts 65% and FP rate 67.3% → 20.0% while keeping 96.7% of genuine breaches (Rule tuning page). | Keep v2.0 at 100% of threshold; the replay shows 120% would capture only 85.7% of genuine events. Re-run the replay quarterly. | Fleet data analyst + Geotab admin |
| 2 | Weekend SLA 28.7% after the change; 0% of weekend High alerts reviewed within 4 h (Triage page, SLA by day raised). | Weekend on-call rota: about 82 reviews (≈3.5 analyst hours) per weekend day after the change, or only the ≈14 High alerts a day if cover is limited; otherwise auto-escalate High alerts to the duty manager. | Head of Fleet |
| 3 | UNP alerts still 90% false; 7 devices = 39% of them; loose harnesses = 59% of post-change UNP reviews (DQ device worklist). | Installer visits for the top-20 devices; add an "unplugged ≥ 3 times in 7 days" device-health alert instead of per-event driver alerts. | Telematics team |
| 4 | Post-change noise is led by customer loading waits and GPS drift at a few sites (noise sources, location worklist). | Geofence the worklist locations with FP > 60%; review speed-map corrections with Geotab. | Geotab admin |
| 5 | Validated scoring puts 120 drivers below 70, against 835 on raw alerts (Driver safety page). | Coach only on validated events; prioritise agency drivers (78.5) and first-6-month starters (80.4) for induction refreshers. | Depot managers |
| 6 | Firmware 41.2 completeness 96.4% vs 98.9% on 43.1; GLA, CDF and MAN have the most gaps (DQ page). | Finish the firmware campaign; check antenna placement and SIM roaming at GLA and CDF. | Telematics team |
| 7 | Aftertreatment = 47% of DTCs; DPF faults 2.9× higher on urban multi-drop vans (Vehicle health page). | Schedule regeneration runs or route rotation for urban vans; track DPF DTCs per 100 vehicle-years monthly. | Workshop manager |
| 8 | 79 inspection items overdue (GLA 10, DIR 9, HAY 8), 9 PMIs overdue, 208 due within 14 days. | Daily overdue list to depot managers; vehicles with an overdue PMI are VOR until inspected. | Maintenance planner |
| 9 | Idling cost £524k, 34% in Dec–Feb; the de-icing exemption reduces alerts but not cost. | Winter idle-reduction campaign (pre-heat timers on eVans, a driver brief); report idle share against the ≤ 12% target. | Fleet manager |
| 10 | DPIA marked *review due* in the control register. | Refresh the DPIA for the v2.0 exemptions and the new scorecard method before the next change. | DPO |
