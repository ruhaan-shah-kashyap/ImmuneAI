# Proposed API v1
Base URL configurable, default http://localhost:8000/api/v1. JSON request/response. Frontend should use a mock adapter by default, with no network required. These routes are proposed, not deployed.

| Method | Route | Response |
|---|---|---|
| GET | /health | health fixture |
| GET | /model | model fixture |
| GET | /results | results fixture |
| GET | /samples | samples fixture |
| POST | /predict | prediction fixture |

POST /predict accepts {"sample_id":"DEMO_001"}. Only known synthetic preset IDs accepted in mock mode. No raw gene input until the exact 74-gene schema, preprocessing, model artifacts and inference semantics are verified. Mock response includes sample_id, mode, response_probability, predicted_class, model_version, is_simulated, disclaimer. All mock scores are fictional. HTTP 422 for unknown sample, 503 for unavailable backend. UI must handle errors and never silently substitute mock for real inference. Real inference is a future separately validated contract.
