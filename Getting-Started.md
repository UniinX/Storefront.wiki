# Getting Started

## Requirements

- Node.js `^22` or `^24` (see `engines.node` in `package.json`)
- npm
- Authorized access to the project's development environment configuration (see below)

## Install

```bash
npm ci
```

## Environment configuration

The storefront needs a `.env` file with Shopify Storefront/Customer Account API credentials. It is **never committed** — obtain it through the team's approved secret-sharing process. At minimum it configures:

- `PUBLIC_STORE_DOMAIN`
- `PUBLIC_STOREFRONT_ID`
- `PUBLIC_STOREFRONT_API_TOKEN`
- `PRIVATE_STOREFRONT_API_TOKEN`
- `PUBLIC_CUSTOMER_ACCOUNT_API_CLIENT_ID`
- `PUBLIC_CUSTOMER_ACCOUNT_API_URL`
- `SESSION_SECRET`

The [Admin Console](Admin-Console) additionally uses `SHOPIFY_ADMIN_ACCESS_TOKEN`, `ADMIN_PASSCODE`, and `SHOPIFY_STOREFRONT_PUBLICATION_ID` — only needed if you're working on `/admin`.

## Day-to-day commands

```bash
npm run dev            # start the Hydrogen dev server (with codegen)
npm test                # run the Vitest suite once
npm run lint            # ESLint
npm run codegen         # regenerate storefrontapi.generated.d.ts from the live schema
npm run build            # production build (with codegen)
npm run ci               # test + lint + build — the full validation gate
```

`npm run dev` and `npm run build` both run `shopify hydrogen ... --codegen`, which means **codegen requires a reachable Shopify store** using the credentials in `.env`. If you only changed a `#graphql` fragment and want to regenerate types without a full dev/build cycle, run `npm run codegen` directly.

## Verifying a change in the browser

This is a server-rendered Hydrogen app — a change isn't confirmed working until you've actually loaded it:

1. `npm run dev` and wait for the `Local: http://localhost:3000` (or similar) URL to print.
2. Load the route you touched.
3. For anything involving hover/interaction timing (the mega menu is a good example — see [Storefront Navigation](Storefront-Navigation)), test the actual interaction, not just that the markup renders.

## Project layout

```text
app/
  components/   Shared storefront and UI components (ds/, ui/, product/, cart/, account/, home/, ...)
  context/      React context providers (e.g. WishlistContext)
  lib/          Catalog, admin, theme, and other application utilities — no React here
  routes/       React Router file-based routes (React Router 7 "flat routes" convention)
  styles/       Semantic design tokens and global CSS
public/         Static public assets
```

Reusable UI primitives live in `app/components/ui` (Radix wrappers: accordion, sheet, bottom-sheet, button). Semantic color, spacing, typography, motion, and responsive tokens live in `app/styles/tokens.css` — prefer referencing a token (`var(--surface-subtle)`, `var(--header-inset)`, etc.) over a raw hex value or magic number when styling.
