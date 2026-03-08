# Setup & Configuration

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.8+ | [Download](https://www.python.org/downloads/) |
| AWS CLI | Latest | [Download](https://aws.amazon.com/cli/) |
| AWS Account | Free Tier | [Create](https://aws.amazon.com) |
| Git | Latest | [Download](https://git-scm.com) |

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Alex-CloudOps/incident-alert-pipeline.git
cd incident-alert-pipeline
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## AWS Setup

### Step 1 — Create IAM User

1. AWS Console → search **IAM** → **Users** → **Create User**
2. Username: `incident-pipeline-agent`
3. **Attach policies directly:**
   - `AmazonSNSFullAccess`
4. Click **Create User**

### Step 2 — Generate Access Keys

1. Click your new user → **Security credentials** tab
2. **Create access key** → **Local code**
3. Download the `.csv` file immediately

> ⚠️ The Secret Access Key is only shown once. Save it securely. Never share it in chat, email, or any public forum.

### Step 3 — Configure AWS CLI
```bash
aws configure
```

Enter when prompted:
- **AWS Access Key ID** — from your CSV
- **AWS Secret Access Key** — from your CSV
- **Default region** — `us-east-2`
- **Default output format** — `json`

### Step 4 — Verify Authentication
```bash
aws sts get-caller-identity
```

### Step 5 — Create SNS Topic

1. AWS Console → **SNS** → **Create topic**
2. Type: **Standard**
3. Name: `incident-alerts`
4. Copy the **Topic ARN**

### Step 6 — Subscribe Your Email

1. SNS topic page → **Create subscription**
2. Protocol: **Email**
3. Endpoint: your email address
4. Confirm via the email AWS sends you

---

## Configuration Reference

### `config/config.ini`
```ini
[pipeline]
incident_db = data/incidents.json
log_file = logs/pipeline.log
log_level = INFO

[aws]
region = us-east-2
sns_topic_arn = arn:aws:sns:us-east-2:YOUR_ACCOUNT_ID:incident-alerts

[thresholds]
auto_close_hours = 24
max_open_incidents = 50

[routing]
rules_file = config/routing_rules.json
default_channel = sns
```

#### `[pipeline]`
| Key | Description | Default |
|---|---|---|
| `incident_db` | Path to incident database | `data/incidents.json` |
| `log_file` | Log output path | `logs/pipeline.log` |
| `log_level` | Logging verbosity | `INFO` |

#### `[aws]`
| Key | Description | Example |
|---|---|---|
| `region` | AWS region | `us-east-2` |
| `sns_topic_arn` | Full SNS Topic ARN | `arn:aws:sns:...` |

#### `[thresholds]`
| Key | Description | Default |
|---|---|---|
| `auto_close_hours` | Hours before auto-close (roadmap) | `24` |
| `max_open_incidents` | Max open incidents before warning | `50` |

---

## Routing Rules

All routing logic lives in `config/routing_rules.json`. No routing decisions are hardcoded anywhere in the codebase.

### Rule Structure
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

### Rule Fields

| Field | Description |
|---|---|
| `name` | Human-readable rule name |
| `conditions.severity` | Match on severity level — null matches any |
| `conditions.source` | Match on event source — null matches any |
| `channel` | Delivery channel — `sns` or `log` |
| `escalate` | Whether to mark alert as escalated |
| `priority` | Rule evaluation order — lower = higher priority |

### Default Routing Rules

| Rule | Condition | Channel | Escalate |
|---|---|---|---|
| Critical Infrastructure | CRITICAL severity | SNS | ✅ |
| High Severity | HIGH severity | SNS | ❌ |
| Medium Severity | MEDIUM severity | Log | ❌ |
| Low Severity | LOW severity | Log | ❌ |
| Uptime Alerts | Source: synthetic-uptime-monitor | SNS | ❌ |
| Telemetry Alerts | Source: cloud-telemetry-agent | SNS | ❌ |

### Adding a Custom Routing Rule
```json
{
    "name": "Database Alerts",
    "conditions": {
        "severity": null,
        "source": "database-monitor"
    },
    "channel": "sns",
    "escalate": true,
    "priority": 2
}
```

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `boto3` | 1.34.69 | AWS SDK |
| `botocore` | 1.34.69 | AWS SDK core |