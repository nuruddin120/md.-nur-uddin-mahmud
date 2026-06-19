# Md. Nur Uddin Mahmud — Personal Site

A single-page static website. No build step, no dependencies — just static files
served as-is.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire site (HTML + CSS + JS in one file) |
| `Md_Nur_Uddin_Mahmud_Resume.pdf` | Linked by the "Download résumé" button |
| `favicon.svg` | Browser tab icon |
| `vercel.json` | Vercel config (clean URLs + PDF caching) |
| `.gitignore` | Standard ignores |

> Keep `index.html` and the PDF in the **same folder** (the repo root) so the
> résumé download link resolves.

## Deploy to Vercel via GitHub

### 1. Put the files on GitHub

**Option A — GitHub website (no tools needed)**
1. Go to https://github.com/new and create a repository (public or private),
   e.g. `mahmud-site`. Leave it empty (no README).
2. On the new repo page, click **Add file → Upload files**.
3. Drag in all the files from this folder, then **Commit changes**.

**Option B — Git on your computer**
```bash
git init
git add .
git commit -m "Personal site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/mahmud-site.git
git push -u origin main
```

### 2. Connect Vercel

1. Go to https://vercel.com and sign in with your GitHub account.
2. Click **Add New… → Project**.
3. **Import** the repository you just created.
4. Vercel auto-detects a static site. Leave the defaults:
   - Framework Preset: **Other**
   - Build Command: *(empty)*
   - Output Directory: *(empty)*
5. Click **Deploy**.

After ~30 seconds you'll get a live URL like `mahmud-site.vercel.app`.

### 3. (Optional) Custom domain

In the project, go to **Settings → Domains** and add a domain you own
(e.g. `nurmahmud.com`). Vercel shows the exact DNS records to set with your
registrar.

## Updating the site later

Edit `index.html` (or replace the PDF), commit, and push to GitHub. Vercel
redeploys automatically on every push to the `main` branch.
