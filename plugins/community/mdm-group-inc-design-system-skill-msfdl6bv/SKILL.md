---
name: mdm-group-design-system
description: Generate on-brand artifacts for MDM Group Inc (construction, Mississauga — six divisions) using the evidence-backed design system in this package: canonical orange #FBA935 with a pinned product-runtime split, DARK/PAPER treatments, DM Sans + JetBrains Mono, and portal-proven component contracts.
user-invocable: true
---

# MDM Group Inc — Design System Skill

## What is inside

- `DESIGN.md` — canonical rules (v2.1): product context, the orange ruling,
  dark/paper/product palettes, type scale, spacing & geometry, treatments,
  component contracts, motion, logo system, voice, anti-patterns, provenance.
- `colors_and_type.css` — the token contract. DARK is the `:root` default;
  `[data-treatment="paper"]` and `[data-treatment="product"]` rescope the
  semantic aliases (`--bg`, `--surface`, `--fg`, `--muted`, `--border`, `--accent`).
- `preview/` — nine focused review cards (colors ×3, typography, spacing ×2,
  components ×2, brand assets). Each is a self-contained HTML page bound to the
  token CSS.
- `assets/` — real preserved marks: group lockups (dark/paper/leaf), twelve
  division SVGs, machine tokens (`brand.contract.json`, `brand.css`,
  `brand_assets.json`), and the Brand System v2 book (PDF/HTML/PPTX).
- `build/` — byte-for-byte runtime icons (Outlook add-in 16–128px, Teams
  color/outline, with source SVGs).
- `source_examples/` — production code evidence: portal `App.tsx`,
  `portal-styles.css`, `ManualGenerator.tsx`, `signature-core/` brand contract
  and signature renderer.
- `ui_kits/app/` — runnable React kit of the MDM Signatures portal shell
  (topbar, sidebar, field grid, live signature preview, status panel).
- `context/` — intake evidence notes (source context, the pasted canonical
  DESIGN.md, and the mdm-design-system bundle note).

## Source context

Evidence comes from the MDM Signatures product (`~/Code/MDM-Projects/mdm-signature-generator`),
the decoded MDM Group website Figma file (`figma/DESIGN-context.md`), the Brand System v2 book
(`assets/`), and the aggregated `mdm-design-system` bundle
(`context/local-code/mdm-design-system.md`). The live public site is built in
Framer and is the origin of canonical `#FBA935`.

## When to use this skill

Any design artifact for MDM Group Inc or its divisions: marketing pages,
decks, dashboards, diagrams (DARK); estimates, takeoffs, letterhead, bid
documents (PAPER); or product UI for KrewPact / MDM Signatures (product
runtime). Also for auditing existing artifacts against the brand contract.

## How to use

1. Read `README.md` and `DESIGN.md` before generating anything; then read
   `colors_and_type.css` and skim `preview/` for the visual contracts, and
   `source_examples/` + `ui_kits/app/` for component patterns.
2. Choose the treatment first — screen → DARK (default `:root`), print →
   `data-treatment="paper"`, product app → `data-treatment="product"`. Never
   mix treatments in one deliverable.
3. Bind tokens, not hex: build with `var(--…)` from `colors_and_type.css`.
   New colors are forbidden unless documented in `DESIGN.md` first.
4. Reproduce the signature motif: orange rule directly under the MDM wordmark
   on every cover, title block, letterhead header, and footer.
5. Use real marks from `assets/` and `build/` — never redraw or recolor them;
   match light/dark variants to the ground.
6. Follow the component contracts: 44px touch targets, `--r-md` controls,
   ink text on orange primaries, border-only hover/focus on inputs, semantic
   status colors, 3px orange `:focus-visible` rings.
7. Verify against `DESIGN.md` §10 anti-patterns before delivery (no retired
   colors, no #FAA935, no orange-as-warning, no mixed treatments, no
   hexagon-dominant diagrams, no Source Sans/Code Pro).

## Design system highlights

- **The orange ruling:** `#FBA935` canonical everywhere new; `#EF7922` pinned
  in product runtimes; `#E0531F` legacy print-book value; `#FAA935` banned typo.
- **Two treatments:** DARK (`#131413` + `#FBFBFB` + orange) for screens;
  PAPER (`#FEF7EE` + `#131413` + orange) for print.
- **Type contrast as identity:** DM Sans display at tight negative tracking
  against JetBrains Mono eyebrows at wide uppercase tracking.
- **Restraint:** no decorative motion (120–200ms ease-out only), no gradients
  or orbs, orange as strong accent — not every button.

## Provenance

Formalized by Open Design from candidate 5afc1abf-1ea0-4920-9dde-e7e3f3ff927f.
