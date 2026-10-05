## Commands

Run from the Command Palette.

| Command | Does |
| --- | --- |
| **Unified Search: Open** | Open the search panel |
| **Unified Search: Open Help** | The guide: operators, examples, keys |
| **Unified Search: Next Result** / **Previous Result** | Step through results (F4 / ⇧F4) |
| **Unified Search: Rebuild Index** | Pick a repo, or All repos, and build its index again from scratch |
| **Unified Search: Restart Search** | Restart the search process |
| **Unified Search: Show Welcome** | Reopen the welcome page |

## Settings

Search for "Unified Search" in Settings.

| Setting | Default | Does |
| --- | --- | --- |
| `unifiedSearch.shortcut.preset` | `quickOpen` | Which key opens search: `quickOpen` (⌘P; Quick Open moves to ⌥⌘P), `findInFiles` (⇧⌘F), or `none` |
| `unifiedSearch.caseSensitive` | `false` | Match case by default. A `case:` in the query always wins |
| `unifiedSearch.defaultCount` | `500` | Results per page without `count:` |
| `unifiedSearch.typingDelayMs` | `120` | Milliseconds to wait after a keystroke before searching |
| `unifiedSearch.open.trigger` | `doubleClick` | Whether a single or double click opens a result. A single click always previews |
| `unifiedSearch.open.preview` | `true` | Open results in a preview editor that the next result replaces |
| `unifiedSearch.open.closeOnOpen` | `true` | Hide the panel after opening a result, except to the side |
| `unifiedSearch.index.historyDepth` | `2y` | How much Git history to index: `6m`, `2y` or `all` |
| `unifiedSearch.index.symbols` | `true` | Find definitions for `symbol:` while indexing |
| `unifiedSearch.index.exclude` | `**/vendor/**`, `**/node_modules/**`, `**/*.min.js` | Globs never indexed, in files or history |
| `unifiedSearch.index.includeIgnored` | `false` | Also index files matched by `.gitignore` |
| `unifiedSearch.index.maxFileSizeKB` | `1024` | Skip larger files |
| `unifiedSearch.index.location` | `~/.unified-search/index` | Where indexes are stored. Never synced |
| `unifiedSearch.ui.showParsedQuery` | `true` | Show the chips under the box |
| `unifiedSearch.ui.recentQueries` | `20` | How many recent queries to remember |

<img src="images/mocks/Settings.png" alt="The extension's settings in VS Code" width="900">
