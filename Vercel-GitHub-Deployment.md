# Deploying Ashby Chart Explorer on Vercel via GitHub

The app is a single static HTML page. No build step, no dependencies.

## 1. Files in the repo

```
ashby-explorer/
├── index.html      # the whole app
├── vercel.json     # clean URLs + basic security headers
└── README.md       # optional
```

Both `index.html` and `vercel.json` are provided with this guide.

## 2. Before you publish (read this)

- **AI button will not work on Vercel.** "Write comments with Claude" and the Claude-assisted custom setup rely on the claude.ai artifact `sample` capability. Outside claude.ai the page hides the button and shows: "Claude is not available in this view. 'Build table (no AI)' works everywhere."
- **Everything else works**: charts, index finder, material advisor table with built-in comments, custom function option.
- **Licensing**: the chart content is based on Ashby's book and the Ansys/Granta chart collection, which are for teaching use. The material data are approximations. Keep the repo **Private**, or keep the site for teaching use only, and credit the sources.
- Never commit API keys.

## 3. Push to GitHub

Create an empty repo on github.com (e.g. `ashby-explorer`), then in the folder:

```bash
git init
git add index.html vercel.json
git commit -m "Ashby Chart Explorer"
git branch -M main
git remote add origin https://github.com/<your-username>/ashby-explorer.git
git push -u origin main
```

Or with the GitHub CLI:

```bash
gh repo create ashby-explorer --private --source=. --push
```

No terminal? On github.com choose **Add file → Upload files**, drag in both files, and commit.

## 4. Deploy on Vercel

1. Sign in at vercel.com with **Continue with GitHub**.
2. **Add New → Project**, then **Import** the `ashby-explorer` repo (grant Vercel access to it if asked).
3. Settings:
   - Framework Preset: **Other**
   - Build Command: leave empty
   - Output Directory: leave empty (root)
   - Install Command: leave empty
4. Click **Deploy**. In about 30 seconds you get `https://ashby-explorer-xxxx.vercel.app`.

## 5. Updating

Edit `index.html`, then:

```bash
git add -A && git commit -m "Update" && git push
```

Vercel redeploys automatically on every push to `main`. Other branches and pull requests get preview URLs.

## 6. Custom domain (optional)

Project → **Settings → Domains → Add**, enter your domain, and add the DNS record Vercel shows (CNAME for a subdomain, A record for an apex domain). HTTPS is automatic.

## 7. Restoring the AI feature (optional, not built yet)

Add a serverless function at `api/claude.js` that calls the Anthropic API, and store the key in **Project → Settings → Environment Variables** as `ANTHROPIC_API_KEY` (never in the repo). Then change the page's AI calls to `fetch('/api/claude')`. Add rate limiting, otherwise anyone with the link can spend your credit. Ask me and I will build this version.

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| 404 on the site | `index.html` must be at the repo root, not inside a subfolder |
| Old version showing | Hard refresh; check the Deployments tab for a failed build |
| Vercel can't see the repo | Vercel → Account → GitHub integration → grant access to the repo |
| AI button missing | Expected outside claude.ai (see section 2) |
