# Progress log

## 2026-12-07: design: dark NETSEC theme on the wireframes
- **Done:** Replaced the pink theme on all 9 canvas artboards with a dark "gunmetal and brass" daisyUI theme and Archivo type. Rewrote the Theme board (swatches, contrast, type specimen, the `globals.css` block).
- **Files:** wireframe canvas (artifact 6727b104…, version 1796653295-7f1e), `CLAUDE.md` UI rules.
- **Decisions:** The palette comes from rack steel and brass terminal hardware, not neon or hacker green. Brass is used only as a fill with dark text (7.5:1), never as text on dark. Headings use Archivo's width axis at 118%.
- **Not done / known issues:** `frontend/app/globals.css` still has the create-next-app defaults; the theme is not applied in code yet. The canvas has not been rendered or checked visually. About 50 middle-dot meta strings remain in the screen copy.
- **Next:** User review of the dark theme, then answers on the open SRS §16 decisions.

## 2026-12-07: setup: frontend scaffold, daisyUI, Claude Code skills
- **Done:**
  - Created the Next.js 16 app in `frontend/` (App Router, TypeScript, Tailwind v4, ESLint, `@/*` alias). Installed daisyUI 5.8.3 and registered it in `app/globals.css`.
  - Installed the Claude Code skills (senior-backend, senior-architect, senior-security, frontend-design, daisyui, shadcn) in `.claude/skills/`.
  - Wrote the README and CLAUDE.md.
- **Files:** `frontend/`, `frontend/app/globals.css`, `.claude/skills/`, `skills-lock.json`, `README.md`, `CLAUDE.md`.
- **Decisions:**
  - Kept the default create-next-app layout, with no `src/` folder.
  - shadcn is not initialised. Its theme variables collide with daisyUI's `--color-primary`, so it waits for a decision.
- **Not done / known issues:**
  - daisyUI still uses its default light and dark themes, and CLAUDE.md bans built-in themes. The custom theme needs the brand colour.
  - The Laravel backend is not scaffolded.
  - The ponytail plugin must be installed by each developer.
  - `docs/git/git.md` is missing, and no git repo exists yet.
  - Generated boilerplate page only; build and lint pass.
- **Next:** Confirm the SRS §16 decisions and the brand colour, scaffold Laravel (PHP 8.2 means Laravel 12), then the Phase 1 design: ERD, routes and role-permission matrix.
