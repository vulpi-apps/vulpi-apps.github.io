# vulpi-apps.github.io

Root GitHub Pages host for the [Vulpi](https://github.com/vulpi-apps/vulpi) organization (`https://vulpi-apps.github.io/`).

## How deployment works

Site content lives in [`vulpi-apps/website`](https://github.com/vulpi-apps/website). This repository runs a token-free GitHub Pages workflow (`.github/workflows/pages.yml`) that checks out public `vulpi-apps/website` (`main`), verifies HTML links and assets, stages the static files, and deploys them to `https://vulpi-apps.github.io/`.

- **Triggers:** `push` to `main`, daily `schedule`, and manual `workflow_dispatch`.
- **License:** MIT
