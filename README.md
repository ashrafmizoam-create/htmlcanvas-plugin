# HTMLCanvas Plugin for Claude Code

A visual HTML editor that runs locally and syncs with AI coding tools. Edit HTML slide decks, pages, and documents visually while your AI writes the code.

## Install

```bash
/plugin install htmlcanvas
```

Or from GitHub:

```bash
/plugin marketplace add ashraf-mizo/htmlcanvas-plugin
/plugin install htmlcanvas@ashraf-mizo/htmlcanvas-plugin
```

## Prerequisites

- Node.js 18+ (download from nodejs.org)

## Usage

In any Claude Code session:

```
/canvas                    # Start the editor
/canvas path/to/file.html  # Start and open a file
```

## How it works

- AI writes code, the editor auto-reloads
- You edit visually, press Save, the AI reads your changes
- The file on disk is the single source of truth
- 100% local, your files never leave your machine
