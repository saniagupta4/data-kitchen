# Sania's Data Kitchen

An interactive 3D food-truck resume. Drag to turn the truck; click any sign, plate or the chef to open a section.

## Share it with a public link (GitHub Pages, free)

1. Create a **public** repository on GitHub, e.g. `data-kitchen`.
2. Upload `index.html` (keep the name) and commit.
3. Settings → Pages → Source: "Deploy from a branch" → branch `main`, folder `/ (root)` → Save.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/data-kitchen/`.

To update: upload the new `index.html` to the same repository; the link stays the same.

## Run it in a Docker container (optional)

```bash
docker build -t data-kitchen .
docker run -p 8080:80 data-kitchen
```

Open http://localhost:8080.

To get a public URL for the container, push this folder to GitHub and create a **Web Service** on render.com from the repository. Render detects the Dockerfile automatically. Free services sleep when idle, so the first visit after a while can take 30–60 seconds.
