# Architecture

## Overview

`incident-alert-pipeline` is built on a linear five-stage pipeline architecture. Every alert event flows through the same path — normalize, enrich, classify, route, record. Each stage owns a single responsibility, making the system transparent, testable, and production-ready.

---

## Pipeline Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                    incident-alert-pipeline                        │
│                                                                   │
│  ┌─────────────┐                                                 │
│  │ ingestor.py │  Normalize raw events from any source          │
│  └─────────────┘                                                 │
│         │                                                         │
│         ▼                                                         │
│  ┌─────────────┐                                                 │
│  │ enricher.py │  Add labels, tags, environment context         │
│  └─────────────┘                                                 │
│         │                                                         │
│         ▼                                                         │
│  ┌────────────────┐                                              │
│  │ classifier.py  │  Assign severity and urgency                │
│  └────────────────┘                                              │
│         │                                                         │
│         ▼                                                         │
│  ┌───────────┐         ┌─────────────────┐                      │
│  │ router.py │────────▶│    AWS SNS      │──▶ Alert Email       │
│  └───────────┘         └─────────────────┘                      │
│         │                                                         │
│         ▼                                                         │
│  ┌──────────────────────┐                                        │
│  │ incident_manager.py  │  Create & persist incident record     │
│  └──────────────────────┘                                        │
│         │                                                         │
│         ▼                                                         │
│  data/incidents.json    Persistent incident database             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### `ingestor.py`
The pipeline entry point. Normalizes raw alert events from any source into a standardized event format — ensuring every downstream stage works with consistent data regardless of where the alert originated.

**Standardized event fields:**
- `event_id` — UUID unique identifier
- `source` — Originating system
- `alert_type` — Event category
- `message` — Human-readable description
- `metadata` — Source-specific context data
- `received_at` — UTC ISO timestamp
- `status` — Pipeline processing status

**Supported sources:**
- `cloud-telemetry-agent` — Metric threshold breaches
- `synthetic-uptime-monitor` — Endpoint failures and slow responses
- `log-intelligence-engine` — Log health degradation
- `manual` — Manually created events

---

### `enricher.py`
The context layer. Transforms raw event data into operationally meaningful information — adding human-readable labels, environment context, and operational tags.

**Adds to each event:**
- `source_label` — Human-readable source name
- `alert_type_label` — Human-readable alert type
- `environment` — Deployment environment
- `enriched_at` — UTC enrichment timestamp
- `tags` — Operational classification tags (compute, memory, storage, network, logging)

---

### `classifier.py`
The intelligence layer. Evaluates enriched events and assigns definitive severity and urgency scores that drive all downstream routing decisions.

**Severity levels:**
| Level | Meaning |
|---|---|
| `CRITICAL` | Immediate action required — service impact likely |
| `HIGH` | Prompt attention required — degradation detected |
| `MEDIUM` | Routine investigation warranted |
| `LOW` | Informational — monitor and log |

**Urgency levels:**
| Level | Meaning |
|---|---|
| `IMMEDIATE` | Act now — do not delay |
| `PROMPT` | Act within 15-30 minutes |
| `ROUTINE` | Act within normal business processes |

**Classification logic:**
- `ENDPOINT_DOWN` → always CRITICAL / IMMEDIATE
- `THRESHOLD_BREACH` → severity based on metric type and value
- `HEALTH_DEGRADED` → severity based on error rate percentage
- `SLOW_RESPONSE` → severity based on response time value

---

### `router.py`
The routing engine. Matches each classified event against a priority-ordered set of routing rules and delivers it to the appropriate channel.

**Routing channels:**
- `sns` — Delivers formatted alert via AWS SNS
- `log` — Logs to incident database only (no external notification)

**Rule matching logic:**
- Rules are evaluated in priority order (lower number = higher priority)
- First matching rule wins
- Rules can match on severity, source, or both
- Default channel used if no rule matches

**SNS alert content:**
- Escalation status
- Source and alert type labels
- Severity and urgency
- Environment and tags
- Full message and event ID

---

### `incident_manager.py`
The record-keeping layer. Creates formal incident records from routed events and persists them to a JSON incident database with full lifecycle tracking.

**Incident record fields:**
- `incident_id` — Formatted as `INC-{TIMESTAMP}-{EVENT_ID_PREFIX}`
- `severity` and `urgency`
- `source` and `alert_type` with human-readable labels
- `routed_channel` and `escalated` flag
- `status` — OPEN or CLOSED
- `opened_at` and `closed_at` timestamps
- `notes` — Array for operational notes

---

### `config/routing_rules.json`
The routing rule registry. Defines all routing logic in a single JSON file — no routing decisions are hardcoded anywhere in the codebase.

**Rule structure:**
```json
{
    "name": "Rule Name",
    "conditions": {
        "severity": "CRITICAL",
        "source": null
    },
    "channel": "sns",
    "escalate": true,
    "priority": 1
}
```

---

## Event Lifecycle
```
1. Alert event created with unique UUID
2. Event normalized into standard format by ingestor.py
3. Human-readable labels and tags added by enricher.py
4. Severity and urgency assigned by classifier.py
5. Routing rules evaluated in priority order by router.py
6. Event delivered to matched channel (SNS or log)
7. Formal incident record created by incident_manager.py
8. Incident persisted to data/incidents.json with OPEN status
9. Incident remains OPEN until explicitly closed
```

---

## Design Principles

- **Source Agnostic** — Any system can feed events into the pipeline
- **Single Responsibility** — Each stage owns exactly one concern
- **Config-Driven** — All routing rules defined in JSON
- **Persistent** — Incidents survive process restarts
- **Extensible** — New sources, channels, or classification rules added without touching existing code
- **NOC-Ready** — Output designed for operational response and reporting