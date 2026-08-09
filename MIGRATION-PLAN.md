# DMS Migration Plan: Frontend (Hostinger) + Backend (GCloud) + Auto Deployment

This document outlines the complete migration plan for the Pharma Document Management System (DMS): React frontend on Hostinger, backend on Google Cloud, one Docker image, database on Aivon Cloud, with auto deployment from GitHub.

---

## Architecture Overview

| Component        | Hosting        | Repo        | Notes                          |
|-----------------|----------------|------------|---------------------------------|
| Frontend (React)| Hostinger      | GitHub (frontend repo) | Static build (Vite); `VITE_API_URL` → backend |
| Backend (API)   | Google Cloud   | GitHub (backend repo)  | Run as Docker container; **region: Singapore** (`asia-southeast1`) |
| **Syncfusion Word Processor** | Google Cloud (Cloud Run) | — | DOCX→SFDT for Document Editor; **region: Singapore** (`asia-southeast1`). Backend calls it via `DOCUMENT_EDITOR_SERVICE_URL`. |
| Database        | Aivon Cloud    | —          | Already deployed                |
| CI/CD           | GitHub Actions + GCloud | Both repos | Auto deploy on push             |

---

## Part 1: Google Cloud Services Required

Use these GCloud services for backend + Docker + auto deployment:

| # | Service | Purpose |
|---|---------|--------|
| 1 | **Cloud Run** | Run your backend Docker container (serverless, auto-scaling). Primary hosting for the API. |
| 2 | **Artifact Registry** | Store Docker images built from your backend repo. Required for Cloud Run. |
| 3 | **Cloud Build** | Build Docker image from GitHub and push to Artifact Registry; optionally deploy to Cloud Run (for auto deployment). |
| 4 | **Secret Manager** | Store DB connection string, API keys, JWT secrets, etc. (no secrets in code or env files in repo). |
| 5 | **Cloud IAM** | Service accounts and permissions for Cloud Build → Artifact Registry → Cloud Run, and for GitHub (Workload Identity or key). |
| 6 | **VPC / Networking** (optional) | If your DB on Aivon is only reachable via private network, use VPC Connector or Private Google Access; otherwise public HTTPS to Aivon is enough. |

**Minimum for “backend in Docker + auto deploy”:**

- **Cloud Run** (run container)
- **Artifact Registry** (store image)
- **Cloud Build** (build from GitHub + deploy)
- **Secret Manager** (DB URL and app secrets)

---

## Part 2: Step-by-Step Migration Plan

### Phase 1: Prerequisites & Accounts

1. **Google Cloud**
   - Create or select a GCP project.
   - Enable billing (required for Cloud Run, Cloud Build, Artifact Registry).
   - Install [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) and run `gcloud auth login` and `gcloud config set project YOUR_PROJECT_ID`.

2. **Hostinger**
   - Have a Hostinger account and (recommended) a domain or subdomain for the frontend (e.g. `app.yourdomain.com` or `dms.yourdomain.com`).

3. **GitHub**
   - Frontend and backend code in **separate** repositories (already done).
   - Decide branch for production (e.g. `main`). Auto deployment will trigger on push to this branch.

4. **Aivon Cloud DB**
   - Note DB host, port, database name, user, password.
   - Ensure the DB is reachable from the internet (or plan VPC/private connectivity if you use GCP VPC later). Whitelist GCloud IPs or use “allow all” for testing, then restrict.

---

### Phase 2: Backend – Docker & Google Cloud

#### Step 2.1 – Dockerize the backend (if not already)

- In the **backend repo**:
  - Add a `Dockerfile` at repo root that:
    - Uses a Node (or your runtime) image.
    - Copies app code, installs dependencies, and runs the API server (e.g. `node server.js` or `npm start`).
    - Exposes the port your app listens on (e.g. `4000`).
  - Add a `.dockerignore` (e.g. `node_modules`, `.env`, `.git`).
- Ensure the app reads configuration from **environment variables** (e.g. `DATABASE_URL`, `PORT`, `JWT_SECRET`). Cloud Run will inject these from Secret Manager or env vars.

#### Step 2.2 – Enable GCP APIs

```bash
gcloud services enable run.googleapis.com
gcloud services enable artifactregistry.googleapis.com
gcloud services enable cloudbuild.googleapis.com
gcloud services enable secretmanager.googleapis.com
```

#### Step 2.3 – Create Artifact Registry repository

```bash
gcloud artifacts repositories create dms-backend \
  --repository-format=docker \
  --location=asia-southeast1 \
  --description="DMS backend Docker images"
```

**Region:** Use **Singapore** (`asia-southeast1`) for Artifact Registry and Cloud Run.

#### Step 2.4 – Store secrets in Secret Manager

- Create secrets for DB URL and any other sensitive config (e.g. JWT secret):

```bash
# Example (replace values with your real ones)
echo -n "postgresql://user:password@aivon-host:5432/dbname" | \
  gcloud secrets create DATABASE_URL --data-file=-

echo -n "your-jwt-secret" | \
  gcloud secrets create JWT_SECRET --data-file=-
```

- Your backend should read `process.env.DATABASE_URL` and `process.env.JWT_SECRET` (or equivalent).

#### Step 2.5 – Deploy Syncfusion Word Processor Server (Cloud Run)

You already have **`docker-compose.syncfusion.yml`** in the backend repo (image: `syncfusion/word-processor-server:latest`, port 6002, `SYNCFUSION_LICENSE_KEY`). Deploy that **same container** as a second Cloud Run service in Singapore so the backend can call it in production.

**2.5.1 – Store Syncfusion license in Secret Manager**

```bash
# Replace with your Syncfusion license key (trial works for evaluation)
echo -n "YOUR_SYNCFUSION_LICENSE_KEY" | \
  gcloud secrets create SYNCFUSION_LICENSE_KEY --data-file=-
```

**2.5.1b – Grant Cloud Run access to the secret**

Cloud Run uses the default compute service account. It must have **Secret Manager Secret Accessor** so the container can read `SYNCFUSION_LICENSE_KEY`:

```bash
# Replace PROJECT_ID with your GCP project ID (e.g. YOUR_PROJECT_ID)
PROJECT_ID=YOUR_PROJECT_ID
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')

gcloud secrets add-iam-policy-binding SYNCFUSION_LICENSE_KEY \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor" \
  --project=$PROJECT_ID
```

Or grant at project level (all secrets):  
`gcloud projects add-iam-policy-binding PROJECT_ID --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" --role="roles/secretmanager.secretAccessor"`

**2.5.2 – Deploy the Syncfusion container to Cloud Run**

Use the same image as in `docker-compose.syncfusion.yml`: `syncfusion/word-processor-server:latest` (Docker Hub). The container listens on **port 80** (not Cloud Run’s default 8080), so set `--port=80`. Deploy in the same region as the backend (`asia-southeast1`):

```bash
# Deploy Syncfusion Word Processor Server (Singapore)
gcloud run deploy dms-word-processor \
  --image=docker.io/syncfusion/word-processor-server:latest \
  --region=asia-southeast1 \
  --platform=managed \
  --port=80 \
  --allow-unauthenticated \
  --set-secrets=SYNCFUSION_LICENSE_KEY=SYNCFUSION_LICENSE_KEY:latest
```

- After deploy, note the **Syncfusion service URL** (e.g. `https://dms-word-processor-xxxxx-asia-southeast1.run.app`). The backend expects the **base URL with no trailing slash** (the backend proxies to `/api/documenteditor`).

**2.5.3 – Point the backend at the Syncfusion service**

Set the backend’s `DOCUMENT_EDITOR_SERVICE_URL` to this URL (see Step 2.6 `cloudbuild.yaml` and/or Cloud Run console):

- Env var: `DOCUMENT_EDITOR_SERVICE_URL=https://dms-word-processor-xxxxx-asia-southeast1.run.app`

**Local:** Run the existing `docker-compose.syncfusion.yml` for local dev: `docker-compose -f docker-compose.syncfusion.yml up -d` → API at `http://localhost:6002/api/documenteditor`. Production uses the Cloud Run URL for `DOCUMENT_EDITOR_SERVICE_URL`.

#### Step 2.6 – Connect GitHub to Cloud Build (for auto deployment)

- In GCP Console: **Cloud Build → Triggers**.
- **Create trigger**:
  - Name: e.g. `dms-backend-deploy`.
  - Event: **Push to a branch**.
  - Source: connect your GitHub account, select the **backend** repo.
  - Branch: `^main$` (or your production branch).
  - Configuration: **Cloud Build configuration file**.
  - Location: `/cloudbuild.yaml` in repo root (you will add this file in the backend repo).
- Ensure **Syncfusion Word Processor** is already deployed (Step 2.5) so you have `DOCUMENT_EDITOR_SERVICE_URL` to inject into the backend.

#### Step 2.7 – Add `cloudbuild.yaml` in backend repo

Create `cloudbuild.yaml` in the **backend** repo root:

```yaml
steps:
  # Build Docker image (region: Singapore = asia-southeast1)
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'build'
      - '-t'
      - 'asia-southeast1-docker.pkg.dev/PROJECT_ID/dms-backend/backend:$COMMIT_SHA'
      - '-t'
      - 'asia-southeast1-docker.pkg.dev/PROJECT_ID/dms-backend/backend:latest'
      - '.'

  # Push to Artifact Registry
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'push'
      - 'asia-southeast1-docker.pkg.dev/PROJECT_ID/dms-backend/backend:$COMMIT_SHA'

  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'push'
      - 'asia-southeast1-docker.pkg.dev/PROJECT_ID/dms-backend/backend:latest'

  # Deploy to Cloud Run (Singapore)
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: gcloud
    args:
      - 'run'
      - 'deploy'
      - 'dms-backend'
      - '--image'
      - 'asia-southeast1-docker.pkg.dev/PROJECT_ID/dms-backend/backend:$COMMIT_SHA'
      - '--region'
      - 'asia-southeast1'
      - '--platform'
      - 'managed'
      - '--allow-unauthenticated'
      - '--set-secrets'
      - 'DATABASE_URL=DATABASE_URL:latest,JWT_SECRET=JWT_SECRET:latest'
      - '--set-env-vars'
      - 'DOCUMENT_EDITOR_SERVICE_URL=https://dms-word-processor-XXXXX-asia-southeast1.run.app'
```

Replace:

- `PROJECT_ID` – your GCP project ID.
- **Region:** Singapore – `asia-southeast1` (same as Artifact Registry).
- `DOCUMENT_EDITOR_SERVICE_URL` – replace with your **Syncfusion Word Processor** Cloud Run URL from Step 2.5 (no trailing slash). Or use a Cloud Build substitution / Secret Manager if you prefer.

If your backend uses different env/secret names, change the `--set-secrets` mapping. For more env vars, add more `--set-env-vars` or additional `--set-secrets`.

#### Step 2.8 – First-time deploy (optional manual deploy)

- Either push to `main` and let the trigger run, or run a one-off build:

```bash
cd /path/to/backend-repo
gcloud builds submit --config=cloudbuild.yaml .
```

- After deploy, note the **Cloud Run URL** (e.g. `https://dms-backend-xxxxx-asia-southeast1.run.app`). This is your backend base URL.

#### Step 2.9 – CORS

The backend reads **`CORS_ORIGIN`** from the environment. Set it to your frontend URL so the browser allows API requests from that origin.

**Option A – Secret Manager (recommended for production)**

```bash
# Replace with your actual frontend URL (no trailing slash)
echo -n "https://app.yourdomain.com" | gcloud secrets create CORS_ORIGIN --data-file=-
```

Grant the Cloud Run service account access to the secret (same as Step 2.5.1b), then add to `cloudbuild.yaml` in the deploy step:

`CORS_ORIGIN=CORS_ORIGIN:latest` in the `--set-secrets` list.

**Option B – Env var in Cloud Run console**

In **Cloud Run → dms-backend → Edit & deploy new revision → Variables & secrets**, add:

| Name        | Value                     |
|------------|----------------------------|
| CORS_ORIGIN | `https://app.yourdomain.com` |

Use your real Hostinger/frontend URL (e.g. `https://dms.yourdomain.com`). No trailing slash.

**Behavior:** If `CORS_ORIGIN` is set, the backend allows only that origin. If empty (e.g. local dev), CORS allows all origins.

**Critical – Cloud Run must allow unauthenticated invocations:**  
The browser sends the CORS preflight (OPTIONS) **without** any auth headers. If the Cloud Run service is set to **"Require authentication"**, Cloud Run returns **403** before the request reaches your app, so no CORS headers are ever sent and you see "No 'Access-Control-Allow-Origin' header".  

- Ensure **dms-backend** (and **dms-word-processor** if the frontend calls it) is **"Allow unauthenticated invocations"** in: **Cloud Run → service → Security → Allow unauthenticated invocations**.  
- Your app still enforces auth with JWT on protected routes; only the gateway must allow the request to reach the container.

---

### Phase 3: Frontend – Hostinger + env for backend URL

#### Step 3.1 – Build with production API URL

- Frontend uses `VITE_API_URL` (see `src/api/client.ts` and `.env.example`). For production:
  - Set `VITE_API_URL` to your **Cloud Run backend URL** (no trailing slash), e.g. `https://dms-backend-xxxxx-asia-southeast1.run.app`.
- Create a production env file (do not commit real URLs if they are secret; for API base URL it’s usually fine):
  - Example: `.env.production` with `VITE_API_URL=https://dms-backend-xxxxx-asia-southeast1.run.app`.
- Build:

```bash
npm ci
npm run build
```

- Output is in `dist/` (Vite default).

#### Step 3.2 – Deploy to Hostinger

- **Option A – Shared hosting (e.g. hPanel):**
  - Upload contents of `dist/` to the public folder (e.g. `public_html`) via File Manager or FTP.
  - Configure the domain/subdomain to point to that folder.
  - Ensure **SPA fallback**: if Hostinger supports “error document” or “redirect rules”, set 404 to `index.html` so client-side routing works.

- **Option B – VPS on Hostinger:**
  - Install Node (or use a static server). Serve the `dist/` folder with Nginx (or similar) and set SPA fallback (try_files → index.html).

#### Step 3.3 – Auto deployment for frontend (Hostinger)

- Hostinger does not have a built-in “GitHub push → deploy” like Cloud Run. Use **GitHub Actions** to build and then deploy:
  - **Build:** checkout repo, `npm ci`, `npm run build` with `VITE_API_URL` set in the workflow (as repo secret or env).
  - **Deploy:** use FTP/SFTP (e.g. `SamKirkland/FTP-Deploy-Action`) or Hostinger’s deployment method (e.g. SSH if available) to upload `dist/` to the server.
- Add a workflow under `.github/workflows/` in the **frontend** repo (e.g. `deploy-hostinger.yml`) that runs on push to `main`, builds, and deploys `dist/` to Hostinger.

---

### Phase 4: Auto Deployment Summary

| Repo     | On push to `main` | How |
|----------|--------------------|-----|
| Backend  | Build Docker image → push to Artifact Registry → deploy to Cloud Run | GCP **Cloud Build** trigger (using `cloudbuild.yaml` in backend repo) |
| Frontend | Build Vite app with `VITE_API_URL` → upload `dist/` to Hostinger | **GitHub Actions** (e.g. FTP/SFTP or SSH to Hostinger) |

---

### Phase 5: Post-Migration Checklist

- [ ] Backend health: `GET https://YOUR_CLOUD_RUN_URL/api/health` returns 200.
- [ ] Frontend loads on Hostinger URL and all API calls go to Cloud Run (check browser Network tab; base URL should be `VITE_API_URL`).
- [ ] Login and critical flows work (DB on Aivon is used by backend).
- [ ] CORS: no block from browser; backend allows frontend origin. If preflight fails, see **CORS troubleshooting** below.
- [ ] Secrets: no DB or JWT secrets in GitHub or in frontend build.
- [ ] Document editor / file endpoints: backend uses `DOCUMENT_EDITOR_SERVICE_URL` (Syncfusion Word Processor Cloud Run URL); frontend calls backend, which proxies to Syncfusion. Confirm Document Editor works end-to-end.
- [ ] **File storage:** On Cloud Run, the filesystem is ephemeral. For persistent `uploads/templates` and `uploads/documents`, mount a **GCS bucket** and set `FILE_STORAGE_PATH` to the mount path. See **FILE-STORAGE-SERVER.md** in the backend repo.
- [ ] Optional: custom domain for Cloud Run and SSL (GCloud-managed cert); optional CDN in front of Hostinger if needed.

---

### File storage on Cloud Run

Locally, uploads go to `uploads/templates` and `uploads/documents`. On Cloud Run that directory is **ephemeral** (lost on restart). To keep templates and documents on the server:

1. Create a **Cloud Storage** bucket in the same project.
2. **Mount the bucket** as a volume on the **dms-backend** Cloud Run service (e.g. mount path `/mnt/uploads`). Cloud Run supports this with Gen2 execution environment.
3. Set env **FILE_STORAGE_PATH** = `/mnt/uploads` (or the mount path you chose).

Step-by-step commands and console instructions: see **FILE-STORAGE-SERVER.md** in the backend repo.

---

### CORS troubleshooting (“No 'Access-Control-Allow-Origin' header”)

1. **Cloud Run blocking OPTIONS (most common)**  
   Preflight OPTIONS requests have no auth header. If the service uses **Require authentication**, Cloud Run returns 403 before your app runs, so no CORS headers are sent.  
   **Fix:** Cloud Run → **dms-backend** → **Edit & deploy new revision** → **Security** → set **Allow unauthenticated invocations** to **Allow all**. Redeploy. Your API still protects routes with JWT.

2. **Wrong or missing CORS_ORIGIN**  
   Set the Secret Manager (or env) value to exactly `https://your-domain.com` (no trailing slash, no spaces/newlines). Redeploy so the new secret is used.

3. **Old revision still serving**  
   Redeploy the backend (push to trigger Cloud Build or deploy from the console) so the revision with the latest CORS middleware is live.

4. **Verify from server**  
   `curl -i -X OPTIONS "https://dms-backend-xxxxx.asia-southeast1.run.app/api/auth/login" -H "Origin: https://your-domain.com"`  
   Response should be **204** with header `Access-Control-Allow-Origin: https://your-domain.com`. If you get **403**, unauthenticated access is still disabled.

---

## Part 3: GCloud Services Quick Reference

| Service | When to use |
|---------|-------------|
| **Cloud Run** | Run the backend Docker image and the Syncfusion Word Processor container; auto-scale, pay per request. |
| **Artifact Registry** | Store and version Docker images used by Cloud Run. |
| **Cloud Build** | Build from GitHub and deploy to Cloud Run (and push images to Artifact Registry). |
| **Secret Manager** | Store `DATABASE_URL`, `JWT_SECRET`, and other secrets; inject into Cloud Run. |
| **IAM** | Grant Cloud Build permission to push images and deploy; restrict who can change secrets. |
| **VPC** | Only if you need private connectivity to Aivon or other private resources. |

---

## Part 4: Estimated Order of Tasks

1. Dockerize backend and test locally.
2. Create GCP project, enable APIs, create Artifact Registry repo.
3. Store secrets in Secret Manager (DB, JWT, Syncfusion license); wire backend to use env vars.
4. Deploy Syncfusion Word Processor Server to Cloud Run (Singapore); note its URL and set `DOCUMENT_EDITOR_SERVICE_URL` for the backend.
5. Add `cloudbuild.yaml` to backend repo; create Cloud Build trigger; deploy once and get Cloud Run URL.
6. Set CORS on backend to frontend origin.
7. In frontend, set `VITE_API_URL` to Cloud Run URL; build and deploy to Hostinger manually once.
8. Add GitHub Actions workflow for frontend to auto deploy to Hostinger.
9. Test end-to-end (including Document Editor → Syncfusion) and then rely on auto deployment for both repos.

This gives you a complete migration path with all required GCloud services and a step-by-step plan for frontend (Hostinger), backend (GCloud Docker on Cloud Run), and auto deployment from GitHub.

---

## Appendix: Example GitHub Actions workflow (Frontend → Hostinger)

Create `.github/workflows/deploy-hostinger.yml` in the **frontend** repo. Replace placeholders with your values and add repo secrets in GitHub (Settings → Secrets and variables → Actions).

```yaml
name: Deploy Frontend to Hostinger

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install and build
        run: |
          npm ci
          npm run build
        env:
          VITE_API_URL: ${{ secrets.VITE_API_URL }}

      - name: Deploy to Hostinger via FTP
        uses: SamKirkland/FTP-Deploy-Action@v4.3.5
        with:
          server: ${{ secrets.FTP_SERVER }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          local-dir: ./dist/
```

**GitHub repo secrets to add:**

- `VITE_API_URL` – your Cloud Run backend URL (e.g. `https://dms-backend-xxxxx.run.app`).
- `FTP_SERVER` – Hostinger FTP host (e.g. `ftp.yourdomain.com`).
- `FTP_USERNAME` – FTP user.
- `FTP_PASSWORD` – FTP password.

If Hostinger gives you SFTP/SSH instead of FTP, use an SSH deploy action and the same build step; only the deploy step changes.
