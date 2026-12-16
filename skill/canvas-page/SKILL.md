---
name: canvas-page
description: Design together on a JSON Canvas (.canvas, Obsidian Canvas) board. The person drags cards in the Claude Canvas web page (https://pierre-mike.github.io/claude-canvas/) while Claude reads and edits the same file on disk. Use when the person wants to sketch, diagram, map, brainstorm or lay something out "on a canvas" or "on the board", mentions a .canvas file, or asks how to work visually with Claude.
---

# Canvas page

The person and Claude share one `.canvas` file on this computer.

- **The person** opens the board's link in Chrome or Edge, picks the folder that holds the file the first time, and drags, resizes, connects and colors cards. Each change saves to disk within half a second.
- **Claude** reads and edits that same file with Read, Edit and Write. The page checks the file every 700ms and redraws with Claude's changes. Its top bar flashes yellow and names the cards that changed.

Nothing is uploaded: the page is static and reads the file through the browser's file access feature.

## Start a session

1. If you don't know which file you're working on, ask for its path. If the person has no board yet, create one, for example `board.canvas` in the current folder, holding `{"nodes": [], "edges": []}`.
2. Give them a link that opens the board directly: `https://pierre-mike.github.io/claude-canvas/#folder=<folder>&file=<file>`. `<folder>` is the folder's path from the home folder, starting with `~/`, for example `~/Github/slice-design`. `<file>` is the path of the `.canvas` file inside it. Encode both as `encodeURIComponent` does, but keep `~` and `/`. For a folder outside the home folder, use only the folder's name. Always write the full path next to the link, starting from the home folder, because the browser can't jump to the folder by itself: "Open this link in Chrome or Edge and click the button. The first time, pick `~/Github/slice-design` (on a Mac, press Command + Shift + G and paste that path). After that, the page remembers the folder." If cards embed other files (notes, images), use the folder that holds those too. Give the link every time you create a board.
3. From then on, "the canvas" or "the board" means that file.

## Edit the file

Read the file fresh before every edit: the person may have moved cards since your last turn. Change only what was asked, and write the whole document back in one Write (or one Edit) so you don't overwrite a drag that lands in between.

JSON Canvas 1.0, tab-indented:

```json
{
	"nodes": [
		{"id": "7f3c2a9e1b4d6c08", "type": "group", "label": "Ideas", "x": -320, "y": -260, "width": 640, "height": 400, "color": "6"},
		{"id": "2b8e4f1a9c7d3e50", "type": "text", "text": "## Title\n\nMarkdown body", "x": -280, "y": -220, "width": 260, "height": 120, "color": "5"}
	],
	"edges": [
		{"id": "5e0b7d2c8f4a1936", "fromNode": "2b8e4f1a9c7d3e50", "fromSide": "right", "toNode": "…", "toSide": "left", "label": "leads to"}
	]
}
```

- Node types: `text` (Markdown in `text`), `file` (a path relative to the opened folder in `file`), `link` (`url`), `group` (`label`). Every node has `id`, `x`, `y`, `width` and `height`.
- Edges: `fromNode` and `toNode`, plus optional `fromSide`/`toSide` (`top`, `right`, `bottom`, `left`), `toEnd` (`arrow`, the default, or `none`), `label` and `color`.
- Colors: `"1"` red, `"2"` orange, `"3"` yellow, `"4"` green, `"5"` cyan, `"6"` purple, or `"#rrggbb"`.
- New ids are 16 random hex characters, unique in the file.
- Keep the ids and positions of existing nodes unless asked to move them.
- Lay cards on a grid: a typical card is 260×120, with gaps of 40 to 80px. Groups go before the cards they hold in `nodes`, and must enclose them with about 40px of padding.
- The file must stay valid JSON with a `nodes` array and an `edges` array. The page refuses to save anything else.

## Good habits

- Say in one line what you changed ("added three cards under Risks, linked to Plan"). The person will see it on the board.
- For a large layout, sketch the structure first (groups and headings), then fill in the cards.
- If the person says the page shows an error or a stale board, ask them to press **Open another** and reopen the file. Chrome sometimes needs permission granted again after a restart.
