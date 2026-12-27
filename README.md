<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Jiyo Long Life

This repository contains the full app source for the Jiyo Long Life experience, ready to run locally and publish to GitHub Pages.

## Run locally

**Prerequisites:** Node.js

1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key.
3. Start the development server:
   `npm run dev`

## Deploy to GitHub Pages

The current Pages configuration publishes the `main` branch root. After changing the app, run `npm run build`, then copy the built entry point and assets into the published root:

```sh
cp dist/index.html index.html
mkdir -p assets
cp -R dist/assets/. assets/
```

Commit those generated files with the app changes. The root entry loads the built app instead of raw TypeScript. The workflow in [.github/workflows/deploy-pages.yml](.github/workflows/deploy-pages.yml) also builds and deploys the same artifact.

The workflow reads the optional `GEMINI_API_KEY` repository secret for AI-generated guidance. Without it, the dashboard uses built-in general wellness guidance.
