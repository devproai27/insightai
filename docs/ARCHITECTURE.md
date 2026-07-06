# InsightAI Architecture

## Overview

InsightAI is a full-stack analytics platform that connects data ingestion, machine learning, and interactive visualization in a single product. The architecture follows a classic three-tier pattern with an async ML worker layer.

```
React SPA  →  FastAPI Gateway  →  Services  →  PostgreSQL / Redis / S3
                    ↓
              Celery Workers (ML training & inference)
```

## Components

### Frontend (ReactJS)

- **Dashboard module** — KPI widgets, time-series charts (Recharts), filter panels
- **Model Hub** — Train, compare, and deploy ML models with performance charts
- **Insight Feed** — AI-generated cards ranked by business impact
- **NL Query bar** — Natural language to SQL with result tables
- **Alert manager** — Rule builder and notification history

State management via TanStack Query for server cache; WebSocket hook for live metric streams.

### Backend (Python / FastAPI)

| Service           | Responsibility                                      |
|-------------------|-----------------------------------------------------|
| `auth`            | JWT issue/refresh, RBAC middleware                  |
| `analytics`       | SQL query execution, aggregations, exports          |
| `ml_service`      | Training job dispatch, inference, model registry    |
| `insight_engine`  | NL→SQL, summarization, recommendation rules         |
| `alert_service`   | Threshold evaluation, webhook/email delivery        |

Long-running ML jobs are queued to Celery workers. Workers load datasets from PostgreSQL, train with scikit-learn/TensorFlow, and persist artifacts to S3-compatible storage.

### Database (PostgreSQL)

- **Core tables** — `users`, `datasets`, `ml_models`, `predictions`, `insights`, `dashboards`, `alerts`
- **TimescaleDB** — Hypertable on `metrics(timestamp, dataset_id, value)` with continuous aggregates
- **pgvector** — Embedding storage for semantic search over insights and documentation
- **Redis** — Session cache, query result cache, Celery broker

Row-level security policies enforce tenant isolation in multi-tenant deployments.

## ML Pipeline

```
Dataset import
    → Schema validation & profiling
    → Feature engineering (Celery)
    → Train / test split
    → Model fit (algorithm selected by task type)
    → Cross-validation & metric logging
    → Model registry (version, metrics, artifact path)
    → Scheduled retraining (cron)
    → Batch or real-time inference
    → Predictions table + WebSocket push
```

### Model Selection Logic

| Task detected      | Default algorithm        |
|--------------------|--------------------------|
| Time series        | Prophet + ARIMA ensemble   |
| Binary classification | XGBoost               |
| Multi-class        | Random Forest            |
| Clustering         | K-Means (+ DBSCAN refine)|
| Anomaly detection  | Isolation Forest         |

## API Design

RESTful JSON API under `/api/v1/` with OpenAPI 3.1 documentation. WebSocket endpoint `/ws/live-metrics` streams metric updates for connected dashboard clients.

Authentication: Bearer JWT in `Authorization` header. Refresh tokens stored httpOnly.

## Deployment

```yaml
# docker-compose.yml services
services:
  frontend:    # nginx + React build
  api:         # uvicorn FastAPI
  worker:      # Celery ML workers
  postgres:    # PostgreSQL 16 + TimescaleDB
  redis:       # Cache & broker
```

CI/CD via GitHub Actions: lint → test → build images → deploy to staging/production.

## Security

- TLS termination at reverse proxy
- Secrets via environment variables / vault
- Audit log on all data mutations
- PII column masking in query results for Viewer role
