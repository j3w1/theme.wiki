**j3w1/theme is the versioned specification of one visual identity: warm-black surfaces, rose text, red focus, dark-red selection, 1px square borders, zero radii, one monospace family.** It ships exact design tokens, component rules, an accessibility contract, a single-page visual reference and machine-readable exports, so that a person or an agent can apply the same design to a web app, an editor, a terminal or a native theme format and say precisely what they did.

This wiki is the guide to using it. The [repository](https://github.com/j3w1/theme) is the source of truth; the [visual reference](https://j3w1.github.io/theme/) is confirmation only.

## Start where your work starts

| I want to… | Start here | Then read |
| --- | --- | --- |
| Style a web application with CSS | [Web integration](https://github.com/j3w1/theme/wiki/Web-integration) | [Tokens](https://github.com/j3w1/theme/wiki/Tokens), [Components](https://github.com/j3w1/theme/wiki/Components) |
| Have an AI agent implement a screen in this theme | [Agent integration](https://github.com/j3w1/theme/wiki/Agent-integration) | [Components](https://github.com/j3w1/theme/wiki/Components), [Verification](https://github.com/j3w1/theme/wiki/Verification) |
| Choose the right colour, size or spacing | [Tokens](https://github.com/j3w1/theme/wiki/Tokens) | [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility) |
| Build or review one component | [Components](https://github.com/j3w1/theme/wiki/Components) | [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility) |
| Get form validation, errors and recovery right | [Forms](https://github.com/j3w1/theme/wiki/Forms) | [Components](https://github.com/j3w1/theme/wiki/Components) |
| Work in Figma | [Figma bridge](https://github.com/j3w1/theme/wiki/Figma-bridge) | [Tokens](https://github.com/j3w1/theme/wiki/Tokens) |
| Theme an editor, terminal or native application | [Ports](https://github.com/j3w1/theme/wiki/Ports) | [Verification](https://github.com/j3w1/theme/wiki/Verification) |
| Judge whether a claim is actually backed by evidence | [Verification](https://github.com/j3w1/theme/wiki/Verification) | [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility) |
| Upgrade, or understand what a version number promises | [Versioning](https://github.com/j3w1/theme/wiki/Versioning) | [Verification](https://github.com/j3w1/theme/wiki/Verification) |
| Change the theme itself | [Contributing](https://github.com/j3w1/theme/wiki/Contributing) | [Concepts](https://github.com/j3w1/theme/wiki/Concepts) |
| Understand a word used here | [Glossary](https://github.com/j3w1/theme/wiki/Glossary) | [Concepts](https://github.com/j3w1/theme/wiki/Concepts) |
| Fix something that is not working | [Troubleshooting](https://github.com/j3w1/theme/wiki/Troubleshooting) | — |

New to the project? [Concepts](https://github.com/j3w1/theme/wiki/Concepts) explains the vocabulary — role, profile, eligibility, revision, evidence — that every other page uses.

## Five rules that apply to every consumer

1. **Preserve the identity.** Warm-black, rose and red. Never substitute a charcoal-and-blue dark theme because the target ships one.
2. **Use the role, not the nearest colour.** Two roles can hold the same hex and still not be interchangeable.
3. **Keep the channels distinct.** Content, selection, keyboard focus, diagnostics and changed text must stay tellable apart. Selection is a fill; focus is a ring.
4. **Nothing is rounded, blurred, glowing or gradient-filled.** Elevation is a 1px border, and a backdrop for modals.
5. **Preserve the host.** Its behaviour, keyboard handling and accessibility settings win. A limit of the host is a recorded deviation, not a licence to redesign.

Two more that are easy to miss: **pin a revision** before you read anything (never a branch), and treat the website as **confirmation only** — never derive a value from it, from a screenshot, or from memory.

## The identity at a glance

| Role | Value | Where it goes |
| --- | --- | --- |
| `color.surface.canvas` | `#0c0909` | Page and terminal background |
| `color.surface.default` | `#160b0b` | Panels and cards |
| `color.text.default` | `#e99499` | Interface and body text |
| `color.text.prose` | `#f4eeee` | Long-form reading text |
| `color.text.muted` | `#bd787d` | Secondary text; darkest permitted chrome text |
| `color.interaction.focus.ring` | `#e53935` | 1px dashed focus ring |
| `color.interaction.selection.bg` | `#911410` | Selected row, tab, workspace |
| `color.action.primary.bg` | `#871f19` | The one filled button in a view |

Eight of the 255 consumable roles, shown for orientation and read from the `v0.1.0` export. Do not copy values out of this wiki into an implementation — read them from [`exports/tokens.resolved.json`](https://github.com/j3w1/theme/blob/v0.1.0/exports/tokens.resolved.json) or [`exports/tokens.css`](https://github.com/j3w1/theme/blob/v0.1.0/exports/tokens.css) at the revision you pinned.

## What the project publishes

| Artifact | What it is | Where |
| --- | --- | --- |
| Tokens | Exact values in DTCG 2025.10 format: primitives, semantic roles, foundations, profile overlays | [`tokens/`](https://github.com/j3w1/theme/tree/v0.1.0/tokens) |
| Specification | Identity, foundations, accessibility, portability, decisions, one file per component | [`spec/`](https://github.com/j3w1/theme/tree/v0.1.0/spec) |
| Machine exports | Resolved tokens, CSS custom properties, per-component JSON and briefs, contrast report, coverage ledger, digests | [`exports/`](https://github.com/j3w1/theme/tree/v0.1.0/exports) |
| Consumption protocol | The seven steps, the lock file, the deviation report | [`agents/consume.md`](https://github.com/j3w1/theme/blob/v0.1.0/agents/consume.md) |
| Visual reference | Every component with its states, composed specimens, stress fixtures, contrast report | [j3w1.github.io/theme](https://j3w1.github.io/theme/) |
| Interactive tools | Token explorer, component workbench, recipes, task kits, form patterns, Figma bridge, release comparison, port capabilities, verification report, issue drafts | linked from the site and from the relevant wiki page |

## Release status

`v0.1.0` is the current release: 48 components specified and demonstrated, 11 with browser tests implemented, 321 tokens in each profile, 856 declared contrast pairs. [Versioning](https://github.com/j3w1/theme/wiki/Versioning) explains what that number does and does not promise.

Several tools described in this wiki — the workbench, task-kit builder, form builder, Figma bridge, release comparison, port explorer and verification report — landed **after** `v0.1.0` and are not in that tag. They are live on the site, which is built from an unreleased revision and discloses the commit it was built from. To use their command-line equivalents, pin that full commit rather than a branch. See [Versioning](https://github.com/j3w1/theme/wiki/Versioning#what-is-in-a-release-and-what-is-only-on-the-site).

## Licence

MIT for code, tokens, schemas, scripts and generated JSON/CSS. CC BY 4.0 for specification prose and specimens. Reference screenshots are all rights reserved, reference only. No font files are distributed; the recommended family is named in [`theme.json`](https://github.com/j3w1/theme/blob/v0.1.0/theme.json). Full terms: [`LICENSE.md`](https://github.com/j3w1/theme/blob/v0.1.0/LICENSE.md).
