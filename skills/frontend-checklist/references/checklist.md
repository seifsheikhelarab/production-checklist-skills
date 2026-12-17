# Frontend Production Checklist

## UX and content
- [ ] Show real content first: text before assets.
- [ ] Offer undo instead of asking to confirm.
- [ ] Highlight differences only.
- [ ] Show password rules upfront.
- [ ] Mark optional fields.
- [ ] Use descriptive button texts.
- [ ] Show format hints upfront.
- [ ] Design clear loading, empty, error, success, and offline states.
- [ ] Prevent double submits; disable the action or show a pending state.
- [ ] Keep interactions responsive (Doherty threshold: feedback within 400 ms).
- [ ] Preserve user input when validation or requests fail.
- [ ] Use real content in production, not placeholder text.
- [ ] Give every empty state a clear next action.
- [ ] Keep the back button, scroll position, and deep links working.
- [ ] Warn before session timeout and let the user extend it.
- [ ] For irreversible legal, financial, or data actions, allow review or confirmation.
- [ ] Do not block paste in passwords, OTPs, or other fields; support password managers and passkeys.
- [ ] Announce status changes and toasts accessibly; do not auto-dismiss errors too quickly.

## Accessibility
- [ ] Treat WCAG 2.2 AA as the baseline.
- [ ] Use semantic HTML first; add ARIA only when needed.
- [ ] Make every control keyboard operable with a logical tab order.
- [ ] Keep keyboard focus visible in every state and never obscured by sticky headers.
- [ ] Give focus indicators enough contrast and size, and support forced-colors and high-contrast modes.
- [ ] Manage focus on route, modal, and drawer changes; return focus to the trigger.
- [ ] Trap focus inside open dialogs and menus, close on Escape, and restore focus to the trigger.
- [ ] Keep heading order logical and use page landmarks.
- [ ] Check contrast in every state: WCAG AA requires 4.5:1 for text and 3:1 for UI.
- [ ] Never use color alone to communicate meaning.
- [ ] Tie labels, errors, and hints to inputs; announce errors and status changes to assistive tech.
- [ ] Use touch targets of at least 24x24 CSS px (WCAG 2.2 minimum); 44x44 px is recommended.
- [ ] Respect `prefers-reduced-motion`.
- [ ] Support 200% zoom, reflow, and text spacing overrides without loss of content.
- [ ] Give meaningful images alt text and hide decorative images.
- [ ] Give icon-only controls accessible names; the accessible name must contain the visible label text.
- [ ] Provide a single-pointer alternative for every drag or swipe action (WCAG 2.5.7).
- [ ] Do not require multi-point or path gestures; cancel actions on pointer cancel and allow undo (WCAG 2.5.2).
- [ ] Allow users to pause, stop, or hide non-essential motion longer than 5 seconds; never flash more than 3 times per second.
- [ ] Keep help mechanisms in the same relative order across pages (Consistent Help).
- [ ] Do not ask for the same information twice in one process; auto-fill or let users select it (Redundant Entry).
- [ ] Do not block paste or require a cognitive test for login without an alternative; support password managers, passkeys, and OTP autofill (Accessible Authentication).
- [ ] Make tooltips and popovers hoverable, dismissible, and persistent.
- [ ] Use semantic tables with captions and header scopes.
- [ ] Use captions, transcripts, and audio descriptions for media; start sound off and give the user control.
- [ ] Allow single-key shortcuts to be turned off or remapped.
- [ ] Add a skip link and page landmarks.
- [ ] Test critical flows with a screen reader.

## Forms
- [ ] Use visible labels, not placeholder-only fields.
- [ ] Use correct `type`, `inputmode`, and `autocomplete` values.
- [ ] Do not block paste; support password managers and autofill.
- [ ] Validate on blur or submit, not on every keystroke unless it helps.
- [ ] Put errors next to the field and state how to fix them.
- [ ] Provide an error summary for long forms with links to the fields.
- [ ] Show password rules upfront.
- [ ] Give password visibility toggles an accessible name and state.
- [ ] Use `autocomplete="one-time-code"` for OTPs and allow OTP paste.
- [ ] Mark optional fields.
- [ ] Use descriptive button texts.
- [ ] Show format hints upfront.
- [ ] Keep entered values after an error.
- [ ] Prefill known information instead of asking again where it is safe.
- [ ] Move focus to the success message or next step after submission.
- [ ] Show submission success or failure clearly.
- [ ] Protect submission from CSRF where relevant and never log sensitive values.

## Interaction and motion
- [ ] Motion must explain a change, give feedback, or guide attention.
- [ ] Use consistent duration and easing tokens.
- [ ] Animate `transform` and `opacity`; avoid layout-thrashing properties.
- [ ] Make interactions interruptible and responsive.
- [ ] Respect reduced motion and provide an instant equivalent; add an in-app way to reduce motion too.
- [ ] Keep focus and hit areas stable during motion.
- [ ] Never flash more than 3 times per second; let users pause, stop, or hide long motion.
- [ ] Keep transitions short and skippable; never block the next action.
- [ ] Provide a non-drag control for drag, swipe, slider, and carousel interactions.
- [ ] Start sound off; do not use sound as the only feedback; provide captions and transcripts for media.
- [ ] Do not depend on hover for touch devices; use `@media (hover: hover)` and `pointer: coarse`.
- [ ] Use the View Transitions API where supported, with a fallback.
- [ ] Use Cuelume or another sound library if sound fits the product.
- [ ] Use BoneyardJS or another skeleton library; match the final layout and hand off without a hard swap.
- [ ] Avoid motion that blocks input or delays content.
- [ ] Test animation performance on low-end devices.

### Motion and interaction catalog
- [ ] Toggle squash: the knob stretches as it slides, then lands round.
- [ ] Hold to confirm: let go early and it drains back; use for safer deletes.
- [ ] Magnetic button: it leans toward the cursor, and the label leans further.
- [ ] Tab pill glide: the front edge moves first, and the back catches up.
- [ ] Skeleton handoff: the shimmer itself reveals the content with no hard swap.
- [ ] Button to progress: the button becomes the bar, then turns back.
- [ ] Origin-aware menu: it grows from the button that was clicked, not from nowhere.
- [ ] Search expand: the icon unrolls into the field and slides aside.
- [ ] Velocity tilt: the bubble swings with how fast the user drags.
- [ ] Liquid heart: it fills like a glass, sloshes, then settles.
- [ ] Pulse to confirm.
- [ ] Expand the same element.
- [ ] Crossfade icons with blur.
- [ ] Rubber band past the edge.
- [ ] Reveal with masks.
- [ ] Stage the focus with blur.
- [ ] Dark-mode wipe: the new theme spreads out from the toggle like ink.
- [ ] Number odometer: each digit rolls into place and never just swaps.
- [ ] Text decode: letters scramble, then resolve into the headline.
- [ ] Drag lift: the card lifts, its shadow grows, and the list parts around it.
- [ ] Avatar fan-out: stacked faces spread apart on hover.
- [ ] Toast stack: notifications compress into a pile, then expand.
- [ ] Swipe actions: the row slides and the actions stretch in behind it.
- [ ] Checkmark draw: the circle closes and the tick draws itself.
- [ ] Carousel depth: side cards shrink and blur, while the center card stays sharp.
- [ ] Delete collapse: the row folds away and the list closes the gap.

## UX laws
- [ ] Fitts's law: make important targets large and easy to reach.
- [ ] Hick's law: reduce choices; group options or reveal them progressively.
- [ ] Doherty threshold: show feedback within 400 ms and keep the interface responsive.
- [ ] Gestalt grouping: use spacing and alignment to show what belongs together.
- [ ] Progressive disclosure: show the common path first and details on demand.
- [ ] Error prevention: constrain inputs and prevent mistakes before they happen.
- [ ] Recognition over recall: show choices and context instead of making users remember.
- [ ] Consistency: keep patterns, wording, and help in the same place.

## HTML, CSS, images, and media
- [ ] Use `<button>` for actions and `<a>` for navigation; validate HTML and check for broken links.
- [ ] Declare UTF-8 charset in the head and keep IDs unique.
- [ ] Lazy-load off-screen images and iframes; give iframes a `title`.
- [ ] Use `<picture>`, `srcset`, and `sizes` with AVIF or WebP; set width and height or an aspect ratio.
- [ ] Compress images, strip metadata, and optimize or sanitize SVGs.
- [ ] Provide video posters, captions, transcripts, and `preload="metadata"` where appropriate.
- [ ] Minify CSS, remove unused CSS, avoid `@import`, and load critical CSS early.

## Code quality and JavaScript
- [ ] Enforce lint, format, typecheck, and pre-commit hooks.
- [ ] Use strict types if the project uses TypeScript; avoid `any` and ignored errors.
- [ ] Handle unhandled promise rejections and global errors.
- [ ] Keep components small; separate data fetching, state, and presentation.
- [ ] Follow framework conventions and supported APIs.
- [ ] Remove debug logs and never log personal data or tokens in the console.
- [ ] Keep dependencies minimal, pinned, and checked for vulnerabilities.

## Performance
- [ ] Track Core Web Vitals: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1.
- [ ] Measure field data at p75 with real-user monitoring, not only lab scores.
- [ ] Enforce performance budgets in CI (for example Lighthouse CI).
- [ ] Reserve dimensions for images, ads, and fonts to avoid layout shift.
- [ ] Use responsive images, modern formats, and lazy-load below-the-fold media.
- [ ] Use `srcset`, `sizes`, and `fetchpriority="high"` for the LCP image.
- [ ] Optimize fonts: limit weights, subset where useful, and use `font-display`.
- [ ] Use `preconnect`, `dns-prefetch`, and `preload` only for critical assets.
- [ ] Split code by route and lazy-load heavy widgets.
- [ ] Set a bundle budget and remove unused dependencies.
- [ ] Cache static assets with hashed filenames and long cache lifetimes.
- [ ] Minify and compress assets (for example Brotli).
- [ ] Defer non-critical scripts.
- [ ] Audit third-party scripts; load them async or defer, self-host where possible, and use facades for embeds.
- [ ] Break long tasks over 50 ms; yield to the main thread and move heavy work to web workers.
- [ ] Prefetch likely next routes on hover or focus intent; stream server rendering where it helps.
- [ ] Avoid main-thread jank; virtualize long lists.
- [ ] Clean up timers, listeners, and observers to avoid memory leaks.
- [ ] Measure with Lighthouse, WebPageTest, or real devices.

## Layout and responsive design
- [ ] Design mobile-first and test small, tablet, desktop, and large screens.
- [ ] Make tables readable on mobile: scroll container, sticky key column, or cards.
- [ ] Avoid horizontal overflow at 320 CSS px width and at 400% zoom.
- [ ] Handle safe areas, portrait and landscape, and the on-screen keyboard.
- [ ] Test iOS Safari viewport changes with sticky elements.
- [ ] Do not block pinch-to-zoom.
- [ ] Provide tap equivalents for hover-only controls.
- [ ] Use responsive typography and spacing; check text spacing overrides do not clip content.
- [ ] Use container queries where they simplify components.
- [ ] Avoid fixed heights that clip content.
- [ ] Check dark-mode contrast in every state.
- [ ] Allow for text expansion in other languages and support RTL layouts with logical CSS properties.

## Visual design and theming
- [ ] Use design tokens for color, spacing, type, radius, shadow, and motion.
- [ ] Define component states: default, hover, active, focus, disabled, loading, and error.
- [ ] Create clear hierarchy, whitespace, and alignment.
- [ ] Implement dark mode with tokens, not simple color inversion.
- [ ] Support forced-colors and high-contrast modes.
- [ ] Keep image and icon styles consistent.
- [ ] Use Impeccable skills for better UI design when available.
- [ ] Follow the product brand; avoid generic template styling.

## State, data, and errors
- [ ] Separate server state from client state.
- [ ] Handle loading, empty, error, and success states; retry with clear feedback.
- [ ] Use optimistic updates with rollback on failure.
- [ ] Cancel stale requests and avoid race conditions.
- [ ] Use request timeouts and cancellation; show retry when a request fails.
- [ ] Keep cached data consistent after mutations and invalidate stale entries.
- [ ] Handle 401 responses and session expiry by preserving the return path and asking the user to sign in again.
- [ ] Show stale or offline state when applicable.
- [ ] Add error boundaries for render failures.
- [ ] Do not lose form state on navigation.
- [ ] Report errors to monitoring without personal data; upload private source maps instead of shipping them publicly with secrets.

## Security and privacy
- [ ] Keep secrets out of client bundles and public env vars (`NEXT_PUBLIC_`, `VITE_`).
- [ ] Use a strict CSP with nonces or hashes, `strict-dynamic`, `object-src 'none'`, and `base-uri 'none'`.
- [ ] Set `Referrer-Policy`, `Permissions-Policy`, and HSTS; use `frame-ancestors` for clickjacking protection.
- [ ] Use Subresource Integrity for external scripts and styles where possible.
- [ ] Use `rel="noopener noreferrer"` on external links.
- [ ] Avoid `dangerouslySetInnerHTML`, `innerHTML`, and `eval`; sanitize HTML with a trusted library.
- [ ] Validate `event.origin` and use an explicit `targetOrigin` with `postMessage`.
- [ ] Store auth tokens in `HttpOnly`, `Secure`, and `SameSite` cookies where possible; keep access tokens short-lived.
- [ ] Clear local auth state on logout and invalidate the session on the server.
- [ ] Do not store tokens or sensitive data in `localStorage` when safer options exist.
- [ ] Add CSRF protection (tokens or `SameSite`) and rate-limit client-visible auth flows.
- [ ] Validate on the client for UX, but rely on the server for enforcement.
- [ ] Keep sensitive data out of URLs, logs, local storage, and analytics.
- [ ] Make rejecting cookies as easy as accepting; do not load non-essential trackers before consent.

## Tooling, skills, and MCPs
- [ ] Run Ponytail Audit (`ponytail-audit`) on the app or target area and use its ranked findings for bugs, security risks, scale issues, missing tests, slow paths, and code to simplify; verify each finding before changing code.
- [ ] If Ponytail Audit is missing, tell the user to install it with `npx skills add DietrichGebert/ponytail --skill ponytail-audit`.
- [ ] Use skills for the used framework and packages; check for MCP servers too.
- [ ] Check installed versions and current docs; avoid deprecated APIs.
- [ ] Use Impeccable skills for better UI design when available.
- [ ] Use Cuelume for sounds, the View Transitions API or alternatives, and BoneyardJS or alternatives for skeletons when they fit.
- [ ] Run typecheck, lint, format check, unit/component tests, E2E, build, accessibility checks, and performance budgets in CI.
- [ ] Scan for secrets and vulnerable dependencies; commit the lockfile and pin versions.
- [ ] Set up error monitoring.
- [ ] Check browser support and add polyfills or fallbacks where needed.
- [ ] Keep preview and staging environments `noindex` and use non-production data.

## Testing
- [ ] Add unit tests for logic, hooks, and utilities.
- [ ] Add component tests for states and interactions.
- [ ] Add end-to-end tests for critical user flows.
- [ ] Test the app with Playwright MCP and frontend testing.
- [ ] Test user-visible behavior with role and accessible-name locators, not CSS classes or implementation details.
- [ ] Isolate each test with fresh storage, cookies, and data; do not rely on shared state or fixed sleeps.
- [ ] Mock external services at the network boundary.
- [ ] Run axe-core in Playwright and remember automated checks catch only part of WCAG issues.
- [ ] Run accessibility checks: axe, keyboard, and screen reader.
- [ ] Test 401/session expiry, validation errors, slow network, offline, and retry paths.
- [ ] Test keyboard-only, screen reader, reduced motion, high contrast, 200% zoom, and drag alternatives.
- [ ] Add visual regression checks for key screens and keep snapshots stable with fixed data, fonts, and clocks.
- [ ] Test the consent reject path and cookie behavior.
- [ ] Test mobile viewport and touch interactions.
- [ ] Test with reduced motion enabled.
- [ ] Test on Chrome, Firefox, Safari/WebKit, Edge, and real iOS/Android devices.

## Content, SEO, and i18n
- [ ] Use one unique title and meta description per page and one clear H1.
- [ ] Set page titles, meta descriptions, canonical URLs, and Open Graph tags for public pages.
- [ ] Use semantic headings and landmarks.
- [ ] Set the `lang` attribute and `dir`; test RTL layout and mirrored UI.
- [ ] Translate metadata, alt text, placeholders, errors, and emails.
- [ ] Localize dates, numbers, and currency; use ICU messages or another pluralization system and never concatenate sentences.
- [ ] Add `hreflang` and canonical links for localized pages.
- [ ] Add JSON-LD structured data for relevant public content.
- [ ] Mark staging and preview deployments `noindex`.
- [ ] Separate content from layout; do not hard-code text in components when i18n is needed.
- [ ] Provide useful 404 and 500 pages.
- [ ] Add sitemap and robots.txt for public sites.

## Standards and references

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- What is new in WCAG 2.2: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- Core Web Vitals: https://web.dev/articles/vitals
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- MDN CSP guide: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP
- Playwright best practices: https://playwright.dev/docs/best-practices
- Front-End Checklist: https://frontendchecklist.io/
- Agent Skills specification: https://agentskills.io/specification
