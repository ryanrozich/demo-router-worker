# Claude Context for Demo Router Worker

This document provides context for AI assistants (like Claude) to understand and work with this project effectively.

## Project Overview

This is a Cloudflare Worker that acts as a centralized router for hosting multiple demo applications. It serves as infrastructure for portfolio sites, allowing developers to deploy multiple demos under subpaths of a single domain.

## Architecture

- **Worker**: Routes requests and serves static assets
- **R2 Storage**: Stores demo application files (HTML, JS, CSS, images)
- **KV Namespace**: Stores demo metadata (name, description, last updated)
- **Custom Domain**: Serves demos at `demo.yourdomain.com/demo-name/`

## Key Files

- `src/index.ts` - Main router logic with SEO and analytics
- `src/utils.ts` - Helper functions for content types and caching
- `src/types.ts` - TypeScript interfaces
- `src/security.ts` - Security headers and rate limiting
- `src/analytics.ts` - Analytics integration (PostHog, Plausible, etc.)
- `wrangler.toml` - Cloudflare Worker configuration
- `scripts/setup.sh` - Automated setup script
- `scripts/deploy-demo.sh` - Demo deployment helper

## Common Tasks

### Setting Up the Project
```bash
npm run setup  # Automated setup script
```

### Local Development
```bash
npm run dev  # Starts local development server
```

### Deploying the Router
```bash
npm run deploy  # Deploys to Cloudflare
```

### Deploying a Demo
```bash
npm run deploy-demo <demo-name> <build-dir> [description] [github-url]
```

## Configuration Requirements

1. **R2 Bucket**: Must be created in Cloudflare dashboard
2. **KV Namespace**: Must be created and ID added to wrangler.toml
3. **Custom Domain**: Must be configured in Worker settings
4. **API Token**: Needs Workers, KV, and R2 permissions

## Testing

- Check if worker is deployed: `curl https://worker-subdomain.workers.dev`
- Check custom domain: `curl https://demo.yourdomain.com`
- List demos: `npm run list-demos`
- Run tests: `npm test`
- Type check: `npm run typecheck`
- Lint code: `npm run lint`

## Common Issues

1. **"KV namespace not found"**: The KV namespace ID in wrangler.toml is incorrect
2. **"R2 bucket not found"**: The bucket name doesn't match or hasn't been created
3. **Custom domain not working**: Needs to be added as "Custom domain" not "Route"
4. **API token errors**: Token needs Workers, KV, and R2 permissions

## Project Structure
```
demo-router-worker/
├── src/               # Worker source code
├── scripts/           # Automation scripts
├── .github/           # GitHub Actions workflows
└── wrangler.toml      # Cloudflare configuration
```

## Deployment Flow

1. Demo projects build their assets
2. Assets are uploaded to R2 under `project-name/`
3. Metadata is stored in KV
4. Router serves assets and generates homepage

## Features Added

- **SEO Optimization**: robots.txt, sitemap.xml, meta tags
- **Analytics Support**: Multiple providers (PostHog, Plausible, Cloudflare)
- **Security**: Basic headers, rate limiting (1000 req/min)
- **Testing**: Vitest with Cloudflare Workers support
- **Linting**: Trunk.io with ESLint, Prettier, and more
- **CI/CD**: GitHub Actions for testing and deployment

## Important Notes

- This is a public repository template
- Users need their own Cloudflare account and resources
- The setup script automates most configuration
- Custom domains are configured in Cloudflare dashboard, not DNS
- Security is intentionally permissive for demo sites
- Analytics are privacy-friendly and optional

<!-- catalyst-house-rules:begin -->
## Working the Loop (every agent — interactive too, not just skills)

These are house rules for anyone touching this repo's dev / PR / ticket workflow — whether you are
running a slash-command skill **or** working interactively and ad-hoc. They are **default
reflexes, not skill internals**: reach for them without being told, even on a one-off PR you opened
by hand. They defer their mechanism to the `catalyst-dev` plugin, available in every Catalyst-managed
repo. If that plugin is somehow unavailable, that is a broken environment — repair it (reload the
plugin) rather than routing around it. For GitHub state only, a single **bounded** `gh` check is an
acceptable last resort while you do; never a poll loop, and never a raw Linear API read (the
replica-read rule below is absolute).

- **Waiting on GitHub / CI / Linear state → subscribe to the event log, don't poll.** To block on a
  state change (a PR merged, CI turning green, a review posted, a push to a branch, a ticket
  transition), wait on the unified Catalyst event log instead of re-querying in a loop. Reach for
  the `catalyst-dev:wait-for-github` skill for GitHub events and `catalyst-dev:monitor-events` for
  the general wait-for-a-state-change pattern (they own the broker/webhook mechanics — don't
  reimplement them). A `gh` / `linearis` poll loop burns shared-quota API budget and silently misses
  reaction-only signals (next bullet). When the broker / webhook infra is down — or absent on a host
  with no event-log substrate — these skills degrade to a bounded single-event wait and a bounded
  poll becomes acceptable, but that degradation is the fallback, never your opening move.
- **Judging an automated code review → a clean pass is a reaction, not a review object.** The
  automated PR reviewer signals "no issues" with a 👍 reaction (or a terse "no major issues"
  comment) **instead of** opening review threads — detect it via the PR's reactions and issue
  comments, not only the reviews API. Recognizing the clean pass does **not** waive the rule that a
  PR is mergeable only once **every** review thread has been addressed and resolved.
- **Reading one Linear ticket → the freshness-gated local replica, not bare `linearis`.**
  Invoke the `catalyst-dev:linearis` skill and follow its "Reading Linear" contract — it reads the
  local replica behind a freshness gate (via its `linear_read_ticket` helper, run in the plugin's
  skill context) and does the loud stale/absent fallback for you. Don't hand-roll the read yourself:
  an **un-gated** `sqlite3` of the replica skips the freshness check (you may read stale data or
  create an empty DB), and a bare `linearis issues read <ID>` hits the rate-limited API and 429s the
  shared fleet quota — don't reach for it even as a fallback; the skill's helper owns the loud
  stale/absent path. Writes and list/search go through `linearis`.
<!-- catalyst-house-rules:end -->
