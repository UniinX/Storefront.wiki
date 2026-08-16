# Deployment

Deployments run on **Shopify Oxygen**, triggered automatically via GitHub Actions on every push (`.github/workflows/oxygen-deployment-*.yml`).

## What the workflow does

1. Checks out the repo, sets up Node, restores an npm cache.
2. `npm ci`
3. Verifies the Oxygen deployment token secret is present (fails fast with a clear error if it isn't configured, rather than failing deep inside the Shopify CLI).
4. `npx shopify hydrogen deploy --no-json-output`

`shopify hydrogen deploy` runs its own production build (with codegen) and publishes it to Oxygen using the deployment token — there's no separate manual build step.

## Manual deploys

For a local/manual deploy (e.g. previewing before pushing):

```bash
npm run deploy            # shopify hydrogen deploy
npm run deploy:preview    # shopify hydrogen deploy --preview
```

Both require the same deployment token available in your environment that CI uses — this is operational credential material and is intentionally not documented here. Obtain it through the team's approved secret-sharing process, same as `.env` (see [Getting Started](Getting-Started)).

## Local preview of a production build

```bash
npm run build      # shopify hydrogen build --codegen
npm run preview    # shopify hydrogen preview --build
# or:
npm run start       # build then preview in one step
```

This runs the built app locally through MiniOxygen, which is the closest local approximation to how it behaves on real Oxygen.

## What's intentionally not in this wiki

Per the project README's security policy: deployment credentials, environment variable *values*, storefront identifiers, workflow secret names beyond what's already visible in the public workflow YAML, and production URLs are not documented in public-facing docs (this wiki lives on a **public** repository). If you need that information, get it through the team's approved private channel, not by adding it here.
