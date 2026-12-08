# Daniel Workman Portfolio

Personal portfolio site for Daniel Workman, built with Astro, Tailwind CSS, and the Cloudflare adapter. The site includes a homepage, project case studies, blog routes, profile data, and a contact form endpoint ready to run on Cloudflare.

## Tech Stack

- Astro 7
- Tailwind CSS 4
- Cloudflare Workers/Assets via `@astrojs/cloudflare`
- TypeScript
- pnpm

## Local Development

Use Node.js `22.12.0` or newer.

```sh
pnpm install
pnpm dev
```

Common commands:

```sh
pnpm build
pnpm preview
```

The homepage and Projects page use the shared `ProjectGallery` component: four
featured projects on the homepage and the full curated collection on Projects.
Cards use two columns on desktop and one on mobile, with previews configured in
`src/components/ProjectPreview.astro`.

The Gallery (B) design was chosen to show the work more clearly while keeping
the site's existing colours, fonts and content. The design studies are archived
on the local branch `prototypes/project-gallery-study`.

## Testing

```sh
pnpm test        # fast Vitest unit suite
pnpm test:e2e    # builds, boots `wrangler dev`, asserts edge cache headers
```

## Caching model

Content pages are prerendered to static assets and served by Cloudflare Workers
Static Assets — versioned and replaced atomically on deploy, so there is no cache
to purge. Cache headers:

- `/_astro/*` (content-hashed JS/CSS): `public, max-age=31536000, immutable`,
  injected into `_headers` automatically by the `@astrojs/cloudflare` adapter at
  build time.
- Prerendered HTML: platform default (`max-age=0, must-revalidate`) with ETag 304s.
- `POST /api/contact` (the only dynamic route): `no-store`, set in `src/middleware.ts`.

## Deploy

Production deploys happen in Cloudflare Workers Builds on every push to `main`
(`pnpm run build` then `npx wrangler deploy`); other branches get a preview
version. A manual deploy from a local shell:

```sh
pnpm run deploy                    # not `pnpm deploy`, which is pnpm's own command
pnpm build && pnpm exec wrangler versions upload   # preview first
```

Turnstile (secret) and Resend values are Worker secrets, set with
`wrangler secret put <NAME>`. The Turnstile *site* key is public and lives in
`src/config.ts`.

## Error monitoring

Client errors report to Sentry (`daniel-workman/danielworkmandev`, EU region),
gated to the production hostname the same way as GA4 — localhost and previews
never load the SDK. For readable stack traces, export `SENTRY_AUTH_TOKEN`
(org auth token with `project:releases` scope, created in Sentry → Settings →
Auth Tokens) wherever the deploy build runs — the Cloudflare Workers Builds
build variables for pushes to main, or the local shell for a manual
`pnpm run deploy`: the build then uploads the hidden source maps, tags them with
the commit as the release, and deletes them from `dist/`. Without the token the
build skips the upload and `.assetsignore` keeps the leftover `.map` files off
the CDN.

Server-side errors deliberately don't go to Sentry. The only dynamic route,
`POST /api/contact`, catches its own failures and logs them, and Workers Logs
keeps those.

## Project Structure

- `src/pages/` - Astro routes, including home, projects, blog, and API routes.
- `src/data/` - Profile, project, and blog content stored as JSON.
- `src/layouts/` - Shared page layout.
- `src/styles/` - Global Tailwind styles.
- `public/` - Static images and favicon assets.
- `wrangler.jsonc` - Cloudflare deployment config.
