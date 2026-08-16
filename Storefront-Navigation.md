# Storefront Navigation

`app/components/Header.jsx` renders the floating desktop header, its Radix-powered mega menu (Men / Women / Collections / More), and a separate Sheet-based mobile nav. This page covers the two non-obvious parts: how department category shortcuts are derived, and a CSS gotcha behind the mega menu's hover behavior.

## Department category shortcuts

Hovering "Men" or "Women" opens a panel with up to six category shortcuts (e.g. "T-Shirts", "Hoodies"). These come from `deriveDepartmentCategories(products)` in `Header.jsx`, fed by the `MegaMenuProducts` GraphQL query in `app/root.jsx`.

```js
function deriveDepartmentCategories(products) {
  return Object.fromEntries(
    SHOP_DEPARTMENTS.map((department) => {
      const categories = new Map();
      for (const product of products) {
        if (!belongsToDepartment(product, department.key)) continue;
        const category = getProductCategory(product); // see Product Taxonomy
        if (!category || categories.has(category)) continue;
        categories.set(category, {
          label: category,
          to: categoryHref(department.key, category),
        });
      }
      return [department.key, [...categories.values()].slice(0, 6)];
    }),
  );
}
```

Two things worth knowing:

1. **Category comes from `getProductCategory` (the real Shopify taxonomy field), not from guessing off `tags`/`productType`.** See [Product Taxonomy](Product-Taxonomy) for why that matters. If a product has no `category`, it simply doesn't contribute a shortcut — there's no fallback derivation, and the panel shows an empty-state message rather than a guessed label.
2. **`belongsToDepartment` treats gender-neutral products as belonging to *both* Men and Women:**

```js
function belongsToDepartment(product, department) {
  const tags = (product.tags ?? []).map((tag) => tag.toLowerCase());
  if (tags.includes(department) || tags.includes('unisex')) return true;
  return !tags.includes('men') && !tags.includes('women');
}
```

A product tagged `unisex`, *or a product with no gender tag at all*, shows up under both departments. Only a product explicitly tagged `men` (and not `women`/`unisex`) is Men-only, and vice versa.

### Where the links go

Category shortcuts don't link to a Shopify collection page (a taxonomy category isn't a routable collection). They link into the catalog page's own search-filter params, which `getProductSearchQuery` in `catalog.js` already understands:

```js
function categoryHref(department, category) {
  const params = new URLSearchParams({type: category, collection: department});
  return `/collections/all?${params.toString()}`;
}
```

e.g. `/collections/all?type=T-Shirts&collection=men`.

## The mega menu hover gotcha: `backdrop-filter` and containing blocks

The mega menu's dropdown panel (`NavigationMenu.Content`) is `position: fixed`, positioned some distance below the header. Radix's built-in hover-to-close behavior gives the user a **150ms grace period** after the pointer leaves the trigger button, during which it waits to see if the pointer lands on the dropdown content before actually closing.

If there's a real, non-hoverable gap between the trigger and the panel, a user moving their mouse at normal (not instant) speed can spend more than 150ms crossing that gap — and the menu snaps shut before they ever reach it. This is exactly what was happening here, for a reason that isn't visible by reading the Tailwind classes alone:

> **`motion.header` uses `backdrop-blur-xl` (`backdrop-filter: blur(...)`)`.** Per the CSS spec, an element with a non-`none` `backdrop-filter` establishes a new **containing block** for its `position: fixed` descendants — in Chromium, at least. That means `NavigationMenu.Content`'s `top` offset was being measured from the *header's own box*, not the viewport, silently producing a much larger real gap than the CSS numbers implied.

### The fix

Rather than trying to hand-tune a `top` value against a moving containing-block origin, the panel is now structured so its **outer hoverable shell has zero real gap from the trigger**, and the *visual* gap (the nice floating-panel look) comes from `padding-top` on that same shell instead of from `top` positioning:

```jsx
<NavigationMenu.Content className="radix-navigation-content fixed left-1/2 top-[58px] hidden w-[calc(100vw-2*var(--header-inset))] max-w-[var(--content-max)] -translate-x-1/2 pt-9 lg:block">
  <div className="overflow-hidden rounded-xl border border-border bg-surface text-foreground shadow-[var(--shadow-overlay)] lg:grid lg:grid-cols-[0.8fr_1.4fr_1fr]">
    <DepartmentMenu ... />
  </div>
</NavigationMenu.Content>
```

The outer `NavigationMenu.Content` div is the thing Radix attaches its `onPointerEnter`/`onPointerLeave` hover-tracking to — since its box (including the transparent `pt-9` padding) now touches the trigger's own bottom edge, the pointer is *always* inside either the trigger or the content, at any mouse speed, with no timing race. The rounded/bordered/shadowed visual chrome moved to an **inner** `<div>` so the visible panel still looks identical, `data-[state=open]` animation included — only the underlying hoverable hit-box changed.

### If this breaks again

If the mega menu starts feeling "sticky" or closes prematurely again:

1. Check whether `top-[58px]` still matches the trigger's real bottom edge — that number is `header height (72px at `lg`) minus the trigger's vertical inset within the header row`, and it's fragile to header height/padding changes. If the header's height classes (`lg:h-[72px]` etc.) change, this needs recomputing.
2. Verify empirically, not just visually — `getBoundingClientRect()` on the trigger and on `.radix-navigation-content[data-state="open"]` should show `content.top <= trigger.bottom`. A visual screenshot of the open panel looking fine tells you nothing about whether the *hover* actually survives a slow mouse movement.
3. Don't "fix" it by increasing Radix's `delayDuration`/`skipDelayDuration` props — those control the *open* delay, not the close grace period, and won't touch this bug.

## Mobile navigation

The mobile nav (`MobileNavigation`, rendered inside a `Sheet`) is a completely separate code path — it doesn't use `NavigationMenu` at all, so it's unaffected by anything on this page. It reuses `deriveDepartmentCategories`'s output for its accordion category links.
