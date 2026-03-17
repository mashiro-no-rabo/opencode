# Modifications from upstream opencode

This file documents all custom modifications applied on top of the upstream opencode codebase. When merging future upstream changes, reproduce these modifications.

## 1. Serve frontend from local build instead of proxying to app.opencode.ai

**Goal:** The upstream `opencode web` reverse-proxies all frontend assets from `https://app.opencode.ai`. We build the app locally and serve from disk instead, making the web interface fully self-contained and offline-capable.

**Build step (one-time, or after frontend changes):**

```bash
cd packages/app && bunx vite build
```

This produces `packages/app/dist/` with all static assets.

**Files changed:**

- `packages/opencode/src/server/server.ts`:
  - Added `import path from "path"` and `import { existsSync } from "fs"`
  - Added `GET /__favicon__` route that serves a local favicon file via `Bun.file()`
  - Replaced the catch-all proxy with: first check `packages/app/dist/` for local assets, serve them directly with `Bun.file()`. For HTML requests (root `/` or SPA fallback), apply title/favicon rewriting. Falls back to the upstream proxy only if no local `dist/` exists.

**Behavior:**

- If `packages/app/dist/` exists → serves locally (no internet needed)
- If `packages/app/dist/` does not exist → falls back to proxy (original behavior)

## 2. Custom Favicon (via CLI/config, local file path)

**Goal:** Allow setting a custom favicon from a local file path via `--favicon` CLI flag or `server.favicon` in `opencode.json`. The file is served via a `/__favicon__` route.

**Files changed:**

- `packages/opencode/src/config/config.ts` — Added `favicon: z.string().optional()` to `Config.Server` schema
- `packages/opencode/src/cli/network.ts` — Added `--favicon` CLI option; resolved from CLI flag → config fallback
- `packages/opencode/src/server/server.ts` — `createApp` and `listen` accept `favicon?` option; `GET /__favicon__` route serves the file from disk; HTML rewriting strips existing favicon `<link>` tags and injects `<link rel="icon" href="/__favicon__">`

**Usage:**

```bash
opencode web --favicon /path/to/icon.png
```

or in `opencode.json` (only use with new build — old versions will reject unknown keys due to `strict()` schema):

```json
{ "server": { "favicon": "/path/to/icon.png" } }
```

## 3. Custom Page Title (via CLI/config)

**Goal:** Allow setting a custom `<title>` for the web interface via `--title` CLI flag or `server.title` in `opencode.json`.

**Files changed:**

- `packages/opencode/src/config/config.ts` — Added `title: z.string().optional()` to `Config.Server` schema
- `packages/opencode/src/cli/network.ts` — Added `--title` CLI option; resolved from CLI flag → config fallback
- `packages/opencode/src/server/server.ts` — HTML rewriting replaces `<title>...</title>` with the custom title

**Usage:**

```bash
opencode web --title "My Custom Title"
```

## 4. Sound Notifications Disabled by Default

**Goal:** All sound notifications (agent, permissions, errors) are disabled by default instead of enabled.

**Files changed:**

- `packages/app/src/context/settings.tsx` — Changed `agentEnabled`, `permissionsEnabled`, `errorsEnabled` defaults from `true` to `false` in `defaultSettings.sounds`

**Note:** Users can still enable sounds in Settings > Sounds. This only changes the out-of-box default. Requires rebuilding the app (`bunx vite build` in `packages/app`).

## 5. Custom Font via Free Text Input (default: Fira Code)

**Goal:** Replace the fixed font dropdown with a free-text input field so users can type any font name. Default changed from "IBM Plex Mono" to "Fira Code".

**Files changed:**

- `packages/app/src/context/settings.tsx`:
  - Default `appearance.font` changed from `"ibm-plex-mono"` to `"Fira Code"`
  - `monoFontFamily()` updated: if the font string doesn't match a known preset key, it wraps the raw string in quotes and appends the generic monospace fallback stack
- `packages/app/src/components/settings-general.tsx`:
  - Removed `fontOptions` / `fontOptionsList` arrays
  - Replaced the `<Select>` font dropdown with a `<TextField>` text input (import added)
  - The input shows the current font value, styled with that font for live preview

**Note:** Requires rebuilding the app (`bunx vite build` in `packages/app`).

## Compatibility notes

- **Config file (`opencode.json`):** The `server.title` and `server.favicon` fields will cause old/upstream versions to fail to start (the `Config.Server` schema uses `.strict()` which rejects unknown keys). Use CLI flags `--title`/`--favicon` instead if you need to run both old and new versions.
- **Frontend changes (mods 4, 5):** Only take effect when serving from the local build. If falling back to the proxy, the upstream UI is served unchanged.
