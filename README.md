# Jobored

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![No build step](https://img.shields.io/badge/build-none-informational)

An Awwwards-level UI mockup for **Jobored**, a freelance-platform layout — job list, project detail, and freelancer profile in one screen.

**Live:** https://anatolilavra-droid.github.io/Jobored/

Part of my [portfolio](https://anatolilavra-droid.github.io/Portfolio/).

![Jobored hero section](docs/preview.png)

## Features

- Cursor-reactive ambient glow and a custom dot cursor that scales over interactive elements
- 3D tilt on job cards on hover
- Staggered card entrance animation on load
- Animated stat counters (rating, projects, spent)
- A floating pill indicator under the active tab (Best Matches / Featured / Most Recent)
- Copy-to-clipboard on the project link, with visual confirmation
- Header that gains a blur and compacts on scroll
- `prefers-reduced-motion` respected throughout

## Fonts

- Bricolage Grotesque — headings/logo
- Inter — body text
- IBM Plex Mono — metadata, stats, links

Loaded from Google Fonts.

## Stack

Plain HTML/CSS/JS — no framework, no build step. Avatar and logo images are embedded as base64, so the only external requests are the Google Fonts stylesheet.

## Run locally

```bash
npx serve .
# or just open index.html directly in a browser
```

## Deploy

Pushing to `main` runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which publishes the site to GitHub Pages automatically.

## License

MIT — see [LICENSE](LICENSE).
