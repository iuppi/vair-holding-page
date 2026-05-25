# vair-holding-page

Minimal holding page for **vair.nl**. Deployed via Cloudflare Pages, git-connected — pushes to `main` auto-deploy.

## What this is

A single static page saying "Vair — website coming soon — contact info@vair.nl" in Dutch. Nothing more.

## What this is not

The actual Vair marketing site. That's a separate project owned by the marketing domain — see `Norio/marketing/projects/vair-website-2026/` in the firm's coordination repo. This holding page is utility scaffolding only; it retires when the real site ships.

## Deploy

Auto-deploys on push to `main` via Cloudflare Pages git integration. Preview deploys: any branch other than `main` deploys to `<branch>.vair-holding-page.pages.dev`.

To preview locally: open `index.html` directly in a browser. No build step.

## Editing rules

- Stays minimal. No brand assets, no marketing claims, no service descriptions.
- Dutch primary language (firm operates in NL).
- `noindex, nofollow` is set so search engines do not pick this up. Leave it.
- If a change drifts toward "real site" scope, that work belongs in the marketing-domain `vair-website-2026` case, not here.

## Retirement

When the real Vair marketing site goes live at `vair.nl`, this repo's Cloudflare Pages project is detached from the custom domain and this repo is archived (not deleted) for record.
