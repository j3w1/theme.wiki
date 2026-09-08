# 05 · Build a sample form

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Sketch a form and keep its design**

> **Your goal:** build a five-field example, try it, and download its definition.
>
> A **definition** describes the fields. It does not contain the answers someone enters in the preview. The builder is a draft reference tool with no account or backend.

## Step 1 · Add your first field

1. Open the [Reference form builder](https://j3w1.github.io/theme/builder/).
2. Under **Field type**, choose **Text**.
3. Select **Add field**.
4. In **Field label**, enter `Your name`.
5. In **Field help**, enter `Use a made-up name for this example.`
6. Check **Required field**.
7. Select **Save field definition**.

**What you should see:** the field appears in the list and in the preview.

## Step 2 · Add four more fields

Repeat the same process with these example choices:

| Field type | Suggested label | What the person can do |
| --- | --- | --- |
| **Textarea** | `Your message` | Enter several lines of text. |
| **Select** | `Preferred contact` | Choose from a drop-down list. |
| **Checkbox** | `I have checked this example` | Turn one choice on or off. |
| **Radio** | `Preferred time` | Choose one item from a visible group. |

For Select and Radio, the **Options JSON** box holds the available choices. JSON is a text format with a fixed structure. Each choice has an `id` for the tool and a `label` for the person reading the form.

For the Select field, you can paste this example into **Options JSON**:

```json
[
  { "id": "email", "label": "Email" },
  { "id": "phone", "label": "Phone" }
]
```

For the Radio field, paste this example:

```json
[
  { "id": "morning", "label": "Morning" },
  { "id": "afternoon", "label": "Afternoon" }
]
```

Keep the quotation marks, commas and brackets. Select **Save field definition** after each edit. Each choice field supports 1–20 options.

> **When changing a choice later**
> Keep its `id` and edit its `label`. The ID gives that choice a stable identity, even when its visible wording changes.

## Step 3 · Put the fields in order

Use **Move up** or **Move down** beside a field. Use **Edit field** to change its details, or **Remove field** to remove it. You do not need to drag anything.

Choose **Preview density** to compare Compact and Comfortable spacing.

Changing the form definition clears the preview's answers and errors. Finish the design before entering a long set of sample answers.

## Step 4 · Try the form

1. Leave a required field empty and select **Review values** in the preview.
2. Follow an error link and enter a sample answer.
3. Select **Review values** again.
4. Inspect the review, then use **Edit values** or the simulation buttons as needed.

The workflow is explained in [Chapter 04](https://github.com/j3w1/theme/wiki/04-Try-a-form-workflow). Keep using made-up answers; the preview is not collecting real submissions.

## Step 5 · Download your design

1. Go to **Transfer definition**.
2. Select **Show definition JSON** to inspect the field definition.
3. Select **Download definition**.
4. Find `theme-form.json` in your browser's downloads.
5. Keep that file with a short note about what the form is for.

**What you should have:** a reusable definition containing your field design. Preview answers are excluded. Downloading this file does not publish a web form.

## Open a saved definition

1. Open your saved JSON file in a plain-text editor.
2. Copy the whole file into **Definition JSON** on the builder page.
3. Select **Import definition JSON**.
4. Read the status message before making further changes.

The import supports up to 20 fields and 64 KiB of definition text. It checks the format, supported field types, unique IDs and the matching theme content identity. If it rejects the file, the current form definition stays in place.

A definition from another theme build may need help from a developer. Do not delete the identity information just to get past an error.

## Finish safely

Download the definition before leaving if you want to keep it. The tool has no durable save feature. **Reset builder** clears the current form; **Reset values** clears only the preview answers and errors.

---

[← 04 · Try a form workflow](https://github.com/j3w1/theme/wiki/04-Try-a-form-workflow) · [Next: 06 · Prepare a handoff →](https://github.com/j3w1/theme/wiki/06-Prepare-a-handoff)
