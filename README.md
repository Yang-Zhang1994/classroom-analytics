# Classroom Analytics Lab

Python **pandas** reporting + **FastAPI** analytics APIs + a small dashboard UI.
Sample CSV mirrors BC PhysEd–style classroom progress (modules, scores, coins).

Standalone portfolio lab (not part of GrainMart / ecommerce). Related student app:
[bc-physed.vercel.app](https://bc-physed.vercel.app).

## Local

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python3 scripts/report_progress.py
uvicorn api.main:app --reload --port 8000
```

### API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Liveness |
| GET | `/api/summary` | Class-level KPIs |
| GET | `/api/by-module` | Completion by module |
| GET | `/api/students` | Per-student rollup |

## Azure

```bash
bash scripts/azure-deploy.sh
```

Pipeline smoke: `azure-pipelines-analytics.yml`
