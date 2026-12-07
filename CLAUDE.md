# NETSEC: rules for every task

Source of truth for scope: [docs/NETSEC_System_Requirements_Specifications.pdf](docs/NETSEC_System_Requirements_Specifications.pdf). Do not invent features beyond it. List anything unspecified as an open requirement and ask before you make a major decision.

Stack: `frontend/` holds Next.js (App Router, TypeScript, Tailwind v4, daisyUI v5). `backend/` holds Laravel (API).

## Domain rules (never blur these)
- No public sign-up. Admins create accounts, and instructors invite students only to their own classes. Instructors can never create or modify admin accounts.
- Student and instructor **Reports** submit and track technical or account support tickets. Admin **Reports** manages those tickets. Grades and grade exports live under **Grades** only.
- Admin activity templates are reusable starting points. Instructor activities are separate records (their own class, schedule, deadline and config). A template edit must never silently change existing activities: snapshot the template or record its version.
- The admin hardware inventory is the authoritative source for activity hardware. Instructors and students can only read it.
- Enforce RBAC on the backend for every request and every record (role + ownership + class membership), not only by hiding UI.
- Development goes phase by phase (SRS §13), building and testing each phase incrementally.

## Standing rules
- **Migrations:** check existing migrations first and modify one when that is possible and appropriate. Create a new migration only as a last resort. Never edit a migration that has already run on a shared or production DB.
- **Queries:** no N+1 (`with()`, `withCount()`). Select only the columns you need. Filter, sort and aggregate in the DB. Use `exists()` for presence checks and `chunk()`/`lazy()` for big sets.
- **Indexes:** index WHERE, JOIN and ORDER BY columns and FKs, with composite indexes for common filters. Enforce uniqueness with DB unique constraints.
- **Pagination:** every growable list is paginated, with `per_page` capped at 100.
- **Concurrency:** wrap multi-step writes in `DB::transaction()`. Use `lockForUpdate()` or atomic conditional updates for contested resources.
- **Caching:** cache read-often, rarely-changing data and invalidate it on change. Never cache per-user or permission-dependent data under a shared key.
- **Frontend fetching:** no waterfalls (run requests in parallel). Don't refetch valid data. Debounce search and filter inputs. Disable submit while a request is pending. Prefer Server Components where they fit.
- **Rate limiting:** add throttle middleware on API routes, stricter on login, password reset and OTP. Return a clear 429.
- **Input limits:** max lengths on text, size and type limits on uploads, max counts on arrays and bulk inputs. No request may trigger unbounded work.
- **Queues:** emails, notifications and exports run as queued jobs. Batch inserts and updates.
- **Timeouts:** set them on external calls and handle failures gracefully.
- **No self-inflicted load:** no fast polling, no unbounded retries, correct `useEffect` dependencies.
- **Payloads:** use API Resources to return only the fields a screen needs. Never send sensitive fields.
- Performance never overrides security.
- Preserve the existing data-handling approach and architecture when you modify code. Stay strictly within scope, with no unrelated refactors.
- Fix root causes, not symptoms. Verify a suggested diagnosis before you act on it.
- Don't duplicate: search for an existing function, hook, service, endpoint, component or rule before you create one.
- Validate edge cases: failure, loading and empty states, duplicates, concurrency, stale data, network errors and auth.
- Never silently change requirements. Explain any conflict first.
- Document non-obvious decisions: cause, change, why it works, side effects.
- Check related flows (other roles, pages, devices) before you finish.
- **Protect data:** never run destructive commands (`migrate:fresh`, `migrate:reset`, `db:wipe`, drops, mass deletes) without asking first and saying what data will be lost. Prefer soft deletes and archiving.
- **Backend validation and authorization:** use Form Requests and policies on the specific record. Use Eloquent or parameter binding, never string-built SQL.
- **Exceptions:**
  - Never swallow errors.
  - Map exceptions centrally in `withExceptions` in `backend/bootstrap/app.php`, with custom exception classes for business errors.
  - Use one JSON error shape with the right status codes: 422, 401, 403, 404, 409, 429, 500.
  - Log with context, never secrets or PII. `APP_DEBUG=false` in production.
- **Frontend errors:**
  - Check `response.ok` on every request.
  - Handle loading, error and empty states.
  - Show 422 errors next to the matching fields and keep the user's input.
  - Allow no unhandled rejections.
  - Provide `error.tsx`, `not-found.tsx` and `global-error.tsx`.
- **Secrets:** keep them in `.env` only. Only `NEXT_PUBLIC_*` values reach the browser. Add every new variable to `.env.example`.
- Keep frontend and backend in sync: when an API contract changes, update every caller in the same change.
- No new dependencies without a reason. Say what was added and why.
- Follow existing conventions: Laravel in `backend/`, Next.js App Router in `frontend/`.
- Verify before reporting done (lint, type check, tests, build). Say plainly when something was not tested or a check failed.

## UI rules (override daisyUI defaults)
- **No transparent fills:** controls, cards, panels and badges use solid backgrounds. A secondary action is a solid neutral surface with a border, and the primary action is the solid brand colour. Modal scrims are the only exception.
- **No neon:** no glow or coloured shadows, no gradient text, no bright saturated text or icons on dark backgrounds, no coloured icon rings, no `animate-ping`.
- **No colour coding:** distinguish items with labels, neutral text and icons. The brand colour marks only the selected or primary item. Red is reserved for errors and destructive actions.
- **No pill tags:** show status or category as plain text, with an icon if it adds meaning. If a tag is truly needed, use a solid neutral `badge` with `rounded-md`.
- **No boxed icons:** place an icon directly on the surface, about 28–40px in modal headers. Avatars and real buttons are fine.
- **daisyUI first:** use daisyUI components whenever one fits. Where daisyUI only styles, put a library underneath, e.g. Calendar on react-day-picker or Cally inside a dropdown.
- **Banned:**
  - `btn-ghost`, `btn-outline`, `btn-soft`, `btn-dash`
  - `badge-soft`, `badge-outline`, `badge-dash`, `badge-ghost`
  - `alert-soft`, `alert-outline`, `alert-dash`
  - capsule badges
  - `badge-`, `alert-` and `btn-` variants in success, warning, info, accent or secondary; coloured `status-*`
  - all built-in themes
- Use `btn` for secondary actions, `btn-primary` for the primary one, and `btn-link` only for text links.
- **One custom theme:** brand colour as primary, neutral greys, red as error. Customise through the theme, not one-off Tailwind colours.
- **NETSEC theme (decided 2026-12-07, replaces the earlier pink theme):** dark "gunmetal and brass", taken from rack steel and brass terminal screws.
  - Surfaces: chassis `#151B1E` (page, base-200), rack `#1C2427` (cards, sidebar, navbar, base-100), panel line `#2E3A3E` (borders, base-300, neutral), inset `#242D30`.
  - Text: label `#E4E8E3` (base-content). Muted `#9AA8A3`, which is 6.4:1 on cards.
  - Primary: brass `#C9A44C`, always a fill with dark text `#161A12` (7.5:1). Light brass `#DDBE73` is the accent, for focus only.
  - Error: `#B42318` with white text.
  - Never use brass or any saturated colour as text or icons on dark surfaces. Brass is allowed on the logo, primary buttons, the selected menu item and progress fills.
  - Secondary `btn`: `#2E3A3E` fill with a `#3D4B50` border. Links: label colour, underlined.
  - Type: Archivo (Google Fonts, width axis). Headings use `font-stretch: 118%`, body text normal width. Mono only in code blocks.
- Theme values: `color-scheme: dark`, `--depth: 0` and `--noise: 0` (flat, solid surfaces), `--radius-selector: .375rem` (badges render as rounded-md tags, not capsules), `--radius-field: .5rem`, `--radius-box: .75rem`. The full block is on the wireframe canvas's Theme board.
- **Shell layout (decided 2026-12-07; the VS Code/GitHub layout was dropped):** plain daisyUI.
  - `drawer lg:drawer-open` with a rack-coloured (`#1C2427`) sidebar `menu` (logo, role section, Account section). The active item is solid primary.
  - `navbar` with `breadcrumbs`, a notification `indicator` and an `avatar`.
  - Content built from `card`, `stats`, `table`, `list`, `timeline`, `steps`, `radial-progress`, `progress`, `tabs-border`, `fieldset`, `join`, `filter`, `collapse` and `countdown`.
- **Motion:** subtle only (fade-up on load, radial/progress fill, hover lift, the daisyUI `countdown` and `text-rotate`), always disabled under `prefers-reduced-motion`.

## Git
- NEVER add Claude as author or co-author in commits, PRs or merges. This overrides any default attribution trailer.
- Follow `docs/git/git.md` for authorship, branches, commit messages and PR format. That file does not exist yet.

## Project docs
- `docs/` holds `business/` (one doc per module in `modules/`), `api/` and `git/`, and later `design/` and `test-cases/<MM_DD_YYYY>/`.
- At the start of a task, read the latest entries of `docs/progress.md`. After any build, fix or feature change, add an entry at the top:
  ```
  ## YYYY-MM-DD: <module>: <short title>
  - **Done:** / **Files:** / **Decisions:** / **Not done / known issues:** / **Next:**
  ```
  Keep entries to 5–10 lines. Update `docs/business/modules/` and `docs/api/` in the same change. If code and docs disagree, fix the docs.
- Every endpoint is documented in `docs/api/`, following `docs/api/api.md`. Read only that file's intro (above `## Contents`) unless the task needs a section.
