# Shreyas – VFX Compositor Portfolio

A single-page, three-view portfolio (Home, Workspace, Contact) for a fresher VFX compositor.
Plain HTML, CSS and JavaScript. There is **no framework, no dependencies and no build step**.

## Project structure

```
.
├── index.html          # the whole site (HTML, CSS, JS)
├── assets/
│   └── showreel.mp4    # showreel video (1080p, about 15 MB)
├── vercel.json         # Vercel config: clean URLs, security and cache headers
├── .gitignore
└── README.md
```

Notes:
- The only external request is Google Fonts (Syne, Instrument Sans, Unbounded).
- The before/after plates, the portrait and the Nuke node graphs are embedded in `index.html`.
- Pages are switched with the URL hash (`#home`, `#workspace`, `#contact`), so no server routing is needed.

## Run locally

Open `index.html` directly, or serve the folder (recommended, so the video loads exactly as in production):

```bash
npx serve .
# or
python3 -m http.server 3000
```

Then open the printed address (for example http://localhost:3000).

## Deploy with GitHub and Vercel

### 1. Push to GitHub

1. Create an empty repository on https://github.com/new (no README, no .gitignore).
2. In this folder run:

```bash
git init
git add .
git commit -m "Initial commit: portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

GitHub rejects files over 100 MB. `assets/showreel.mp4` is about 15 MB, so it is fine.

### 2. Deploy on Vercel

1. Go to https://vercel.com/new and sign in with GitHub.
2. Click **Import** next to your repository.
3. Use these settings:
   - **Framework Preset:** Other
   - **Build Command:** leave empty
   - **Output Directory:** leave empty (the project root is served)
   - **Install Command:** leave empty
4. Click **Deploy**. Vercel gives you a link like `https://<project>.vercel.app`.

Every `git push` to `main` redeploys the site automatically.

### 3. Custom domain (optional)

Vercel dashboard, your project, **Settings**, **Domains**, then add your domain and follow the DNS steps.

## Updating content

- **Text, colours, sections:** edit `index.html`, commit and push.
- **Showreel:** replace `assets/showreel.mp4` and keep the same file name. Use MP4 (H.264 + AAC). Keep it under about 50 MB so it loads quickly.
  To shrink a large video:
  ```bash
  ffmpeg -i input.mp4 -vf "scale=1920:-2" -c:v libx264 -preset slow -b:v 1700k -c:a aac -b:a 96k -movflags +faststart assets/showreel.mp4
  ```
- **Phone / email:** search for `Contact` in `index.html`.

## Troubleshooting

- **Video does not play:** make sure the file is exactly `assets/showreel.mp4` (names are case-sensitive on Vercel) and that it was committed and pushed.
- **404 on the deployed site:** `index.html` must be in the repository root, not inside a subfolder. If it is in a subfolder, set **Root Directory** in the Vercel project settings.
- **Fonts look different:** Google Fonts needs an internet connection. The page falls back to system fonts if it is blocked.
