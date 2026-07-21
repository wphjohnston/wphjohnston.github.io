# wphjohnston.github.io

Personal portfolio and blog built with [Astro](https://astro.build), Tailwind CSS, and deployed to GitHub Pages.

Live site: https://wphjohnston.github.io

## Features

- Astro blog starter with MDX support
- Tailwind CSS v4
- SEO-friendly metadata, sitemap, and RSS feed
- GitHub Actions deployment to GitHub Pages

## Local development

```sh
npm install
npm run dev
```

Open http://localhost:4321 in your browser.

## Build

```sh
npm run build
npm run preview
```

## Deploy to GitHub Pages

This repo is configured as a GitHub Pages **user site** (`username.github.io`), so the site is served from the repository root with no `base` path.

1. In GitHub, open **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Merge to `main`. The workflow in `.github/workflows/deploy.yml` builds and publishes the site automatically.

The site URL is configured in `astro.config.mjs`:

```js
site: 'https://wphjohnston.github.io',
```

## Project structure

```text
├── public/
├── src/
│   ├── components/
│   ├── content/blog/
│   ├── layouts/
│   ├── pages/
│   └── styles/
├── astro.config.mjs
└── .github/workflows/deploy.yml
```
