# Career ROI AI PRO — Vercel Deployment Guide

## Project Structure

```
career-roi-ai/
├── public/
│   └── index.html       ← Your complete website (unchanged)
├── vercel.json          ← Vercel routing + security headers config
└── README.md            ← This file
```

---

## How to Deploy on Vercel

### Option A — Deploy via Vercel Dashboard (Recommended, No CLI needed)

1. **Create a free Vercel account** at https://vercel.com/signup

2. **Upload your project**
   - Go to https://vercel.com/new
   - Click **"Browse"** and upload the entire `career-roi-ai` folder

3. **Configure settings** (Vercel auto-detects static sites):
   - Framework Preset: **Other**
   - Root Directory: *(leave blank)*
   - Build Command: *(leave blank)*
   - Output Directory: `public`

4. **Click Deploy** — your site will be live in ~30 seconds.

5. You'll receive a free URL like: `https://career-roi-ai.vercel.app`

---

### Option B — Deploy via GitHub (Recommended for ongoing updates)

1. Create a GitHub account at https://github.com if you don't have one.

2. Create a new repository named `career-roi-ai` (can be private).

3. Upload this entire project folder to that repository.

4. Go to https://vercel.com/new → **Import Git Repository** → select your repo.

5. Click **Deploy**. Every future push to GitHub auto-redeploys the site.

---

### Option C — Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Navigate to the project folder
cd career-roi-ai

# Deploy (follow the prompts)
vercel

# For production deployment
vercel --prod
```

---

## What vercel.json Does

| Setting | Purpose |
|---|---|
| `"use": "@vercel/static"` | Tells Vercel this is a static HTML site |
| Route `/(.*) → /public/$1` | Serves files from the `public/` folder |
| `X-Content-Type-Options` | Prevents MIME-type sniffing attacks |
| `X-Frame-Options: SAMEORIGIN` | Prevents clickjacking |
| `X-XSS-Protection` | Enables browser XSS filtering |
| `Referrer-Policy` | Controls referrer data for GDPR compliance |

---

## Features Preserved (Nothing Removed)

- ✅ Botpress chatbot (floating bubble + inline iframe)
- ✅ GDPR/KVKK compliance notice
- ✅ Accessibility panel with Text-to-Speech
- ✅ AI screen reader text box
- ✅ ROI Calculator with risk-adjusted output
- ✅ All original styles, animations, and scripts

---

## Custom Domain (Optional)

After deploying, go to your Vercel project → **Settings → Domains** → add your own domain (e.g. `careerroiai.com`). Vercel provides free SSL/HTTPS automatically.

---

## Notes

- The Botpress chatbot requires the Botpress CDN to be reachable — it works as long as your Botpress bot is published.
- The iframe chat panel loads from `cdn.botpress.cloud` — no changes needed.
- Text-to-Speech uses the browser's native Web Speech API — no server required.
