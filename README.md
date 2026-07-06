# InsightAI

**AI-powered analytics and insights platform** — transform raw data into actionable intelligence with machine learning, real-time dashboards, and natural-language queries.

## Tech Stack

| Layer      | Technology                                      |
|------------|-------------------------------------------------|
| Frontend   | ReactJS, TypeScript, Recharts, Tailwind CSS     |
| Backend    | Python, FastAPI, Celery, Pydantic               |
| Database   | PostgreSQL, TimescaleDB, Redis, pgvector        |
| ML / AI    | Scikit-learn, TensorFlow, Prophet, spaCy        |

## Project Presentation

Open the interactive slide deck in your browser:

```bash
# From the repo root
open presentation/index.html   # macOS
xdg-open presentation/index.html   # Linux
start presentation/index.html   # Windows
```

Or serve it locally:

```bash
cd presentation && python -m http.server 8080
# Visit http://localhost:8080
```

**Navigation:** Arrow keys, Space (next), or Prev/Next buttons.

### Slide Overview

1. Title — Platform introduction
2. Problem — Data overload and fragmented tooling
3. Solution — InsightAI value proposition
4. Features — Dashboards, ML Hub, NL queries, alerts
5. Tech Stack — Python, React, PostgreSQL ecosystem
6. Architecture — System diagram and service layers
7. ML Models — Five built-in models with metrics
8. Database — PostgreSQL schema design
9. API — REST endpoint reference
10. Dashboard — UI mockup preview
11. Data Pipeline — Ingestion through insight generation
12. Security — Auth, encryption, ML governance
13. Roadmap — Product phases
14. Getting Started — Docker and local dev setup
15. Thank You — Contact and resources

## Documentation

- [Architecture Overview](docs/ARCHITECTURE.md) — System design, services, and data flow
- [Contributing](CONTRIBUTING.md) — Development setup and guidelines

## Quick Start

```bash
# Clone and start with Docker
git clone https://github.com/org/insightai.git
cd insightai
docker compose up -d
```

| Service   | URL                        |
|-----------|----------------------------|
| Frontend  | http://localhost:3000      |
| API Docs  | http://localhost:8000/docs |
| PostgreSQL| localhost:5432             |

## ML Models

| Model              | Type           | Use Case                    |
|--------------------|----------------|-----------------------------|
| RevenueForecaster  | Time Series    | Sales & revenue prediction  |
| ChurnPredictor     | Classification | Customer retention risk     |
| AnomalyDetector    | Unsupervised   | Real-time metric anomalies  |
| SegmentClusterer   | Clustering     | Customer segmentation       |
| DemandForecaster   | Regression     | Inventory planning          |

## License

MIT License — see [LICENSE](LICENSE) for details.
