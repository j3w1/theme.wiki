**What the theme guarantees, what it leaves to you, and the limitations it records rather than hides.** Read this before you claim anything about an interface built with it.

Contents: [What is claimed](#what-is-claimed-and-what-is-not) · [Contrast](#contrast) · [Focus](#focus) · [Keyboard](#keyboard) · [Motion](#motion) · [Forced colours](#forced-colours) · [Reflow and zoom](#reflow-zoom-and-text) · [Never colour alone](#colour-is-never-the-only-channel) · [Recorded limitations](#recorded-limitations) · [Your responsibilities](#what-is-yours)

## What is claimed, and what is not

WCAG 2.2 criteria are used as **measurable design targets** for the roles this theme defines. A green contrast report and a clean automated scan of the site are evidence that the specified colours and the reference markup meet those targets.

They are **not** a conformance claim for any application that adopts the theme. Keyboard operation, focus management, labels, reading order and reflow in your product are your responsibility, and the theme's own limitations are listed below.

Nobody — the theme, a task kit, an agent, or a passing axe run — can hand you an accessibility claim for your application. What the theme can do is make sure the colours and states you are given were designed to be checkable, and were checked.

## Contrast

| Case | Floor |
| --- | --- |
| Ordinary text | 4.5:1 against the actual background of the state it is in |
| Large text (18.66px bold, 24px regular and above) | 3:1 |
| Control boundaries, focus rings, meaningful icons, chart marks | 3:1 (WCAG 1.4.11) |
| Disabled text | Exempt under 1.4.3, but held to 3:1 by house policy — `text.disabled` is `#8a5559`, 3.33:1 |

Measured on resolved sRGB values after compositing translucent colours. **Never rounded into a pass**: `4.4996` displays as 4.50 and fails.

"Against the background of the state it is in" is the clause that catches real bugs. Text that passes on the panel can fail on the hover fill, on the selection fill, or on `raised`. That is exactly why `color.text.accent` is restricted to canvas and default surfaces, and `color.text.accent-strong` exists for `raised`.

Every declared pair is published in [`exports/contrast.md`](https://github.com/j3w1/theme/blob/v0.1.0/exports/contrast.md) — the global pairs from `spec/contrast.json` plus every `stateTokens` and `contrast[]` entry of every component. A waived pair carries its reason, and a waiver is only valid for decorative graphics that are never the sole boundary of a control.

Heritage values that fail — `#a3676b` as text, `#7d1310` anywhere as text — are flagged `$deprecated` in the `heritage-ansi` profile and never presented as ordinary passes.

## Focus

**Focus is never lost and never invisible.**

| Case | Indicator |
| --- | --- |
| Controls and rows | `focus.ring` — 1px dashed `#e53935`, offset −2px |
| Focusable containers | `focus.ring-container` — 2px solid `#ffa2a7`, offset −3px |
| Inside a 2px invalid border | the same ring at offset −4px, so it stays visible |
| On a fill | the component's explicit ring role (D-015): primary and checked controls use `focus.ring-container` where declared; destructive fills use their on-fill text role |

Recolouring a ring for a fill **does not change its geometry**.

`:focus` without `:focus-visible` deliberately draws nothing — that keeps pointer clicks quiet without hiding keyboard focus. A component that removes a host's default indicator **must** draw this one.

The site's state matrices render every declared combination including `selected + focus-visible` and `invalid + focus-visible`, because those are the combinations where rings disappear in real implementations.

## Keyboard

Native controls keep native keyboard behaviour — which is the reason the specifications insist on real elements rather than `div`s with roles.

Custom widgets follow the WAI-ARIA Authoring Practices pattern cited in the component's `aria.apg` field: roving `tabindex` in toolbars, tabs, trees and listboxes; `aria-activedescendant` in comboboxes; focus trapping and `Escape` in dialogs and drawers; arrow keys in radio groups and menus.

Positive `tabindex` is banned. Every icon-only control has an accessible name. The site's own controls — search, filters, inspector, copy — are keyboard reachable and operable, and the no-JS build keeps every normative section readable.

## Motion

Durations are at most 150ms and apply to opacity, transform and background only.

Under `prefers-reduced-motion: reduce` every duration becomes **0.01ms**: toasts, dialogs and drawers appear in place, indeterminate progress shows static stripes, loading glyphs do not spin, skeletons do not shimmer, tab indicators do not slide.

No behaviour is sequenced on `transitionend`. If your code waits for a transition to finish before doing something important, reduced motion will change your timing — design so it does not matter.

## Forced colours

Under `forced-colors: active`: rings use `Highlight`, selections use `Highlight` / `HighlightText`, borders survive because they are **real borders** rather than box-shadows imitating borders, and pattern fills keep charts and diffs legible.

If you replace a border with a shadow to get a softer look, you have removed it from forced-colours mode. The theme has no soft looks, which makes this easy to get right by accident — and easy to break deliberately.

## Reflow, zoom and text

Components reflow at 320 CSS pixels with no horizontal page scrolling, at 200% browser zoom, and at 200% text-only zoom. Rings and borders stay 1px / 2px CSS. Targets are at least 24×24 CSS pixels with 4px spacing in `compact` density. Long labels wrap, or truncate with a visible affordance.

The site's stress fixtures exercise English, Spanish, Chinese and Arabic with `dir="rtl"`. Use them in the [workbench](https://j3w1.github.io/theme/workbench/) before you decide your layout is finished.

## Colour is never the only channel

Every status has a glyph. Every state has a border, pattern or ARIA change. Diffs keep `+ − ~` markers. Charts carry pattern fills and a table fallback.

This is also why only three extra hues exist and why they are confined to status, diagnostics and diffs: a hue is a second channel, not a first one.

## Recorded limitations

The project writes these down rather than fixing them silently.

- The theme specifies colours, states and reference markup. It cannot make a host application's focus management, labels or reading order correct.
- The site's automated scan uses axe-core with the WCAG 2.x A and AA rule sets. It does not evaluate every success criterion. Manual checks — keyboard walks, screen-reader reading, zoom — need their own execution evidence; a missing protocol stays **not run** and is never implied by the scan.
- `text.disabled` at 3.33:1 is below the ordinary-text floor by design, relying on the WCAG exemption for inactive controls.
- Heritage ANSI slots 1, 4, 6, 8, 9, 10, 12, 13, 14 and 15 fail 4.5:1 on the terminal background. Programs that render errors or directories in those slots inherit that failure; the `extended` overlay proposes a corrected set.
- Inside an editor selection, the keyword, type, property and comment syntax roles drop below 4.5:1 on `code.selection-bg`. Selection is transient; the limitation is recorded in the code-editor specification.
- The automated browser suite targets Chromium. Other engines remain **not run**.

## What is yours

The theme hands you checked colours and a stated contract. Everything below is still your work, and no artifact from this project substitutes for it:

- Focus order and focus management in your own flows.
- Accessible names, descriptions and relationships in your own markup.
- Reading order, landmarks and headings.
- Live-region announcements and error handling.
- A real keyboard walk, and a real screen-reader pass, with recorded protocol and environment.
- Testing on the engines and devices your users actually have.

A passing contrast ratio proves two colours are distinguishable. It says nothing about whether your interface can be used.

Source: [`spec/accessibility.md`](https://github.com/j3w1/theme/blob/v0.1.0/spec/accessibility.md).

---

Next: [Verification](https://github.com/j3w1/theme/wiki/Verification) · [Components](https://github.com/j3w1/theme/wiki/Components) · [Web integration](https://github.com/j3w1/theme/wiki/Web-integration)
