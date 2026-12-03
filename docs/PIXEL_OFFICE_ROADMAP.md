# Pixel Office — Phase 1 plan

Pixel Office is a community fork and visual evolution of Munder Difflin. The goal is to keep the upstream multi-agent runtime and local-first workflows working while making the office feel like a polished, modern pixel-art workspace.

## Product principles

- Preserve the upstream agent orchestration, terminal, task ledger, memory, integrations, and safety controls.
- Make the office scene the visual heart of the product, not a replacement for the management tools.
- Use a calm blue/teal product palette with warm wood, daylight, greenery, and readable neutral surfaces.
- Keep pixel-art rendering crisp; use the pixel display face sparingly and a readable UI face for controls and long-form text.
- Respect reduced-motion settings and maintain keyboard/focus accessibility.
- Keep desktop capabilities intact; do not expose local filesystem or process APIs to a browser renderer.

## Phase 1 — Visual foundation

- [x] Establish a blue/teal accent direction in CSS design tokens.
- [x] Align PixiJS world palette tokens with the CSS palette.
- [ ] Review the running office scene at common desktop sizes and tune contrast, framing, and floor readability.
- [ ] Refresh the agent dock, cards, and management panels as one coherent design system.
- [ ] Replace remaining Munder Difflin product-facing branding with Pixel Office branding while retaining upstream attribution and license notices.
- [ ] Run type checks and focused tests after each visual change.

## Phase 2 — Office experience

- Improve room zoning and visual hierarchy (work area, meeting area, break area).
- Give agent roles clearer visual identity without changing their underlying IDs or persisted data.
- Improve responsive camera framing and interaction affordances.
- Keep status, task, and activity information available without relying on color alone.

## Phase 3 — Web and desktop delivery

The current repository is an Electron application (electron-vite, Electron main process, node-pty, local filesystem and SQLite dependencies). A browser build is therefore not just a CSS breakpoint: it needs a separate web-safe runtime and backend boundary.

- Keep a shared React renderer and design system where possible.
- Isolate Electron-only APIs behind existing/prepared platform adapters.
- Add a web shell that talks to a trusted server for agent sessions, persistence, and task events.
- Never ship local process spawning, filesystem access, or secrets into the browser.
- Validate desktop builds independently from the web deployment.

## Working rules

- Develop on `pixel-office/phase-1-modern-office`; keep `main` unchanged until a reviewed release is ready.
- Prefer small, reversible commits.
- Preserve upstream MIT license and attribution; verify licenses for any new art, fonts, or third-party assets.
- Do not claim a build or test passed unless it has actually been run.