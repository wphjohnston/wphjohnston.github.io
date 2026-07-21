# wphjohnston.github.io

Personal portfolio and digital garden built with the [Patrika](https://astro.build/themes/details/patrika/) Astro theme.

Live site: https://wphjohnston.github.io

## Features

- Notebook-inspired editorial design with essays and short notes
- Obsidian-flavored markdown (wikilinks, highlights, asides)
- Pagefind search, RSS feed, and sitemap
- Tailwind CSS v4 typography system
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

This repo is configured as a GitHub Pages **user site** (`username.github.io`).

1. In GitHub, open **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Push to `main` — the workflow in `.github/workflows/deploy.yml` builds and publishes automatically.

Site URL is set in `astro.config.mjs` and `src/content/siteConfig/config.yaml`:

```js
site: 'https://wphjohnston.github.io',
```

## Customization

- **Site metadata** — `src/content/siteConfig/config.yaml`
- **Essays** — `src/content/posts/`
- **Notes** — `src/content/notes/`
- **Pages** — `src/content/pages/` (About, Now, Colophon)
- **Styles** — `src/styles/`

## Theme

[Patrika](https://github.com/thelocalhoststudio/patrika) by Amit K / The Localhost Studio.
