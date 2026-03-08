# Roadmap

> Planned features, enhancements, and integrations for `incident-alert-pipeline`.

---

## Currently Implemented

| Feature | Status |
|---|---|
| Event ingestion and normalization | ✅ Complete |
| Contextual enrichment | ✅ Complete |
| Severity and urgency classification | ✅ Complete |
| Rule-based routing engine | ✅ Complete |
| AWS SNS alert delivery | ✅ Complete |
| Persistent incident database | ✅ Complete |
| Incident lifecycle tracking | ✅ Complete |
| Escalation flagging | ✅ Complete |
| Config-driven routing rules | ✅ Complete |
| Ecosystem source integration | ✅ Complete |

---

## Near-Term

### REST API Endpoint
Expose a lightweight Flask API so external systems can push alert events into the pipeline in real time — replacing the current sample event generator:
```
POST /api/events          # Ingest new alert event
GET  /api/incidents       # Query incident database
GET  /api/incidents/open  # Query open incidents only
PUT  /api/incidents/{id}/close  # Close an incident
```

---

### Event Deduplication
Implement deduplication logic to prevent multiple incident records for the same underlying condition — comparing source, alert_type, and a configurable time window before creating a new record.

---

### Incident Auto-Close
Automatically close incidents after a configurable number of hours if no follow-up alerts have been received — reducing manual housekeeping on transient issues.

---

### Escalation Timer
Fire a follow-up SNS alert if a CRITICAL incident remains OPEN beyond a configurable time threshold — ensuring no critical incident goes unacknowledged.

---

## Mid-Term

### Slack Integration
Add Slack as a routing channel alongside AWS SNS — delivering formatted incident alerts to configurable Slack channels based on severity and source.
```python
def send_slack_alert(event, webhook_url):
    payload = {
        'text': f"*[{event['severity']}]* {event['message']}",
        'attachments': [...]
    }
    requests.post(webhook_url, json=payload)
```

---

### Email Channel
Add direct SMTP email delivery as a routing channel — enabling alert delivery without requiring AWS SNS configuration.

---

### Incident Metrics and Reporting
Generate periodic incident summary reports — mean time to acknowledge (MTTA), mean time to resolve (MTTR), incident volume by severity, and top alert sources.

---

### Multi-Environment Support
Support separate incident databases and routing rules per environment — production, staging, development — from a single pipeline deployment.

---

## Long-Term

### Power BI Dashboard Integration
Feed incident data into the `observability-dashboard` Power BI dataset — enabling executive-level incident trend visualization, SLA reporting, and MTTR tracking over time.

---

### Webhook Support
Accept inbound webhook payloads from external monitoring tools — PagerDuty, Datadog, Grafana, or any webhook-capable system — normalizing them into the standard event format.

---

### Incident Correlation Engine
Automatically correlate related incidents from multiple sources — grouping a CPU breach, memory breach, and endpoint slowdown into a single parent incident when they occur within a configurable time window.

---

### Unit Test Coverage
Full pytest test suite covering:
- Event normalization accuracy
- Enrichment label mapping
- Classification logic for all alert types and severities
- Routing rule matching and priority ordering
- Incident record structure and persistence
- Close and query operations

---

## Integration Roadmap

| Integration | Target Repo | Status |
|---|---|---|
| Cloud Telemetry Agent | `cloud-telemetry-agent` | 🔲 Planned |
| Synthetic Uptime Monitor | `synthetic-uptime-monitor` | 🔲 Planned |
| Log Intelligence Engine | `log-intelligence-engine` | 🔲 Planned |
| Observability Dashboard | `observability-dashboard` | 🔲 Planned |

---

*`incident-alert-pipeline` is the operational backbone of the Alex-CloudOps observability ecosystem — the system that turns raw alerts into managed, tracked, and resolved incidents. Every portfolio repository feeds into this pipeline, and this pipeline feeds into the observability dashboard.*