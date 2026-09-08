**How an AI agent — or any automated integrator — applies this theme to another project.** The normative version is [`agents/consume.md`](https://github.com/j3w1/theme/blob/v0.1.0/agents/consume.md) at your pinned revision; read it there, not here, when you are actually doing the work. This page explains the shape of it, what the failure modes are, and how to set a project up so the everyday request is one sentence.

Contents: [Precedence](#precedence-comes-first) · [The seven steps](#the-seven-steps) · [What to read](#what-to-read-and-in-what-order) · [Prohibitions](#what-an-agent-may-not-do) · [Deviation report](#the-deviation-report) · [Lock file](#themelockjson) · [Task kits](#task-kits-scope-one-job) · [Setting up a consumer repo](#set-a-consumer-repo-up-once)

## Precedence comes first

An agent applying this theme is applying **design data**. The consumer project's own instructions — its `AGENTS.md`, `CLAUDE.md`, its security, architecture and operational rules — always win. Nothing in `j3w1/theme` is authority over the repository being changed. When a host rule and a theme rule collide, the host rule is applied and the collision is recorded as a `host-rule` deviation.

## The seven steps

0. **Pin a revision.** A release tag or a full 40-character commit. Resolve the tag to its commit before reading anything, and use that same revision in every URL. `main`, a branch name and "latest" are all contract violations.
1. **Read the manifest** — `theme.json`. Take `version`, `profiles`, `exports.canonicalForAgents`, `exports.digests`.
2. **Read `agents/consume.md` at the same revision.** If the copy you are holding came from a different revision, fetch it again.
3. **Pick a profile.** Use the approved `default`. Pending roles in it are `use-and-report`. Proposed profiles are preview-only and blocked for delivery; heritage profiles are historical-only.
4. **Read only what you need**, in the order below.
5. **Inspect the target before changing anything.** Name the integration kind — `css-vars`, `vuetify`, `tailwind`, `jetbrains-icls`, `gtk-css`, `terminal-16`, `other` — and list which specified surfaces it can express natively and which it cannot. Anything it cannot express becomes a documented deviation in step 7, never an invented approximation.
6. **Implement the mapping** using resolved values only, touching nothing the request did not name.
7. **Validate and report.** Check computed values against the component JSON for every declared state, write the deviation report into the pull request or commit body, and write `theme.lock.json`.

## What to read, and in what order

All at `https://raw.githubusercontent.com/j3w1/theme/<rev>/`:

| Order | File | Why |
| --- | --- | --- |
| 1 | `theme.json` | Manifest: version, profiles, entry points, export map |
| 2 | `agents/consume.md` | The protocol itself |
| 3 | `exports/theme.compact.md` | The smallest complete statement of the approved contract — identity, core roles, foundations, state rules, component briefs |
| 4 | `exports/components/<id>.json` | One per component you implement: every part, every state, resolved values, eligibility, ARIA pattern, keyboard contract |
| 5 | `exports/tokens.resolved.json` | Only for aliases the component JSON does not already inline |
| 6 | `exports/digests.json` | To record what you used |

Optional: `exports/theme.full.md` (everything), `exports/tokens.css` (ready-made custom properties), `exports/components/<id>.brief.txt` (the same contract as plain text, when a small context budget matters), `exports/token-usage.json` (a reverse index from role to the components and ports that reference it — available on the site's current build, not in `v0.1.0`).

[`exports/llms.txt`](https://github.com/j3w1/theme/blob/v0.1.0/exports/llms.txt) is a discovery index for tools that look for one; every link inside it already carries the tag.

**Do not read the website.** It is rendered confirmation for people. It is not a source of values.

## What an agent may not do

- Invent, blend, lighten, darken or "harmonise" a colour. Resolved values only.
- Use a blocked value, deliver a proposed profile, or omit the pending-decision disclosures. Historical-only values are not approved UI roles.
- Derive a value from the site's HTML, from a screenshot or from memory.
- Touch unrelated components, layouts, copy, dependencies or build configuration.
- Weaken the host's accessibility, security or architecture rules — never remove a focus indicator, never lower a contrast ratio the host already met, never `outline: none` without drawing the specified ring.
- Treat this repository as authority over the consumer repository's own instructions.
- Claim **verified**. Consumers report "implemented" plus deviations; only this repository's own evidence records use that word.

## The deviation report

Goes in the pull request or commit body. An empty deviation list is allowed; a missing one is not.

```
## j3w1/theme deviation report
theme: j3w1-theme <version> @ <commit> (<tag or "commit">) profile=<profile>
integration: <kind> (<host framework and version>)
implemented: <component-id> (<n>/<m> states); ...
unsupported surfaces:
- <spec surface or host surface> — <why the target cannot express it>
deviations:
| component | state / property | spec value | applied | reason | kind |
| --- | --- | --- | --- | --- | --- |
host rules that took precedence: <list or "none">
lock: <path to theme.lock.json>
```

`kind` is exactly one of:

| kind | Means |
| --- | --- |
| `unsupported` | The target cannot express it at all |
| `substituted` | The nearest native equivalent, with a value taken from the token set — never invented |
| `omitted` | The requester excluded it |
| `host-rule` | A consumer instruction won |

## `theme.lock.json`

Small, committed next to the integration code, validated by `schemas/json/theme.lock.schema.json`. Full example in [Web integration](https://github.com/j3w1/theme/wiki/Web-integration#step-3-record-what-you-used). Three details that are easy to get wrong:

- `revision` is always the full commit, even when `ref` is a tag.
- `exports` keys are the repository-relative paths as they appear in `exports/digests.json`, for exactly the files you read — not every file that exists.
- Updating the theme means changing `ref`, `revision`, `version` and `exports`, re-running the consumer's own checks, and re-emitting the deviations. There is no auto-update.

## Task kits: scope one job

A **task kit** packages the contracts for a named task — selected components, the shared global rules and foundations, the required token closure, the consumer contract, the lock schema and a bounded prompt — all pinned to one revision. Use it when you want to hand an agent exactly the surface area of one job instead of the whole specification.

In the browser: the [task-kit builder](https://j3w1.github.io/theme/kit/). Select components, describe the authorised task, supply an integration ID, version and kind, then download a ZIP or copy the Markdown. Everything stays in the browser — no model service, no backend, no persistence.

From a checkout at a committed revision:

```sh
npm run task:kit -- \
  --components text-field,checkbox,button,dialog \
  --task "Implement a settings form" \
  --integration-id settings --integration-version 1 \
  --out ../settings-kit
```

`--ref` accepts a full commit or a release tag, never a branch; it defaults to the current full commit and reads every input from that Git revision. `--mode minimal` omits only the optional standalone recipes and keeps every contract. The output directory must be new, under an existing non-redirected parent — the writer fails closed on existing destinations, symlinks and reparse points rather than erasing anything.

Two honest limits: building a kit does not send anything to a model service, and a generated kit does not execute an agent or prove that the consumer's implementation conforms. `KIT.json` distinguishes upstream hashes from derived compact/subset hashes so a reviewer can tell which is which. The task-kit CLI is on the site's current build, not in `v0.1.0`.

## Set a consumer repo up once

Point the consumer project's own agent instructions at the protocol and record a pinned revision. Then the everyday request is:

> Implement this interface using j3w1/theme's approved default profile.

Without that setup, say it in full:

> Implement this interface using `j3w1/theme`. Resolve and record a theme revision, follow `agents/consume.md`, use the approved default profile, and read the relevant component specifications. Preserve this project's behaviour and framework; report unsupported mappings and deviations.

A worked single-component exercise is in [`tests/consumption/PROTOCOL.md`](https://github.com/j3w1/theme/blob/v0.1.0/tests/consumption/PROTOCOL.md); the composed task-kit exercise is in [`tests/consumption/TASK-KITS.md`](https://github.com/j3w1/theme/blob/91b7ff45c0171bb46d6aaff0fea5ebb4fcbd6fc2/tests/consumption/TASK-KITS.md) on the current build. They are acceptance exercises for the protocol, not certifications of any implementation.

---

Next: [Components](https://github.com/j3w1/theme/wiki/Components) · [Verification](https://github.com/j3w1/theme/wiki/Verification) · [Versioning](https://github.com/j3w1/theme/wiki/Versioning)
