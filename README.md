# aws-github-actions-complete

An Emergent.sh full-stack scaffold (FastAPI + Motor/MongoDB backend, Create React App frontend). The frontend `App.js` is the stock Emergent template ("Building something incredible ~!"); the backend `server.py` is the stock FastAPI starter with a `/api` router. `boto3` is in the requirements, but there is no AWS or GitHub Actions code anywhere in the repo despite the repository name.

## What's inside

- `backend/` — FastAPI starter (`server.py`), full requirements list (`fastapi`, `motor`, `pydantic`, `boto3`, `pyjwt`, `bcrypt`, `pytest`, lint/type tooling)
- `frontend/` — stock CRA app with shadcn/ui components and an emergent health-check webpack plugin
- `.emergent/emergent.yml` — job metadata showing it was generated 2026-06-25

## Run

- Backend: `uvicorn server:app` from `backend/` (requires `MONGO_URL` and `DB_NAME` env vars)
- Frontend: `npm start` from `frontend/` (requires `REACT_APP_BACKEND_URL`)

## Status

Unfilled scaffold. No application logic beyond the generator's templates; the AWS/GitHub-Actions functionality the name promises is not present.
