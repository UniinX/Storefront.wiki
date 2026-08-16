# UniinX Storefront Wiki

UniinX is a responsive ecommerce storefront built on **Shopify Hydrogen** and **React Router**, deployed to **Shopify Oxygen**. This wiki documents how the codebase is organized, the conventions it follows, and the parts of the system that aren't obvious from reading a single file.

For install/run instructions, start with the [repository README](https://github.com/UniinX/Storefront#readme) — this wiki complements it with deeper explanations, not a duplicate quick start.

## Pages

- **[Getting Started](Getting-Started)** — local dev setup, environment configuration, day-to-day commands
- **[Architecture](Architecture)** — how routes, components, and `app/lib` fit together; the loader → GraphQL → normalize → render data flow
- **[Product Taxonomy](Product-Taxonomy)** — the `collection` / `category` / `collections` distinction, the metafields behind it, and the GraphQL conventions for product queries
- **[Storefront Navigation](Storefront-Navigation)** — how the mega menu derives its category shortcuts, and the CSS containing-block gotcha behind its hover behavior
- **[Admin Console](Admin-Console)** — the internal `/admin` tools for managing designs, product families, and publishing
- **[Testing](Testing)** — Vitest conventions, what's covered, and how to add coverage for new code
- **[Deployment](Deployment)** — how builds ship to Shopify Oxygen (high-level; operational secrets live outside this wiki)

## Tech stack at a glance

| Layer | Choice |
|---|---|
| Storefront framework | Shopify Hydrogen on React Router 7 |
| Styling | Tailwind CSS v4 + semantic design tokens (`app/styles/tokens.css`) |
| UI primitives | Radix UI (`@radix-ui/react-*`), wrapped in `app/components/ui` |
| Animation | Framer Motion |
| Testing | Vitest + Testing Library (jsdom) |
| Hosting | Shopify Oxygen, deployed via GitHub Actions |
| Admin data | Shopify Admin GraphQL API (`app/lib/admin.js`) — metaobjects, metafields, draft products |

## Conventions worth knowing before you dig in

- **Product taxonomy is three separate concepts, not one.** See [Product Taxonomy](Product-Taxonomy) before touching anything that reads `collectionName`, `category`, or `collections` off a product.
- **GraphQL fragments are duplicated per-route, not shared from one file.** Each route (`collections.all.jsx`, `search.jsx`, `products.$handle.jsx`, etc.) defines its own inline `#graphql` fragment. When you add a field one place, check whether the other fragments need it too — see [Architecture](Architecture).
- **`storefrontapi.generated.d.ts` is generated, not hand-edited.** Run `npm run codegen` (needs a reachable store) after changing any `#graphql` query/fragment.
- **The `/admin` console is a separate authenticated area**, gated by a session flag (`requireAdmin`), not Shopify's own admin — see [Admin Console](Admin-Console).
