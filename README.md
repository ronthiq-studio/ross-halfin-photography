# Ross Halfin Photography

GitHub-ready deployment package for the Ross Halfin Photography website.

## Project structure

- `frontend/` — public website
- `backend/` — Node.js/Express API and admin backend
- `backend/data/` — runtime data (kept out of Git)
- `backend/uploads/` — runtime uploads (kept out of Git)

## Local backend

```bash
cd backend
npm install
npm start
```

The backend uses `process.env.PORT` when provided and exposes:

```text
GET /api/health
```

## Railway deployment

1. Create a new Railway project from this GitHub repository.
2. Set the Railway service **Root Directory** to:

```text
/backend
```

3. Use the start command:

```text
node server.js
```

4. Add the required environment variables from `backend/.env.example`.
5. Add a Railway Volume mounted at:

```text
/data
```

6. Set:

```text
DATA_DIR=/data
UPLOAD_DIR=/data/uploads
```

7. Generate a Railway public domain.
8. Verify:

```text
https://YOUR-RAILWAY-DOMAIN/api/health
```

Expected response:

```json
{"ok":true}
```

## Security

Never commit real `.env` files, secrets, passwords, or runtime data to GitHub.
