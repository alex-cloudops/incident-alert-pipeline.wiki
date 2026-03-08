# Troubleshooting

> Common issues, error messages, and their resolutions for `incident-alert-pipeline`.

---

## Installation Issues

### `pip install` fails with permission error

**Error:**
```
ERROR: Could not install packages due to an OSError
```

**Resolution:**
Ensure your virtual environment is activated:
```bash
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

---

## Runtime Issues

### Pipeline runs but produces no output

**Symptoms:** Terminal returns to prompt immediately with no pipeline stages printed

**Resolution:**
1. Verify you are running from the project root directory:
```bash
   cd incident-alert-pipeline
   python main.py
```
2. Verify `main.py` contains the correct pipeline orchestration code
3. Verify the `if __name__ == "__main__":` block is present in `main.py`

---

### `ModuleNotFoundError`

**Error:**
```
ModuleNotFoundError: No module named 'pipeline.router'
```

**Resolution:**
Verify all files in the `pipeline/` folder are named correctly:
```bash
dir pipeline
```

Expected files:
- `__init__.py`
- `ingestor.py`
- `enricher.py`
- `classifier.py`
- `router.py`
- `incident_manager.py`

If any file is misnamed, rename it:
```bash
ren pipeline\wrong-name.py pipeline\correct-name.py
```

---

### No incidents created

**Symptoms:** Pipeline completes but `data/incidents.json` remains empty

**Resolution:**
1. Verify `data/` directory exists:
```bash
   dir data
```
2. If missing, create it:
```bash
   mkdir data
```
3. Verify `incidents.json` contains valid JSON:
```bash
   python -c "import json; json.load(open('data/incidents.json')); print('JSON valid')"
```
4. Verify `incident_db` path in `config.ini` matches your directory structure

---

### All events routing to default channel

**Symptoms:** Terminal shows `No routing rule matched` for every event

**Resolution:**
1. Verify `config/routing_rules.json` exists and is valid JSON:
```bash
   python -c "import json; json.load(open('config/routing_rules.json')); print('JSON valid')"
```
2. Verify `rules_file` path in `config.ini` matches:
```ini
   [routing]
   rules_file = config/routing_rules.json
```
3. Review rule conditions — verify severity and source values match exactly what the classifier produces

---

### Events classified at wrong severity

**Symptoms:** CRITICAL events showing as MEDIUM or LOW

**Resolution:**
Review the classification logic in `classifier.py` for the specific `alert_type`:

- `ENDPOINT_DOWN` → always CRITICAL
- `THRESHOLD_BREACH` → depends on metric and value
- `HEALTH_DEGRADED` → depends on error rate
- `SLOW_RESPONSE` → depends on response time

Verify the `metadata` values in your event match the expected classification thresholds.

---

## AWS & Alerting Issues

### SNS delivery fails

**Error:**
```
❌ SNS delivery failed: An error occurred (AuthorizationError)
```

**Resolution:**
1. Verify IAM user has `AmazonSNSFullAccess` policy attached
2. Verify AWS CLI is configured:
```bash
   aws sts get-caller-identity
```
3. Verify `sns_topic_arn` in `config.ini` is the Topic ARN — not the subscription ARN

---

### `Invalid parameter: TopicArn`

**Resolution:**
Your SNS Topic ARN is incorrect. The Topic ARN ends at the topic name — not a UUID.

✅ Correct:
```
arn:aws:sns:us-east-2:123456789012:incident-alerts
```

❌ Incorrect (subscription ARN):
```
arn:aws:sns:us-east-2:123456789012:incident-alerts:8836f0af-4f63-4a07-abcc-94981d66ab1c
```

---

### No alert email received

**Resolution:**
1. Check spam/junk folder
2. Verify SNS subscription status is **Confirmed** in AWS Console
3. Test SNS directly:
```bash
   aws sns publish --topic-arn YOUR_TOPIC_ARN --message "Test" --subject "Test"
```

---

## Incident Database Issues

### `incidents.json` growing too large

**Symptoms:** File becoming unwieldy with hundreds of incident records

**Resolution:**
1. Close resolved incidents programmatically:
```python
   from pipeline.incident_manager import get_open_incidents, close_incident
   open_incidents = get_open_incidents()
   for incident in open_incidents:
       print(f"{incident['incident_id']} — {incident['message']}")
```
2. Archive old closed incidents to a dated backup file:
```bash
   copy data\incidents.json data\incidents-archive-2026-03-08.json
```
3. Reset the database:
```bash
   echo {"incidents": []} > data\incidents.json
```

---

### Duplicate incidents created

**Symptoms:** Multiple incident records for the same event

**Resolution:**
This occurs when `main.py` is run multiple times with the same sample events. Each run generates new UUIDs and creates new records.

In production this is resolved by:
- Deduplication logic based on source + alert_type + timestamp window
- This feature is on the roadmap

---

## Git & GitHub Issues

### `git push` fails — password rejected

**Resolution:**
GitHub requires a Personal Access Token:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use token as password when git prompts

> ⚠️ Never share your Personal Access Token in chat, email, or any public forum.