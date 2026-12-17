---
name: frontend-checklist
description: Builds, reviews, and hardens frontend apps using a UX, accessibility, motion, performance, responsive design, security, tooling, and testing checklist. Use when creating or auditing frontend UI, interactions, forms, animations, themes, or web app release readiness.
---

# Frontend Production Checklist

## Purpose

Use this skill to review and improve a frontend app before release. The full checklist lives in `references/checklist.md`.

## When to use

- Building a new frontend or feature.
- Reviewing an existing UI before release.
- Adding interactions, animations, themes, or skeleton loaders.
- Auditing accessibility, responsive behavior, or frontend performance.
- Setting up frontend testing and design tooling.

## Workflow

1. **Map the app.** Identify the framework, styling system, component library, routes, key flows, and test setup.
2. **Check available tooling.** Look for relevant framework/package skills and MCP servers, and use Impeccable skills for UI design when available.
3. **Run Ponytail Audit when available.** Use the `ponytail-audit` skill on the app or target area. Fold its ranked findings for bugs, security, scale, missing tests, slow paths, and code to cut into the review. It reports findings only and does not change code. If it is missing, tell the user to install it with `npx skills add DietrichGebert/ponytail --skill ponytail-audit`.
4. **Read the checklist.** Open [references/checklist.md](references/checklist.md) and load only the sections that apply to the task.
5. **Run the review.** Mark each item as pass, fail, not applicable, or needs verification.
6. **Fix in small batches.** Keep existing design conventions and dependencies where possible.
7. **Verify.** Run typecheck, lint, build, and focused tests. Use Playwright MCP or the existing browser-test setup for changed flows.
8. **Report.** List what changed, what passed, what failed, and what still needs manual or visual review.

## Checklist sections

The reference covers: UX and content; accessibility; forms; interaction and motion; UX laws; HTML, CSS, images, and media; code quality and JavaScript; performance; layout and responsive design; visual design and theming; state, data, and errors; security and privacy; tooling, skills, and MCPs; testing; content, SEO, and i18n.

## Verification

- Run the project's typecheck, lint, build, and focused tests.
- Use Playwright MCP or the existing browser tests on changed flows.
- Check keyboard navigation, visible focus, and reduced-motion behavior.
- Check mobile width, 200% zoom, and dark mode contrast when relevant.
- If visual review is needed, say that you did not view the UI and list what the user should check.

## Report format

1. **Changed:** files and fixes made.
2. **Passed:** checks that ran and passed.
3. **Failed or blocked:** checks that failed and why.
4. **Not verified:** items that need visual, device, or assistive-tech review.
5. **Follow-ups:** remaining gaps, ordered by user impact.

## Pitfalls

- Do not add motion for decoration alone; it must serve feedback, hierarchy, or continuity.
- Do not ignore reduced motion, keyboard users, or contrast in hover/focus/disabled states.
- Do not use placeholder-only labels or vague button text.
- Do not make tables or forms unusable on small screens.
- Do not claim a UI looks right without viewing it.
