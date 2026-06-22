# Render Deployment

This folder is ready for Render deployment as a two-service app:

- `astram-backend`: FastAPI web service
- `astram-frontend`: React static site

## Required environment variables

Set these after Render creates the service URLs:

Backend service:

```text
FRONTEND_ORIGINS=https://YOUR_FRONTEND_SERVICE.onrender.com
```

Frontend static site:

```text
VITE_API_BASE_URL=https://YOUR_BACKEND_SERVICE.onrender.com
```

## Health check

After deployment, open:

```text
https://YOUR_BACKEND_SERVICE.onrender.com/health
```

Expected:

```json
{
  "status": "ok",
  "service": "ASTRaM Backend",
  "version": "0.3.0",
  "model_loaded": true,
  "model_load_error": null
}
```
