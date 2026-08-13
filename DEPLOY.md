# Deploying to Vercel

This app is a standard Next.js 16 app, so Vercel deploys it with zero config.
The only thing you must set up is **Vercel Blob** storage, which is what makes
the "Share to X" flow work (it stores the generated card image and gives it a
public URL for the OG image preview).

## 1. Push this repo to GitHub

```bash
cd HH_ID_generatorP-main
git init
git add .
git commit -m "Initial commit: HH Goa Builder ID Card Generator"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## 2. Import into Vercel

1. Go to https://vercel.com/new
2. Import the GitHub repo you just pushed
3. Framework preset should auto-detect as **Next.js** — leave build settings default
   (`next build`, output dir auto-detected)
4. Click **Deploy** once (it will succeed even without Blob configured — uploads
   just won't persist yet, see step 3)

## 3. Add Vercel Blob storage (required for Share to X)

1. In your Vercel project dashboard, go to **Storage** tab
2. Click **Create Database** → choose **Blob**
3. Accept the default name and click **Create**
4. Vercel automatically adds a `BLOB_READ_WRITE_TOKEN` environment variable to
   your project — no manual copy/paste needed
5. Redeploy (Vercel → Deployments → ⋯ → Redeploy) so the new env var takes effect

Without this step, `app/api/upload/route.ts` falls back to writing files into
`public/uploads/` on the server's local disk — this works for local dev but
**will not persist** on Vercel's serverless/ephemeral filesystem, so images
saved this way in production will disappear and share links will 404.

## 4. Set your production site URL

1. In Vercel → Project → Settings → Environment Variables, add:
   - `NEXT_PUBLIC_SITE_URL` = `https://<your-project>.vercel.app` (or your custom domain)
2. This is used to build the absolute image URL in the Open Graph / Twitter
   card meta tags on `/share/[id]` — without it, X/Twitter link previews may
   fail to load the image when the app doesn't know its own public domain.
3. Redeploy after adding it.

## 5. Verify the live flow

1. Visit your deployed URL, upload a photo, fill in the fields
2. Click **Share to X**
   - On mobile with native share support: the OS share sheet opens directly
   - On desktop (no native share API): it uploads to Blob, then redirects to
     `/share/<id>`, which auto-redirects to a pre-filled X post intent after ~1.2s
3. Open the `/share/<id>` link in an incognito tab or a link-preview debugger
   (e.g. https://cards-dev.twitter.com/validator) to confirm the OG image renders

## Notes / things worth knowing before the hackathon deadline

- **Local dev works without any setup** — `npm install && npm run dev`, uploads
  just save to `public/uploads/` locally.
- **First AI background removal is slow** (downloads a WASM segmentation model
  in-browser, tens of MB) — subsequent uploads in the same session are fast
  since the model is cached. Warn users on slow connections.
- **HEIC (iPhone) photos are supported** via client-side conversion before the
  background removal step.
