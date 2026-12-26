# VeriLingo

VeriLingo is a FastAPI-based claim-verification project.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Open http://127.0.0.1:8000/ for the health message and http://127.0.0.1:8000/docs for the interactive API documentation.

## Deploy

Push this folder's contents to a GitHub repository, then create a Render Web Service connected to that repository. Use:

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

The included `render.yaml` provides the same basic configuration.

## Current implementation note

The `/verify` endpoint in `main.py` currently uses exact claim matching against `data/evidence.json`. The embedding retrieval and verifier modules are separate scripts and are not yet wired into this API endpoint.
