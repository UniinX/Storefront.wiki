# Product Taxonomy

A product in this storefront carries **three distinct, non-interchangeable pieces of taxonomy data**. Conflating them is an easy mistake to make (product objects have `tags`, `productType`, `collections`, and metafields that all *look* like they could answer "what category is this?") — this page exists so you don't have to rediscover the distinction by reading a stack trace.

## The three concepts

| Field on the normalized product | Source in Shopify | Example |
|---|---|---|
| `collection` | The `custom.collection_name` metafield | `"Solids"` |
| `category` | Shopify's built-in **Standard Product Taxonomy** field, `product.category` | `"T-Shirts"` |
| `collections` | Actual Shopify **collection memberships** (`product.collections.nodes`) | `["Solids", "Women's Classic T-Shirt"]` |

These can overlap in confusing ways — a product can belong to a Shopify *collection* literally named "T-Shirts" while its taxonomy *category* is also "T-Shirts", and its `custom.collection_name` metafield ("Solids") is a third, unrelated value describing a themed drop rather than a garment type. Do not assume any one of them can substitute for another.

## GraphQL: how to fetch it

```graphql
category {
  id
  name
}
```

fetched alongside the existing pattern for the metafield and memberships:

```graphql
collectionName: metafield(namespace: "custom", key: "collection_name") { value }
category { id name }
collections(first: 10) { nodes { id handle title } }
```

This trio is now present in every product fragment that renders a product card (`CollectionItem`, `ProductItem`, `SearchProduct`, `RecommendedProduct`, `RelatedProductCard`) and in the header's `MegaMenuProducts` query. If you add a new fragment for product cards, include all three — they're cheap fields and consumers increasingly expect them.

## Parsing: `app/lib/catalog.js`

```js
export function getProductCollection(product) {
  return product?.collectionName?.value ?? null;
}

export function getProductCategory(product) {
  return product?.category?.name ?? null;
}

export function getProductCollectionMemberships(product) {
  return (product?.collections?.nodes ?? [])
    .map((node) => node?.title)
    .filter(Boolean);
}

export function normalizeProductTaxonomy(product) {
  return {
    collection: getProductCollection(product),
    category: getProductCategory(product),
    collections: getProductCollectionMemberships(product),
  };
}
```

**Rule of thumb: don't derive `category` from `tags`, `productType`, or `collections.nodes`.** Those are legitimate signals for *other* purposes (see below), but they are not the product's taxonomy category, and guessing at one from the others is exactly the bug this data model exists to prevent.

### The one legitimate exception: `getProductCategoryCollections`

`catalog.js` also exports `getProductCategoryCollections(product)`, which *does* derive a label from `collections.nodes` titles (via a fuzzy `categoryLabel()` matcher against known garment-type keywords). This is intentionally separate from `getProductCategory` — it powers the **PLP filter sidebar** (`getCatalogFilterOptions`), which needs a `{label, value: collectionHandle}` pair so a filter selection can link to an actual Shopify collection page. That's a UI/filtering concern, not the product's canonical taxonomy, and the two should not be merged.

## Regression coverage

`app/lib/catalog.test.js` has the canonical example fixture: a product with

```text
custom.collection_name = "Solids"
Shopify category.name  = "T-Shirts"
collections membership = ["Solids", "Women's Classic T-Shirt"]
```

asserting `normalizeProductTaxonomy` returns `{collection: "Solids", category: "T-Shirts", collections: ["Solids", "Women's Classic T-Shirt"]}`, and that swapping in unrelated collection memberships never overwrites `collection` or `category`. If you touch this parsing logic, extend that fixture rather than writing a new one from scratch — it's the one place that encodes "these three fields must never leak into each other."

## Where this shows up downstream

- **PLP filter sidebar** (`CatalogFilters.jsx`) — "Category" filter uses `getProductCategoryCollections`, not `getProductCategory`.
- **Mega menu department shortcuts** (`Header.jsx`) — uses `getProductCategory` directly. See [Storefront Navigation](Storefront-Navigation) for how that data flows into clickable links.
- **Product detail page swatch/theme color** (`productCardTheme.js`) — reads the `collectionName` metafield only, via its own `getProductCollectionName` helper (not the one in `catalog.js` — yes, there are two similarly-named helpers in different files with slightly different null-handling; this is a known wart, not a bug).
