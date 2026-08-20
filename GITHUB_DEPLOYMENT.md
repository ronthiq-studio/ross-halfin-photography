# GitHub + Railway Deployment

## GitHub

Create a repository named:

`ross-halfin-photography`

Upload the contents of this folder to the repository root.

Do not upload `.env`, `node_modules`, runtime uploads, or runtime data.

## Railway

Connect the GitHub repository to Railway.

Service settings:

- Root Directory: `/backend`
- Start Command: `node server.js`
- Healthcheck: `/api/health`

Recommended variables:

- `NODE_ENV=production`
- `SERVE_FRONTEND=0`
- `RH_SECRET=<your-long-random-secret>`
- `CORS_ORIGIN=*`
- `DATA_DIR=/data`
- `UPLOAD_DIR=/data/uploads`

Add a Railway Volume mounted at `/data`.

No custom domain is required initially. Railway can generate a public `*.up.railway.app` domain for testing.
