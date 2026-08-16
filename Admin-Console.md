# Admin Console

`/admin/*` is an internal tool for the UniinX team to manage designs, product families, and catalog publishing — **it is not Shopify's own `/admin`**, and it's a separate authentication mechanism from customer accounts.

## Authentication

- `app/routes/admin_.login.jsx` accepts a passcode (`ADMIN_PASSCODE` env var) and sets `session.set('admin_authenticated', true)` plus a timestamp.
- Every other `/admin/*` route sits under `app/routes/admin.jsx`, whose `loader` calls `requireAdmin(context)` (in `app/lib/admin.js`) before rendering anything.
- `requireAdmin` checks the session flag **and** that it isn't older than `ADMIN_SESSION_TTL_MS` (currently 1 hour); an expired or missing session redirects to `/admin/login`.
- Signing out (`Form method="POST"` in the admin layout) clears both session keys.

This is a shared-passcode gate suitable for a small internal team, not a per-user permission system — don't extend it to model roles/permissions without redesigning the session shape first.

## Pages

| Route | Purpose |
|---|---|
| `admin._index.jsx` | Dashboard landing |
| `admin.designs.jsx` / `admin.designs.new.jsx` | Manage `uniinx_design` metaobjects (typographic design assets) |
| `admin.products.jsx` / `admin.products.new.jsx` | Create draft products and their size/color variants |
| `admin.review.jsx` | QA & publishing — presumably the step before a draft product goes live |
| `admin.setup.jsx` | One-time/idempotent Shopify schema setup (metaobject + metafield definitions) |

## The Shopify Admin API wrapper: `app/lib/admin.js`

All Admin GraphQL calls go through `adminQuery(query, variables, env)`, which:

- Builds the request against `https://${env.PUBLIC_STORE_DOMAIN}/admin/api/2026-04/graphql.json`
- Authenticates with `env.SHOPIFY_ADMIN_ACCESS_TOKEN`
- Times out after 15 seconds
- Throws on both transport errors and any `payload.errors` in the GraphQL response

`adminQueryAll(query, variables, env, getConnection)` is the pagination helper — pass a function that plucks the `{nodes, pageInfo}` connection out of the response shape, and it pages through automatically.

### Schema bootstrapping

`initializeAdminSchema(env)` (used by `admin.setup.jsx`) idempotently ensures:

- The `uniinx_design` metaobject definition exists (`getOrCreateDesignMetaobjectDefinition`)
- The `product_family` metaobject definition exists (`getOrCreateProductFamilyDefinition`)
- All entries in `PRODUCT_METAFIELD_DEFINITIONS` exist as `custom.*` product metafield definitions (`ensureProductMetafieldDefinitions`)

Each of these **verifies rather than overwrites** if the definition already exists — `verifyMetaobjectDefinition` checks field types and Storefront-read access match expectations, and *reports* a mismatch rather than mutating merchant-configured schema. If you add a new custom field the storefront depends on, add it to `PRODUCT_METAFIELD_DEFINITIONS` (or the relevant `*_FIELDS` array) here, then re-run setup — don't create it by hand in the Shopify admin and let it drift from what this file expects.

### Creating a product

`createShopifyDraftProduct(productData, env)` is a multi-step, best-effort-transactional flow:

1. `productCreate` — title, type, vendor, tags, `status: DRAFT`, options
2. `productVariantsBulkCreate` — size/color variants with SKU + weight
3. `metafieldsSet` — the `custom.*` metafields (design reference, family reference, color, language, etc.)
4. Optionally `addProductToFamily` — appends the new product ID to a `product_family` metaobject's `products` list

If any step after product creation fails, the product is deleted (`deleteShopifyProduct`) to avoid leaving a half-configured draft behind — check the `catch` block in `createShopifyDraftProduct` before changing this flow, since it's what keeps failed admin submissions from littering the store with broken drafts.

### Publishing

`publishProductToStorefront(productId, env)` requires `env.SHOPIFY_STOREFRONT_PUBLICATION_ID` to be set — without it, the function throws rather than silently activating a product that isn't actually reachable on the storefront's sales channel. It activates the product, publishes it to that publication, confirms the publication actually took (`publishedOnPublication`), and finally sets `custom.catalog_status = "Published"`.

## SKU convention

Draft product variants are created with SKUs of the shape `UNX-{designCode}-{garmentTypeCode}-{colorCode}-{size}`, built in `app/routes/admin.products.new.jsx`'s `buildVariants()`. Garment type and color codes are derived by truncating/uppercasing the input (see `admin.test.js` for exact expected output, e.g. `generateVariantSku('OTS', 'T-Shirt', 'White', 'XL')` → `'UNX-OTS-T-S-WHI-XL'`).
