# GENESIS — Living Planet

A browser-based artificial-life simulation. The GitHub Actions workflow extracts the bundled app, applies the ecology, creature-rendering and speciation improvements, and publishes it to GitHub Pages.

## Enable the web app

1. Open **Settings → Pages** in this repository.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Open the **Actions** tab and check **Deploy GENESIS to GitHub Pages**. It runs on pushes to `main` and can also be started manually.
4. When the deployment succeeds, open the Pages URL shown in the workflow summary. On Android, use the browser menu → **Add to Home screen**.

The simulation runs locally in the browser using WebGL and a Web Worker. It is an artificial-life model, not a fully validated scientific model.
