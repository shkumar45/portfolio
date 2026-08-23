# Portfolio

A static personal portfolio site — plain HTML/CSS/JS, no build step, no framework.

## Local preview

Open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Deploy to Render

This repo includes a `render.yaml` blueprint, so the easiest path is:

1. Push this folder to a GitHub repo (e.g. `shkumar45/portfolio`).
2. In the [Render dashboard](https://dashboard.render.com), click **New > Blueprint**, connect the repo, and Render will read `render.yaml` and provision the static site automatically.

### Manual alternative (no blueprint)

1. Push this folder to a GitHub repo.
2. In the Render dashboard, click **New > Static Site**, connect the repo.
3. Leave **Build Command** empty.
4. Set **Publish Directory** to `.` (the repo root).
5. Deploy. Render will give you a free `*.onrender.com` URL, and you can attach a custom domain afterward under the site's **Settings > Custom Domains**.

## Editing content

All content lives directly in `index.html` — experience, skills, and project cards are plain markup, no CMS or data file. Update the relevant `<section>` and redeploy (Render auto-deploys on push if connected to GitHub).
