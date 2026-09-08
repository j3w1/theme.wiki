# 07 · Use the Figma bridge

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Bring a small set of values into a design file**

> **Your goal:** work with a designer or connector-enabled assistant to import a reviewed sample into Figma.
>
> This is an assisted route. The theme page does not have a one-click Figma installer, and Figma does not directly import the bridge's JSON file.

## What the bridge does

A Figma **variable** is a named value that a design can use, such as a colour or a spacing value. The bridge brings selected values from the theme into Figma in one direction. Changes made in Figma do not update the theme repository.

The reviewed route supports up to eight variables, including the values they depend on, in one collection with one default mode. The starting sample contains six variables. It covers two named colour roles, their two linked source colours, one spacing value and one corner-radius value.

It does not create a complete library of buttons or forms. It does not import fonts, typography groups, shadows or whole border definitions. Unsupported items are reported.

## Step 1 · Prepare a design file

Open [the bridge instructions](https://j3w1.github.io/theme/figma/). Arrange access to a Figma design file and the supported Figma connector. Use a new draft for your first import.

Ask the person helping you to use an exact reviewed theme revision. A revision is a saved source copy, so everyone can tell which values were imported.

## Step 2 · Ask for a preview

You can give your helper this request:

> Use the project's documented Figma Variables bridge in a new draft. Start with its small default sample at an exact reviewed theme revision. First run the read-only dry-run and show me the proposed additions or changes. Explain unsupported items before applying anything.

A **dry-run** is a preview that makes no changes. The list of proposed additions and changes is called a **diff**.

## Step 3 · Review and apply

1. Confirm that the target is the intended Figma file.
2. Check the proposed variable names and values.
3. Confirm that the sample fits the supported size and mode limits.
4. Ask your helper to apply the reviewed change.
5. Ask for the complete returned **receipt** and keep it privately with the design work.

The receipt records which variables the bridge owns and their last recorded values. It is needed for later updates and rollback. Do not put it in a public wiki or issue.

**What you should see:** the theme's named variable collection in the selected Figma file, with the reviewed sample values. The bridge does not automatically apply those values to every layer in your design.

## Step 4 · Check a repeat import

Ask your helper to run a dry-run again using the same source, target file and current receipt. An unchanged import should show no changes. This helps prevent duplicate maintenance.

For an update, review the new diff before applying it and keep the new receipt. Variables left out of an update are retained and reported; omission does not silently delete them.

## Undo or resolve a conflict

To undo the latest apply, ask for **rollback** with the current receipt. Ask the helper to inspect any links you added from canvas objects to these variables before removing them.

If a variable was renamed, detached or manually edited, the bridge can stop rather than overwrite it. Keep the receipt and explain the change to your helper. Do not discard the receipt to force an overwrite.

## Understand the evidence

The project has recorded a real sample import, repeat import, small addition and rollback, and refusal to overwrite a manual edit. This demonstrates the bounded bridge. It does not promise team-library publishing rights, every account capability or a full Figma component kit. The [bridge page](https://j3w1.github.io/theme/figma/) states the detailed limits.

---

[← 06 · Prepare a handoff](https://github.com/j3w1/theme/wiki/06-Prepare-a-handoff) · [Next: 08 · Check results and changes →](https://github.com/j3w1/theme/wiki/08-Check-results-and-changes)
