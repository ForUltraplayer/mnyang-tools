[한국어](README.md)

# mnyang-tools

A static site for finding and downloading Windows, Android and web utilities by device and category.

- Site: https://forultraplayer.github.io/mnyang-tools/
- Each item carries install steps and tips written for this site, which the original repositories may not have.
- External items link to their original source only. Their binaries are never copied into this repository or redistributed.

## Overview

| Item | Details |
|---|---|
| Framework | Astro (static output) |
| Hosting | GitHub Pages (`base: /mnyang-tools`) |
| Item data | `src/content/items/*.md` (one file per item) |
| Item schema | `src/lib/schema.ts` |
| Latest release display | Queried from the GitHub API at build time (never from the visitor's browser) |
| Profile image | Downloaded to `public/avatar.png` when the build or dev server starts |

## Local development

| Command | What it does |
|---|---|
| `npm ci` | Install dependencies |
| `npm run dev` | Start the dev server |
| `npm test` | Unit tests (excludes `tests/dist.test.ts`) |
| `npm run build` | Build into `dist/` |
| `npm run test:dist` | Check `dist/` (base paths, no external resources); run after a build |
| `npm run preview` | Preview the build output |

- Node.js 24 is the reference version (same as the deploy workflow; astro requires 22.23.4 or later).
- If the `GITHUB_TOKEN` environment variable is set, release lookups use it. Without it, unauthenticated lookups are limited to 60 requests per hour.
- Locally, a failed release or profile image lookup only prints a warning. With `CI=true`, it fails the build.

## Adding an item

Create `src/content/items/<slug>.md` with this frontmatter:

| Field | Value | Required |
|---|---|---|
| `title` | Display name | Yes |
| `summary` | One-line summary on the list card | Yes |
| `devices` | One or more of `windows`, `android`, `web` | Yes |
| `source` | One of `mine`, `modified`, `external` | Yes |
| `category` | One of the values in `src/lib/categories.ts` | Yes |
| `repo` | `owner/name` | At least one of `repo` or `website` |
| `website` | http/https URL | At least one of `repo` or `website` |
| `download` | http/https URL (if omitted, the latest release link of `repo`) | No |
| `order` | Sort value (default 100) | No |

The Markdown body is shown on the item's detail page.

## Deployment

| Trigger | When |
|---|---|
| Push to `main` | Immediately |
| Scheduled run (`schedule`) | Daily at 21:17 UTC (06:17 KST) |
| Manual run (`workflow_dispatch`) | From the Actions tab |

- The workflow (`.github/workflows/deploy.yml`) runs `npm ci && npm test`, builds with `withastro/action`, and deploys with `actions/deploy-pages`.
- The scheduled run refreshes the version shown on the site when another repository publishes a new release.
- The repository's Pages source must be set to GitHub Actions.

## License

The site code in this repository is under the [MIT License](LICENSE). The external tools listed on the site, and their screenshots and trademarks, remain under their owners' licenses.
