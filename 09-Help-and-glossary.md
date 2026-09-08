# 09 · Help and glossary

[Manual home](https://github.com/j3w1/theme/wiki/Home) · **Find a fix or explain a problem**

## Try these simple fixes

| What you see | What to do |
| --- | --- |
| No interactive controls | Allow JavaScript, then reload. The main rules and static examples remain readable without it. |
| Few or no search results | Clear the search and reset the filters. Combined filters can exclude all matches. |
| The main page feels too crowded | Choose Comfortable under **Specimen density**, or use **Reset page preferences**. |
| Copy does not work | Your browser may block clipboard access. Select the visible text manually or use the offered download. |
| A shared preview cannot show its old build | Read the unavailable-build message and keep the written configuration. Ask the sender which revision they meant. |
| A task kit fails a source check | Reload and try once with the same intended choices. If it still fails, report the exact message. Do not treat a partial package as complete. |
| A form import is rejected | Check that you copied the whole definition. It must fit the supported size, field types and theme identity. Keep the original file and ask for help rather than removing its identity fields. |
| Preview answers disappeared after editing a field | This is expected: definition changes reset the preview. Download the design, then enter fresh sample answers. |
| The simulated form is still busy | Select **Complete simulation**. No real server is expected to answer. |
| A font looks different on another computer | The project names fonts but does not bundle font files. Ask the implementer about the intended font and fallback. |
| Figma reports a manual-edit conflict | Keep the receipt. Ask your helper to review the changed variables before trying another apply or rollback. |

## Report a problem, step by step

1. Open [Report a specification issue](https://j3w1.github.io/theme/report/).
2. Choose the affected **Component or token** and the **Profile**.
3. Use **Search existing issues** to check whether the problem is already recorded.
4. Fill in **Expected**, **Actual**, **Steps to reproduce** and **Evidence notes**.
5. Select **Prepare draft for review**.
6. Read the entire **Public issue body**. Remove anything you do not want to publish.
7. Check **I reviewed this draft for public sharing**.
8. Select **Open GitHub composer**. Sign in if GitHub asks you to.
9. Review the draft on GitHub and submit it yourself when ready.

**What you should see:** a reviewed draft with the target and build context. Preparing or opening the draft does not submit the issue automatically.

If the draft is too long for a link, choose **Copy draft** and paste it into GitHub's issue form. **Clear draft** clears the local draft. The direct GitHub link also works without JavaScript.

### A useful example

| Box | Example wording |
| --- | --- |
| **Expected** | The whole button label should remain readable. |
| **Actual** | The final word is cut off in the narrow preview. |
| **Steps to reproduce** | Open the button workbench. Choose a 360 px viewport. Enter the sample label. |
| **Evidence notes** | Include the public preview link, browser name and the build shown on the page. |

This is sample wording, not a claim that the button currently has this problem.

## What stays local, and what you share

| Information | How the tools handle it |
| --- | --- |
| Main-page profile and density | May be remembered in this browser as viewing preferences. |
| Workbench label and help text | Excluded from the share payload unless you explicitly include them. Review before copying. |
| Preview form answers | Stay in the page; they are not included in definition downloads. |
| A form definition or task kit | Becomes a file or copied text that you choose where to store or send. |
| An issue draft | Becomes public when you submit it to this public GitHub project. Review your own writing first. |
| A Figma import receipt | Keep it privately with the design work; do not publish it in an issue. |

The project does not automatically attach your screenshots to an issue. If you choose to add one, check that it contains only the example you want to share.

## Small glossary

| Word | Basic meaning |
| --- | --- |
| **Component** | One reusable interface part, such as a button. |
| **Specimen** | A sample shown for inspection. |
| **Token / role** | A named design choice and the job it is meant to do. |
| **Profile** | A named set of theme choices. |
| **Variant** | A supported version of a component. |
| **State** | A condition, such as selected, busy or invalid. |
| **Density** | How much space the layout leaves around things. |
| **Viewport** | The visible space available to a page or preview. |
| **Contrast** | How clearly a foreground stands out from its background. |
| **Revision / build** | An exact saved copy of the project or the site made from it. |
| **Pinned** | Tied to one exact source copy rather than a moving branch. |
| **Digest** | A fingerprint used to check that file contents match. |
| **JSON** | Structured text used to save data, such as a form definition. |
| **Markdown** | Readable text with simple formatting marks. |
| **Recipe** | A packaged reference for one component. |
| **Task kit** | Selected design rules and files for one implementation task. |
| **Port** | A theme adaptation for another application or format. |
| **Dry-run / diff** | A no-change preview / a list of proposed changes. |
| **Receipt / rollback** | An ownership record / undoing the last supported change. |

## Keep this guide nearby

Bookmark [the manual home](https://github.com/j3w1/theme/wiki/Home). You can use your browser's Print command to print a chapter or save that chapter as a PDF. Check the print preview before saving; browser and GitHub page layouts can differ.

---

[← 08 · Check results and changes](https://github.com/j3w1/theme/wiki/08-Check-results-and-changes) · [Return to the manual home →](https://github.com/j3w1/theme/wiki/Home)
