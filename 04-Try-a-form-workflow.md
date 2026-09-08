# 04 · Try a form workflow

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Make a mistake, then recover**

> **Your goal:** see how a form keeps your information while helping you fix an error.
>
> This is a local simulation. “Save” does not create or update a real record.

## Step 1 · Enter the sample details

Open [Validation and recovery](https://j3w1.github.io/theme/patterns/validation-recovery/). Under **Try the local workflow**, enter:

| Field | Sample entry |
| --- | --- |
| **Name** | `ws-07` |
| **Hostname** | `ws-07` |
| **Role** | **Development** |
| **Notes** | `Keep these notes while I correct the form.` |
| **Enable after saving** | Checked |

These are made-up exercise details. The example deliberately reserves `ws-07` so you can practise fixing an error. The role choice does not grant account permissions.

## Step 2 · Show the errors

Select **Review values**.

**What you should see:** an error summary with links to Name and Hostname. Your notes and choices should remain in the form. Focus moves to the summary so a keyboard user can find the problem.

## Step 3 · Correct the form

1. Follow the Name error link and change the value to `ws-08`.
2. Follow the Hostname error link and change that value to `ws-08` too.
3. Leave your notes and choices alone.
4. Select **Review values** again.

The hostname uses lowercase letters, digits and single hyphens between parts. Spaces and capital letters do not fit this example's rule.

Errors are checked when you select **Review values**. An old error message can remain while you type; the page does not announce a new error on every keystroke.

## Step 4 · Review before continuing

Read the review table. Confirm that your corrected values, notes and choices are still there.

If you want to change something, select **Edit values**, make the change, and select **Review values** again.

## Step 5 · Finish the simulation

1. Select **Simulate save**.
2. Notice the busy message and the disabled form controls.
3. Select **Complete simulation**.
4. Read the success message.

The separate completion button is deliberate. Starting a save and completing a save are different events.

**Your finished exercise:** enter → see errors → correct → review → simulate save → complete.

## Start again or inspect the static examples

**Reset values** clears the current values and errors. There is no saved record to recover from this example.

The page also contains static normal, invalid, busy and success examples. These remain readable without JavaScript. They show the states, while the interactive exercise shows the journey between them.

---

[← 03 · Try components](https://github.com/j3w1/theme/wiki/03-Try-components) · [Next: 05 · Build a sample form →](https://github.com/j3w1/theme/wiki/05-Build-a-sample-form)
