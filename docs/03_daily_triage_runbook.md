# 03 Daily alert triage runbook

How the fleet data analyst works the Geotab exception queue each morning, using the **Alert Triage Control Room** page.

| Time | Step | Dashboard element |
|---|---|---|
| 08:00 | Check the open backlog and any SLA breaches since yesterday. Clear High-severity alerts first (4 h SLA). | KPI band: *Open backlog*, *SLA met*; Severity slicer = High |
| 08:15 | Work the queue by rule. For each alert, confirm the **cause** (metric, duration, speed limit, temperature, PTO, shift) and the **location** (map / worklist). | Queue by rule, alert map, location worklist |
| | Is it a known noise pattern (depot gate, yard move, de-icing, mis-mapped limit)? Close it as a false positive and tag the noise source. | Noise source tags feed the Rule tuning page |
| | Is it genuine? Escalate to the driver's **line manager** with the evidence, or log it if it needs no action (e.g. a single minor event). | Funnel stage 5 *Escalated to LM* |
| 11:00 | Data checks: devices not reporting, unplugged repeat offenders, unassigned driver IDs. Raise installer jobs. | Data Quality page: device worklist |
| Weekly | Review the top false-positive rules and locations with the Geotab team; propose geofences or threshold changes; test with the what-if replay; pilot at one or two depots before fleet-wide rollout under a change ticket. | Rule tuning page: heatmap, noise sources, what-if |
| Monthly | Report safety scores (validated events only), SLA, utilisation, cost and inspections to depot managers. | Executive overview, Driver safety, Vehicle health |

**Principles:** score drivers only on analyst-validated events; never share names in reports (pseudonymised DRV- keys, HR lookup restricted to line managers); respect private mode; keep an audit trail of every triage decision.
