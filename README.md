# LumaSync-Site

Marketing site, docs, and blog for [**LumaSync**](https://github.com/voyvodka/LumaSync) — the tray-first open-source ambilight + Philips Hue desktop app.

- **Site**: https://lumasync.app
- **App repo**: https://github.com/voyvodka/LumaSync

## Stack

- Astro 6 + MDX content collections (`docs`, `compare`, `legal`, `blog`)
- Pagefind for offline in-browser search; Umami for cookie-free analytics
- Cloudflare Pages (direct-upload via `wrangler`) + Cloudflare DNS
- IBM Plex Sans / Mono (self-hosted WOFF2, preloaded)
- No secrets bundled; the site never talks to the desktop app

## Develop

Requires Node 22.12+ and Bun (pinned via `packageManager` in `package.json`). Bun is the package manager only; the build itself runs on Node.

```bash
bun install
bun run dev     # http://localhost:4321
bun run lint    # prettier --check
bun run check    # astro check (type-check + content schema)
bun run build    # astro build + pagefind index
```

## Deploy

Every push to `main` triggers `.github/workflows/deploy.yml`, which lint- and type-checks, builds, and ships `dist/` to Cloudflare Pages.

Required repo secrets for CI: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.

## License

- **Code** (Astro components, layouts, CI, styling) — [MIT](./LICENSE)
- **Content** (MDX under `src/content/`, docs, comparisons, blog) — CC BY 4.0
- **MondeSIM logo** (`src/assets/brand/mondesim-logo-dark.svg`) — MondeSIM's brand asset, not covered by either license

See [`/license`](https://lumasync.app/license) for the public-facing summary and [`LICENSE`](./LICENSE) for the full text.

## Contributing

Issues and PRs welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md) for scope, local preview, and commit conventions. For app-level bugs (firmware, USB pipeline, Hue streaming), file against the [LumaSync app repo](https://github.com/voyvodka/LumaSync/issues) instead.

## Security

Report vulnerabilities through GitHub's Private Vulnerability Reporting — see [`SECURITY.md`](./SECURITY.md) or [`/.well-known/security.txt`](https://lumasync.app/.well-known/security.txt).
