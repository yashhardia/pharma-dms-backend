# Document Editor (Syncfusion) – 404 / proxy setup

## How it works

- Frontend calls **dms-backend**: `POST /api/document-editor/Import` (and other document-editor paths).
- **dms-backend** proxies these to the **Syncfusion Word Processor** service:  
  `/api/document-editor/*` → `DOCUMENT_EDITOR_SERVICE_URL/api/documenteditor/*`
- Example:  
  `https://dms-backend-xxx.run.app/api/document-editor/Import`  
  → `https://dms-word-processor-xxx.run.app/api/documenteditor/Import`

## If you get 404 on `/api/document-editor/Import`

### 1. Check backend response

After the latest deploy:

- **503** with body like `"Document editor not configured"`  
  → **DOCUMENT_EDITOR_SERVICE_URL** is not set (or invalid) on **dms-backend**.  
  **Fix:** Set the secret/env to the Syncfusion service URL and redeploy (see below).

- **404**  
  → Proxy is mounted; the 404 is coming from the **Syncfusion** service (dms-word-processor).  
  **Fix:** Check dms-word-processor (see step 2).

### 2. Set DOCUMENT_EDITOR_SERVICE_URL on dms-backend

In **Cloud Run → dms-backend** (or in Secret Manager and then deploy):

- **Variable / secret name:** `DOCUMENT_EDITOR_SERVICE_URL`
- **Value:** Syncfusion service URL **with no trailing slash**, e.g.  
  `https://dms-word-processor-xxxxx.asia-southeast1.run.app`

Redeploy **dms-backend** so the new value is used. On startup you should see in logs:  
`[App] Syncfusion proxy mounted: /api/document-editor -> https://dms-word-processor-...`

### 3. If you still get 404 (proxy is mounted)

Then the request is reaching **dms-word-processor** and that service is returning 404. Check:

- **Cloud Run → dms-word-processor → Logs:** confirm requests are received and what path they use.
- **Scaling:** if **Min instances: 0**, the first request after idle can hit a cold start; consider **Min instances: 1** for testing or add retry in the client.
- **Path:** Syncfusion Word Processor Server expects paths like `/api/documenteditor/Import`. The backend proxy sends exactly that path; if the Syncfusion image uses a different base path, the service may need different configuration or a custom image.

### 4. Test Syncfusion directly

```bash
curl -i -X POST "https://dms-word-processor-xxxxx.asia-southeast1.run.app/api/documenteditor/Import" \
  -H "Content-Type: multipart/form-data" \
  -F "files=@test.docx"
```

- If this returns **404**, the problem is in **dms-word-processor** (path, image, or config).
- If this returns **200** (or another non-404), the backend proxy or path mapping may need to be aligned with this URL.
