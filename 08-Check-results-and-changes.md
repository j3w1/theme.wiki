# 08 · Check results and changes

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Read what was actually checked**

> **Your goal:** understand a result without assuming it proves more than it does.

## Read the verification report

1. Open the [verification report](https://j3w1.github.io/theme/verification/).
2. Read the run information and the source identity at the top.
3. Find the component you care about. Use the report's filters where available, or your browser's Find command.
4. Read the result together with the tested states, browser, environment and limits.
5. Follow its run or protocol reference when you need the supporting record.

**What you should see:** results tied to named checks and a recorded source copy, rather than a general “everything is accessible” badge.

| Label | Meaning |
| --- | --- |
| **Specified** | Written rules exist. |
| **Demonstrated** | A maintained example exists. |
| **Test implemented** | A test exists; this alone does not say that it ran or passed. |
| **Passed** | The named check passed within its recorded scope. |
| **Failed** | The named check found a problem. |
| **Skipped** | The check was left out of that run for a stated reason. |
| **Not run** | There is no completed check for that case. |
| **Stale** | Earlier evidence no longer establishes a pass for the current source or artifact. |
| **Not applicable** | The check does not apply, with a reason. |

An automatic colour or browser check is useful evidence. It does not replace a person's screen-reader review or prove that every browser works. Read the recorded method before making a claim.

## Compare two published revisions

1. Open [Release comparison](https://j3w1.github.io/theme/releases/).
2. Choose **Before revision** and **After revision** from the available choices.
3. Choose **Profile**. Use `default` for the everyday theme.
4. Select **Open comparison**. Choose a pair that appears under **Available comparisons**; only prepared pairs are published.
5. Read the change summary and inspect the before-and-after examples.
6. Use the page's report downloads when you want to give the findings to an implementer.

The page also lists direct comparison links that work without JavaScript. If the pair you need is absent, ask an implementer to prepare it; typing an arbitrary revision into a link does not create a new report.

A **checkpoint** is a recorded source copy. It is not automatically a new release or an approval. The comparison frames are historical visual examples with static states. They do not run the old application's full behaviour.

## Check support for another application

1. Open [Port capabilities](https://j3w1.github.io/theme/ports/).
2. Look for the application or format you need. If a search box is offered, enter its name or a role name.
3. Read its supported surfaces. Editor colours and application toolbars may be separate surfaces.
4. Read both the mapping status and import evidence.
5. Before installing anything, follow **Installation and scope** and read the rollback instructions.

| Mapping label | Plain meaning |
| --- | --- |
| **Mapped** | A theme role has a named destination in the target. |
| **Inherited** | The target keeps its own value or behaviour. |
| **Unsupported** | The target cannot provide that part within the recorded scope. |
| **Out of scope** | That part was deliberately left outside this port. |
| **Not implemented** | That part has not been built. |

**Verified** requires recorded evidence from a real application import. A list of mappings, an experimental label or a successful file check does not establish that. If the catalogue has no verified port for your target, treat that as an honest gap and ask your implementer about it.

---

[← 07 · Use the Figma bridge](https://github.com/j3w1/theme/wiki/07-Use-the-Figma-bridge) · [Next: 09 · Help and glossary →](https://github.com/j3w1/theme/wiki/09-Help-and-glossary)
