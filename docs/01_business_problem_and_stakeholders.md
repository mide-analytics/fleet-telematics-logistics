# 01 Business problem & stakeholders

## Problem
Veltara Logistics runs Geotab telematics on 1,240 delivery vehicles. Alerts are meant to protect drivers, the public and the operator's licence, but under rule set v1.0 two thirds of reviewed alerts were false positives. The analyst queue could not keep up, genuine breaches reached line managers late, and driver scorecards built on raw alerts were unfair. The business needs to:

1. Triage every alert quickly: establish the cause and location, and escalate genuine breaches to the right line manager within SLA.
2. Reduce false positives with the Geotab team without losing genuine detections.
3. Trust the data: completeness, device health, driver identification, privacy.
4. Report fleet safety, utilisation, cost and vehicle health to managers in a consistent way.

## Stakeholders and decisions

| Stakeholder | Decisions supported | Pages |
|---|---|---|
| Head of Fleet / Transport Director | Is the fleet safe, compliant and efficient? Is the rule change working? | Executive overview |
| Fleet data analyst (this role) | What do I review first today? Which alerts are genuine? Which rules or places are noisy? | Triage control room, Rule tuning, Data quality |
| Depot / line managers | Which of my drivers need a conversation? Which vehicles are overdue an inspection? | Driver safety, Vehicle health |
| Geotab administrator / telematics team | Which thresholds, geofences or exemptions should change? Which devices need an installer? | Rule tuning, Data quality |
| Workshop / maintenance planner | Which fault codes recur? Which inspections (PMI, MOT, LOLER, tachograph) are due? | Vehicle health |
| Data protection officer | Are drivers pseudonymised, private mode respected, retention and DPIA in date? | Data quality & governance |

## KPI targets (`ref_kpi_targets`)

| KPI | Target |
|---|---|
| Utilisation (weekday) | ≥ 85% |
| False-positive rate (reviewed alerts) | ≤ 30% |
| Triage SLA met | ≥ 90% |
| Fleet safety score | ≥ 85 |
| GPS data completeness | ≥ 98.5% |
| Maintenance overdue items | 0 (red > 1%) |
| Idle share of engine-on time | ≤ 12% |
| Genuine breaches escalated within SLA | ≥ 95% |

On the Power BI executive page, the scorecard rates each KPI On track / Watch / Action for whatever period the slicers select.
