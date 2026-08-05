# MDM Group Inc — Design System Package

Reusable, evidence-backed design system for **MDM Group Inc**, a construction
company in Mississauga, Ontario operating six divisions: MDM Group (parent),
MDM Contracting, MDM Homes, MDM Wood, MDM Electrical, and MDM Telecom.
Brand voice in one sentence: confident, modern construction-industry visuals —
dark and deliberate on screen, clean cream-and-ink on paper, always anchored by
the orange MDM mark.

## Product Overview

The source product family, its primary UI surfaces, and the core capabilities
evidenced by the captured README, package, and source files:

- **MDM Signatures** (`~/Code/MDM-Projects/mdm-signature-generator`; intake
  notes in `context/source-context.md`) — internal Microsoft 365 signature product built as a React employee/manager
  portal, Node API, Outlook add-in, Teams personal app, and a shared
  `signature-core` package whose `brand.contract.json` enforces the brand in CI
  (`npm run verify:brand` blocks retired colors). The app provides directory-
  driven signature generation, live preview, and add-in/Teams deployment status.
- **MDM Group website** (`figma/DESIGN-context.md` — evidence notes decoded
  from `MDM Group Website.fig`, 6,729 nodes) — public marketing site across the divisions: dark hero surfaces,
  photography-led, DM Sans type. The live site runs in Framer and is the origin
  of the canonical orange `#FBA935`.
- **Brand System v2 book** (`assets/MDM-Group-_-Brand-System-v2.pdf`,
  `assets/MDM-Brand-System-_offline_.html`) — the David Guirguis brand
  guidelines that the machine contract hashes against.

An aggregated bundle, `~/Code/MDM-Projects/mdm-design-system` (ingested as
`context/local-code/mdm-design-system.md`), contributed the master
logo package, the twelve division lockups, and the machine token files under
`assets/tokens/`.

## The one rule to know first

One brand, one orange — with a documented runtime split: canonical `#FBA935`
for marketing, web, and all new deliverables; `#EF7922` pinned in product
runtimes (KrewPact / MDM Signatures); `#FAA935` is a drift typo and is banned.
Screen work uses the DARK treatment (`#131413` ground); print uses PAPER
(`#FEF7EE` ground). Never mix treatments in one deliverable. Orange never means
warning.

## Package contents

| Path | What it is |
| --- | --- |
| `DESIGN.md` | Canonical rules: context, color, type, spacing, treatments, components, motion, logo system, voice, anti-patterns |
| `colors_and_type.css` | Token contract: paste-ready `:root` (DARK default) + `[data-treatment="paper"]` + `[data-treatment="product"]`, type scale classes, focus rule |
| `SKILL.md` | Agent-usable skill entry for generating on-brand artifacts from this package |
| `preview/` | Nine focused review cards — see the Preview Manifest below |
| `ui_kits/app/` | Runnable React UI kit modeled on the MDM Signatures portal (`index.html` + `components/` + README) |
| `assets/logos/` | Real lockups: `mdm-group-on-dark.png`, `mdm-group-on-paper.png`, `mdm-logo-leaf.png` (master leaf variant) |
| `assets/division-logos/` | Twelve division lockup SVGs (six divisions × light/dark) |
| `assets/tokens/` | Machine tokens: `brand.contract.json`, `brand.css`, `brand_assets.json` |
| `assets/` (root) | Brand System v2 book: PDF, offline HTML, PPTX |
| `build/` | Byte-for-byte runtime icons from the signature generator: Outlook add-in `icon-16/32/64/80/128.png` + `icon-source.svg`, Teams `teams-color.png` / `teams-outline.png` + source SVGs |
| `source_examples/` | Real source code: `App.tsx`, `ManualGenerator.tsx`, `portal-styles.css`, `brand.ts`, `signature-core/` (brand contract + signature renderer) |
| `context/` | Intake evidence notes: `source-context.md`, `input-DESIGN.md`, `local-code/mdm-design-system.md` |
| `figma/` | Website decode evidence: `DESIGN-context.md` (type inventory + imagery notes) |
| `brand.json`, `brand.html`, `guide.md`, `system/` | Extractor outputs kept for the Brands pipeline (`brand.json`/`brand.html` reconciled 2026-08-04 to the approved site: DARK tokens, DM Sans + JetBrains Mono, real lockups) |
| `brand-operations-plan.md` | Governed plan for all operations content: document taxonomy, forge-coder / takeoff ingestion workflow, open TODOs |

No font binaries exist in the evidence; DM Sans and JetBrains Mono (both SIL
OFL) bind from Google Fonts in `colors_and_type.css` with the contract's
declared fallback stacks, so there is no `fonts/` directory.

## Preview Manifest

| Card | Inspect | Demonstrates |
| --- | --- | --- |
| `preview/colors-primary.html` | The orange ruling table, six-step orange family, retired-color strip | `--c-orange` family tokens; rulings 2026-07-13 / 2026-06-30; banned hexes from `brand.contract.json` |
| `preview/colors-theme-dark.html` | Five dark surface layers, four text levels, semantic status fills | `--c-ink*` stack, `--c-paper`/`--c-rule-2`, status colors on dark |
| `preview/colors-theme-light.html` | PAPER treatment letterhead sample with the on-paper lockup and orange rule, cream swatches, zebra table | `[data-treatment="paper"]`, `--c-cream*`, `assets/logos/mdm-group-on-paper.png` |
| `preview/typography-specimens.html` | Full seven-tier type scale, sans/mono pairing cards | `--f-sans`/`--f-mono`, tracking contrast rule, type classes in `colors_and_type.css` |
| `preview/spacing-tokens.html` | 4–56px spacing bars, portal app-shell diagram (74px topbar / 238px sidebar) | `--s-*` tokens, shell metrics from `portal-styles.css` |
| `preview/spacing-radius.html` | Radius trio, hairline/strong/orange-left borders, `--shadow-card` on cream | `--r-md/lg/pill`, border tokens, elevation evidence |
| `preview/components-buttons.html` | Primary/secondary/text/disabled buttons on product surface; brand/ghost pair on dark | Portal button contract (44px, ink-on-orange, pressed hover), one-primary rule |
| `preview/components-inputs.html` | Field grid with hover/focus/readonly/invalid states, chips, notices, status dots | Input contract from `App.tsx`, orange-50 notice, semantic error pair |
| `preview/brand-assets.html` | Real `<img>` loads of every preserved mark | `assets/logos/`, `assets/division-logos/` (6 dark variants), all 7 `build/` icons |

## Reuse workflow

1. Read `DESIGN.md` in full — especially the orange ruling and the DARK/PAPER
   treatment split.
2. Paste or link `colors_and_type.css` into the artifact's first `<style>`/`<link>`
   and build only with `var(--…)` tokens. Pick the treatment scope before layout.
3. Match component shapes to the portal evidence (`source_examples/`,
   `preview/components-*.html`): 44px controls, `--r-md` radius, ink text on
   orange, border-only hover/focus on inputs.
4. Pull marks from `assets/` (never recolor; pair the wordmark with the orange
   rule; match the light/dark variant to its ground).
5. For app surfaces, start from `ui_kits/app/` and keep `data-treatment="product"`.
6. Before shipping, check against `DESIGN.md` §10 anti-patterns.
