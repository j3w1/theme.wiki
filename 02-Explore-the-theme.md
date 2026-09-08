# 02 · Explore the theme

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Find the right design choice**

> **Your goal:** find a design value by its purpose and share its name with someone else.

## Read the main page comfortably

1. Open the [visual reference](https://j3w1.github.io/theme/).
2. Use the contents list to choose a section, or enter a word in **Search components, documents and tokens**.
3. Leave **Specimen profile** on `default` for everyday design work.
4. Choose **comfortable** under **Specimen density** for more space, or **compact** for a tighter layout.
5. If sections seem to be missing, clear your search and check the **Families** filters. **Reset page preferences** returns the page controls to their starting choices.

The main page can remember your density and profile in this browser. These are viewing preferences, not changes to the theme itself.

## Understand profiles and status labels

A **profile** is a named set of theme choices.

| Profile | What it means | What to do |
| --- | --- | --- |
| `default` | The approved everyday profile | Start here for new work. |
| `heritage-ansi` | Historical terminal colours | Use it to study the old design, not as the default for a new interface. |
| `extended` | A proposed set of extra choices | Preview and discuss it; do not treat it as approved for delivery. |

A component may also be marked **draft**. This means its documented example is available, but it has not become a production-ready component library.

## Find a colour by its job

A **token** is a named design value. Think of it as a labelled choice, such as “ordinary text colour” or “panel background.” Two tokens can have the same colour while doing different jobs.

1. Open the [token usage explorer](https://j3w1.github.io/theme/tokens/).
2. Set **Profile** to `default`.
3. In **Path, variable, hex or words**, enter `color.text.default`.
4. Open the matching token page.
5. Read its description and permitted use. Look at its status and any decision notes.
6. Copy the token's role name, or copy the page address, and give that to your designer or developer.

**What you should see:** the token's value, its meaning, its status, and recorded places where it is used.

> **Choose by purpose**
> “Use the ordinary text role” is a clearer instruction than “use whichever pink looks closest.” The role carries rules that a colour sample alone cannot explain.

## Use filters when the list is long

Choose one extra filter at a time, such as a component or a state. A **state** is a condition such as disabled, selected or invalid. The explorer combines your filters, so too many choices may leave no results. Use **Reset filters** to begin again.

**Permitted roles only** helps narrow the list. It does not turn a proposed choice into an approved one.

| Use label | Plain meaning |
| --- | --- |
| `use` | Use the role within its written scope. |
| `use-and-report` | The role may be used in the approved default profile, but its pending decision must be reported. Ask the implementer to keep that note in the handoff. |
| Preview-only, historical-only or blocked | Inspect it for context. Do not silently use it as an approved choice for new work. |

## Inspect a colour sample

Small colour samples appear beside colour codes on the main reference page. Moving a mouse or pen over one can show matching token names. Matching values do not mean that the roles are interchangeable. The written token tables remain available if a hover preview is not available on your device.

---

[← 01 · Start here](https://github.com/j3w1/theme/wiki/01-Start-here) · [Next: 03 · Try components →](https://github.com/j3w1/theme/wiki/03-Try-components)
