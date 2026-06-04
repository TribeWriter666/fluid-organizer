# Fluid Organizer

A fast, private, single-file workspace for nested notes, documents, and rich-text pages. No account, no server, no build step—open `index.html` in your browser and go.

**Originally developed as `notes2.html` in a larger workspace; this repo is the dedicated home for the app.**

## Why Fluid Organizer

- **Tree sidebar** — Folders and documents you can expand, reorder (drag-and-drop), rename, color-code, and search
- **Tabbed pages** — Each document holds multiple pages (tabs) with independent rich content
- **Quill editor** — Headers, lists, checklists, links, code blocks with syntax highlighting, dividers, timestamps
- **Auto-save** — Debounced writes to `localStorage` plus IndexedDB backup and periodic snapshots
- **Dark / light theme** — Remembers preference; respects system dark mode on first visit
- **Focused or full-width editor** — Toggle reading width; collapsible sidebar rail
- **Export / restore** — Full workspace JSON backup from the sidebar

Built for daily use: one HTML file, CDN libraries, everything stays on your machine.

## Quick start

1. Clone or download this repository.
2. Open **`index.html`** in Chrome, Edge, or Firefox.
3. Use **+** in the sidebar to add items; click a document to open tabs and edit.

Optional local server:

```bash
npx serve .
# open http://localhost:3000/
```

## Structure (data model)

Your workspace is a **tree of items**:

| Level | Typical use |
|-------|-------------|
| Top-level nodes | Categories / workspaces |
| Children | Documents (projects) |
| **Pages** (tabs) | Individual notes inside a document |

Each node has an `id`, `title`, optional `children`, optional `pages` (each page has `title` + HTML `content` from Quill).

## Features in detail

### Sidebar

- **Search** — Matches titles and page body text; expands tree to show hits
- **Drag-and-drop** — Reorder folders and documents (SortableJS)
- **Per-item actions** — Add child, rename (inline), color (palette icon; Shift+click to reset), delete (with confirmation modal)
- **Collapse sidebar** — Rail toggle; state persisted

### Editor

- **Rich text** — Quill “snow” theme
- **Code blocks** — highlight.js auto-detection; overlay copy button
- **Custom toolbar** — Horizontal rule (`divider`), insert timestamp (**Ctrl+Shift+T**)
- **Tab bar** — Add, close (minimum one tab per document), rename, reorder, per-tab colors
- **Save indicator** — “Saved” / “Unsaved…” in the sidebar header

### Layout & theme

- **Dark mode** — Star toggle in sidebar header
- **Editor width** — Focused vs full-width toggle in the top bar
- **Custom modals** — Deletes and warnings use in-app dialogs (not browser `confirm` for destructive tree deletes)

## Data storage & backup

All data stays **in your browser**.

| Layer | Purpose |
|-------|---------|
| **`localStorage`** key `fluid_organizer_data` | Primary store (versioned JSON wrapper `{ v: 2, d: [...], t }`) |
| **IndexedDB** `fluid_organizer_db` | Secondary copy (`current`) + **auto snapshots** every 30s when content changed (keeps last 20 snapshots) |
| **Export** button | Downloads `organizer_backup_YYYY-MM-DD.json` |
| **Restore** button | Replaces workspace from a JSON file (validates structure) |

Other persisted UI keys:

- `fluid_organizer_theme` — `light` / `dark`
- `fluid_organizer_width` — `full` / `focused`
- `fluid_organizer_sidebar` — `collapsed` / `expanded`

### Protecting your history

1. Use **Export** regularly and keep files in cloud storage or email.
2. Rely on auto-save for day-to-day work; use **Restore** only when migrating machines or recovering from a bad edit (snapshots in IndexedDB help if localStorage is cleared but IDB remains—recovery runs on next load if localStorage was empty).

Clearing site data for this origin removes both localStorage and IndexedDB.

## Tech stack

| Piece | Role |
|-------|------|
| [Quill](https://quilljs.com/) | Rich text |
| [highlight.js](https://highlightjs.org/) | Code syntax in editor |
| [SortableJS](https://sortablejs.github.io/Sortable/) | Tree and tab drag-and-drop |
| [Phosphor Icons](https://phosphoricons.com/) | UI icons |
| Inter / JetBrains Mono | Typography |

Single file: **`index.html`** (self-contained app + styles + scripts).

## Development

Edit `index.html` directly. If you still maintain a copy as `notes2.html` elsewhere, sync changes into this repo’s `index.html` before committing.

## Related files

- **`index.html`** — Canonical entry (same app as legacy `notes2.html`)
- Legacy name **`notes2.html`** — Kept in some monorepos; prefer **`index.html`** for new links and bookmarks

## License

Personal / internal use unless you add an explicit license file.
