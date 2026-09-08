**Find the right role, understand what it is allowed to do, and hand its name to someone else.** For designers, developers and anyone reviewing a decision about colour, spacing or type.

Contents: [Naming](#how-a-role-is-named) · [Three ways to look one up](#three-ways-to-look-a-role-up) · [Choose by purpose](#choose-by-purpose-not-by-appearance) · [The ladders](#the-two-ladders-you-will-use-most) · [Non-colour tokens](#non-colour-tokens) · [Contrast](#contrast) · [Handing a role to someone](#handing-a-role-to-someone-else)

## How a role is named

A role path reads group → subject → variant, and converts mechanically into the other two forms you will meet:

| Form | Example |
| --- | --- |
| Role path (spec, JSON, conversation) | `color.action.primary.hover-bg` |
| CSS custom property | `--color-action-primary-hover-bg` |
| Key in `exports/tokens.resolved.json` | `"color.action.primary.hover-bg"` |

Dots become dashes. Nothing else changes. If you know one form you know all three.

`color.primitive.*` is the exception you never consume: those 66 entries are the raw palette, exposed for inspection so you can see what a role is made of. Their eligibility is `blocked`.

## Three ways to look a role up

**1 · The token explorer** — [j3w1.github.io/theme/tokens/](https://j3w1.github.io/theme/tokens/). Search by path, CSS variable, hex or plain words. Filter by role group, component, part, state, variant, profile, status and surface. Every selected facet must match the same declaration, so combining filters narrows fast and an unknown relationship simply has no match; **Reset filters** starts over. **Permitted roles only** hides what you may not consume — it does not promote anything.

Each role has a persistent page: all profile values, eligibility, pending decisions, alias dependencies, provenance, which components and ports reference it, and its declared contrast pairs. Filter URLs are shareable. The tables stay readable without JavaScript.

**2 · The resolved export** — [`exports/tokens.resolved.json`](https://github.com/j3w1/theme/blob/v0.1.0/exports/tokens.resolved.json), every profile with every alias already resolved. This is what you read programmatically.

```sh
curl -fsSL https://raw.githubusercontent.com/j3w1/theme/v0.1.0/exports/tokens.resolved.json \
  | jq '.profiles.default.tokens["color.text.muted"]'
```

You get the value, the alias it came from, the description, the status, and the eligibility block with any pending decision IDs.

**3 · The reverse index** — `exports/token-usage.json` answers "what actually uses this role?". It is generated from declared source mappings, not from colour similarity, so a missing consumer means *unknown*, never *unused*. Available on the site's current build; not in `v0.1.0`.

## Choose by purpose, not by appearance

Work from the job, not the swatch. "Use the ordinary text role" is a usable instruction; "use whichever pink looks closest" is not, because the role carries scope and restrictions that a colour sample cannot.

A worked example. You need the colour for a secondary caption under a heading.

1. Search the explorer for `text`, or open the `color.text.*` group.
2. Read the descriptions rather than the swatches. `color.text.muted` is "secondary text; the darkest colour permitted for chrome text"; `color.text.subtle` is "metadata, comments, line numbers".
3. Check the caption size rule in the foundations: `font.size.caption` is only permitted with `text.muted` or lighter.
4. Check the eligibility action. Both are `use`.
5. Take the role name — not the hex — into your design note or your CSS.

The trap this avoids: `color.text.accent` and `color.interaction.focus.ring` are both `#e53935`. Using the accent role for a focus ring, or the ring role for a piece of text, produces a UI that looks right today and breaks the moment either role moves. Equal values never imply equal roles.

The other trap: `color.text.accent` is safe on canvas and default surfaces but measures 4.30:1 on `raised` and fails there — `color.text.accent-strong` exists precisely for that case. Roles encode where they are allowed, and the explorer shows it.

## The two ladders you will use most

**Surfaces**, darkest to lightest: `desktop` → `canvas` → `chrome` → `sunken` → `default` → `raised` / `overlay`. Plus `input` for form-control fill, `code` and `terminal` for developer surfaces, and `backdrop` for the modal scrim. A port must reproduce the canvas → default → raised → overlay → input ladder or record why it cannot.

**Text**, brightest to quietest: `bright` (headings, emphasis, links) → `prose` (long-form reading) → `default` (interface and body) → `muted` (secondary; the floor for chrome text) → `subtle` (metadata, comments, line numbers) → `disabled`. Then the purpose-built ones: `placeholder`, `accent`, `accent-strong`, `link`, `link-hover`, `link-underline`, and the `on-*` family for text sitting on a fill — `on-selection`, `on-action`, `on-danger`, `on-light`, `inverse`.

When text sits on a fill, use the `on-` role that belongs to that fill. That is the pairing the contrast report measured.

## Non-colour tokens

Colour is the loud part; these carry just as much of the identity.

| Group | What is in it |
| --- | --- |
| `border.width.*` | `default` 1px — every border — and `emphasis` 2px for selected indicators, sticky-header rules and invalid borders |
| `radius.none` | `0px`. The only radius. |
| `font.family.mono` | One family for chrome, reading and code. Named, not bundled. |
| `font.size.*` | `ui-sm` 12, `ui-md` 13, `ui-lg` 14, `reading` 15, `code` 13, `terminal` 13, `h1` 20, `h2` 16, `h3` 13, `caption` 11 |
| `focus.*` | `ring` 1px dashed `#e53935`, `ring-container` 2px solid `#ffa2a7`, and the offsets: −2px controls, −3px containers, −4px inside a 2px invalid border |
| `motion.duration.*` | `fast` 80ms, `base` 120ms, `slow` 150ms — 150ms is the maximum |
| `density.*` | `compact` and `comfortable` sets of control height, row height, horizontal padding, icon size and gap |
| `space.*`, `layout.*`, `breakpoint.*`, `icon.*`, `z.*`, `shadow.floating` | spacing scale, measure and max widths, breakpoints, icon sizing, stacking order |

The type scale is small and deliberate: a 20px h1 in a 13px interface is the whole heading hierarchy. Do not add sizes between the steps.

## Contrast

Every declared pair is measured and published — 856 of them in the current default profile — in [`exports/contrast.md`](https://github.com/j3w1/theme/blob/v0.1.0/exports/contrast.md) and `exports/contrast.json`. That covers the global pairs plus every component's `stateTokens` and declared `contrast[]` entries.

Ratios are never rounded into a pass: `4.4996` displays as 4.50 and fails. Waived pairs carry their reason, and a waiver is only valid for decorative graphics that are never the sole boundary of a control.

The workbench's contrast lab checks a foreground and background live. Keep **Threshold context** on the declared pair unless you know which use you are checking — text and non-text have different floors — and remember that a passing ratio is a property of two colours, not a statement about the interface. See [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility).

## Handing a role to someone else

Give the **role path**, the **profile**, and the **revision** — `color.text.muted`, default profile, `v0.1.0`. Optionally the explorer URL, which carries the filters. That is enough for a developer or an agent to resolve the exact value and its restrictions, and it stays correct if the underlying value ever changes.

Do not hand over a hex code alone, and do not hand over a screenshot as the specification. If the role is one of the five `use-and-report` roles, say so, and name the decision — the implementer has to disclose it.

---

Next: [Components](https://github.com/j3w1/theme/wiki/Components) · [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility) · [Web integration](https://github.com/j3w1/theme/wiki/Web-integration)
