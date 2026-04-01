---
name: HTMLcanvas
description: Start the HTMLCanvas visual editor and optionally open a file for editing. Use when the user wants to visually edit HTML, design slide decks, or refine AI-generated HTML output.
argument-hint: "[file-path]"
---

# HTMLCanvas Editor

Start the HTMLCanvas visual editor for designing and editing HTML files visually.

## Steps

1. **Check if the editor is already running:**
   ```bash
   curl -s -o /dev/null -w "%{http_code}" http://localhost:3002/ 2>/dev/null
   ```
   If the response is `200`, the editor is already running. Skip to step 3.

2. **Start the editor** (if not running):
   ```bash
   npx htmlcanvas-editor &
   ```
   Wait a few seconds for it to start, then verify it's running with the curl check above.
   If npx fails (Windows path issues), fall back to:
   ```bash
   cd <project-directory> && node server.js &
   ```

3. **Open a file** (if a file path was provided as an argument):
   - If `$ARGUMENTS` contains a file path, open it in the editor via the GET endpoint:
     ```bash
     curl -s "http://localhost:3002/api/file?path=$ARGUMENTS"
     ```
   - Tell the user the editor is ready at http://localhost:3002/

4. **If no file path was provided**, just tell the user the editor is running and they can open files from the welcome screen.

## Two-way sync (how collaboration works)

- **Auto-reload:** When you (Claude) edit an HTML file via code, the editor detects the change via file watching and reloads automatically. No user action needed.
- **Save to disk:** When the user saves in the editor (Ctrl+S or Cmd+S), the file updates on disk instantly. You can then read the file to see their visual changes.
- **Conflict-free:** If the user has unsaved edits when you change the file, the editor queues the reload until after they save. No data loss.
- **The file on disk is always the single source of truth.** Both sides read and write the same file.

## Important notes

- The editor runs locally at `http://localhost:3002/` (or the next available port 3000-3010)
- Files are edited locally, nothing is uploaded to any server
- Relative image paths in HTML files resolve correctly (images in the same folder as the HTML will display)
- **Node.js is required.** If `npx` is not found, tell the user to install Node.js from nodejs.org first
- **Do not run npx from inside the htmlcanvas-editor package directory** (it conflicts with the local package.json)
