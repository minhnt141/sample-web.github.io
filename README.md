# sample-web.github.io

This Vite app is configured for deployment to GitHub Pages.

## Local development

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

Pushing to the `main` branch runs `.github/workflows/deploy-pages.yml`, builds the app, and publishes `dist` to GitHub Pages. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.