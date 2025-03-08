Tldr; To enable Syntax Highlighting, please add `_highlight.min.js`, `_github-dark.min.css` and all files inside `languages/` in your Anki's collection.media folder, then change `syntaxHighlighting = false` to `syntaxHighlighting = true` in all of the Front and Back sides of the templates you want to use it on. Use valid HTML to wrap your code.

## 1. Download the files and extract to collection.media

You'll need to download `highlight_js.7z` from the Releases tab.

<img alt="highlightjs install" src="https://github.com/user-attachments/assets/1bd72b58-1167-47a3-aeb0-b11fb7f60570" width="800">

## 2. Enable syntaxHighlighting in the card template
On the front and back sides of the Card Templates (you'll need to do this for both Q&A and Cloze cards), enable syntaxHighlighting.

<img alt="enable_syntax_in_card" src="https://github.com/user-attachments/assets/3af37c1c-1d2f-49cb-b12c-ecf44261e04a" width="1000">

## 3. Format your code
You'll need to use the correct HTML for code blocks and inline code. Be sure to turn on the HTML editor to preserve code snippets.
> [!IMPORTANT]
> Code blocks are `<pre> <code> </code> </pre>` elements and inline-code are `<code> </code> ` elements.

> [!TIP]
> If you use the Markdown support for code blocks and inline code (addon: `1844938046`), it's MUCH easier to copy paste code snippets. See below.

<img alt="use correct HTML to use syntax highlighting" src="https://github.com/user-attachments/assets/ee3be754-1917-44ef-9b95-b7db60200e8c" width="500">

#### With Markdown add-on:
<img alt="markdown demo" src="https://github.com/user-attachments/assets/120c1817-409f-48b1-ac18-b086924e884f" width="900">

## Complete! You'll be able to see syntax highlighting.
<img alt="syntax highlighting demo" src="https://github.com/user-attachments/assets/a74f5992-9be9-4646-95b0-0960141d8db4" width="500">
