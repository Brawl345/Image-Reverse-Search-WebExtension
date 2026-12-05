# Reverse Image Search WebExtension

TypeScript, Svelte 5 options page (`source/options/`), service worker (`source/service-worker/`), bundled by `build.ts` (esbuild) into `public/build/`.

## Commands

- `npm run build`: production build
- `npm run check`: svelte-check (`.ts` and `.svelte`), Oxlint, Oxfmt check, Vitest, `web-ext lint`. Run after every change
- `npm run format`: Oxfmt, including `.svelte` files
- Never run `npm run dev` (watcher) or `start:*` (the user starts the browser)

## Rules

- Every user-facing string goes through `getMessage` with a key in every `public/_locales/*/messages.json`. German uses "Du"
- Tests only for core code, none for Svelte components
- Options state lives in Svelte stores, not `$state`, so `chrome.storage.sync.set` gets plain objects. Child components bind to `$options.storageProviders[index].field` and `$derived` only primitives from it: a bound mutation keeps the object reference, so object props and `$derived(object)` stay stale
- `typescript` stays on 6.x: `svelte-check` does not support TypeScript 7
