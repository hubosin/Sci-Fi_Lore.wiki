Everything here is plain **Markdown** — the same formatting you'd use on Discord or Reddit. Click **Edit** at the top right of any page, change the text, and click **Save page**. That's it.

## The golden rule

> **Don't delete anything.** If you want to change an idea, add your alternative **next to or under the original** using an `Alternative` note, so we can go back if we change our minds. *(Jack)*

## Basic formatting

| You type | You get |
|---|---|
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `## Heading` | a section heading (also shows in the page's table of contents) |
| `- item` | a bullet point |
| `[text](Page-Name)` | a link to another wiki page |
| `[text](Page-Name#section-name)` | a link to a section on a page |
| `![caption](images/file.png)` | an image |

Page names use hyphens instead of spaces: the page **The Remnants** is linked as `(The-Remnants)`. Section links are the heading in lowercase with hyphens: `## How many survived?` → `#how-many-survived`.

## Notes, comments and alternatives

The old Google Doc used comments for a lot of different things. On the wiki, write them straight into the page using these labels so everyone can tell at a glance what's decided and what isn't. Start the line with `>` to make a grey box, and put your name in brackets.

| Label | Use it for | Example |
|---|---|---|
| **Note** | A side comment, source, or reaction | `> **Note (Ben):** PACIFIC RIM MOMENT` |
| **Idea** / **Story idea** | Something proposed but not agreed yet | `> **Idea (William):** Maybe their homeworld was near a black hole?` |
| **Alternative** | A different version of what's written above it — **the original stays** | `> **Alternative — I-Line (Jack):** A bomb is launched instead…` |
| **Decided** | The outcome of a discussion | `> **Decided:** About 14 million Remnants survive.` |
| **Question** | Something someone needs to answer | `> **Question:** How long does the bomb take?` |
| **TODO** | A gap that still needs filling | `> **TODO:** Species (b) description.` |
| **Branch** / **Ending** / **Mechanic** | Choose-your-own-adventure paths and rules | `> **Branch — "Rest your eyes":** …` |

### Long discussions

When a back-and-forth goes through a lot of iterations, **write the conclusion in the page** and fold the conversation away underneath so it's kept but out of the way:

```markdown
<details>
<summary>Discussion: how many Remnants survived?</summary>

- **William:** Ballpark? 100? 1,000? 10,000?
- **Jack:** Maybe ~10,000 for now.

**Outcome:** ~14 million.
</details>
```

Leave a blank line after `<summary>…</summary>` or the formatting inside won't work.

For quick chats that don't need to be kept, just use your group chat or the repo's **Discussions/Issues** tab instead.

## Timeline tags

Put this at the top of every lore or story page:

```markdown
**Timeline:** [RHV](Timeline-RHV)
```

Tags: `Canon`, `I-Line`, `RHV`, `EACO`, `Red Line`, or `N/A`. See [Timelines](Timelines) for what they mean. If something only exists in one branch, say so on the branch's page too.

## Adding a new page

1. Open the right template: [Story](Template-Story), [Species](Template-Species), [Tech](Template-Tech).
2. Click **Edit**, copy everything, then **Cancel**.
3. Click **New Page** (top right), give it a name, paste, and fill it in.
4. **Add it to the sidebar** — click the pencil on the sidebar (or edit the page called `_Sidebar`) and add a line like `- [My Page](My-Page)`.
5. For stories, also add a row to the table on [Stories](Stories) and a line on the right timeline page.

## Adding images

**Easiest way:** while editing a page, drag the image into the edit box. GitHub uploads it and inserts the link for you.

**Keeping images organised** (optional, for whoever manages the wiki repo): put the file in the `images/` folder of the wiki repo and link it with `![caption](images/your-file.png)`. To control size, use HTML: `<img src="images/your-file.png" height="200">`.

Always **link the source** if the image isn't yours: `[![caption](images/file.png)](https://source-link)`.

## Adding a timeline event

Dated events go on [Canon Timeline](Timeline-Canon) in date order, using the [event format](Template-Timeline-Event). Alternatives go directly under the event they change.

## Editing the timeline diagram

The branch map on [Timelines](Timelines) is a **Mermaid** diagram — it's drawn from the text in the ```` ```mermaid ```` block, so you edit it like text:

```text
    K["New event text"]          ← a box (give it a new letter/ID)
    J --> K                       ← an arrow from box J to box K
    K(["An ending"])              ← rounded box, used for endings
    class K iline                 ← colour it: canon, iline, red, or ending
```

To add a branch: add a box, add the arrow(s), and add its ID to one of the `class` lines. Arrow colours are set by the `linkStyle` lines at the bottom, which count arrows **in the order they're written, starting at 0** — if you add a new arrow in the middle, those numbers shift, so the easiest thing is to add new arrows at the **end** of the arrow list and add their numbers to a `linkStyle` line. You can preview changes at [mermaid.live](https://mermaid.live) before saving.

## Working offline / in bulk (optional)

The wiki is a Git repository. Anyone comfortable with Git can clone it:

```bash
git clone https://github.com/hubosin/Sci-Fi_Lore.wiki.git
```

edit the `.md` files in any text editor (VS Code previews Markdown and Mermaid), then commit and push. Each page is one file; the file name is the page name.

## Page history

Every page has a **History** link (under the title). You can see who changed what and restore any older version — so nothing is ever really lost.
