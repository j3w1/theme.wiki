**The vocabulary every other page uses.** Read this once and the tokens, the exports, the site and the decision log all become legible.

Contents: [Four authorities](#four-authorities-and-what-each-one-owns) · [Tokens, primitives, roles](#tokens-primitives-and-roles) · [Profiles](#profiles) · [Status and eligibility](#status-and-eligibility-are-different-things) · [Component vocabulary](#component-vocabulary) · [Revisions and digests](#revisions-digests-and-the-lock-file) · [Evidence words](#evidence-words) · [Normative or not](#what-is-normative-and-what-is-only-confirmation)

## Four authorities, and what each one owns

Nothing in this project has two owners. When two places disagree, that is a defect to fix, not a choice to make.

| Authority | Owns | Lives in |
| --- | --- | --- |
| Token files | Literal values and aliases | [`tokens/`](https://github.com/j3w1/theme/tree/v0.1.0/tokens) |
| Specification | Meaning, permitted use, constraints | [`spec/`](https://github.com/j3w1/theme/tree/v0.1.0/spec) |
| Port mappings | Native keys in a target application | `ports/<slug>/mapping.json` |
| Evidence records | What was actually tested, and in what environment | `evidence/`, the verification report |

The README, the website and every picture *summarise* those four. They never replace them. A screenshot never overrides a token value, and historical source material is evidence of where the palette came from, not permission to reintroduce a value the accessible design rejected.

## Tokens, primitives and roles

A **token** is a named design value. This project keeps two layers, and the distinction is the single most important thing on this page.

- A **primitive** is a raw value in the palette: `color.primitive.red.800` = `#e53935`. There are 66 of them. They are **blocked for consumption** — inspection only.
- A **role** (a semantic token) is a value with a job: `color.interaction.focus.ring` = `#e53935`, "1px dashed focus ring on controls and rows". There are 255 consumable roles in the default profile.

Roles are usually **aliases** of primitives, written `{color.primitive.red.800}` in the source and resolved for you in the exports. Two roles can resolve to the same hex and still not be interchangeable: `color.text.accent` and `color.interaction.focus.ring` are both `#e53935`, but one is text on specific surfaces and the other is a ring. Choosing by appearance instead of by role is the most common way an implementation drifts.

Role paths are grouped by what they do:

| Group | Covers |
| --- | --- |
| `color.surface.*` | desktop, canvas, chrome, sunken, default, raised, overlay, input, backdrop, code, terminal |
| `color.text.*` | the text ladder: default, bright, prose, muted, subtle, disabled, placeholder, accent, link, and the on-fill colours |
| `color.border.*` | default, strong, active, disabled, control, divider, overlay, selected indicators |
| `color.interaction.*` | focus, selection, text selection, hover, pressed, disabled, marquee, drop target, scrollbar |
| `color.action.*` | the primary, secondary, tertiary and destructive button tones |
| `color.status.*` | danger, warning, success, info, neutral — each with text, fill, on-fill, tint and border |
| `color.code.*`, `color.diagnostic.*`, `color.diff.*`, `color.terminal.*`, `color.chart.*`, `color.icon.*` | developer and data surfaces |
| `space.*`, `font.*`, `border.width.*`, `radius.none`, `focus.*`, `motion.duration.*`, `density.*`, `layout.*`, `breakpoint.*`, `icon.*`, `z.*`, `shadow.floating` | the non-colour foundations |

Only three hues exist outside red and rose — amber `#c9973f`, green `#86a46f`, blue `#7e9ebb` — and only for status, diagnostics and diffs (decision D-001). They are forbidden in surfaces, chrome, text, borders, buttons, links and selections. Syntax highlighting stays monochrome in the default profile.

Where to look things up: [Tokens](https://github.com/j3w1/theme/wiki/Tokens).

## Profiles

A **profile** is a named composition of token files. Three exist.

| Profile | Status | What it is for |
| --- | --- | --- |
| `default` | approved | The everyday composition. Every implementation targets this. |
| `heritage-ansi` | heritage | The sixteen historical terminal slots, exact — including the ones that fail the contrast floor. Study it; do not ship it. |
| `extended` | proposed | Semantic hues for syntax, a full sixteen-slot terminal palette that reaches 4.5:1, coloured chart series. Preview and discuss; blocked for delivery. |

In [`exports/tokens.css`](https://github.com/j3w1/theme/blob/v0.1.0/exports/tokens.css) the default profile is `:root` and the other two are `[data-profile="heritage-ansi"]` and `[data-profile="extended"]` blocks — so switching profiles is an attribute, not a different stylesheet.

## Status and eligibility are different things

Every token carries a **status** that says where the value came from and how settled it is, and an **eligibility action** that says what you are allowed to do with it. They are not the same field, and the second one is the one that governs your work.

| Status | Meaning |
| --- | --- |
| `observed` | Taken from the preserved original implementation |
| `approved` | Adopted through an accepted decision |
| `proposed` | Awaiting the owner's decision |
| `deprecated` | Kept for history; blocked for new mappings |

| Eligibility action | What you do |
| --- | --- |
| `use` | Use it within the role's documented scope. 250 roles. |
| `use-and-report` | You may use it in the approved default profile, but you must disclose its pending decision IDs in your deviation report. 5 roles. |
| blocked | Do not use: primitives, heritage-only values, deprecated roles, anything in a proposed profile. 66 roles. |

The five `use-and-report` roles in the default profile today:

| Role | Value | Pending decision |
| --- | --- | --- |
| `color.border.control` | `#a3676b` | D-007 |
| `color.surface.sunken` | `#0a0707` | D-008 |
| `color.surface.backdrop` | `rgb(0 0 0 / 65%)` | D-008 |
| `color.border.divider` | `#2b0e0d` | D-008 |
| `color.border.overlay` | `#e53935` | D-008 |

Reporting a pending decision is a disclosure, not a warning to avoid the role — and never an invitation to substitute a value of your own. The decision IDs travel with each resolved token in `eligibility.decisionIds`, including through alias dependencies. The log is [`spec/decisions.md`](https://github.com/j3w1/theme/blob/v0.1.0/spec/decisions.md).

**A release number approves nothing.** That `0.1.0` is a release does not promote a proposed profile or a pending role.

## Component vocabulary

48 components are specified. Each one declares:

| Word | Meaning |
| --- | --- |
| **family** | One of nine groups: foundations, actions, forms-basic, forms-advanced, navigation, display, feedback, developer, composed |
| **priority** | `R1` is the first-release inventory; `L` marks a later addition |
| **maturity** | How settled the component's contract is |
| **variant** | A supported version of the component — a button's primary, secondary, tertiary, destructive |
| **state** | A condition it can be in — default, hover, focus-visible, active, disabled, loading, selected, invalid, read-only, busy |
| **anatomy part** | A named piece — a button's root, icon, loading glyph, label |
| **density** | `compact` or `comfortable`; changes control heights, row heights, padding and gaps, never colour |
| **fixture** | A stress case the component must survive — long labels, 320px, 200% zoom, RTL, i18n, reduced motion, forced colours, touch |
| **stateTokens** | The declared foreground, background and outline for each state — what a contrast check and an anatomy inspection measure against |

A **specimen** is a rendered sample for inspection. A **composed specimen** puts several components together (settings panel, administrative form, filterable table, i3 window frame). A **recipe** is a downloadable standalone package for one component.

Where to look things up: [Components](https://github.com/j3w1/theme/wiki/Components).

## Revisions, digests and the lock file

The theme is not a package you install; it is data you read at an exact revision.

- A **revision** is a release tag (`v0.1.0`) or a full 40-character commit SHA. A branch name — `main`, "latest" — is never acceptable, in any URL, for any consumer. Resolve a tag to its commit before you read anything, and use the same revision for every file: mixing revisions is a contract violation.
- A **digest** is the sha256 of one exported file, listed in [`exports/digests.json`](https://github.com/j3w1/theme/blob/v0.1.0/exports/digests.json). It lets you prove that everything you read came from one revision.
- **`theme.lock.json`** is the small record you commit next to your integration code: which theme version, tag, commit and profile, which exports you read with their digests, which components you implemented, and every deviation. It is not a package manager — no dependency graph, no install step, no auto-update. Upgrading means editing it deliberately.

Where to look things up: [Agent integration](https://github.com/j3w1/theme/wiki/Agent-integration), [Versioning](https://github.com/j3w1/theme/wiki/Versioning).

## Evidence words

The project is deliberately strict about what a result means. These words are not synonyms.

| Word | Means |
| --- | --- |
| **Specified** | The component's written specification validates |
| **Demonstrated** | A maintained example renders every declared variant |
| **Test implemented** | A browser test exists — *not* that it ran, and *not* that it passed |
| **Passed** / **Failed** | The named check reached that outcome within its recorded scope |
| **Skipped** / **Not run** | Left out of the run for a stated reason / no completed check exists |
| **Stale** | Earlier evidence no longer covers the current source or artifact |
| **Not applicable** | The check does not apply, with a reason |
| **Verified** | Reserved for this repository's own evidence records, backed by a real import. Consumers say "implemented" plus deviations. |

`tested` survives as a compatibility alias for `testImplemented`. It has never meant "passed".

## What is normative, and what is only confirmation

Normative: the token files, the specification prose, the component contracts, and the exports generated from them.

Confirmation only: the website. It renders the same sources and adds no values. It exists so people can look at the thing. An agent should not read it, and nobody should derive a value from a rendered pixel or a screenshot.

## What this project is not

It is not a component library you install, not a copy of a purchased admin template, not a backup of anyone's dotfiles, and not a promise to maintain the demonstrated widgets as products. A themed table on the site is a specification specimen. `j3w1/theme` **defines** the theme; [`j3w1/j3w1.github.io`](https://github.com/j3w1/j3w1.github.io) **demonstrates** it and will later consume a pinned release.

---

Next: [Web integration](https://github.com/j3w1/theme/wiki/Web-integration) · [Agent integration](https://github.com/j3w1/theme/wiki/Agent-integration) · [Tokens](https://github.com/j3w1/theme/wiki/Tokens)
