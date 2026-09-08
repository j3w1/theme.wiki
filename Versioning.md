**What a version number promises, how to pin one, and how to move to the next.**

Contents: [Semver over the contract](#semantic-versioning-over-the-contract-not-the-code) · [Pinning](#pinning) · [Release vs site](#what-is-in-a-release-and-what-is-only-on-the-site) · [Upgrading](#upgrading) · [What a release does not do](#what-a-release-number-does-not-do)

## Semantic versioning over the contract, not the code

| Bump | Caused by |
| --- | --- |
| **Major** | Removing or renaming a role; changing an approved value or its meaning; removing a component or a state; an incompatible export or lock schema |
| **Minor** | New roles, components, states, variants or profiles; promoting `proposed` to `approved` |
| **Patch** | Prose, generation, test and site fixes; evidence updates |

Every global appearance change gets a changelog entry and a downstream impact note. Read those notes: they are written for the person who has to decide whether an upgrade touches their product.

Releases are tags. Consumers pin them. The current release is **`v0.1.0`**; work since then is under **Unreleased** in [`CHANGELOG.md`](https://github.com/j3w1/theme/blob/91b7ff45c0171bb46d6aaff0fea5ebb4fcbd6fc2/CHANGELOG.md).

## Pinning

A revision is a release tag or a full 40-character commit SHA. Never a branch, never "latest", in any URL, for any consumer.

```sh
git ls-remote https://github.com/j3w1/theme refs/tags/v0.1.0
# 328076217d2728ee7dc2aea01c2f71452dbfc9c5  refs/tags/v0.1.0^{}
```

Record the tag **and** the dereferenced commit. Use the same revision for every file you read — mixing revisions is a contract violation, and `exports/digests.json` exists so you can prove you did not.

Raw file base: `https://raw.githubusercontent.com/j3w1/theme/<rev>/`.

## What is in a release, and what is only on the site

This distinction matters more than usual right now, so it is worth stating plainly.

`v0.1.0` (commit `3280762`, September 2026) contains the theme itself: `theme.json`, `tokens/`, `spec/`, `agents/consume.md`, `schemas/`, `templates/`, and these exports —

```
exports/theme.compact.md      exports/theme.full.md
exports/tokens.resolved.json  exports/tokens.css
exports/components/*.json     exports/components/*.brief.txt
exports/contrast.json         exports/contrast.md
exports/coverage.json         exports/digests.json
exports/llms.txt
```

Everything an integrator or an agent needs is in that list.

The tooling built after the tag is **not** in it: the component workbench, the token usage explorer, standalone recipes, the task-kit builder and CLI, the form builder, the validation-and-recovery pattern, the Figma Variables bridge, the release comparison, the port capability explorer, the verification report and the issue-draft composer. Nor are the exports they generate — `token-usage.json`, `port-capabilities.json`, `recipes/`, `figma/`, `forms/`, `patterns/`, `task-inputs.json`.

Those are live on [the site](https://j3w1.github.io/theme/), which is built from an unreleased revision and discloses the commit it was built from. So:

- **Using the browser tools?** Just use the site. It is confirmation and diagnosis; nothing you build depends on which commit rendered it.
- **Using a CLI or an export that only exists after the tag?** Take the full commit the site discloses, and pin *that*. A full commit is a legitimate revision; a branch name is not, and the prohibition on `main` does not relax because a feature is unreleased.
- **Shipping an integration?** Pin `v0.1.0` unless you specifically need something newer, and record which you chose.

## Upgrading

Upgrading is deliberate work, not a dependency bump. There is no auto-update, no dependency graph and no install step.

1. Read the changelog entries between your revision and the target, and their downstream impact notes.
2. If both revisions are in the published catalogue, run the [release comparison](https://j3w1.github.io/theme/releases/) or the CLI:
   ```sh
   npm run release:compare -- --from v0.1.0 --to <full-commit> --out ../release-comparison
   ```
   It separates value, alias, status/decision, component/state, portability and appearance-source changes. Remember that "known affected" means a declared contract changed — not that anything was observed to break — and that unregistered consumers stay unknown.
3. Re-fetch every export you use at the new revision, and re-check the digests.
4. Update `theme.lock.json`: `ref`, `revision`, `version`, `exports`.
5. Re-run your own checks, and re-emit your deviation report. A deviation that was accurate against the old revision may not be accurate against the new one — including your pending-decision disclosures, since a decision may have been accepted.

An optional `--migrations` file, following the generated `release-migration` schema, names both commits and any explicit role renames. Equal values alone never imply a rename; a rename has to be declared.

## What a release number does not do

- It does not approve a profile. `extended` stays `proposed` and blocked for delivery no matter what the version says.
- It does not promote a pending role. The five `use-and-report` roles still carry D-007 and D-008.
- It does not certify a consumer's implementation.
- It does not make a checkpoint a release. A published commit checkpoint is a recorded source copy and nothing more.

Approval happens in one place only: an accepted entry in [`spec/decisions.md`](https://github.com/j3w1/theme/blob/v0.1.0/spec/decisions.md), changed by the owner. See [Contributing](https://github.com/j3w1/theme/wiki/Contributing).

---

Next: [Verification](https://github.com/j3w1/theme/wiki/Verification) · [Agent integration](https://github.com/j3w1/theme/wiki/Agent-integration) · [Contributing](https://github.com/j3w1/theme/wiki/Contributing)
