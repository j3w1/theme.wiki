**Apply the theme to a web application with CSS custom properties.** For front-end developers. Assumes you have read [Concepts](https://github.com/j3w1/theme/wiki/Concepts) — in particular that roles are the contract and primitives are not.

Contents: [Pin](#step-1-pin-a-revision) · [Choose a route](#step-2-choose-a-route) · [Wire up tokens.css](#route-a-wire-up-tokenscss) · [The density layer](#the-density-layer-you-have-to-supply) · [Write a component](#write-a-component-against-the-contract) · [Recipes](#route-b-start-from-a-standalone-recipe) · [Frameworks](#frameworks-and-utility-css) · [Lock file](#step-3-record-what-you-used) · [Self-check](#self-check-before-you-call-it-done)

## Step 1 · Pin a revision

Everything below reads files at one exact revision. Resolve the tag to its commit first and keep both.

```sh
git ls-remote https://github.com/j3w1/theme refs/tags/v0.1.0
# 328076217d2728ee7dc2aea01c2f71452dbfc9c5  refs/tags/v0.1.0^{}
```

The `^{}` line is the dereferenced commit — that is the value you record. The equivalent over HTTP is `https://api.github.com/repos/j3w1/theme/git/ref/tags/v0.1.0`, then follow the object it names.

Use the same revision in every URL. Never `main`, never a branch, never "latest".

## Step 2 · Choose a route

| Route | Use it when | You get |
| --- | --- | --- |
| **A · `exports/tokens.css`** | You are writing your own components, or theming an existing app | Every role as a CSS custom property, all three profiles |
| **B · a standalone recipe** | You want one component's reference markup and CSS to copy from | Self-contained `tokens.css` + `foundation.css` + `component.css` + `markup.html` for button, text-field or dialog |

Most integrations use A and read B for reference. Recipes exist on the site's current build, not in `v0.1.0` — see [Versioning](https://github.com/j3w1/theme/wiki/Versioning#what-is-in-a-release-and-what-is-only-on-the-site).

## Route A · Wire up `tokens.css`

Fetch the sheet and its digest ledger at your pinned revision:

```sh
REV=v0.1.0
curl -fsSLO https://raw.githubusercontent.com/j3w1/theme/$REV/exports/tokens.css
curl -fsSL  https://raw.githubusercontent.com/j3w1/theme/$REV/exports/digests.json -o theme-digests.json
```

Check what you downloaded against the ledger before you use it:

```sh
printf 'sha256-%s\n' "$(openssl dgst -binary -sha256 tokens.css | openssl base64)"
# compare with the exports/tokens.css entry in theme-digests.json
```

Then include it first, before any of your own styles, and set the page ground:

```css
@import url("./theme/tokens.css");   /* or a <link> — it must load first */

:root {
  color-scheme: dark;
}

html {
  background: var(--color-surface-canvas);
  color: var(--color-text-default);
  font-family: var(--font-family-mono);
  font-size: var(--font-size-ui-md);
}

::selection {
  background: var(--color-interaction-text-selection-bg);
  color: var(--color-interaction-text-selection-text);
}
```

Role paths become custom property names mechanically: dots turn into dashes. `color.text.default` is `--color-text-default`, `focus.ring` is `--focus-ring`, `border.width.default` is `--border-width-default`. Primitives appear as `--color-primitive-*` and are there for inspection only — using one in your own CSS is a contract violation, not a shortcut.

To render a different profile, set the attribute on a subtree; the sheet already carries the overrides:

```html
<div data-profile="heritage-ansi"> … </div>
```

Only do that for study or previews. `heritage-ansi` is historical-only and `extended` is proposed; neither is eligible for delivered work.

### The density layer you have to supply

This is the one thing that surprises people. `exports/tokens.css` publishes density as two flat sets — `--density-compact-control-height`, `--density-comfortable-control-height`, and so on — because those are the token paths. The reference component CSS reads a *resolved* name, `--density-control-height`. Nothing in `exports/tokens.css` connects the two. Add the switch yourself, once:

```css
[data-density="compact"] {
  --density-control-height: var(--density-compact-control-height);
  --density-row-height: var(--density-compact-row-height);
  --density-control-padding-x: var(--density-compact-control-padding-x);
  --density-icon: var(--density-compact-icon);
  --density-gap: var(--density-compact-gap);
}

[data-density="comfortable"] {
  --density-control-height: var(--density-comfortable-control-height);
  --density-row-height: var(--density-comfortable-row-height);
  --density-control-padding-x: var(--density-comfortable-control-padding-x);
  --density-icon: var(--density-comfortable-icon);
  --density-gap: var(--density-comfortable-gap);
}
```

Then put `data-density="comfortable"` (or `compact`) on `<html>` or on any container. Standalone recipes ship this layer already, scoped to `.j3w1-recipe`.

### Fonts are named, not shipped

`--font-family-mono` names SauceCodePro NFM first and falls back through Source Code Pro, Cascadia Mono, Consolas, Liberation Mono and DejaVu Sans Mono to `monospace`. **No font binaries are distributed with the theme.** Either install or self-host a family yourself, or accept the fallback — and if the family your users actually get is not the intended one, that is a deviation worth recording, because monospace character is part of the identity.

## Write a component against the contract

Do not invent the mapping. Every component publishes the exact role for every part and state. Read the brief first — it is plain text and fits on a screen:

```sh
curl -fsSL https://raw.githubusercontent.com/j3w1/theme/v0.1.0/exports/components/button.brief.txt
```

Then follow the pattern the reference CSS uses: private slots per tone, states rewriting the slots, token variables only.

```css
.button {
  --_bg: var(--color-action-primary-bg);
  --_fg: var(--color-action-primary-text);
  --_border: var(--color-action-primary-border);
  --_bg-hover: var(--color-action-primary-hover-bg);
  --_bg-active: var(--color-action-primary-pressed-bg);
  --_ring: var(--color-interaction-focus-ring-container);

  min-height: var(--density-control-height, 32px);
  padding: 0 var(--density-control-padding-x, 12px);
  background: var(--_bg);
  color: var(--_fg);
  border: var(--border-width-default) solid var(--_border);
  border-radius: var(--radius-none);
  font: inherit;
  font-size: var(--font-size-ui-md);
  outline: 0;
}

.button-secondary {
  --_bg: var(--color-action-secondary-bg);
  --_fg: var(--color-action-secondary-text);
  --_border: var(--color-action-secondary-border);
  --_bg-hover: var(--color-action-secondary-hover-bg);
  --_bg-active: var(--color-action-secondary-pressed-bg);
  --_ring: var(--color-interaction-focus-ring);
}

.button:hover  { background: var(--_bg-hover); }
.button:active { background: var(--_bg-active); }

.button:focus-visible {
  outline: var(--border-width-default) dashed var(--_ring);
  outline-offset: var(--focus-offset);
}
```

Three things in that snippet are non-negotiable and easy to get wrong:

- **`outline: 0` is only safe because `:focus-visible` draws the ring back.** Removing an indicator without drawing this one breaks the accessibility contract. `:focus` without `:focus-visible` deliberately draws nothing, so pointer clicks stay quiet while keyboard focus stays visible.
- **The ring colour changes with the fill.** On the filled primary tone it is `--color-interaction-focus-ring-container`; on the outline tones it is `--color-interaction-focus-ring`; on a destructive fill it takes the on-fill text colour. The geometry does not change with the colour.
- **Selection is a fill, focus is a ring.** Never express one as the other.

### Motion and reduced motion

Durations are at most 150ms and apply to opacity, transform and background only. Under `prefers-reduced-motion: reduce`, every duration becomes 0.01ms — things appear in place rather than sliding, indeterminate progress shows static stripes, loading glyphs do not spin. Never sequence behaviour on `transitionend`; with reduced motion the event effectively arrives immediately.

```css
@media (prefers-reduced-motion: reduce) {
  * { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; }
}
```

### Forced colours

Under `forced-colors: active`, rings use `Highlight`, selections use `Highlight` / `HighlightText`, and borders survive because they are real borders — not box-shadows standing in for borders. Keep pattern or glyph channels on charts, diffs and status so meaning does not depend on colour that the mode replaces.

## Route B · Start from a standalone recipe

Recipes package one component from its maintained demo and CSS: button, text-field and dialog. Browse them in the [recipe viewer](https://j3w1.github.io/theme/recipes/), or read the generated files under `exports/recipes/<id>/`.

```
tokens.css        the roles this component needs, scoped to .j3w1-recipe
foundation.css    the shared ground rules, scoped the same way
component.css     the component itself
markup.html       the reference markup
example.html      all of the above in one openable file
two-instances.html   proof that two copies coexist
manifest.json     source and output digests, pending decision IDs
README.md, LICENSE.md
```

Include `tokens.css`, `foundation.css`, `component.css` **in that order**, then `markup.html`. Keep `.j3w1-recipe` and `data-density` on the wrapper element. If you use more than one copy on a page, give each copy a unique instance prefix — the viewer generates one — and rewrite the IDs and every ID reference together, or labels and ARIA relationships will cross-wire.

Two limits worth stating plainly: **no JavaScript behaviour module is bundled**, and the dialog recipe is a *visual* reference — modal lifecycle, close actions, focus trapping and focus return are the host's responsibility. Fonts are not bundled here either.

## Frameworks and utility CSS

For Tailwind, Vuetify, a design-system theme file or anything else with its own theme keys, the job is a mapping, not a rewrite:

1. Name the integration kind (`css-vars`, `tailwind`, `vuetify`, `other`, …). You will record it in the lock file.
2. List the surfaces the framework can express natively and the ones it cannot — a framework with no read-only field style, a token system with no separate inactive selection, a component library that hard-codes a radius.
3. Map roles onto the framework's keys using resolved values only. Never blend, lighten, darken or "harmonise" a colour to make it fit.
4. Everything the target cannot express becomes a **documented deviation**, not an approximation. Radii are 0, borders are 1px, the family is monospace; a host that forbids one of those produces a deviation, not a redesign.

The fallback table in [`spec/portability.md`](https://github.com/j3w1/theme/blob/v0.1.0/spec/portability.md) already answers the common cases — no dashed outlines, no inactive-selection slot, no read-only hook, fixed radii, a host that forbids removing its own focus indicator.

## Step 3 · Record what you used

Write a `theme.lock.json` next to your integration code and commit it. Minimal shape, validated by [`schemas/json/theme.lock.schema.json`](https://github.com/j3w1/theme/tree/v0.1.0/schemas/json):

```json
{
  "schemaVersion": 1,
  "theme": "j3w1-theme",
  "version": "0.1.0",
  "ref": "v0.1.0",
  "revision": "328076217d2728ee7dc2aea01c2f71452dbfc9c5",
  "profile": "default",
  "integration": { "id": "my-app-css-vars", "version": "1", "kind": "css-vars" },
  "resolvedAt": "2026-09-08T00:00:00Z",
  "exports": {
    "exports/tokens.css": "sha256-…",
    "exports/components/button.json": "sha256-…"
  },
  "components": ["button"],
  "deviations": []
}
```

`revision` is always the full commit even when `ref` is a tag. `exports` keys are the repository-relative paths from `exports/digests.json` for exactly the files you read. `deviations` may be empty but must be present — and if you used any of the five `use-and-report` roles, disclose their decision IDs alongside it. The full report format is in [Agent integration](https://github.com/j3w1/theme/wiki/Agent-integration#the-deviation-report).

## Self-check before you call it done

- [ ] Every colour in your CSS comes from a `var(--…)` role. No hex literals, no `--color-primitive-*`.
- [ ] Keyboard focus is visible on every interactive element, including inside fills, selected rows and invalid fields.
- [ ] Selection and focus are still tellable apart, and so are hover, selection and inactive selection.
- [ ] Nothing is rounded, blurred, glowing or gradient-filled.
- [ ] Text meets 4.5:1 against the background of the state it is actually in; control boundaries and rings meet 3:1. Check the state, not just the resting appearance.
- [ ] `prefers-reduced-motion` and `forced-colors` both produce a usable page.
- [ ] The layout survives 320px, 200% zoom and RTL.
- [ ] `theme.lock.json` is committed and names one revision.

For the reasoning behind each of those, see [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility). To confirm your rendering against the maintained specimen, use the [component workbench](https://j3w1.github.io/theme/workbench/) — as confirmation, never as a source of values.

## What not to do

- Do not read values from the website, from a screenshot or from memory.
- Do not invent, blend or "harmonise" a colour that the target does not have.
- Do not ship a proposed profile or a heritage value.
- Do not restyle anything the request did not name, and do not change behaviour, markup semantics, focus order or keyboard handling to make a style fit.
- Do not lower a contrast ratio the host already met, or remove a focus indicator without drawing the specified one.
- Do not claim "verified". You implemented it, and you report deviations.

---

Next: [Components](https://github.com/j3w1/theme/wiki/Components) · [Tokens](https://github.com/j3w1/theme/wiki/Tokens) · [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility)
