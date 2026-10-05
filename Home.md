**Unified Search** is a VS Code extension with one search box for file names, code, symbols and Git history across every repo in your workspace.

```text
author:jane file:.*test\.py$ timeout
```

That finds Jane's commits that changed a Python test and mention `timeout` in a changed line or the message. Drop `author:` and the same
query searches today's files instead.

```mermaid
flowchart LR
  WV["Webview<br/><small>search panel</small>"] -- postMessage --> EH["Extension host<br/><small>VS Code glue</small>"]
  EH -- "JSON-RPC over stdio" --> D["Search daemon (Go)<br/><small>parse · plan · search · index</small>"]
  D --> IX[("Index on disk")]
```

## Use it

- [[Getting Started]]: install, first run, first searches
- [[Query Language]]: every operator and rule
- [[Using the Panel]]: keys, suggestions, recent queries, previews
- [[How Searches Behave]]: errors, empty results, indexing, folders without Git
- [[Settings and Commands]]

## See it

- [[Screens]]: all 23 design mocks, with the built panel beside them

## Understand it

- [[Architecture Overview]]: the three processes and who owns what
- [[Search Flow]]: one keystroke, end to end
- [[Protocol]] and [[Indexing]]
- Code map: [[Daemon]] · [[Extension Host]] · [[Webview]]

## Change it

- [[Invariants]]: rules a change must not break
- [[Decisions]]: why it was built this way
- [[Contributing]] and [[Testing]]

## In the repo

- [README](https://github.com/cruisinme30/unified-search/blob/main/README.md) and [CHANGELOG](https://github.com/cruisinme30/unified-search/blob/main/CHANGELOG.md)
- [Implementation plan](https://github.com/cruisinme30/unified-search/blob/main/docs/dev/implementation-plan.md): the full original design
- [Progress](https://github.com/cruisinme30/unified-search/blob/main/docs/dev/progress.md): what each milestone delivered
