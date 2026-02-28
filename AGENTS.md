# Repository Guidelines

## Project Structure & Module Organization
- `index.html`: App shell that loads the module entry.
- `main.js`: Three.js bootstrap (renderer, scene, camera, loop). Add new features as small ES modules and import them here (e.g., `./modules/controls.js`).
- `public/`: Static assets (textures, models, audio). Refer to files as `/texture.png` at runtime.
- As the project grows, consider moving source to `src/` and keeping `main.js` as the entry.

## Build, Test, and Development Commands
- `npm install`: Install dependencies.
- `npx vite`: Start the dev server with hot reload (default http://localhost:5173).
- `npx vite build`: Production build to `dist/`.
- `npx vite preview`: Serve the production build locally.

## Coding Style & Naming Conventions
- **Language:** JavaScript ES modules; 2‑space indentation; use semicolons; single quotes preferred.
- **Naming:** camelCase for variables/functions; PascalCase for classes; kebab-case for filenames/modules; lowercase-hyphenated asset names.
- **Imports:** `import * as THREE from 'three'` (avoid deep subpath imports unless necessary).
- **Structure:** Keep rendering/update logic small and composable (e.g., `systems/animation.js`, `systems/resizer.js`). Add short module headers describing purpose.

## Commit & Pull Request Guidelines
- **Commits:** Imperative, present tense; prefix scope when helpful (e.g., `feat: add orbit controls`, `fix: correct camera aspect`). Reference issues with `#123`.
- **PRs:** Include a concise description, linked issues, screenshots/video for visual changes, and reproduction or testing steps. Keep diffs focused; avoid adding large binaries without context.

## Architecture Overview
- **Runtime:** Browser app using Vite bundling and Three.js rendering.
- **Entry loop:** `main.js` owns the render loop (`requestAnimationFrame`), scene creation, and resize handling. Encapsulate features (controls, loaders, UI) as importable modules to keep `main.js` minimal.

## Security & Configuration Tips
- Do not commit secrets or API keys. If needed, use Vite env files (`.env.local`) and read via `import.meta.env`.
- Place only public assets in `public/`; all files there are served as‑is.
