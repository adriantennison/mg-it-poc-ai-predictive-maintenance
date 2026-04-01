# AI Predictive Maintenance Pipeline

**MG IT Solutions — Serverless IoT Predictive Maintenance**

Turns raw IoT sensor data into actionable maintenance decisions — automatically.

## Pipeline
1. **Ingest** — IoT sensors push readings (temperature, vibration, pressure) via REST API
2. **Detect** — Statistical analysis (Z-score, IQR, rate-of-change) + AI classification
3. **Predict** — Bedrock Claude estimates failure probability and remaining useful life (RUL)
4. **Schedule** — AI-optimised maintenance windows balancing cost, uptime, and criticality
5. **Alert** — Multi-channel notifications (email, SMS, webhook) with severity routing

## Architecture
- **6 Lambda functions** (ARM64, up to 8GB)
- **Step Functions** — hourly analysis pipeline
- **4 DynamoDB tables** — sensor readings, equipment registry, predictions, maintenance schedules
- **Bedrock Claude** — anomaly classification, failure prediction, schedule optimisation
- **SNS** — multi-channel alerting
- **API Gateway** — dashboard REST API + sensor ingestion
- **CloudWatch Dashboard** — real-time operational visibility

## Target Sectors
Manufacturing, automotive, food production, industrial distribution — any business with equipment that breaks and costs money when it does.

## Cost
~£50-100/month for 50 equipment units, 1000 sensors, hourly analysis.

vs £80k+/year condition monitoring team or £500k+ unplanned downtime per incident.

## API Endpoints
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/sensors/ingest` | POST | Single sensor reading |
| `/sensors/batch` | POST | Batch sensor readings |
| `/dashboard/equipment` | GET | Equipment status overview |
| `/dashboard/predictions` | GET | Failure predictions |
| `/dashboard/schedule` | GET | Maintenance schedule |

## Deployment
```bash
sam build
sam deploy --guided --parameter-overrides AlertEmail=ops@company.com
```

---
*Built by MG IT Solutions — AI & Cloud Services, Northampton, UK*
