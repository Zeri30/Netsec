# NETSEC

NETSEC is a web-based learning, class, activity and account-management system for hands-on security-systems training (CCTV, FDAS and microcontroller boards). It has three roles, and role-based access control (RBAC) is enforced on the backend.

- **Instructors** create classes, invite and enroll students, build activities (from admin templates or from scratch), generate randomized groups, grade student work and export grades to PDF or Excel.
- **Students** join classes, view modules and assigned activities, join activity sessions, submit work and view their own grades.
- **Administrators** manage user accounts, reusable activity templates, the hardware/equipment inventory, announcements, system settings and the support-ticket queue.

There is no public sign-up. Administrators create accounts, and instructors invite students by email. On first login, users set their own password.

The **Reports** menu is only for technical and account support tickets. It does not hold academic reports, which live under **Grades**.

## Tech stack (planned)

| Layer    | Technology                                             |
| -------- | ------------------------------------------------------ |
| Frontend | Next.js 16 (App Router, TypeScript), Tailwind CSS v4, daisyUI v5 |
| Backend  | Laravel (REST API, Sanctum SPA auth)                   |
| Database | MySQL / PostgreSQL (to be confirmed)                   |

## Repository layout (planned)

```
frontend/   Next.js app
backend/    Laravel API
docs/       business rules, API docs, git conventions, progress log
```

## Getting started

### Frontend

Needs Node.js 20.9 or later.

```bash
cd frontend
npm install
npm run dev      # http://localhost:3000
```

daisyUI is already installed as a dev dependency and registered in `frontend/app/globals.css` with `@plugin "daisyui";`. You don't need to install it separately.

### Backend

The Laravel API has not been scaffolded yet.

## Claude Code skills and plugins

This project uses the Claude Code skills below. They are committed in `.claude/skills/`, so cloning the repo already gives you them. Restart Claude Code after cloning so it picks them up. To reinstall or update them, run these commands from the repo root.

| Skill | What it's for | Install command |
| ----- | ------------- | --------------- |
| senior-backend | API design, database optimisation, auth, backend reviews | `npx claude-code-templates@latest --skill development/senior-backend` |
| senior-architect | System design, architecture decisions, diagrams | `npx claude-code-templates@latest --skill development/senior-architect` |
| senior-security | Threat modelling, security reviews, secure implementation | `npx claude-code-templates@latest --skill development/senior-security` |
| frontend-design | Visual and UI design direction | `npx claude-code-templates@latest --skill creative-design/frontend-design` |
| daisyui | Official daisyUI 5 component reference | `npx skills add saadeghi/daisyui --agent claude-code --yes` |
| shadcn | Official shadcn/ui skill | `npx skills add shadcn-ui/ui@shadcn --agent claude-code --yes` |

`skills-lock.json` pins the exact versions of the daisyui and shadcn skills.

Plugin (type these inside Claude Code, in this order):

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Optional tool: [Caveman](https://github.com/JuliusBrussee/caveman) (`npx @caveman-ai/cli@latest`) wraps Claude Code with local context compression. It isn't a skill. To use it, run `npx @caveman-ai/cli@latest setup --install` once, then start Claude Code through it with `caveman claude`.

The UI rules in [CLAUDE.md](CLAUDE.md) take priority over these skills' defaults. For example, they ban daisyUI's built-in themes and its ghost, outline and soft variants.

## Documentation

- Requirements: [docs/NETSEC_System_Requirements_Specifications.pdf](docs/NETSEC_System_Requirements_Specifications.pdf)
- Progress log: `docs/progress.md`
