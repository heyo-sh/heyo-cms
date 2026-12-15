---
"@heyo-sh/heyo-cms": minor
"@heyo-sh/create-heyo-cms": minor
---

Drop Next.js and Vercel support. Heyo CMS projects are generated for React Router or Astro on Cloudflare Workers.

Breaking changes:

- `@heyo-sh/heyo-cms/next` is removed. Mount the handler with the React Router, Astro, SvelteKit or Nuxt adapter, or call `cms.handler` directly.
- `create-heyo-cms` no longer offers `--template next`, `--deployment vercel` or `--storage local`. It defaults to React Router on Cloudflare Workers with D1 and R2; Postgres, MongoDB and S3 remain available.
- `assertSupportedProjectOptions` checks the value of every option and rejects an unknown template, deployment, database or storage.
