# Runbook

> NOC-style operational procedures for triaging, investigating, escalating, and closing incidents created by `incident-alert-pipeline`.

---

## Incident Response Procedures

### INC-001 — CRITICAL Severity Incident

**Trigger:** Incident created with `severity: CRITICAL` and `urgency: IMMEDIATE`

**Response Time:** Immediate — do not delay

**Initial Response:**
1. Open `data/incidents.json` and locate the incident record
2. Review `source`, `alert_type_label`, `message`, and `tags`
3. Identify the originating system:
   - `cloud-telemetry-agent` → Infrastructure issue
   - `synthetic-uptime-monitor` → Endpoint/service outage
   - `log-intelligence-engine` → Application health degradation

**If Source is `cloud-telemetry-agent`:**
1. SSH into the affected host immediately
2. Check the specific metric:
```bash
   # CPU
   top
   # Memory
   free -h
   # Disk
   df -h
```
3. Identify root cause — runaway process, memory leak, disk fill
4. Take remediation action or escalate to system owner

**If Source is `synthetic-uptime-monitor`:**
1. Manually verify the affected endpoint:
```bash
   curl -I https://affected-url.com
```
2. Determine scope — single endpoint or multiple?
3. Check service status page if available
4. Escalate to service owner if no maintenance window

**If Source is `log-intelligence-engine`:**
1. Open the intelligence report:
```bash
   type log-intelligence-engine\logs\output\report.json
```
2. Review `top_issues` for the flagged file
3. Identify error patterns and escalate to application owner

**Resolution:**
```python
from pipeline.incident_manager import close_incident
close_incident('INC-XXXXXXXXXXXXXXXX', notes='Root cause identified and resolved — describe action taken')
```

---

### INC-002 — HIGH Severity Incident

**Trigger:** Incident created with `severity: HIGH` and `urgency: PROMPT`

**Response Time:** Within 15-30 minutes

**Initial Response:**
1. Locate incident in `data/incidents.json`
2. Review full incident record — source, type, message, tags
3. Assess whether the condition is:
   - **Improving** — Monitor, document, close if resolved
   - **Stable** — Investigate root cause, notify owner
   - **Worsening** — Escalate immediately to CRITICAL handling

**Escalation Trigger:** Condition worsens or remains unresolved after 30 minutes

---

### INC-003 — MEDIUM Severity Incident

**Trigger:** Incident created with `severity: MEDIUM` and `urgency: ROUTINE`

**Response Time:** Within normal business processes

**Initial Response:**
1. Review incident record
2. Determine if condition is:
   - **Known and expected** — Document and close
   - **Unknown** — Investigate during business hours
3. Add operational note to incident record:
```python
   from pipeline.incident_manager import close_incident
   close_incident('INC-XXXXXXXXXXXXXXXX', notes='Investigated — slow response during peak traffic, within acceptable parameters')
```

---

## Operational Procedures

### Reviewing the Incident Database
```bash
# View all incidents
type data\incidents.json

# Search for open incidents (PowerShell)
Get-Content data\incidents.json | Select-String "OPEN"

# Search for CRITICAL incidents
Get-Content data\incidents.json | Select-String "CRITICAL"
```

---

### Running the Pipeline Manually

At any time trigger a fresh pipeline run:
```bash
python main.py
```

Review terminal output for classification and routing decisions.

---

### Verifying Routing Rules

To confirm a routing rule is working as expected review the terminal output during a pipeline run:
```
Routing: [CRITICAL] HTTPBin Simulated Failure is DOWN...
    📋 Rule matched: 'Critical Infrastructure' → channel: SNS
    ✅ SNS alert delivered
```

If a rule is not matching as expected review `config/routing_rules.json` and verify:
- Priority ordering is correct
- Severity and source conditions match the event
- Channel is set correctly

---

### Adding an Emergency Routing Rule

When a new alert source needs immediate routing:

1. Open `config/routing_rules.json`
2. Add a high-priority rule:
```json
   {
       "name": "Emergency Source",
       "conditions": {
           "severity": null,
           "source": "emergency-monitor"
       },
       "channel": "sns",
       "escalate": true,
       "priority": 1
   }
```
3. Save — takes effect on next pipeline run

---

### Closing Multiple Incidents

After a widespread incident is resolved close all related incidents:
```python
from pipeline.incident_manager import close_incident

incident_ids = [
    'INC-20260308161020-E416C24A',
    'INC-20260308161020-CB2DE352',
    'INC-20260308161020-A835995F'
]

for incident_id in incident_ids:
    close_incident(incident_id, notes='Resolved — AWS us-east-2 service degradation cleared')
```

---

## Escalation Matrix

| Condition | Severity | Action |
|---|---|---|
| CRITICAL incident, any source | CRITICAL | Immediate response, escalate within 5 min |
| HIGH incident, worsening | CRITICAL | Escalate immediately |
| HIGH incident, stable | HIGH | Investigate within 30 min |
| MEDIUM incident, unknown cause | MEDIUM | Investigate during business hours |
| MEDIUM incident, known/expected | LOW | Document and close |
| Pipeline not producing output | HIGH | Restore service, investigate |
| SNS delivery failures | MEDIUM | Verify credentials, check AWS status |
| Incident DB growing unbounded | MEDIUM | Review and close resolved incidents |

---

## Post-Incident Documentation

After every CRITICAL or HIGH incident, document the following:

- **Incident ID** — From `data/incidents.json`
- **Source system** — Which repo generated the alert
- **Alert type** — What kind of failure was detected
- **Severity and urgency** — As classified by the pipeline
- **Time to detect** — When alert fired vs. when issue started
- **Time to respond** — When investigation began
- **Time to resolve** — When incident was closed
- **Root cause** — What caused the alert
- **Action taken** — What was done to resolve it
- **Follow-up** — Any preventive measures, config changes, or tickets raised