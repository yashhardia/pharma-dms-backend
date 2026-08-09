# Fix: Login 500 / `getaddrinfo EAI_AGAIN base`

## What the error means

- **`getaddrinfo EAI_AGAIN`** – DNS lookup failed.
- **`hostname: 'base'`** – the app is trying to connect to a host named `"base"`, which is not a real server.

So the **DATABASE_URL** (or DB host) used in Cloud Run is wrong. Often the secret was created with a placeholder or an incomplete URL, so the host is literally `"base"` (e.g. from “data**base**” or a bad URL).

---

## Fix: Set the correct DATABASE_URL in Secret Manager

Use your **real** Postgres URL (e.g. Aiven). Example format:

```text
postgres://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
```

Example (replace with your actual values):

```text
postgres://avnadmin:YOUR_PASSWORD@YOUR_AIVEN_HOST.aivencloud.com:26422/pharma_dms?sslmode=require
```

### Option A – Create a new version of the secret

```bash
# Use your real Aiven URL (no spaces, one line)
echo -n "postgres://avnadmin:AVNS_xxxx@YOUR_AIVEN_HOST.aivencloud.com:26422/pharma_dms?sslmode=require" | ^
  gcloud secrets versions add DATABASE_URL --data-file=- --project=YOUR_PROJECT_ID
```

Cloud Run will use `DATABASE_URL:latest`, so the next request will pick this up (or deploy a new revision to be sure).

### Option B – Recreate the secret

If the secret was created with the wrong value:

```bash
# Delete the old version or create a new secret name, then:
gcloud secrets create DATABASE_URL --data-file=- --project=YOUR_PROJECT_ID
# Paste the full postgres URL and press Ctrl+Z then Enter (Windows) or Ctrl+D (Linux/Mac)
# Or use echo -n "FULL_URL" | gcloud secrets create DATABASE_URL --data-file=- ...
```

Then redeploy **dms-backend** so it uses the new secret.

---

## Check the current secret value (without revealing the password)

```bash
gcloud secrets versions access latest --secret=DATABASE_URL --project=YOUR_PROJECT_ID
```

Confirm the output is a single line and the **host** (between `@` and `:`) is your Aiven host (e.g. `YOUR_AIVEN_HOST.aivencloud.com`), not `base` or empty.

---

## After updating

Redeploy the Cloud Run service (or wait for the next deploy). Login should then use the correct database and the error should stop.
