# Luminary — Your Daily Light

A free personal growth web app. Journal, mood tracking, meditations, nutrition, fitness, habits, mental wellbeing, and more — all in a single file, all data stored privately on your device.

---

## Deploying to Vercel (free, takes 5 minutes)

### Option 1 — Deploy via GitHub (recommended)

1. **Create a free GitHub account** at github.com if you don't have one
2. **Create a new repository** — click the + button, name it `luminary`, set it to Public
3. **Upload these files** — drag and drop the entire `luminary-deploy` folder contents into the repo:
   - `public/index.html`
   - `package.json`
   - `vercel.json`
   - `README.md`
4. **Go to vercel.com** and sign up for free (sign in with GitHub)
5. Click **"Add New Project"**
6. **Import your luminary repository** from GitHub
7. Vercel auto-detects the config — just click **"Deploy"**
8. Your site will be live at `luminary-yourname.vercel.app` in about 30 seconds

Every time you push an update to GitHub, Vercel redeploys automatically.

---

### Option 2 — Deploy via Vercel CLI (no GitHub needed)

1. Install Node.js from nodejs.org (free)
2. Open your terminal and run:

```bash
npm install -g vercel
cd luminary-deploy
vercel
```

3. Follow the prompts — log in or create a free account
4. Your site is live instantly

---

## File structure

```
luminary-deploy/
├── public/
│   └── index.html      ← The entire app (single file)
├── package.json        ← Project metadata
├── vercel.json         ← Vercel deployment config
└── README.md           ← This file
```

---

## Updating your site

Just replace `public/index.html` with your updated version and push to GitHub (or run `vercel` again). Vercel redeploys in seconds.

---

## Custom domain (optional)

Once deployed on Vercel you can add a custom domain (like `luminary.app`) for free in the Vercel dashboard under Project Settings → Domains.

---

Built with care. Free forever.
