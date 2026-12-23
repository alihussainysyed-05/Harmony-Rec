# HarmonyRec

HarmonyRec is a music therapy and recommendation app with a React frontend and a FastAPI backend. It offers mood-based music recommendations, user profiles, listening history, and journal features.

## Run locally

Install the backend and frontend dependencies:

```powershell
python -m pip install -r backend/requirements.txt
npm --prefix frontend install
```

In one terminal, start the API:

```powershell
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

In another terminal, start the frontend:

```powershell
npm run dev
```

Set `JWT_SECRET_KEY` in your environment for a stable signing key. If it is unset, the backend generates a secure process-local key; tokens will stop working when the backend restarts. The Render configuration generates this value automatically. Never commit `.env` files or real credentials.
