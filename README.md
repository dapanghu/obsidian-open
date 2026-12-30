# obsidian-open (v0.1.0)

A static page on GitHub Pages that turns `https://dapanghu.github.io/obsidian-open/#vault=main&file=<quoted path>` into
`obsidian://open?vault=main&file=<quoted path>`.

Why: Feishu on the Mac does nothing when a card link is `obsidian://…` (tested 2026-12-30: a lark_md link, a markdown
element, a button with `pc_url`, a `<link>` tag), but it opens https links in the browser. Cards give the desktop this
page (`pc_url`) and the phone the `obsidian://` link itself (it opens there).

- The path is in the URL's hash, which the browser never sends to GitHub.
- Only `obsidian://open?vault=…&file=…` with URL-quoted values is built (a regex check): it can't redirect elsewhere.
- The first time, the browser asks whether to open Obsidian; tick "always allow".
