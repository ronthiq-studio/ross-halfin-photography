# Deploy Darkroom on Railway (5 minutes)

This sandbox cannot log into *your* Railway account. You click; the `backend/` folder is already wired.

## Dashboard (no CLI)

1. Open [railway.app/new](https://railway.app/new)
2. **Empty project**
3. **Add a service** → **GitHub repo**  
   (push this project first) **or** empty service then use CLI below
4. Service settings → **Root Directory** = `backend`
5. **Variables** → add:

```
NODE_ENV=production
SERVE_FRONTEND=0
RH_SECRET=replace-with-a-long-random-string
CORS_ORIGIN=https://your-frontend.vercel.app
DATA_DIR=/data
UPLOAD_DIR=/data/uploads
```

6. **Volumes** → Add volume → mount path `/data`  
   (vault + uploads survive restarts)
7. **Settings → Networking → Generate domain**
8. Open `https://YOUR-APP.up.railway.app/api/health`  
   Should show `{"ok":true}`
9. Darkroom: `https://YOUR-APP.up.railway.app/__darkroom`

Demo login: `demo` / `ronthiq` / `TRIX`

## Then Vercel

In `frontend/js/config.js`:

```js
window.RH_API = "https://YOUR-APP.up.railway.app";
```

Root Directory on Vercel = `frontend`. No build command.

## CLI (if you prefer)

From your laptop, in this repo:

```bash
cd backend
npx @railway/cli login
npx @railway/cli init
npx @railway/cli up
npx @railway/cli variables set NODE_ENV=production SERVE_FRONTEND=0 DATA_DIR=/data UPLOAD_DIR=/data/uploads
npx @railway/cli domain
```
