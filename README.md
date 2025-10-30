# Beat Analyzer MVP

A simple FastAPI backend that analyzes uploaded beats and provides basic mixing/mastering feedback.

## How to Deploy (Simple Steps)

1. Go to [https://render.com](https://render.com)
2. Create a free account and click **New → Web Service**.
3. Upload this project (ZIP or GitHub repo).
4. Set the **Start Command** to:
   ```
   uvicorn beat_analyzer:app --host 0.0.0.0 --port $PORT
   ```
5. Click **Deploy** — after build, your backend will be live!

## Local Test (optional)
```bash
pip install -r requirements.txt
uvicorn beat_analyzer:app --reload --host 0.0.0.0 --port 8000
```
Visit http://localhost:8000/docs to test.
