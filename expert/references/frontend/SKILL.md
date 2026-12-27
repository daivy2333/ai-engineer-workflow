---
name: frontend
description: Design, build, review, and audit web and app interfaces. Covers visual design direction, UI/UX systems and searchable style data, Apple-style fluid motion and gesture design, accessibility (WCAG 2.2), performance and Core Web Vitals analysis, Web Interface Guidelines review, React/Next.js performance rules, and React composition patterns. Use when designing pages/components, choosing palettes/typography/layout, reviewing UI/UX, implementing animations/gestures, optimizing LCP/INP/CLS, auditing a site, or building reusable React component APIs.
---

# Frontend

Use the matching section and reference. Start from runtime behavior when available: observed failures localize source inspection, while patterns found only in code remain hypotheses.

## 1. Design direction and visual identity

Ground the design in the subject: audience, industry, materials, vocabulary, and primary job. If the brief omits the subject, propose one concrete subject/audience/job and confirm.

- **Hero first.** Open with the most characteristic thing in the subject's world: headline, image, animation, live demo, or interaction. The "big number + small label + supporting stats + gradient accent" is the default treatment; use it only when truly best.
- **Typography carries personality.** Use one typeface, or two clearly distinct ones. Set a deliberate type scale (per *The Elements of Typographic Style*), weights, widths, and spacing. When type is a headline/visual element, make the treatment active. Keep line lengths under ~80 characters; serif body text can go slightly longer with more line-height.
- **Avoid generated-page tells:** accenting a single word in a headline; ALL-CAPS labels; unnecessary eyebrow labels above content; numbered markers unless the content is genuinely a sequence; fade-and-slide-up on every section; hover transitions on every card; a warm cream background with serif display and terracotta accent; near-black with one acid-green/vermilion accent; broadsheet hairline/zero-radius dense columns; identical rounded cards with one radius and the same soft grey shadow; template chrome (tracked ALL-CAPS eyebrow, `A · B · C` meta strings, `WORD — fragment`, tinted near-black, monospace small labels, `→` on every link/button). These are legitimate only when the brief asks for them; where the brief leaves freedom, do not spend it on these defaults.
- **Visual structure is information.** Borders, numbering, eyebrows, dividers, and labels should encode content, not decorate it.
- **Motion:** one orchestrated moment beats scattered effects; offload entrance animations on every section are generic. Motion that answers user action is welcome when it shows what changed.
- **Copy is design content.** Write from the user's perspective, name things plainly, use active voice, keep actions consistent through the flow ("Publish" → "Published"), treat errors and empty states as direction (explain what happened and how to fix it), no filler.
- **Restraint.** Spend boldness in one place; keep everything else quiet. Build to a quality floor without announcing it: responsive to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious palette. Critique against the brief before coding; if a plan part looks like a generic default, revise it and say why.

Plan first: compact token system (4–6 named hex colors, typefaces and roles, layout concept with alignment and simple ASCII wireframes, principles), review against the brief for uniqueness, then build. Watch CSS selector specificity so section/component rules do not cancel each other.

Full guides: [references/frontend-design.md](references/frontend-design.md), [references/apple-design.md](references/apple-design.md).

### Searchable UI/UX design data

The bundled local tool searches styles, product palettes/reasoning profiles, typography, colors, UX guidelines, icons, GSAP presets, charts, and stack rules. Full usage and caveats: [references/ui-ux-pro-max/usage.md](references/ui-ux-pro-max/usage.md).

Run from this skill's root (or use the quoted absolute path of `search.py`):

```bash
python references/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain>
python references/ui-ux-pro-max/scripts/search.py "<product_type> <industry> <keywords>" --design-system [-p "Project Name"]
python references/ui-ux-pro-max/scripts/search.py "<keyword>" --stack <stack>
```

- New project/page or system-wide direction: `--design-system`; targeted concern/component bug: one explicit `--domain`; known stack: `--stack` (detect from project, never assume). Domains: `product`, `style`, `color`, `typography`, `google-fonts`, `chart`, `ux`, `landing`, `icons`, `gsap`, `react`, `web`. Stacks include `react`, `nextjs`, `vue`, `svelte`, `astro`, `nuxtjs`, `nuxt-ui`, `angular`, `laravel`, `swiftui`, `react-native`, `flutter`, `jetpack-compose`, `html-tailwind`, `shadcn`, `threejs`.
- One dominant intent and 2–5 terms per query; verify returned domain/category/top result fits before applying. Retry once narrower/explicit; if still empty, say no verified match and label general guidance as fallback. Never present 0 results as data; never fabricate.
- `--persist` requires `--output-dir` pointed at the project root; it writes `design-system/<slug>/MASTER.md` + `pages/` overrides. Read an existing MASTER before regenerating; never pass `--force` without explicit authorization. `--tokens dtcg|css` exports tokens; `--variance/--motion/--density 1-10` tune design dials; `--rtl`/`--rtl=full` surfaces RTL compatibility.
- Accessibility: query the observable outcome first (`"error summary validation" --domain ux`), then component/icon semantics, then stack. Text-layout/compact bugs: semantic UX outcome first, then stack.
- For native/mobile app UI, load [references/ui-ux-pro-max/references/pro-rules.md](references/ui-ux-pro-max/references/pro-rules.md) before delivery; it has the canonical pre-delivery checklist. Full web/desktop category rules: [references/ui-ux-pro-max/references/quick-reference.md](references/ui-ux-pro-max/references/quick-reference.md).

## 2. Motion and interaction (Apple-style)

Fluid interfaces start from the current on-screen value, inherit the user's velocity, project momentum, and can be grabbed/reversed at any instant. Springs are the tool: inherently interruptible and velocity-aware.

- **Respond immediately:** on pointer-down (not release), continuous 1:1 feedback during the gesture, audit artificial delays. No input lockouts during transitions.
- **Direct manipulation:** Pointer Events + `setPointerCapture`; respect grab offset; keep a short position/timestamp history for release velocity.
- **Interruptibility:** animate from the *presentation* (live) value, never the target value; avoid CSS transitions/`@keyframes` for gesture-driven motion; blend velocity on reversal (no brick wall); decompose 2D motion into independent X/Y springs.
- **Springs:** Apple parameters are **damping ratio** (1.0 critically damped/no bounce; ~0.8 slight overshoot) and **response** (seconds to reach target; not duration). Defaults: damping 1.0, response 0.3–0.4; use bounce only for momentum-driven gestures. In Motion/Framer Motion, `bounce: 0` by default is a safe house style; reserve bounce for flick/drag release.
- **Velocity handoff:** pass release velocity into the spring; if normalized, `velocity / (target − current)`.
- **Momentum projection:** `project(v, d) = (v / 1000) * d / (1 - d)` with `d ≈ 0.998` (normal scroll) or `0.99` (snappier); snap to the nearest target to `current + project(releaseVelocity)`, then hand off velocity.
- **Spatial consistency:** exit along the same path as entry; anchor popovers/menus/sheets to their trigger (transform-origin), not screen center; telegraph the outcome through intermediate motion.
- **Rubber-banding:** progressive resistance past bounds: `overshoot * dimension * c / (dimension + c * abs(overshoot))`, `c ≈ 0.55`.
- **Gesture details:** highlight on touch-down, commit on touch-up; ~10px hysteresis; require ~10px movement before committing direction; track all plausible gestures in parallel from the first move; avoid final-state-only events (`swipeleft`); minimize double-tap disambiguation delays.
- **Frame smoothness:** animate `transform`/`opacity`; add `will-change` only after measuring; consider subtle motion blur for fast motion.
- **Materials/depth:** translucent `backdrop-filter` chrome with content scrolling under; heavier/darker material for structural areas, lighter for interactive elements; never stack light translucent on light; stronger blur/shadow for bigger surfaces; dim to focus with a modal scrim, use translucency+offset without scrim for parallel panels; scroll edge fade instead of hard dividers; animate blur+scale together on materialize.
- **Multimodal feedback:** causality (trigger on the causal event), harmony (visual/sound/haptic same frame), utility (only meaningful moments).
- **Accessibility:** respect `prefers-reduced-motion` (cross-fade/static instead of slide/spring; drop overshoot), `prefers-reduced-transparency` (frostier/solid; drop blur), `prefers-contrast: more` (near-solid + border); avoid full-viewport motion, slow oscillations, abrupt brightness jumps; make large moving surfaces semi-transparent/fade while repositioning.
- **Typography:** tracking is size-specific (negative for large display, near 0 for body, slightly positive for small); leading inversely tracks size; build hierarchy from weight+size+leading; respect user text-size settings and scale spacing in `rem`/`em`; prefer the system font unless a custom face has a reason.
- **Design foundations:** purpose, agency (with easy undo; avoid overusing confirms), responsibility (privacy/safety, AI misuse), familiarity, flexibility, simplicity (not minimalism), craft (every spacing/timing deliberate), delight (result of the other seven, not decoration). Feedback kinds: status, completion, warning, error. Every screen answers where am I, where can I go, what's here, how do I get out. Group related controls; direct specific labels beat generic umbrellas. Prototype interactively; design interaction and visuals together; test with real people and review motion in slow motion.

Full guide and tables: [references/apple-design.md](references/apple-design.md).

## 3. Web quality, performance, and accessibility

Audits combine live browser measurements with source inspection; an aggregate Lighthouse score is a summary, not a conformance check. If a page runs, establish a baseline first (representative URLs/states, mobile/desktop scope) using [references/web-quality/performance-references/MEASUREMENT.md](references/web-quality/performance-references/MEASUREMENT.md). Record measurement sources and conditions, and keep measured findings separate from source-only hypotheses. Re-run equivalent checks after fixes.

| Need | Prefer | Fallback |
|---|---|---|
| Performance / Core Web Vitals | browser performance trace + focused insights (Chrome DevTools MCP: `performance_start_trace`, `performance_analyze_insight`) | Lighthouse CLI / PageSpeed Insights lab data |
| Real-user perf | CrUX in current trace summaries, PageSpeed Insights/CrUX Vis | direct CrUX API only if key already available/automation requested |
| Accessibility, SEO, Best Practices, Agentic browsing | live Lighthouse audit (`lighthouse_audit`) | category-specific Lighthouse CLI + manual checks |
| Rendered semantics/interaction | accessibility tree snapshot + exercise UI with keyboard | browser/manual |
| Source smoke test | `references/web-quality/...` checklists and direct source inspection | — |

Core Web Vitals (p75): LCP ≤ 2.5s good (2.5–4 needs work, >4 poor), INP ≤ 200ms good (200–500, >500), CLS ≤ 0.1 good (0.1–0.25, >0.25).

- **Performance:** LCP resource discoverable in initial HTML and prioritized (`fetchpriority="high"`; preload only for late-discovered resources), optimized responsive AVIF/WebP fallbacks, critical CSS inlined, no render-blocking JS, `font-display: swap`, TTFB < 800ms via CDN/caching/compression HTTP/2+, code-split JS, preconnect/dns-prefetch, cache immutable hashed assets, lazy-load below-fold, defer third parties/facades, avoid layout thrashing, batch reads/writes, rAF for animation, virtualize long lists, View Transitions/Speculation Rules with measured hit rate and side-effect gating. Starting guardrails (not universal): <1.5MB page, <300KB JS compressed, <100KB CSS, <500KB above-fold images, <100KB fonts, <200KB third-party.
- **CLS/INP:** reserve dimensions/aspect-ratio for images/embeds/ads; fix fonts/dynamic content; split long tasks; `scheduler.yield()` / yielding; break up JS and defer non-urgent work; single-session observers for debugging only.
- **Accessibility (WCAG 2.2 AA):** meaningful alt text (empty alt for decorative); 4.5:1 normal / 3:1 large text contrast, 3:1 UI/graphics/focus indicators; don't rely on color alone; captions/transcripts; keyboard-operable with native elements preferred; visible focus; focus not obscured (scroll-margin); skip links; timing controls; 24×24 CSS px minimum target (44×44 recommended); dragging alternatives; reduced-motion; page `lang`; consistent navigation/help; programmatic labels; error identification/announcement/focus; redundant-entry avoidance; accessible auth (paste/autofill or alternative); correct ARIA roles/states and live regions. Automated tools cover only a subset; complete manual keyboard/screen-reader/zoom/high-contrast checks.
- **Reporting findings:** group by severity (Critical/High/Medium/Low) and category, with file references, user impact, and a specific fix; say whether each finding is measured or inferred from source. Do not promise ranking changes from CWV; keep agentic browsing separate from SEO; `llms.txt` is optional.

Full references: [audit.md](references/web-quality/audit.md), [performance.md](references/web-quality/performance.md), [core-web-vitals.md](references/web-quality/core-web-vitals.md), [accessibility.md](references/web-quality/accessibility.md), plus [LCP.md](references/web-quality/core-web-vitals-references/LCP.md), [INP.md](references/web-quality/core-web-vitals-references/INP.md), [CLS.md](references/web-quality/core-web-vitals-references/CLS.md), [RUM.md](references/web-quality/performance-references/RUM.md), [WCAG.md](references/web-quality/accessibility-references/WCAG.md), [A11Y-PATTERNS.md](references/web-quality/accessibility-references/A11Y-PATTERNS.md).

### Web Interface Guidelines review

When asked to review UI files for compliance, read [references/web-interface-guidelines.md](references/web-interface-guidelines.md) first, then the target files; apply all rules and output terse `file:line` findings using the bundled output format. Do not fetch rules from the network. If no target files are given, ask which files/pattern to review.

## 4. React / Next.js performance

Load the matching rule file under `references/vercel-react/rules/` before optimizing (full compiled guide: [references/vercel-react/REFERENCE.md](references/vercel-react/REFERENCE.md)):

1. **Eliminating waterfalls (CRITICAL):** `async-cheap-condition-before-await`, `async-defer-await`, `async-parallel`, `async-dependencies`, `async-api-routes`, `async-suspense-boundaries`.
2. **Bundle size (CRITICAL):** `bundle-barrel-imports`, `bundle-analyzable-paths`, `bundle-dynamic-imports`, `bundle-defer-third-party`, `bundle-conditional`, `bundle-preload`.
3. **Server-side performance (HIGH):** `server-auth-actions`, `server-cache-react`, `server-cache-lru`, `server-dedup-props`, `server-hoist-static-io`, `server-no-shared-module-state`, `server-serialization`, `server-parallel-fetching`, `server-parallel-nested-fetching`, `server-after-nonblocking`.
4. **Client data fetching (MEDIUM-HIGH):** `client-swr-dedup`, `client-event-listeners`, `client-passive-event-listeners`, `client-localstorage-schema`.
5. **Re-render optimization (MEDIUM):** `rerender-defer-reads`, `rerender-memo`, `rerender-memo-with-default-value`, `rerender-dependencies`, `rerender-derived-state`, `rerender-derived-state-no-effect`, `rerender-functional-setstate`, `rerender-lazy-state-init`, `rerender-simple-expression-in-memo`, `rerender-split-combined-hooks`, `rerender-move-effect-to-event`, `rerender-transitions`, `rerender-use-deferred-value`, `rerender-use-ref-transient-values`, `rerender-no-inline-components`.
6. **Rendering performance (MEDIUM):** `rendering-animate-svg-wrapper`, `rendering-content-visibility`, `rendering-hoist-jsx`, `rendering-svg-precision`, `rendering-hydration-no-flicker`, `rendering-hydration-suppress-warning`, `rendering-activity`, `rendering-conditional-render`, `rendering-usetransition-loading`, `rendering-resource-hints`, `rendering-script-defer-async`.
7. **JavaScript performance (LOW-MEDIUM):** `js-batch-dom-css`, `js-index-maps`, `js-cache-property-access`, `js-cache-function-results`, `js-cache-storage`, `js-combine-iterations`, `js-length-check-first`, `js-early-exit`, `js-hoist-regexp`, `js-min-max-loop`, `js-set-map-lookups`, `js-tosorted-immutable`, `js-flatmap-filter`, `js-request-idle-callback`.
8. **Advanced patterns (LOW):** `advanced-effect-event-deps`, `advanced-event-handler-refs`, `advanced-init-once`, `advanced-use-latest`.

## 5. React composition patterns

Use when refactoring boolean-prop-heavy components, building reusable component libraries, designing flexible component APIs, or reviewing component architecture. Load the matching rule under `references/vercel-composition/rules/` (full guide: [references/vercel-composition/REFERENCE.md](references/vercel-composition/REFERENCE.md)):

- **Component architecture (HIGH):** `architecture-avoid-boolean-props` (compose instead of adding boolean modes), `architecture-compound-components` (shared context + compound parts).
- **State management (MEDIUM):** `state-decouple-implementation` (provider is the only place that knows how state is managed), `state-context-interface` (state/actions/meta interface for dependency injection), `state-lift-state` (move state into provider for sibling access).
- **Implementation patterns (MEDIUM):** `patterns-explicit-variants` (explicit variant components over boolean modes), `patterns-children-over-render-props`.
- **React 19+ only:** `react19-no-forwardref` (use `ref` prop / `use()` instead of `forwardRef`/`useContext`). Skip for React 18 and earlier.
