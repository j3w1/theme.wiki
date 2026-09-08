# 03 · Try components

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Explore before you decide**

> **Your goal:** try a component in different conditions and share the exact starting setup.

## Change one example

1. Open the [component workbench](https://j3w1.github.io/theme/workbench/).
2. Choose a listed component. Start with [button](https://j3w1.github.io/theme/workbench/button/) or [text-field](https://j3w1.github.io/theme/workbench/text-field/).
3. Read the short introduction. Keep **Profile** on `default`.
4. Choose a **Variant**. This is a supported version of the component, such as a different button style.
5. Choose an **Initial state**, such as its normal or disabled state.
6. Change the visible label or help text where those controls are available. Use sample text.
7. Try **Density**, **Direction** and **Text fixture**. A text fixture is a ready-made example, such as a long label or Arabic text.
8. Select **Reset specimen** when you want the starting example again.

**What you should see:** the live preview changes while the underlying theme stays the same.

Some states are forced visual examples. A disabled-looking or invalid-looking preview does not prove a real application has implemented that behaviour. Try the interactive controls where available and read the notes below them.

## Compare two layouts

1. Choose a narrow **Viewport preset**, such as **360 px**.
2. Turn on **Compare the same specimen in another environment**.
3. Set **Comparison width** to **1280 px**.
4. Compare text wrapping and spacing. You can also change **Comparison density** or **Comparison direction**.

The widths describe the space inside the preview frame. They are useful for comparison, but they do not cover every device or browser.

## Look more closely

| Tool | How to use it | What it tells you |
| --- | --- | --- |
| **Inspect anatomy part** | Choose a named part | Shows which piece of the component is being measured. |
| **Anatomy and measurements** | Read the results below the preview | Compares written design values with browser measurements. A mismatch is reported, not automatically fixed. |
| **Contrast lab** | Start with a **Declared pair** | Checks a recorded foreground and background combination. |
| **Motion inspection** | Use replay controls when they are offered | Shows a maintained transition and its reduced-motion outcome. |

For contrast, keep **Threshold context** on the declared pair unless you know which use you are checking. Text and control edges have different rules. **Copy contrast result** includes the context needed to discuss the result. A passing colour contrast result does not prove that the whole interface is accessible.

Your system's reduced-motion setting takes priority. If an animation barely moves, this may be the expected result.

## Share the setup

1. Scroll to **Share this configuration**.
2. Read **Review structured payload**. This is a written description of what the link will share.
3. Leave **Include entered label and help text in the displayed share payload** off unless you want to share those words.
4. Select **Copy preview link**.
5. Paste the link into your message and explain what the other person should look at.

**What you should see:** a link that identifies the preview's starting configuration and supplying build. It does not record every click or form value from your session.

If a shared build is no longer available, the tool reports that limit. Keep a short written description with important links.

---

[← 02 · Explore the theme](https://github.com/j3w1/theme/wiki/02-Explore-the-theme) · [Next: 04 · Try a form workflow →](https://github.com/j3w1/theme/wiki/04-Try-a-form-workflow)
