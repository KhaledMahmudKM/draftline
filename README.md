# Draftline

**A browser-based Markdown editor with a live visual view, highlights and notes, equations, and export to PDF, Word and HTML.**

Version 0.7 (December 2026)

### [▶ Open Draftline](https://khaledmahmudkm.github.io/draftline/)

No sign-up and nothing to install. It runs entirely in your browser.

![Draftline with the Markdown source on the left, the visual view on the right, and the annotations panel open](assets/screenshot.png)

---

## Why Draftline?

Most Markdown editors make you choose between writing raw syntax and working in a visual editor. Draftline gives you both, side by side and kept in sync:

- **Markdown pane:** plain text, exactly as it will be saved.
- **Visual pane:** a formatted page you can type in directly, like a word processor.

Use whichever suits the moment. Edits in one pane show up in the other straight away.

## Features

### Writing and formatting
- **Three views:** Markdown, Split and Visual. The divider between panes can be dragged.
- **One toolbar for both panes:** headings H1 to H6, bold, italic, strikethrough, inline code, links, clear formatting, bulleted, numbered and task lists, indent and outdent, quotes, and dividers.
- **Formatting as you type** in the Visual pane: start a line with `## `, `- `, `1. `, `> ` or `[] ` and it turns into a heading, list, quote or task list.
- **Tables:** pick the number of columns and rows from a grid.
- **Code blocks** with syntax highlighting for about 34 languages, including Bash, PowerShell, Python, C, C++, Java, JavaScript, SQL, YAML, JSON, Dockerfile, Nginx and x86 Assembly.
- **Images** (PNG, JPEG, SVG, GIF, WebP) from a button, by pasting, or by dragging a file in.

### Equations
- Write LaTeX inline as `$E = mc^2$` or on its own line between `$$ ... $$`.
- The **Σ** button opens an equation editor with a live preview and a palette of fractions, roots, sums, integrals, limits, matrices, Greek letters and common symbols.
- Click any equation to edit it.
- Equations on their own line can be centred or left aligned. The choice is saved in the document.

### Review and annotate
- **Highlight** text in four colours.
- **Add notes** to highlighted text. Notes are numbered in the text and listed in the Notes panel.
- In Word exports, notes become real **Word comments**.

### Export
| Format | What you get |
|---|---|
| **PDF** | Selectable text, highlights, coloured code, equations |
| **Word (.docx)** | Headings, lists, tables, images, highlights, notes as comments, and most equations as editable Word equations |
| **HTML** | A single web page with everything included |
| **Markdown + images (.zip)** | The `.md` file with normal links, plus an `assets/` folder of image files |
| **Markdown without annotations** | A clean copy with highlights and notes removed |

### Comfort
- Choose an accent colour, the document font and the page width from the **Look** menu.
- Your current draft is kept in the browser automatically, so a reload doesn't lose your work.
- A built-in **Markdown guide** and shortcut list under **Help**.
- Light and dark mode follow your system setting.

## Getting started

1. Open **https://khaledmahmudkm.github.io/draftline/**.
2. Start typing in either pane, or press **Open** to load an existing `.md` or `.zip` file.
3. Press **Save** (or `Ctrl+S`) to download your document, or use **Export** for other formats.

The first time you open Draftline, a short sample document shows the main features. **New** brings it back at any time; select all and delete it to start with a blank page.

### Running it offline or on your own server
Draftline is a single `index.html` file. Download it and open it in a browser, or host it on any static web server. An internet connection is still needed the first time, to load the open-source libraries and fonts listed below.

## How your files are saved

| | **Save** (single `.md`) | **Export > Markdown + images (.zip)** |
|---|---|---|
| Images | Stored inside the file as text (data URIs) | Separate files in an `assets/` folder |
| Shows images in | VS Code, Draftline | GitHub, browser Markdown extensions, most other tools |
| Best for | Keeping everything in one file | Sharing, publishing, version control |

Draftline can open both kinds.

## Markdown quick reference

| You type | You get |
|---|---|
| `# Heading` … `###### Heading` | Headings, levels 1 to 6 |
| `**bold**`, `*italic*`, `~~strike~~` | **bold**, *italic*, ~~strike~~ |
| `` `code` `` | Inline code |
| `[text](https://example.com)` | A link |
| `![alt text](assets/picture.png)` | An image |
| `- item` / `1. item` / `- [ ] task` | Bulleted, numbered and task lists |
| `> quote` | A quote |
| ```` ```python ```` … ```` ``` ```` | A code block with Python highlighting |
| `$x^2$` / `$$ ... $$` | An equation, inline or on its own line |
| `---` | A divider |

**Draftline extras**
- Highlights are stored as standard HTML, for example `<mark data-c="yellow">text</mark>`, so other Markdown tools still show the text.
- Document settings go in a front matter block at the very top of the file, which most Markdown tools hide:
  ```
  ---
  equations: left
  ---
  ```

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Save as .md | `Ctrl+S` |
| Open a file | `Ctrl+O` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Bold / italic | `Ctrl+B` / `Ctrl+I` |
| Add or edit a link | `Ctrl+K` |
| Nest / un-nest a list item | `Tab` / `Shift+Tab` |
| Leave a code block | `Enter` twice at its end |
| Save a note or equation | `Ctrl+Enter` |
| Close a menu or dialog | `Esc` |

On macOS, use `Cmd` in place of `Ctrl`.

## Privacy

Your documents stay in your browser. Nothing you write is uploaded anywhere. The page only downloads its code libraries and fonts from public content delivery networks (jsDelivr and Google Fonts).

## Built with

Draftline is a single HTML file that uses these open-source libraries and fonts:

| Library | Used for | Licence |
|---|---|---|
| [marked](https://github.com/markedjs/marked) | Markdown to HTML | MIT |
| [DOMPurify](https://github.com/cure53/DOMPurify) | Keeping rendered HTML safe | Apache 2.0 / MPL 2.0 |
| [Turndown](https://github.com/mixmark-io/turndown) + GFM plugin | Visual edits back to Markdown | MIT |
| [highlight.js](https://github.com/highlightjs/highlight.js) | Code colours | BSD 3-Clause |
| [MathJax](https://github.com/mathjax/MathJax) | Equations | Apache 2.0 |
| [pdfmake](https://github.com/bpampuch/pdfmake) | PDF export | MIT |
| [docx](https://github.com/dolanmiu/docx) | Word export | MIT |
| [JSZip](https://github.com/Stuk/jszip) | .zip files | MIT |
| IBM Plex, Inter, Source Sans 3, Literata | Fonts | SIL Open Font License |

## Browser support

Developed and tested in Chromium-based browsers (Google Chrome and Microsoft Edge). Other modern browsers should work but have not been tested as thoroughly.

## Known limitations

- PDF export uses a single font, so a few maths symbols (such as ∈) may be missing from equations written inside a line of text.
- In Word exports, complex equations such as matrices are inserted as pictures rather than editable equations.
- Editing in the Visual pane rewrites the Markdown in a standard style. For example, bullets become `-`. The content stays the same.
- A web page cannot create folders on your disk, so a separate images folder comes as a `.zip` file.

## Version history

| Version | Highlights |
|---|---|
| **0.7** | Save and open `.zip` files with an `assets/` folder of images |
| **0.6.x** | LaTeX equations with a palette and live preview; equation alignment saved in the document; Help menu and About dialog |
| **0.4 to 0.5** | Look menu (colours, fonts, page width), table size picker, H4 to H6, undo and redo, code-block languages |
| **0.2 to 0.3** | The Visual pane became a full editor with a shared toolbar |
| **0.1** | First release: split view, highlights and notes, images, PDF and Word export |

## Feedback

Found a bug or have an idea? Please [open an issue](https://github.com/khaledmahmudkm/draftline/issues).
