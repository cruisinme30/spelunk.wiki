The Go binary the extension spawns, one per VS Code window. Lives in [`daemon/`](https://github.com/cruisinme30/unified-search/blob/main/daemon).

```mermaid
flowchart LR
  rpc --> server --> query
  query -- Plan --> trigram
  query -- Plan --> history
  indexer --> trigram
  indexer --> history
  lang -.-> trigram
  symbols -.-> trigram
```

| Package | Owns | Knows nothing about |
| --- | --- | --- |
| [`cmd/unified-search-daemon`](https://github.com/cruisinme30/unified-search/blob/main/daemon/cmd/unified-search-daemon) | The binary's entry point | |
| [`internal/rpc`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/rpc) | JSON-RPC framing, concurrency, cancellation | Search |
| [`internal/server`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/server) | Maps each method to the parts below; search IDs, batching | Index contents |
| [`internal/query`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/query) | **The only parser.** Diagnostics, fix-its, completions, and the planner that turns a query into a `Plan` | Files and Git |
| [`internal/trigram`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/trigram) | Working-tree index and engine: list files, build shards, run a `Plan`, preview | Commits |
| [`internal/history`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/history) | Commit index and engine behind `author:`, `msg:`, `type:commit`; last commit per file for `since:` | The working tree's shards |
| [`internal/indexer`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/indexer) | Keeps both indexes current and publishes snapshots. **Only writer** to the index directory | Answering searches |
| [`internal/lang`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/lang) | A file's language from its name and shebang; `lang:` values | |
| [`internal/symbols`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/symbols) | Definitions in a file, by a few regexes per language, for `sym:` and the preview outline | |
| [`internal/protocol`](https://github.com/cruisinme30/unified-search/blob/main/daemon/internal/protocol) | Generated types (see [[Protocol]]) | |

Run its tests alone with `cd daemon && go test ./...`. Trace a session with `UNIFIED_SEARCH_TRACE=<file>`.
