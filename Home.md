# incident-alert-pipeline

> A production-grade incident alert pipeline that ingests alert events from across a CloudOps ecosystem, enriches them with operational context, classifies severity and urgency, routes them through configurable rules, and maintains a persistent incident database with full lifecycle tracking.

---

## What Is This?

Alerts don't manage themselves. In a real NOC environment the difference between chaos and control is what happens *between* the alert firing and the engineer responding — enrichment, classification, routing, and logging.

`incident-alert-pipeline` automates that entire middle layer. Raw alert events from any source enter the pipeline and emerge as formal, classified, routed incident records — complete with severity scores, urgency ratings, operational tags, and unique incident IDs.

This is NOC automation. This is what separates reactive operations from proactive ones. 😤

---

## Wiki Navigation

| Page | Description |
|---|---|
| [Architecture](Architecture) | Pipeline design, component breakdown, and event lifecycle |
| [Setup & Configuration](Setup-and-Configuration) | Environment setup, AWS configuration, and routing rules |
| [Usage Guide](Usage-Guide) | Running the pipeline and interpreting incident records |
| [Runbook](Runbook) | NOC-style procedures for incident triage and escalation |
| [Troubleshooting](Troubleshooting) | Common issues, error messages, and fixes |
| [Roadmap](Roadmap) | Planned features and future integrations |

---

## Quick Stats

| Property | Detail |
|---|---|
| Language | Python 3.x |
| Cloud Provider | AWS (Free Tier compatible) |
| Key Services | SNS, IAM |
| Alert Sources | cloud-telemetry-agent, synthetic-uptime-monitor, log-intelligence-engine |
| Severity Levels | CRITICAL, HIGH, MEDIUM, LOW |
| Urgency Levels | IMMEDIATE, PROMPT, ROUTINE |
| Incident Storage | Persistent JSON database |

---

## At a Glance
```
Alert Event (any source)
        │
        ▼
  ingestor.py      →  Normalize & standardize
        │
        ▼
  enricher.py      →  Add labels, tags, environment context
        │
        ▼
  classifier.py    →  Assign severity & urgency
        │
        ▼
  router.py        →  Match routing rules → AWS SNS or log
        │
        ▼
  incident_manager.py  →  Create & persist incident record
        │
        ▼
  data/incidents.json  →  Persistent incident database
```

---

## Sample Run
```
============================================================
  INCIDENT ALERT PIPELINE
============================================================
📥 Ingesting alert events...
  → 5 event(s) received
🎯 Classifying severity...
  [CRITICAL] HTTPBin Simulated Failure is DOWN — status code 503
  [CRITICAL] cpu_percent is at 97.0% on prod-server-02
  [HIGH] memory_percent is at 91.0% on my-server-01
🚦 Routing events...
  📋 Rule matched: 'Critical Infrastructure' → channel: SNS
    ✅ SNS alert delivered
📝 Creating incident records...
    📝 Incident created: INC-20260308161020-E416C24A [CRITICAL]
============================================================
  ✅ PIPELINE COMPLETE
  Events Processed  : 5
  Incidents Created : 5
  Critical          : 3
  High              : 1
  Medium            : 1
============================================================
```

---

## Why an Incident Pipeline?

Most monitoring tools fire an alert and stop there. A real NOC operation needs more:

- **Who does this alert go to?** → Routing rules
- **How urgent is this?** → Severity and urgency classification
- **What exactly happened?** → Enrichment and context
- **Is this being tracked?** → Incident database
- **Did we close it?** → Lifecycle management

`incident-alert-pipeline` answers all five questions — automatically. 💪

---

*Part of the Alex-CloudOps observability portfolio — built to demonstrate production-grade NOC automation and incident management engineering practices.*