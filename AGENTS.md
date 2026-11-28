# AGENTS.md

Repository context and conventions for `digital-dash`, an automotive digital dashboard web app built with SvelteKit, Svelte 5, TypeScript, Tailwind CSS v4, and Vite.

## Project Goal & Runtime Environment

- **Target Deployment:** Runs inside a car on a **Raspberry Pi**, **completely offline** (no internet connectivity required or available at runtime).
  - Do not introduce external CDN dependencies, remote fonts, or online API calls; everything needed at runtime must be bundled or served locally.
- **Planned Hardware & Data Pipeline (Backend Not Yet Implemented):**
  - The Raspberry Pi will read **analog vehicle signals via its hardware pins**, and a **Node.js backend** (most likely integrated with SvelteKit) will broadcast telemetry updates over a **WebSocket** to the frontend for real-time visualization.
  - The current repository is frontend-only (`vite.config.ts` still uses `@sveltejs/adapter-auto`); implementing the Pi Node.js + WebSocket server will likely require switching to `@sveltejs/adapter-node` or a custom Node server entrypoint.
  - Keep sensor/telemetry visualization decoupled from hardware I/O so the dashboard remains testable off-device (e.g., via simulated/manual controls in `src/routes/+page.svelte`) and keep SVG updates lightweight for Raspberry Pi rendering performance.

## Stack & Configuration

- **Framework:** SvelteKit (`@sveltejs/adapter-auto`) with **Svelte 5 in forced runes mode** (`vite.config.ts` sets `runes: true` for all project files outside `node_modules`).
- **TypeScript:** `strict: true` (`tsconfig.json`).
- **Styling:** Tailwind CSS v4 via `@tailwindcss/vite` imported in `src/routes/layout.css` (note: `layout.css` also defines global base `button` styles).
- **Package Imports:** `package.json` defines `#lib` (`./src/lib/index.js`) and `#lib/*` (`./src/lib/*`). Prefer `#lib/...` over relative `../../` imports when referencing `src/lib/`.

## Architecture & SVG Rendering Pattern

- **Shared SVG Canvas:** Dashboard widgets in `src/lib/components/` are SVG fragments (not standalone HTML/SVG wrappers). They are rendered inside a single root `<svg>` element in `src/routes/+page.svelte` and accept coordinate props (`x`, `y`) to position themselves on the canvas.
  - Keep new gauges and indicators as SVG fragments (`<g>`, `<circle>`, `<rect>`, `<line>`, `<text>`, SMIL `<animate>`, etc.) positioned relative to `x` and `y` so they compose cleanly inside the root `<svg>`.
  - Avoid `id` collisions inside SVG `<defs>` (for example, `DotDigits.svelte` defines `<filter id="led-glow">`) if a component may be mounted multiple times.
- **Key Files:**
  - `src/routes/+page.svelte` — main dashboard canvas and interactive test controls (notes planned widgets: boost gauge, spark indicator, coolant temp x2, RPM, GPS speed, RPM slider).
  - `src/lib/gear.ts` — `Gear` union type (`'R' | 'N' | 1 | 2 | 3 | 4 | 5`), `gearUp`/`gearDown` helpers, and 7x5 `GLYPHS` bitmaps for `DotDigits.svelte`.
  - `src/lib/random.ts` — shared random helpers used by particle animations (`LineAirParticle.svelte`).
  - `src/lib/components/` — SVG dashboard components (`SpeedGauge`, `RPMGauge`, `GearIndicator`, `DotDigits`, `TvisIndicator`, `BooleanIndicator`, `LineAirParticle`, `AirParticle`). Note that `RPMGauge.svelte` and `AirParticle.svelte` are early/WIP components.
- **Reference Photos:** `20251008_194512.jpg` and `Rally_gear_indicator.jpg` in the repo root are visual reference images; leave them untouched unless asked.

## Coding Conventions

- **Svelte 5 Runes:** Always use `$props()`, `$state()`, `$derived()`, and `$effect()`, plus standard event attributes (`onclick={...}` rather than `on:click`). Do not use legacy `export let` props or `$:` reactive statements.
- **Formatting (`prettier.config.js`):**
  - Tabs (`useTabs: true`)
  - Single quotes (`singleQuote: true`)
  - No trailing commas (`trailingComma: 'none'`)
  - `printWidth: 100`
  - Uses `prettier-plugin-svelte` and `prettier-plugin-tailwindcss` (pointing to `./src/routes/layout.css`).
- **Linting (`eslint.config.js`):** Uses `@eslint/js`, `typescript-eslint` (`recommendedTypeChecked` with `projectService: true`), `eslint-plugin-svelte`, and Prettier integration. All Svelte/TS code—including action callbacks and helper parameters—must satisfy strict type-checked ESLint rules (avoid implicit `any`).

## Verification Commands

Run relevant checks after making changes:

- `npm run check` — runs `svelte-kit sync && svelte-check --tsconfig ./tsconfig.json`
- `npm run lint` — runs `prettier --check . && eslint .`
- `npm run format` — formats the repo with Prettier
- `npm run build` — verifies the production Vite/SvelteKit build
- `npm run dev` — starts the local Vite dev server
