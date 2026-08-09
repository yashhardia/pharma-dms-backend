# File storage on the server (Cloud Run)

Locally, uploads go to **`uploads/templates`** and **`uploads/documents`** (via `FILE_STORAGE_PATH`, default `./uploads`). On **Cloud Run the container filesystem is ephemeral**: anything written to disk is lost on restart or scale-to-zero. You need **persistent storage** for templates and documents.

---

## Option A: Google Cloud Storage bucket mounted as a volume (recommended)

Cloud Run can **mount a GCS bucket** as a directory. The app keeps using the same file paths; no code changes. Set `FILE_STORAGE_PATH` to the mount path.

### 1. Create a bucket (e.g. in the same project and region)

```bash
# Replace with your project and a unique bucket name (globally unique)
export PROJECT_ID=YOUR_PROJECT_ID
export BUCKET_NAME=pharma-dms-uploads-${PROJECT_ID}

gcloud storage buckets create gs://${BUCKET_NAME} --location=asia-southeast1 --project=${PROJECT_ID}
```

### 2. Grant the Cloud Run service account access to the bucket

```bash
# Get the Cloud Run service account (default compute SA)
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
SERVICE_ACCOUNT="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"

# Allow read/write to the bucket
gcloud storage buckets add-iam-policy-binding gs://${BUCKET_NAME} \
  --member="serviceAccount:${SERVICE_ACCOUNT}" \
  --role="roles/storage.objectAdmin" \
  --project=${PROJECT_ID}
```

### 3. Mount the bucket in Cloud Run and set FILE_STORAGE_PATH

**Using the console (after at least one deploy):**

1. **Cloud Run** → **dms-backend** → **Edit & deploy new revision**.
2. Open **Volumes** (or **Container(s)** → **Volume mounts**).
3. **Add volume** → **Cloud Storage bucket** → choose your bucket → **Mount path**: e.g. `/mnt/uploads`.
4. In **Variables & secrets**, set **FILE_STORAGE_PATH** = `/mnt/uploads`.
5. Deploy.

**Using gcloud (Gen2 execution environment required for volume mounts):**

```bash
gcloud run services update dms-backend \
  --region=asia-southeast1 \
  --project=YOUR_PROJECT_ID \
  --execution-environment=gen2 \
  --add-volume=name=uploads,type=cloud-storage,bucket=YOUR_BUCKET_NAME \
  --add-volume-mount=volume=uploads,mount-path=/mnt/uploads \
  --set-env-vars="FILE_STORAGE_PATH=/mnt/uploads"
```

Replace `YOUR_BUCKET_NAME` with the bucket you created. If the service was created without Gen2, the update may prompt or require a new revision.

### 4. Redeploy so new revisions use the volume

After the volume and env are set, new revisions will have the bucket mounted at `/mnt/uploads` and will store templates and documents there persistently.

---

## Option B: Use AWS S3 for templates (already in the app)

Templates are **optionally** uploaded to S3 when `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_S3_BUCKET_NAME` are set. The file is still written locally first; S3 is an extra copy and the DB stores `s3_bucket` / `s3_key`. Documents are **not** uploaded to S3 today.

- For **templates only**: configure S3 in Cloud Run (secrets or env) and ensure the app can reach S3. Local template files on Cloud Run are still ephemeral unless you use Option A.
- For **documents**: you’d need to extend the app to read/write documents from S3 (or GCS) when running in production; that’s a larger change.

---

## Option C: GCS or S3 in app code (future)

You could add a storage abstraction that, when a bucket is configured, writes/reads files to **Google Cloud Storage** or **S3** instead of the local filesystem. Then in Cloud Run you’d set the bucket and skip local storage. This requires code changes in `fileStorage.js`, template/document services, and controllers (e.g. stream from GCS/S3 instead of `sendFile`).

---

## Summary

| Environment | What to do |
|-------------|------------|
| **Local** | Keep `FILE_STORAGE_PATH=./uploads` (default). Templates and documents go to `uploads/templates` and `uploads/documents`. |
| **Cloud Run** | Use **Option A**: create a GCS bucket, mount it at e.g. `/mnt/uploads`, set **FILE_STORAGE_PATH=/mnt/uploads**, and deploy. No code changes; templates and documents are stored in the bucket. |

If you don’t set a volume and don’t change the app, uploads on Cloud Run will disappear on the next deploy or scale-to-zero.
