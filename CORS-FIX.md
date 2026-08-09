# Fix: "No 'Access-Control-Allow-Origin' header" from Cloud Run

## Why this happens

1. The browser sends a **preflight OPTIONS** request to your API (no cookies, no auth header).
2. If **dms-backend** on Cloud Run is set to **"Require authentication"**, Cloud Run returns **403** **before** the request reaches your Node app.
3. That 403 response has **no CORS headers**, so the browser reports: *"Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header"*.
4. Your app’s CORS code (and `CORS_ORIGIN` / `CLIENT_ORIGIN` secrets) never run.

So the problem is **Cloud Run blocking OPTIONS**, not your app code.

---

## Fix: Allow unauthenticated invocations

Run this once (use your project and region):

```bash
gcloud run services add-iam-policy-binding dms-backend \
  --member="allUsers" \
  --role="roles/run.invoker" \
  --region=asia-southeast1 \
  --project=YOUR_PROJECT_ID
```

This lets **anyone** call the service (including OPTIONS). Your API still enforces auth with JWT on protected routes; only the **gateway** must allow the request to reach the container.

---

## Or fix in the Console

1. Open [Cloud Run](https://console.cloud.google.com/run) → select **dms-backend**.
2. Click **Manage traffic** (or **Edit & deploy new revision**).
3. Open the **Security** (or **Authentication**) tab.
4. Set **"Allow unauthenticated invocations"** to **Allow all**.
5. Save / deploy.

---

## Verify

After the change, run:

```bash
curl -i -X OPTIONS "https://dms-backend-xxxxx.asia-southeast1.run.app/api/auth/login" -H "Origin: https://your-domain.com"
```

You should see:

- **HTTP/2 204** (or 200)
- Header: `Access-Control-Allow-Origin: https://your-domain.com`

If you still get **403**, unauthenticated access is not enabled for the service.
