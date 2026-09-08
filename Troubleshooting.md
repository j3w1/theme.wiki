**Symptoms, causes and fixes — for the site, for an integration, and for the repository itself.** Then how to report something that is genuinely wrong.

Contents: [Integration](#integrating-the-theme) · [The site and its tools](#the-site-and-its-tools) · [Repository and tests](#repository-builds-and-tests) · [Report a problem](#report-a-problem) · [What stays local](#what-stays-local-and-what-you-share)

## Integrating the theme

| Symptom | Cause and fix |
| --- | --- |
| Controls are the wrong height, or padding collapses | `--density-control-height` and friends are unset. `exports/tokens.css` publishes `--density-compact-*` and `--density-comfortable-*`; you supply the `[data-density]` layer that resolves them. [How](https://github.com/j3w1/theme/wiki/Web-integration#the-density-layer-you-have-to-supply) |
| Everything is unstyled, or colours fall back | `tokens.css` is not loading first, or a `var()` name is wrong. Role paths convert to property names by replacing dots with dashes — nothing else changes. |
| The typeface is not the intended one | No font binaries are distributed. Install or self-host the family, or accept the documented fallback stack — and record it as a deviation if the result is not monospace as intended. |
| Focus is invisible on a filled control | The ring role changes with the fill: `focus.ring-container` on filled controls, `focus.ring` on outline ones, the on-fill text colour on a destructive fill. The geometry does not change. |
| Focus disappears on an invalid field | The 2px invalid border needs the −4px ring offset (`--focus-offset-invalid`), not the −2px control offset. |
| Focus rings appear on mouse clicks | Use `:focus-visible`, not `:focus`. `:focus` alone is specified to draw nothing. |
| Contrast passes in your check but fails in the report | You measured against the resting background. The floor applies to the background of the state the text is actually in — hover, selection, `raised`. |
| A colour looks right but reviews badly | You probably chose by appearance. Two roles can share a hex and not be interchangeable. Look the role up by purpose in the [explorer](https://j3w1.github.io/theme/tokens/). |
| Your target cannot express something | That is a **deviation**, recorded with a `kind`, not an approximation you invent. [Format](https://github.com/j3w1/theme/wiki/Agent-integration#the-deviation-report) |
| An agent read `main` and got different values | `main` is never a valid revision to read. Pin a tag or a full commit and use it for every file. |
| Digests do not match | You mixed revisions, or a file was modified after download. Re-fetch everything at one revision and compare against `exports/digests.json`. |
| A recipe's labels collide with another copy | Each copy needs a unique instance prefix, with IDs and every ID reference rewritten together. |
| A dialog does not trap focus | The dialog recipe is a visual reference. Modal lifecycle, close actions, focus trapping and focus return are the host's responsibility; no behaviour module is bundled. |

## The site and its tools

| Symptom | Cause and fix |
| --- | --- |
| No interactive controls | JavaScript is blocked. Allow it and reload — the normative content and static specimens stay readable without it. |
| Few or no search results | Combined facets must all match the same declaration. Clear the search and **Reset filters**. |
| The page feels cramped, or too loose | Change **Specimen density**, or use **Reset page preferences**. These are viewing preferences stored in your browser, not theme changes. |
| A copy button does nothing | The browser blocked clipboard access. Select the visible text, or use the download the tool offers. |
| A shared preview link cannot show its build | The supplying revision is no longer available. The tool says so rather than substituting another build. Ask the sender which revision they meant; keep the written configuration alongside any link that matters. |
| A task kit fails a source check | The deployment bytes did not match the expected digests. Retry once with the same choices; if it still fails, report the exact message. **Never send a partly built kit as if it were complete.** |
| The kit builder will not package | An ordinary unpinned local build shows the workflow with packaging disabled. A pinned build needs committed generated inputs and `GITHUB_SHA` set to that full commit. |
| A form definition import is rejected | It must fit 64 KiB, 20 fields, 20 options per choice field, 120-character labels, 400-character help — with unique IDs, supported kinds and a matching theme identity. Rejection is atomic; your current definition is untouched. Do **not** strip the identity fields to force it through. |
| Preview answers vanished after an edit | Expected: changing the definition clears preview values and errors. Finish the design first, then enter sample answers. |
| The simulated form stays busy | Choose **Complete simulation**. No server is expected to answer — busy and success are deliberately separate events. |
| The release pair you want is missing | Only prepared pairs are published. Typing an arbitrary revision into a URL creates nothing; ask an implementer to prepare the pair. |
| A port shows unclassified roles | The port has no `capabilities.json`; the older mapping contract still applies and the explorer reports what is missing rather than guessing. |
| Figma reports a manual-edit conflict | Correct behaviour. Keep the receipt, review the changed variables, and resolve it deliberately. Discarding the receipt to force an overwrite is never the fix. |
| Motion barely moves | Your system's reduced-motion setting takes priority, and every duration becomes 0.01ms. That is the specified outcome. |

## Repository, builds and tests

| Symptom | Cause and fix |
| --- | --- |
| `npm run check` fails on drift | A generated artifact is stale. Run `npm run generate` and commit the result — never hand-edit anything under `exports/`, `schemas/json/` or `site/src/styles/tokens.generated.css`. |
| A browser test cannot bind its port | Another checkout is testing. The suites default to 4173; set `PW_PORT` to a free port first — `$env:PW_PORT = '4174'` in PowerShell, `PW_PORT=4174` in a POSIX shell. |
| Browser tests fail immediately | Finish `npm run build` before starting them. |
| `validate` fails on private material | The scan in `scripts/lib/private-material.mjs` found forbidden content. Remove it — do not weaken the scan. |
| A contrast test fails by a hair | It is meant to. Ratios are never rounded into a pass. Change the value through a decision, or record the limitation. |
| A task-kit or comparison run refuses to write | The writer fails closed on existing destinations, symlinks and reparse points. Give it a new directory under an existing, non-redirected parent. |
| `parity:private` reports **not run** | No licensed target was supplied. That is a truthful prerequisite record, not a failure; public checks never require a private target. |
| A release comparison has no historical export | Missing or unsupported historical contracts stay unsupported and are disclosed. Absent historical eligibility fields stay unknown. |

Tempted to fix a red result by loosening a check? That is explicitly forbidden: never weaken a test, add a tolerance, or remove a state to obtain a green result.

## Report a problem

Use the [issue draft composer](https://j3w1.github.io/theme/report/). It builds a reviewed draft carrying the build, profile and public anchor — and it always omits entered specimen text.

1. Choose the affected **Component or token** and the **Profile**.
2. **Search existing issues** first.
3. Fill in **Expected**, **Actual**, **Steps to reproduce** and **Evidence notes**.
4. **Prepare draft for review**, then read the entire public issue body and remove anything you do not want published.
5. Tick the review confirmation, then **Open GitHub composer** and submit it yourself.

Opening the composer never submits an issue. If the draft exceeds the 8,000-character portable URL budget, copy it and paste it into GitHub's form instead. The direct GitHub link works without JavaScript.

A report that can be acted on names: what you expected, what happened, the exact steps, the **build shown on the page**, the profile, the browser, and a public preview link if the problem is visual. "The button looks wrong" cannot be investigated; "the label truncates at 360px in the compact density, build `<sha>`" can.

## What stays local, and what you share

| Information | How it is handled |
| --- | --- |
| Site profile and density preferences | Stored in your browser as viewing preferences |
| Workbench label and help text | Excluded from the share payload unless you explicitly include it; always excluded from issue drafts |
| Preview form answers | Stay in the page; never included in a definition download; never persisted |
| A form definition or task kit | Becomes a file or copied text — you choose where it goes. Building a kit sends nothing to any model service. |
| An issue draft | Becomes public when **you** submit it to a public repository. Read it first. |
| A Figma import receipt | A private ownership record. Keep it with the design work; never publish it in an issue or a wiki. |
| Private parity configuration and results | Stay outside Git and off the public site, including when verification fails |

Screenshots are never attached automatically. If you add one, check what else is in the frame.

---

Next: [Glossary](https://github.com/j3w1/theme/wiki/Glossary) · [Verification](https://github.com/j3w1/theme/wiki/Verification) · [Web integration](https://github.com/j3w1/theme/wiki/Web-integration)
