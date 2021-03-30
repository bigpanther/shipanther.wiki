https://cloud.google.com/storage/docs/cross-origin#Configuring-CORS-on-a-Bucket

```json
[
  {
    "origin": ["domain"],
    "method": ["GET"],
    "maxAgeSeconds": 3600
  }
]
```

```bash
gsutil cors set cors.json gs://bucket-name
```