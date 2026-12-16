# Claude Canvas

A web page for designing on a JSON Canvas (`.canvas`, the Obsidian Canvas format) together with Claude Code.

**Open it:** https://pierre-mike.github.io/claude-canvas/

You drag, resize, connect and color cards in the page. Claude Code reads and edits the same file on your disk. Each side sees the other's changes within a second. Nothing is uploaded: the page is static and uses the browser's File System Access API to read and save the file you pick.

## Use it

1. Open the page in Chrome or Edge on a desktop. Safari and Firefox don't support local file access yet.
2. Choose **Open a folder** and pick the folder that holds your canvas, or **Open a file** for a single board. Use the folder when cards embed notes or images.
3. In Claude Code, tell Claude the path of the file, for example "let's work on `~/notes/board.canvas`".
4. Ask Claude to sketch, map or rearrange things on the board, and move cards yourself whenever you like.

The page remembers the last board. After a browser restart, **Reopen** asks for permission again.

## Link to a board

A link can name the board to open:

```
https://pierre-mike.github.io/claude-canvas/#folder=~/Github/slice-design&file=board.canvas
```

- `folder` is the path of the folder from your home folder, starting with `~/`. The page shows it so you know where to look, but the browser can't jump there. The folder's name alone also works.
- `file` is the path of the `.canvas` file inside that folder, for example `boards/plan.canvas`.
- Encode special characters the way `encodeURIComponent` does: a space is `%20` and a plus sign is `%2B`.

The page names the board and waits for your click before it reads anything. The first time, you pick the folder and the board opens. After that, the page remembers the folder and the browser may ask you to allow access again. If you have two folders with the same name, the page remembers the one you opened last, and **Pick a different folder** switches.

The names come after `#`, so the browser doesn't send them to the web server.

## The skill

`skill/canvas-page/SKILL.md` teaches Claude how to work with the page: how to start a session, the JSON Canvas format, and layout habits. Install it for yourself:

```bash
mkdir -p ~/.claude/skills && cp -R skill/canvas-page ~/.claude/skills/
```

Then ask Claude something like "let's design the onboarding flow on a canvas".

## How it works

`dsh/client.js` is the canvas editor from the DeepSeek Harness bundle `dsh-obsidian-canvas`, unchanged. That bundle normally talks to a small server that reads and saves files. `index.html` answers those requests in the browser instead, using the folder or file you picked, and checks the file for outside changes every 700ms. React 18.3.1 is in `vendor/`.

To run it locally, serve the folder over `localhost` (file access needs `https` or `localhost`):

```bash
python3 -m http.server 8000
```
