**Unified Search** is a VS Code extension with one search box for file names, code, symbols and Git history across every repo in your workspace.

```text
author:jane file:.*test\.py$ timeout
```

That finds Jane's commits that changed a Python test and added or removed `timeout`. Drop `author:` and the same
query searches today's files instead.

```mermaid
flowchart LR
  WV["Webview<br/><small>search panel</small>"] -- postMessage --> EH["Extension host<br/><small>VS Code glue</small>"]
  EH -- "JSON-RPC over stdio" --> D["Search daemon (Go)<br/><small>parse · plan · search · index</small>"]
  D --> IX[("Index on disk")]
```

## Start here

| I want to… | Read |
| --- | --- |
| Install it and run my first search | [[Getting Started]] |
| Learn every operator and rule | [[Query Language]] |
| Learn the keys, suggestions and previews | [[Using the Panel]] |
| Know what happens on errors, empty results, indexing or no Git | [[How Searches Behave]] |
| Change a setting or find a command | [[Settings and Commands]] |
| See how the pieces fit | [[Architecture Overview]] |
| Follow one keystroke end to end | [[Search Flow]] |
| Find the code for something | [[Daemon]] · [[Extension Host]] · [[Webview]] |
| Know the rules I must not break | [[Invariants]] |
| See what the product looks like | [[Screens]] |
| Know why it was built this way | [[Decisions]] |
| Build, test or release | [[Contributing]] · [[Testing]] |

## In the repo

- [README](https://github.com/cruisinme30/unified-search/blob/main/README.md) and [CHANGELOG](https://github.com/cruisinme30/unified-search/blob/main/CHANGELOG.md)
- [Implementation plan](https://github.com/cruisinme30/unified-search/blob/main/docs/dev/implementation-plan.md): the full original design
- [Progress](https://github.com/cruisinme30/unified-search/blob/main/docs/dev/progress.md): what each milestone delivered
