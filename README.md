# TubeDrop

TubeDrop is the web interface and media-processing backend in this repository. The frontend provides a URL and format selection flow; the FastAPI service uses yt-dlp and FFmpeg to process supported media. Use it only for content you have permission to download or convert.

## Run the local stack

With Docker and Docker Compose installed, run this from the repository root:

```bash
docker compose up --build
```

- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend readiness: [http://localhost:8000/api/health](http://localhost:8000/api/health)

Stop both services with `docker compose down`. These are local development defaults, not a public deployment configuration.

## Run the services separately

Install Python, FFmpeg and a Node.js release supported by the frontend. In `backend/`, create and activate a virtual environment, then run:

```bash
python -m pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

In a second terminal, open `frontend/`, follow its [environment example](frontend/.env.example), and run:

```bash
npm ci
npm run dev
```

The browser-facing API base is `NEXT_PUBLIC_API_BASE_URL`. The backend's [environment example](backend/.env.example) describes server settings. Supported formats and availability depend on the upstream media; listed formats are not a guarantee. In `frontend/`, use `npm run lint`, `npm run typecheck` and `npm run build` to check changes.
