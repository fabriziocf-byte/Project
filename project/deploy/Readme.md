# Deployment Report — Login Anomaly Detection

## 0. Summary
*In progress — final summary to be completed after evaluation and benchmark runs.*

## 1. Who uses it, when, and through which route
- **Stakeholder:** Tier 1 SOC Analysts & SOC Team Lead.
- **Decision moment:** Real-time authentication triage and scheduled daily security audits.
- **Routes:** Scheduled batch scoring (`serving.py`) + REST API (`api.py`) for SIEM/SOAR integration.

## 2. The serving contract
- **Inputs:** `country`, `device_type`, `operating_system`, `browser`, `login_success`, `failed_attempts`, `vpn_used`, `new_device`, `risk_score`.
- **Output:** Binary alert (`anomaly`: 0 or 1) and anomaly probability score.

## 3. Files and how to run them
- `serving.py`: Shared prediction contract, validation, and batch job runner.
- `api.py`: FastAPI REST endpoint.
- `model_card.json`: Model metadata, threshold, and environment versions.

## 4. Proof that it works
*In progress — sample request outputs and error handling checks.*

## 5. Security and data protection
- API authentication via environment variable (`API_KEY`), never hardcoded.
- Telemetry minimization and GDPR compliance.

## 6. Cloud and cost
*In progress — monthly pricing calculator comparison.*

## 7. The architecture, updated
*In progress — updated system architecture diagram.*

## 8. Limits and what the stakeholder should know
*In progress — operational thresholds, failure fallback, and monitoring plan.*

## 9. References
- Kaggle. (n.d.). *Login Anomaly Dataset* [Dataset]. Kaggle.
