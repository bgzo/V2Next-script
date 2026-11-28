# AGENTS.md

V2Next is two Tampermonkey userscripts that inject a Vue 3 UI into v2ex.com: `pc` (desktop) and `mobile`. It is not a website — the dev servers only serve the userscript for installation, and the UI runs on v2ex.com.

## Layout

- `packages/core/` — shared TypeScript source with no build step (`package.json` `main` is `core.ts`): config defaults, types, reply nesting (`createList` / `createNestedList`), UI helpers. Imported as `@v2next/core` or `@v2next/core/types`; changes reach both bundles immediately.
- `packages/{pc,mobile}/src/main.ts` — per-bundle entrypoints. Each scrapes the live v2ex DOM with jQuery, fetches additional reply pages, sets `window.*` state, then mounts `section#app`. Scraping code is duplicated between the two, not shared.
- `packages/pc/src/App.vue` and `packages/mobile/src/pages/App.vue` — UI roots. Components are separate copies per bundle; shared UI changes must be applied to both trees.
- Reply pipeline: `window.parse` in each `main.ts` scrapes replies and fetches other pages; `core` builds the nested tree. Nesting bugs live in core, selector/page-fetch bugs in both `main.ts` copies.
- `packages/pc/dist/V2Next.user.js` — generated, committed build artifact. Never hand-edit.
- `NOTE.MD` — known bugs and v2ex topic IDs used for manual testing (Chinese).

## Commands

pnpm is pinned to 9.1.4. If the `pnpm` shim fails with corepack `Cannot find matching keyid`, use `npx pnpm@9.1.4` instead.

```bash
pnpm install
pnpm -C packages/pc run dev-pc            # port 5552
pnpm -C packages/mobile run dev-mobile    # port 5551
pnpm -C packages/pc run build-pc          # -> packages/pc/dist/V2Next.user.js
pnpm -C packages/mobile exec vite build   # -> packages/mobile/dist/V2Next-Mobile.user.js
```

- Do not use `pnpm --filter mobile`: `packages/mobile/package.json` is named `vite-project`, same as the root, so the filter matches nothing.
- `build-mobile` and `vue-tsc` are broken: vue-tsc 1.x crashes on TypeScript 5.9 with `Search string not found`. Use `vite build` directly; it does not typecheck.
- There are no tests, lint, formatter, or CI. Verify changes by building and exercising them on v2ex.com.

## Userscript gotchas

- `$` is jQuery injected globally by the userscript `@require`. It is not a dependency; do not import it.
- In app code import Tampermonkey APIs from `"gmApi"`, e.g. `import {GM_getValue} from "gmApi"`. The alias comes from `clientAlias` in each `vite.config.ts`; the default `$` collides with Vue macros. `packages/core` imports `vite-plugin-monkey/dist/client` instead.
- Shared helpers expect globals initialized by `run()` in `main.ts`: `window.config`, `window.user`, `window.parse`, `window.cb`, `window.stopMe`, `window.isLogin`, `window.pageData`. Types are in each package's `src/global.d.ts`.
- Userscript metadata (`name`, `version` 10.31 / 8.4, `@match`, update URLs) lives in `monkey.userscript` in `packages/{pc,mobile}/vite.config.ts`; the package.json versions are unrelated.
- Both bundles gate on `const isMobile = !document.querySelector('#Rightbar')`: pc mounts only on the desktop layout, mobile only when `#Rightbar` is absent. The mobile bundle silently does nothing in a desktop viewport.
- Runtime assumptions about v2ex HTML and fetched reply pages are brittle; check changes against real topics (edge cases in `NOTE.MD`).
- Mobile debug console: open with `?eruda=1` or set `localStorage['active-eruda'] = '1'`.
