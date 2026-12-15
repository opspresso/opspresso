<div align="center">
  <a href="https://opspresso.com" target="_blank">
    <img src="docs/images/opspresso.png" alt="OpsPresso Logo" width="150"/>
  </a>
  <h1>OpsPresso Website</h1>
</div>

<p align="center">
  Developer tools for the AI era.
</p>

OpsPresso builds tools for developers working with AI agents, terminals, and infrastructure. This repository contains the static website published at [opspresso.com](https://opspresso.com/).

## Developer Tools

| Tool | Purpose |
| --- | --- |
| [VibeMon](https://vibemon.io) | Monitor coding-agent activity, plan usage, and infrastructure metrics on desktop, web, mobile, and ESP32. |
| [romty](https://romty.dev) | Keep terminal sessions and coding agents running across TUI exits and SSH disconnects. |
| [Toast](https://toastapp.dev) | Launch apps, commands, files, URLs, and scripts from custom button pages; expand text snippets on macOS. |

## Preview locally

No build or package installation is required. With Python 3 installed, run this from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory docs
```

Open <http://127.0.0.1:8000/>. Stop the server with `Ctrl+C`.

## Content and deployment

- `docs/index.html`: Homepage, developer tools, engineering practices, and social preview metadata.
- `docs/policy.html`: Privacy policy, with the same navigation and product links.
- `docs/css/style.css`: Shared layout, product accents, responsive styles, and themes.
- `docs/js/theme.js`: Theme selection and persistence.
- `docs/images/`: Product marks.
- `docs/images/og.png`: Social preview card (1200×630) for both pages. Its source is `og/index.html`, which is not published.
  To update it, serve the repository root (`python3 -m http.server 8000 --bind 127.0.0.1`), open
  <http://127.0.0.1:8000/og/> in a browser at a 1200×630 viewport after the fonts load, and save a screenshot as `docs/images/og.png`.
- `docs/CNAME`: Custom domain for GitHub Pages.

GitHub Pages publishes the `docs/` directory from `main`. A merged change is complete when the Pages workflow succeeds and the updated site is visible at the public domain.

When changing a product, check its current documentation and update the homepage, the social card, both page footers, and this list together. Keep descriptions about user-visible capabilities and their limits. Do not add analytics scripts without a verified source and a matching privacy disclosure.

## Validation

This repository has no configured lint, type-check, or automated test suite. Before merging:

- Run `git diff --check` and, when Node.js is available, `node --check docs/js/theme.js`.
- Check local assets, internal anchors, and product destinations.
- Preview both pages on desktop and narrow mobile screens, including light and dark themes.
- Verify the published pages and assets after deployment.
