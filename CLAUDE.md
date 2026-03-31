# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:3000 (auto-opens browser)
npm run build     # Build to ./build/
```

No test runner is configured.

## Architecture

This is a single-page React app (Vite + TypeScript + Tailwind) with all game logic in `src/App.tsx`. There are no routes, no state management library, and no backend.

**Game logic** (`src/App.tsx`):
- 3 treasure boxes are initialized with one randomly assigned treasure
- Clicking a box opens it: treasure gives +$150, skeleton gives -$50
- Game ends when treasure is found or all boxes are opened
- `motion/react` (Framer Motion) handles open/flip animations
- Audio files in `src/audios/` are imported directly as asset URLs and played via the Web Audio API (`new Audio(...)`)

**UI components** (`src/components/ui/`): shadcn/ui components — do not edit these directly; they are wrappers around Radix UI primitives styled with Tailwind + `class-variance-authority`.

**Assets**:
- `src/assets/` — `treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png`
- `src/results/` — `key_hover.png` (not currently used in App.tsx)
- `src/audios/` — `chest_open.mp3`, `chest_open_with_evil_laugh.mp3`

**Other components**:
- `src/components/figma/ImageWithFallback.tsx` — `<img>` wrapper that renders an SVG placeholder on load error; available for use but not used in App.tsx currently.

**Path alias**: `@` resolves to `src/` (configured in `vite.config.ts`).

**Build output**: `./build/` (not `dist/`).

**Vite config note**: `vite.config.ts` contains versioned package aliases (e.g., `'vaul@1.1.2': 'vaul'`) to handle Figma-generated imports that include version suffixes. No `tsconfig.json` exists at the root; TypeScript is handled by Vite's SWC plugin.

## Deployment

**Vercel**: `vercel.json` sets `outputDirectory` to `build/` (Vercel defaults to `dist/`). Run `/deploy_vercel` (custom command in `.claude/commands/deploy_vercel.md`) to build and deploy to production. Requires `vercel` CLI and an authenticated session (`vercel login`).
