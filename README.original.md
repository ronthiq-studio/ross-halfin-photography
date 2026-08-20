# Ross Halfin — split deploy

Public site on **Vercel**. Darkroom (admin, orders, vault) on **Railway**.

```
frontend/   → Vercel   (static HTML)
backend/    → Railway  (Express + Darkroom + vault.json)
```

## Demo admin

Path: `/__darkroom` on the **Railway** URL (or 8 clicks on the RH mark).

| Field | Value |
|---|---|
| Identity | `demo` |
| Key | `ronthiq` |
| Vault word | `TRIX` |

## 1. Railway (backend — keep this safe)

1. New project → deploy from `backend/`
2. Variables:

```
NODE_ENV=production
RH_SECRET=<long random string>
CORS_ORIGIN=https://YOUR-VERCEL-DOMAIN.vercel.app
SERVE_FRONTEND=0
```

3. Add a **volume** mounted at `/app/data` if you want the vault to survive restarts.  
   Images uploaded in Darkroom live in `uploads/` — for production move those to R2/S3 later.
4. Copy the public URL, e.g. `https://ross-halfin-api.up.railway.app`

Darkroom: `https://ross-halfin-api.up.railway.app/__darkroom`

## 2. Vercel (frontend)

1. New project → root directory `frontend`
2. Open `frontend/js/config.js` and set:

```js
window.RH_API = "https://ross-halfin-api.up.railway.app";
```

3. Deploy. Framework preset: **Other**. No build command. Output: `.`

## Local preview (this sandbox)

Backend still serves the frontend so one URL works:

```
cd backend && npm start
```

Site: `/`  
Darkroom: `/__darkroom`

## What goes where

| Thing | Host |
|---|---|
| Pages, CSS, JS, catalogue stills | Vercel |
| Admin, orders, inquiries, subscribers | Railway |
| Passwords / vault | Railway env + `data/vault.json` |
| Uploaded media | Railway `uploads/` (add volume or R2) |
