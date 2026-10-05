Needs **Go 1.22+**, **Node 20+**, **Git** and golangci-lint v2. Full guide: [CONTRIBUTING.md](https://github.com/cruisinme30/unified-search/blob/main/CONTRIBUTING.md).

```sh
npm install
npx playwright install chromium
npm test
```

Press **F5** in VS Code to run the extension on the sample repos in `testdata/workspace/`.

| Command | Does |
| --- | --- |
| `npm test` | Everything CI runs |
| `npm run lint` | Every linter, zero warnings allowed |
| `npm run gen` | Regenerate protocol types after editing the schema |
| `node scripts/e2e.mjs` | End-to-end tests in a real VS Code |
| `npm run package` | A `.vsix` for this platform in `out/` |
| `cd daemon && go test ./...` | Daemon tests only |

## Where things go

| Change | Also update |
| --- | --- |
| A cross-process message | [[Protocol]] schema first |
| A decision someone might question | A new ADR ([[Decisions]]) |
| Anything user-visible | `CHANGELOG.md` under Unreleased |
| A screen's behaviour | Its `@covers screen:…` tests ([[Screens]]) |
