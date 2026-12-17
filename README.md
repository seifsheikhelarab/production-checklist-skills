# Production Checklist Skills

Agent skills for reviewing and hardening backend and frontend projects before release.

Each skill keeps a short workflow in `SKILL.md` and loads the full checklist from `references/checklist.md`.

## Skills

- **backend-checklist** — Reviews backend APIs and services for code quality, architecture, validation, security, data, reliability, observability, testing, CI/CD, and monitoring.
- **frontend-checklist** — Reviews frontend apps for UX, accessibility, motion, performance, responsive layout, forms, security, tooling, and testing.

Both skills also include Ponytail Audit in their review workflow.

## Install

Install both skills:

```bash
npx skills add seifsheikhelarab/production-checklist-skills --skill backend-checklist --skill frontend-checklist
```

Install one skill:

```bash
npx skills add seifsheikhelarab/production-checklist-skills --skill backend-checklist
```

List the skills in the repo:

```bash
npx skills add seifsheikhelarab/production-checklist-skills --list
```

The CLI requires Node.js 22.20 or later.

## Layout

```text
skills/
  backend-checklist/
    SKILL.md
    references/checklist.md
  frontend-checklist/
    SKILL.md
    references/checklist.md
```

The root `Backend-checklist.md` and `Frontend-checklist.md` files are pointers to the reference checklists. Edit the reference files, not the root files.

## License

MIT
