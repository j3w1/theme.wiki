**How to read a result from this project without assuming it proves more than it does — and how to produce one yourself.**

Contents: [Two different ledgers](#two-different-ledgers) · [The words](#the-words-and-what-they-cost) · [Reading a record](#reading-one-evidence-record) · [Freshness](#freshness-and-staleness) · [Running the checks](#running-the-checks-yourself) · [Comparing releases](#comparing-two-published-revisions) · [What automation cannot say](#what-automation-cannot-say)

## Two different ledgers

Confusing these two is the most common misreading of this project.

| | Coverage ledger | Verification report |
| --- | --- | --- |
| Answers | "Does this exist in the sources?" | "What actually happened when it ran?" |
| Contains | `specified`, `demonstrated`, `testImplemented` | per-test outcomes, per-component summaries, environments |
| Lives in | `exports/coverage.json`, the README table, each component JSON | [the published report](https://j3w1.github.io/theme/verification/) |
| Proves execution | **No** | Yes, within its recorded scope |

No source coverage boolean proves execution, and none of them proves WCAG conformance.

## The words, and what they cost

| Word | Means | Does **not** mean |
| --- | --- | --- |
| **Specified** | The written specification validates | Anything renders |
| **Demonstrated** | A maintained example renders every declared variant | It was tested |
| **Test implemented** | A browser test exists | It ran, or it passed |
| **Passed** | The named check passed within its recorded scope | Every browser, device or user succeeds |
| **Failed** | The named check found a problem | The component is unusable |
| **Skipped** | Deliberately left out of that run, with a reason | It passes |
| **Not run** | No completed check exists | It fails |
| **Stale** | Earlier evidence no longer establishes a pass for the current source or artifact | The outcome was retracted |
| **Not applicable** | The check does not apply, with a reason | It was avoided |
| **Verified** | Reserved for this repository's evidence records, backed by a real import | A consumer's implementation conforms |

`tested` survives in the exports as a compatibility alias for `testImplemented`, with its original file-existence meaning. It has never meant "passed". A consumer says **implemented**, plus deviations.

## Reading one evidence record

Every browser test carries an explicit `verification` annotation, and evidence schema version 1 records:

| Field | Why it matters |
| --- | --- |
| method | Automated or manual — a manual claim needs a recorded protocol |
| category, component | What was under test |
| states, variants covered | **An empty list means unspecified, never "all"** |
| browser and version, OS | A record from one engine never implies another |
| viewport, profile, density, JavaScript setting | The initial configuration; a test that switches them says so in its scope |
| run or protocol reference | Where the supporting record is |

The shared evidence fixture records the actual browser/OS and final viewport, plus the page root's declared profile and density at test completion. An absent declaration is recorded as `not-declared` rather than guessed, and an unavailable page context is reported explicitly. These fields describe the page, not every nested specimen.

Matrix presence is **rendering coverage only**. A state matrix showing a disabled appearance is not evidence that any application implements disabling.

Every non-pass carries a reason. Skipped, failed, not run and not applicable are four different outcomes, not shades of the same one.

## Freshness and staleness

A record can be correct and no longer current. Freshness compares both the tested artifact's digest and a conservative source fingerprint covering the contract sources, schemas, generators, site code, tests, agent guidance, CI configuration and the package lockfile.

Any change in that set invalidates the claim — which means an unrelated change can invalidate more evidence than strictly necessary. That is the intended trade: over-invalidating is safe, under-invalidating is not. A stale record keeps its actual outcome and stops being a current pass.

## Running the checks yourself

From a checkout on Node 24, after `npm ci`:

```sh
npm run validate                     # sources: manifest, decisions, tokens, docs, spec, contrast, ports, references
npm run generate                     # rewrite every generated artifact
npm run check                        # CI mode: generated artifacts must be current, no orphans
npm test                             # node --test over sources and exports
npm run build && npm run test:dist   # the site under /theme/, base paths, consistency
npm run test:browser                 # keyboard, axe, reflow, motion, no-JS, enhancements, print
```

Then the execution-evidence gates:

```sh
npm run verification:report
npm run verification:check
npm run test:verification
```

Finish the build before starting the browser tests. If another checkout is already testing, pick a free port first — the browser suites default to 4173 and share one server configuration:

```powershell
$env:PW_PORT = '4174'; npm run test:browser
```

```sh
PW_PORT=4174 npm run test:browser
```

Run records belong in the ignored `test-results/` and the published `dist/verification/` — never in the committed deterministic exports.

When you report on a run, **separate the checks that passed from the checks you did not run.** "All green" for a suite you skipped is the failure mode this whole vocabulary exists to prevent.

## Comparing two published revisions

The [release comparison](https://j3w1.github.io/theme/releases/) compares two published revisions from a reviewed catalogue that pins every tag to its dereferenced full commit and distinguishes a release from a published checkpoint. Choose a before and after revision and a profile, then open a prepared pair — only prepared pairs are published, and typing an arbitrary revision into a URL does not create a report.

```sh
npm run release:compare -- --from v0.1.0 --to <full-commit> --out ../release-comparison
```

Both arguments accept only release tags or full commits. The output is JSON and Markdown migration reports plus reconstructed before/after specimens.

The reports distinguish value, alias, status/decision, component/state, portability and appearance-source changes. Two phrases to read precisely:

- **"Known affected"** means a declared dependency or contract changed. It is not an observed application regression.
- **Unregistered consumers remain unknown**, and an empty port catalogue stays empty. Absence of a listed consumer is not evidence that nothing broke.

The visual frames are reconstructed references: both sides at 640×480, comfortable density, LTR, static motion endpoints, no historical JavaScript and no remote assets. They are not historical runtime evidence, and the report says so itself. Fonts depend on the machine that rendered them.

A **checkpoint** is a recorded source copy. It is not automatically a release and it approves nothing.

## What automation cannot say

An axe run and a contrast report are useful evidence about specified colours and reference markup. Neither can tell you that a real user can complete a task.

Specifically not proven by anything in this repository: that your application is accessible, that a component works on an engine nobody ran it on, that a screen reader announces your flow sensibly, or that a design survives contact with your content. Those need their own work, and — if you want to claim them — their own recorded protocol and environment.

---

Next: [Versioning](https://github.com/j3w1/theme/wiki/Versioning) · [Accessibility](https://github.com/j3w1/theme/wiki/Accessibility) · [Contributing](https://github.com/j3w1/theme/wiki/Contributing)
