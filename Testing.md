# Testing

## Running tests

```bash
npm test                 # run once
npm run test:coverage    # with v8 coverage (text + html reporters)
```

Config lives in `vitest.config.js` at the repo root — **deliberately separate** from `vite.config.js`, because the main Vite config wires up the Hydrogen/Oxygen/React Router SSR plugins, which don't play well with jsdom component tests. If a test starts failing with SSR-plugin-shaped errors, check you're not accidentally picking up the wrong config.

- Environment: `jsdom`
- Globals: enabled (`describe`/`it`/`expect` available without importing)
- Setup file: `vitest.setup.js`
- The `~` alias (`app/`) works the same in tests as in the app

## What's covered

Tests are colocated with the code they test (`Foo.jsx` + `Foo.test.jsx` / `Foo.test.js` side by side), not in a separate `__tests__` tree. Coverage skews toward:

- **Pure logic in `app/lib`** — `catalog.js`, `admin.js`, `sizing.js`, `collectionTheme.js`, `context.js` — these are the highest-value tests in the repo since they're framework-agnostic and cheap to reason about.
- **Component behavior via Testing Library** — `Header.test.jsx`, `Configurator.test.jsx`, `ProductCard.test.jsx`, etc. — rendered with `@testing-library/react`, asserting on accessible roles/labels/hrefs rather than implementation details.

## Conventions to follow

- **Query by role/label, not by class or test-id.** Existing tests use `screen.getByRole('button', {name: 'Men', exact: true})`-style queries almost exclusively. `exact: true` matters here specifically — `'Men'` is a substring of `'Women'`, so an inexact role query for "Men" also matches the "Women" button.
- **Wrap components that need it.** Several components depend on context providers or routing — check the existing `render(...)` wrapper in a component's test file before writing a new one (e.g. `Header.test.jsx`'s `renderHeader()` wraps in both `WishlistProvider` and `MemoryRouter`; `Configurator.test.jsx` does the same).
- **Mock narrowly.** `Configurator.test.jsx` mocks `AddToCartButton` specifically because it needs `useFetcher`, which isn't otherwise available in the test environment — it doesn't mock the whole component tree.
- **Test-driven for new logic.** When adding a new pure function to `app/lib`, write the test first, watch it fail, then implement — this codebase's `app/lib` tests read as intentional specs (see `catalog.test.js`'s taxonomy fixture), not after-the-fact coverage padding.
- **Regression tests should name the specific bug they prevent.** E.g. `catalog.test.js`'s `'does not let collection membership overwrite the collection or category fields'` — a future change that reintroduces that exact bug fails loudly with a descriptive test name, not a generic assertion.

## Things that unit tests can't catch

Some bugs in this codebase are only visible with real browser interaction — timing-sensitive hover behavior is the clearest example (see [Storefront Navigation](Storefront-Navigation)). jsdom doesn't model CSS containing blocks, `backdrop-filter`, or real pointer-event timing, so a component test asserting `data-state="open"` after `fireEvent.pointerEnter` can pass while the real browser experience is still broken. When you're touching anything CSS-positioning- or hover-timing-related, verify in an actual (or headless) browser, not just the test suite.

## CI gate

```bash
npm run ci   # npm test && npm run lint && npm run build
```

This is what should pass before a PR merges — it's also literally what `npm run ci` runs locally, so there's no separate CI-only script to keep in sync.
