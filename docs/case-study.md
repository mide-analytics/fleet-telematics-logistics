# Case study: cutting telematics alert noise without missing real breaches

*Synthetic scenario. Veltara Logistics is fictional; the numbers come from the generated dataset and are reproducible with `scripts/run_all.sh`.*

## 1. The problem (Nov 2024 – Nov 2025)

Veltara's Geotab rule set (v1.0) raised **637 alerts a day** across 1,240 vehicles. One analyst team reviewed them by hand, and **67.3%** of reviewed alerts turned out to be false positives. The team's capacity was about 880 reviews per working day, so the queue grew whenever volume spiked. The backlog peaked at **7,879 alerts on 9 March 2025**. Only **71.8%** of alerts met the severity SLA (High 4 h, Medium 24 h, Low 72 h), and Low-severity alerts waited a p90 of **30 days**. Line managers received escalations late, and drivers were coached on events weeks old.

## 2. Diagnosis: where the noise came from

Every false positive was tagged with a cause at triage, and the *Noise sources* chart ranks them. Three causes made up **38%** of pre-change FPs:

| Cause | Rules affected | Fix in v2.0 |
|---|---|---|
| Multi-drop yard / low-speed moves | Seatbelt (SBT) | 30 s above 10 mph instead of 5 s at any speed |
| Cold-start de-icing below 3 °C | Idling (IDL) | First 10 minutes exempt below 3 °C (45% of IDL FPs) |
| GPS drift / brief overshoot | Speeding (SPD) | 20 s duration, +6 mph, corrected speed map (9 mis-mapped segments removed) |

Other patterns: electric vans caused **76%** of harsh-acceleration FPs (instant torque, so a separate 0.40 g threshold); speed humps at depot gates triggered harsh braking (geofence exemption); tail-lift/PTO use inflated idling; authorised night trunking and Saturday rounds tripped the after-hours rule (shift calendar).

The location map showed the clusters: depot gates and a handful of hotspots generated far more alerts than delivery areas, and most of those alerts were noise.

## 3. The change: pilot, then rollout

* **Pilot (CHG-2611):** v2.0 at Newbury (HQ) and Southampton from **1 Dec 2025**. Over the window, pilot depots ran at a **19.6%** FP rate against **73.3%** elsewhere, a like-for-like comparison through the same winter weeks.
* **Fleet-wide (CHG-2624):** from **2 Feb 2026**. Every rule has a versioned row in `dim_rule_version` (threshold, condition, scope, ticket), so any alert can be traced to the rule that fired it.
* **What-if replay:** before go-live, every candidate detection was replayed at 50–200% of the proposed threshold. At 100%, 97.6% of genuine breaches are captured at a 20.5% FP rate; at 120%, capture drops to 85.7%. That is why the thresholds were not pushed further. The same replay is on the dashboard in both tools: a 50–200% slicer in Power BI and 80% / 100% / 120% views in Tableau.

## 4. Results (2 Feb – 31 Oct 2026 vs pre-change)

| KPI | Before | After | Change |
|---|---|---|---|
| Alerts per day | 637 | 224 | −65% |
| False-positive rate | 67.3% | 20.0% | −47.2 pp |
| Genuine breaches per day | 178 | 172 | 96.7% retained |
| Triage SLA met | 71.8% | 89.4% | +17.6 pp |
| p90 hours to triage | 609 h | 42 h | |
| Duplicate alerts auto-closed | 14.6% of alerts | 3.4% | |

Review time saved: about **416 hours a month (≈2.6 FTE)**, now available for coaching follow-up and data-quality work.

## 5. What is still wrong, and the next actions

1. **Weekend cover.** After the change, weekday SLA is 96.5% but weekend SLA is **28.7%**, and **no** weekend High-severity alert met the 4 h SLA. *Action:* a weekend on-call rota, or auto-escalation of High alerts straight to the duty manager.
2. **Device-unplugged alerts are still 90% false.** Seven devices raise 39% of all UNP alerts, and loose OBD harnesses cause 59% of post-change UNP reviews. *Action:* installer visits (the device worklist on the Data Quality page), not another rule change.
3. **Remaining speeding noise** comes from customer loading waits and GPS drift at a few sites. *Action:* review the top-12 location worklist with the Geotab team and add geofences where the FP rate exceeds 60%.
4. **Driver scoring must use validated events.** On raw alerts, 835 drivers would be "high risk"; on validated breaches, 120 are. *Action:* scorecards and coaching use only analyst-confirmed events (human review is a listed privacy control).
5. **Governance.** The DPIA is marked *review due* in the control register. *Action:* refresh it for v2.0, because exemptions change what is collected and acted upon.

## 6. How it was built

Python generates Geotab-shaped raw exports (UTC, km, km/h, hh:mm:ss durations) with realistic defects. These include duplicate trips, orphan test devices, coordinates at null island or with latitude and longitude swapped, late-arriving records and unassigned drivers. A cleaning step validates them, converts to Europe/London, miles and mph, and builds a star schema. The same measures are implemented in DAX (135 measures) and in Tableau (90 calculated fields), and both tools reconcile to `reports/findings.json`.
