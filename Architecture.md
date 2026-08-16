# Architecture

## Routing

Routes live in `app/routes` using React Router 7's flat-file convention (`collections.$handle.jsx`, `account.orders.$id.jsx`, etc.). Each route module typically exports:

- `loader({context, request})` — runs on the server, calls `context.storefront.query(...)` (or `context.customerAccount`/`context.cart` for those flows) and returns loader data
- A default component that reads that data via `useLoaderData()`
- Sometimes `action(...)` for form submissions (cart mutations, admin forms, auth)

Notable route groups:

| Prefix | What it is |
|---|---|
| `collections.*`, `products.$handle`, `search` | Public catalog browsing and PDP |
| `account.*` | Customer account area (orders, addresses, wishlist, profile) — backed by the Customer Account API |
| `admin.*` | Internal tooling for managing designs/products — see [Admin Console](Admin-Console) |
| `cart.*` | Cart line management |
| `blogs.*`, `pages.$handle`, `policies.*` | Shopify content (articles, pages, policies) |

## The GraphQL fragment pattern

There is **no single shared "product query" file**. Each route that needs product cards defines its own inline `#graphql` fragment, e.g.:

- `CollectionItem` in `app/routes/collections.all.jsx`
- `ProductItem` in `app/routes/collections.$handle.jsx`
- `SearchProduct` in `app/routes/search.jsx`
- `RecommendedProduct` in `app/routes/_index.jsx`
- `RelatedProductCard` in `app/routes/products.$handle.jsx`
- `MegaMenuProducts` (inline, no fragment) in `app/root.jsx`

These fragments overlap heavily (most request the same custom metafields, `variants`, `priceRange`, `featuredImage`) but are **not deduplicated into a shared fragment file**. This is a deliberate-enough pattern that it's worth respecting rather than "fixing" unilaterally: when you add a field to one fragment (e.g. `category { id name }`, see [Product Taxonomy](Product-Taxonomy)), check whether the other fragments that render similar product cards need the same field, but don't assume they all do — some routes only need a subset (e.g. the mega menu never needed `collections`).

After changing any `#graphql` string, regenerate types:

```bash
npm run codegen
```

This hits your configured store's schema and rewrites `storefrontapi.generated.d.ts` (and `customer-accountapi.generated.d.ts`). **Never hand-edit those generated files** — they're overwritten wholesale by codegen and any manual edit will silently disappear on the next run.

## Data flow: loader → normalize → render

A typical catalog page follows this shape:

1. **Loader** reads `request.url` search params (`type`, `theme`, `collection`, `color`, `q`, `sort`) and builds a Storefront Search API query string via `getProductSearchQuery()` in `app/lib/catalog.js`.
2. **`context.storefront.query(...)`** runs the route's GraphQL query/fragment against Shopify.
3. **Normalization helpers in `app/lib/catalog.js`** shape the raw response for rendering — `groupCatalogFamilies` (dedupe by product family), `getCatalogFilterOptions` (build the PLP filter sidebar), `normalizeProductTaxonomy` (see [Product Taxonomy](Product-Taxonomy)).
4. **Components render** the normalized shape — `ProductCard`, `Configurator`, `Header`'s mega menu, etc.

`app/lib/catalog.js` is the closest thing to a "product parser" in this codebase — most product-shape logic that isn't presentational belongs there, not scattered across components.

## Component organization

```text
app/components/
  ds/              Design-system primitives re-exported for product rendering (ProductCard, etc.)
  ui/               Radix-based low-level primitives: accordion, sheet, bottom-sheet, button
  product/          PDP/PLP-specific components: Configurator, ProductInfo, ProductFamilySelector, CatalogFilters
  cart/, account/, home/, collection/, about/, content/, motion/
  Header.jsx        Site header + desktop mega menu + mobile nav sheet
  Footer.jsx
```

State that needs to persist across the whole app (not just a route) lives in `app/context` — currently `WishlistContext`, which persists to `localStorage` client-side (no server/account sync).

## Design tokens

`app/styles/tokens.css` defines semantic CSS custom properties (`--surface`, `--surface-subtle`, `--border`, `--header-inset`, `--shadow-overlay`, etc.) with light/dark variants under `:root[data-theme='dark']` and `.dark`. Components should reference these tokens in Tailwind arbitrary values (`bg-[var(--surface-subtle)]`) or the pre-wired token-backed utility classes, rather than hardcoding hex colors — this is what keeps dark mode and future rebrands centralized.
