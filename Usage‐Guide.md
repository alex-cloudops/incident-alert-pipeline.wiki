# Usage Guide

## Running the Pipeline

Ensure your virtual environment is active and `config/config.ini` is properly configured before running.
```bash
python main.py
```

---

## Understanding the Output

The pipeline prints real-time progress through each stage as it processes events.

### Sample Output — Full Run
```
============================================================
  INCIDENT ALERT PIPELINE
============================================================

📥 Ingesting alert events...
  → 5 event(s) received

🔍 Enriching events...
  → 5 event(s) enriched

🎯 Classifying severity...
  [HIGH] memory_percent is at 91.0% on my-server-01...
  [CRITICAL] HTTPBin Simulated Failure is DOWN — status code 503...
  [CRITICAL] cpu_percent is at 97.0% on prod-server-02...
  [CRITICAL] Log analysis detected CRITICAL health status...
  [MEDIUM] GitHub response time of 3200ms exceeds threshold...

🚦 Routing events...

  Routing: [HIGH] memory_percent is at 91.0% on my-server-01...
    📋 Rule matched: 'High Severity' → channel: SNS
    ✅ SNS alert delivered

  Routing: [CRITICAL] HTTPBin Simulated Failure is DOWN...
    📋 Rule matched: 'Critical Infrastructure' → channel: SNS
    ✅ SNS alert delivered

📝 Creating incident records...
    📝 Incident created: INC-20260308161020-815CC2DC [HIGH]
    📝 Incident created: INC-20260308161020-E416C24A [CRITICAL]
    📝 Incident created: INC-20260308161020-CB2DE352 [CRITICAL]
    📝 Incident created: INC-20260308161020-A835995F [CRITICAL]
    📝 Incident created: INC-20260308161020-81B2DF92 [MEDIUM]

============================================================
  ✅ PIPELINE COMPLETE
  Events Processed  : 5
  Incidents Created : 5
  Critical          : 3
  High              : 1
  Medium            : 1
  Low               : 0
  Total Open        : 5
============================================================
```

---

## Reading the Incident Database

Every run appends new incident records to `data/incidents.json`.

### Incident Record Structure
```json
{
    "incident_id": "INC-20260308161020-E416C24A",
    "event_id": "e416c24a-...",
    "source": "synthetic-uptime-monitor",
    "source_label": "Uptime Monitoring",
    "alert_type": "ENDPOINT_DOWN",
    "alert_type_label": "Endpoint Unavailable",
    "severity": "CRITICAL",
    "urgency": "IMMEDIATE",
    "message": "HTTPBin Simulated Failure is DOWN — status code 503",
    "tags": ["network"],
    "environment": "production",
    "routed_channel": "sns",
    "escalated": true,
    "status": "OPEN",
    "opened_at": "2026-03-08T16:10:20+00:00",
    "closed_at": null,
    "notes": []
}
```

### Incident Fields Reference

| Field | Description |
|---|---|
| `incident_id` | Unique formatted ID — `INC-{TIMESTAMP}-{UUID_PREFIX}` |
| `severity` | CRITICAL, HIGH, MEDIUM, LOW |
| `urgency` | IMMEDIATE, PROMPT, ROUTINE |
| `source_label` | Human-readable source name |
| `alert_type_label` | Human-readable alert type |
| `tags` | Operational classification tags |
| `routed_channel` | Where the alert was sent |
| `escalated` | Whether escalation was triggered |
| `status` | OPEN or CLOSED |
| `opened_at` | UTC timestamp when incident was created |
| `closed_at` | UTC timestamp when incident was closed |
| `notes` | Array of operational notes |

---

## Closing an Incident

Use the `close_incident` function from `incident_manager.py`:
```python
from pipeline.incident_manager import close_incident

close_incident(
    'INC-20260308161020-E416C24A',
    notes='Service restored after provider maintenance window completed'
)
```

---

## Querying Open Incidents
```python
from pipeline.incident_manager import get_open_incidents

open_incidents = get_open_incidents()
for incident in open_incidents:
    print(f"[{incident['severity']}] {incident['incident_id']} — {incident['message']}")
```

---

## Alert Emails

When an event routes to SNS a formatted alert email is delivered immediately.

### Sample Alert Email
```
Subject: [CRITICAL] Endpoint Unavailable — synthetic-uptime-monitor

🚨 ESCALATED INCIDENT ALERT

Source      : Uptime Monitoring
Type        : Endpoint Unavailable
Severity    : CRITICAL
Urgency     : IMMEDIATE
Environment : production
Tags        : network

Message     : HTTPBin Simulated Failure is DOWN — status code 503

Event ID    : e416c24a-4f63-4a07-abcc-94981d66ab1c
Received At : 2026-03-08T16:10:20+00:00
```

---

## Adding Custom Event Sources

To ingest events from a new source add a `create_event` call in `ingestor.py`:
```python
create_event(
    source='my-custom-monitor',
    alert_type='CUSTOM_ALERT',
    message='Custom alert message here',
    metadata={'key': 'value'}
)
```

Then add a routing rule in `config/routing_rules.json`:
```json
{
    "name": "Custom Monitor Alerts",
    "conditions": {
        "severity": null,
        "source": "my-custom-monitor"
    },
    "channel": "sns",
    "escalate": false,
    "priority": 3
}
```

---

## Routing Channels

| Channel | Behavior |
|---|---|
| `sns` | Delivers formatted alert via AWS SNS + creates incident record |
| `log` | Creates incident record only — no external notification |