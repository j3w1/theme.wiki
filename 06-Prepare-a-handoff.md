# 06 · Prepare a handoff

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Give the next person a clear starting point**

> **Your goal:** package the design rules for one small task, or download a standalone example.

## Choose the right kind of handoff

| You need… | Use… |
| --- | --- |
| One visual example to inspect | A component recipe |
| Several component rules for a specific task | A task kit |
| Your own draft form layout | A form definition from [Chapter 05](https://github.com/j3w1/theme/wiki/05-Build-a-sample-form) |

These files help someone implement your idea. They do not automatically build it, deploy it or prove that the finished application works.

## Build a task kit

### Step 1 · Choose the components

Open [Build a task kit](https://j3w1.github.io/theme/kit/). Select **Use settings-form selection** for a ready-made starting set: text field, checkbox, button and dialog. A dialog is a small window that appears over the main page.

You can also check components individually. Select only what your task needs.

### Step 2 · Describe the task

In **Implementation task**, explain what the person should build and what they may change. For a practice kit, you could write:

> Create a sample settings form with a name field, a checkbox, a save button and a confirmation dialog. Use the approved default theme. Use made-up data. Keep this as a local example and do not change unrelated screens.

For real work, replace the example with the scope your project owner has approved. Do not paste passwords or private customer information.

### Step 3 · Identify the project

Fill in the three integration fields. “Integration” means the project that will use the theme.

| Field | Meaning | Practice example |
| --- | --- | --- |
| **Integration ID** | A short name for the receiving project or feature | `sample-settings` |
| **Integration version** | The receiving project's version | `1` |
| **Integration kind** | The technology used by that project | `other` for this practice example |

For a real handoff, ask the implementer for the right values. These examples are labels for practice, not account IDs or access keys.

### Step 4 · Choose the package size

Use **Standard — include available recipes** for your first kit. **Minimal — contracts and rules, omit recipes** leaves out optional recipes while keeping required rules.

Select **Build kit**. Wait for the ready message. If a source check fails, use the help page rather than sending a partly built kit.

### Step 5 · Keep and share the kit

Select **Download ZIP** or **Copy complete Markdown kit**. Markdown is readable text with simple formatting. The kit includes the selected rules, required design values and information that identifies the exact source copy.

Give the recipient the kit plus a short message like this:

> Please use this kit for the agreed sample settings form. Follow our project's instructions. Keep the kit's source identity and report any design choices that the target cannot support. Tell me what you tested before calling the implementation complete.

**What you should have:** one package tied to one source revision, with a clear task. Building it does not send your task to an AI service. Sharing it with another service is a separate action you choose.

## Download a component recipe

1. Open the [recipe list](https://j3w1.github.io/theme/recipes/).
2. Choose a listed recipe, such as Button, Text field or Dialog.
3. Read **Behavior and limitations** first.
4. Select **Open standalone example** to view it, or **Download standalone HTML** to save it.
5. Give the developer the example together with **Integration instructions**, **Dependency manifest and digests**, and **Licenses**.

The downloaded HTML is a reference page, not an application installer. In particular, the dialog recipe is a visual reference; a real application must supply its opening, closing and focus behaviour. Fonts are not bundled.

The source-copy controls are for implementers. If someone uses several copies of a recipe, they must give each copy a different **Unique instance prefix** so labels and controls do not get mixed up.

---

[← 05 · Build a sample form](https://github.com/j3w1/theme/wiki/05-Build-a-sample-form) · [Next: 07 · Use the Figma bridge →](https://github.com/j3w1/theme/wiki/07-Use-the-Figma-bridge)
