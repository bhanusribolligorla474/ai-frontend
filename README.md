# AI Resume — Frontend

React 18 + Vite, multi-page (react-router-dom), talks to the FastAPI backend.

## Local setup

```bash
npm install
cp .env.example .env   # set VITE_API_BASE_URL
npm run dev
```

Runs at http://localhost:5173

## Structure

```
src/
  api/client.js        # fetch wrapper for backend REST API
  components/           # Navbar, ResumeCard
  pages/                 # Home, ResumeList, ResumeCreate, ResumeDetail
  styles/index.css       # global styles
  App.jsx                 # routes
  main.jsx                 # entrypoint, BrowserRouter
```

## Deploying to Azure

Two common options:

**Option A — Azure Static Web Apps (recommended for a Vite SPA)**
```bash
npm run build   # outputs dist/
```
Deploy `dist/` via the Azure Static Web Apps GitHub Actions workflow, or `swa deploy` with the Azure Static Web Apps CLI. Set `VITE_API_BASE_URL` as a build-time environment variable pointing to your deployed backend URL.

**Option B — Container on Azure App Service**
Use the included `Dockerfile` (multi-stage build → nginx) — build, push to Azure Container Registry, deploy to App Service for Containers.

Either way, make sure the backend's `CORS_ORIGINS` includes this frontend's deployed URL.
