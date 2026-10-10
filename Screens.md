The 25 design mocks from the [design canvas](https://claude.ai/artifact/GaBrpZJxgp9ZkJPKZqdq7F), grouped as on the canvas. Tests cite them by screen id,
e.g. `@covers screen:file-names-only` ([mocks.md](https://github.com/cruisinme30/spelunk/blob/main/docs/dev/mocks.md)).

Each group page shows the mock and, under **The built panel**, a screenshot of the real panel. Screens 16 and 18 are
VS Code's own editor and Settings, which the screenshot tool can't draw, so they have no screenshot.

## [[Core Query Modes|Core Query Modes]]

The three things you search: names and contents, a path, and history.

| # | Screen | Screen id | Milestone | Built |
| --- | --- | --- | --- | --- |
| 1 | [Plain text: names and contents](Core-Query-Modes#1-plain-text-names-and-contents) | `plain-text-search` | M1 | ✓ screenshot |
| 2 | [`f:` path regex + text](Core-Query-Modes#2-f-path-regex--text) | `path-scoped-search` | M1 | ✓ screenshot |
| 3 | [`author:` + `f:` + text → commit diffs](Core-Query-Modes#3-author--f--text--commit-diffs) | `author-history` | M3 | ✓ screenshot |

## [[Discovering Operators|Discovering Operators]]

How you learn the language without leaving the box.

| # | Screen | Screen id | Milestone | Built |
| --- | --- | --- | --- | --- |
| 4 | [Empty box: recent queries + operator sheet](Discovering-Operators#4-empty-box-recent-queries--operator-sheet) | `empty-box` | M2 | ✓ screenshot |
| 5 | [Autocomplete: operators](Discovering-Operators#5-autocomplete-operators) | `operator-suggestions` | M2 | ✓ screenshot |
| 6 | [Autocomplete: author values](Discovering-Operators#6-autocomplete-author-values) | `value-suggestions` | M3 | ✓ screenshot |
| 31 | [Pinned queries: star a recent query, name it, keep it on top](Discovering-Operators#31-pinned-queries-star-a-recent-query-name-it-keep-it-on-top) | `pinned-queries` | 1.1 | ✓ screenshot |
| 38 | [Query watches: a bell on a pinned history query; new matching commits get a count, a notification and a New tag](Discovering-Operators#38-query-watches-a-bell-on-a-pinned-history-query-new-matching-commits-get-a-count-a-notification-and-a-new-tag) | `query-watches` | 1.2 | ✓ screenshot |

## [[Operators in Action|Operators in Action]]

Each operator family on real results.

| # | Screen | Screen id | Milestone | Built |
| --- | --- | --- | --- | --- |
| 7 | [AND / OR / ( ) / - / `since:` in history](Operators-in-Action#7-and--or--------since-in-history) | `boolean-history` | M3 | ✓ screenshot |
| 8 | [`case:` + `/regex/` + `lang:`](Operators-in-Action#8-case--regex--lang) | `case-regex-language` | M1 | ✓ screenshot |
| 9 | [`sym:` definitions](Operators-in-Action#9-sym-definitions) | `symbol-definitions` | M4 | ✓ screenshot |
| 10 | [`since:` on current files](Operators-in-Action#10-since-on-current-files) | `since-on-files` | M4 | ✓ screenshot |
| 11 | [`msg:"phrase"` + `repo:` + `count:`](Operators-in-Action#11-msgphrase--repo--count) | `message-repo-count` | M3 | ✓ screenshot |
| 12 | [`type:file` + `lang:`](Operators-in-Action#12-typefile--lang) | `file-names-only` | M2 | ✓ screenshot |
| 23 | [Bare words match commit messages too](Operators-in-Action#23-bare-words-match-commit-messages-too) | `words-in-messages` | M3 | ✓ screenshot |
| 24 | [Best match first: definitions and names first, tests last](Operators-in-Action#24-best-match-first-definitions-and-names-first-tests-last) | `ranked-results` | 1.1 | ✓ screenshot |
| 25 | [`order:path` keeps path order](Operators-in-Action#25-orderpath-keeps-path-order) | `path-order` | 1.1 | ✓ screenshot |
| 26 | [`is:test` keeps test files](Operators-in-Action#26-istest-keeps-test-files) | `test-files` | 1.1 | ✓ screenshot |
| 27 | [`author:` + `is:test` → the test changes in commits](Operators-in-Action#27-author--istest--the-test-changes-in-commits) | `test-history` | 1.1 | ✓ screenshot |
| 28 | [`word:yes` keeps whole words](Operators-in-Action#28-wordyes-keeps-whole-words) | `whole-words` | 1.1 | ✓ screenshot |
| 29 | [`case:smart` matches case when the query has a capital](Operators-in-Action#29-casesmart-matches-case-when-the-query-has-a-capital) | `smart-case` | 1.1 | ✓ screenshot |
| 30 | [Facets — counts by repo, language and folder (author and month for commits) narrow the results](Operators-in-Action#30-facets--counts-by-repo-language-and-folder-author-and-month-for-commits-narrow-the-results) | `result-facets` | 1.1 | ✓ screenshot |
| 32 | [Replace in current files: preview every edit, then one undoable change](Operators-in-Action#32-replace-in-current-files-preview-every-edit-then-one-undoable-change) | `replace-in-files` | 1.1 | ✓ screenshot |
| 33 | [Bare words find file names by their letters in order](Operators-in-Action#33-bare-words-find-file-names-by-their-letters-in-order) | `fuzzy-file-names` | 1.1 | ✓ screenshot |
| 34 | [`type:added` finds the commits that added a line](Operators-in-Action#34-typeadded-finds-the-commits-that-added-a-line) | `added-removed-lines` | 1.1 | ✓ screenshot |
| 35 | [`kind:` keeps one kind of definition; `ref:` finds a name's uses](Operators-in-Action#35-kind-keeps-one-kind-of-definition-ref-finds-a-names-uses) | `symbol-kinds` | 1.1 | ✓ screenshot |
| 36 | [Context lines: a few lines around each code match, merged when they touch](Operators-in-Action#36-context-lines-a-few-lines-around-each-code-match-merged-when-they-touch) | `context-lines` | 1.2 | ✓ screenshot |
| 37 | [`-is:generated` / `-is:vendored` leave tool-written and third-party files out](Operators-in-Action#37--isgenerated---isvendored-leave-tool-written-and-third-party-files-out) | `generated-vendored` | 1.2 | ✓ screenshot |
| 39 | [Multiline regex: a regex with `\n` matches across lines, one result per match](Operators-in-Action#39-multiline-regex-a-regex-with-n-matches-across-lines-one-result-per-match) | `multiline-regex` | 1.2 | ✓ screenshot |
| 40 | [`struct:` finds code by its shape: a template's holes take any code, over lines](Operators-in-Action#40-struct-finds-code-by-its-shape-a-templates-holes-take-any-code-over-lines) | `structural-search` | 1.2 | ✓ screenshot |
| 41 | [`at:` searches the files as they were at a tag, branch, commit or time](Operators-in-Action#41-at-searches-the-files-as-they-were-at-a-tag-branch-commit-or-time) | `past-revision` | 1.2 | ✓ screenshot |
| 42 | [`owner:` keeps the files a team owns in CODEOWNERS](Operators-in-Action#42-owner-keeps-the-files-a-team-owns-in-codeowners) | `owner-filter` | 1.2 | ✓ screenshot |

## [[Errors and Edge States|Errors and Edge States]]

What happens when a query is wrong or the index isn't ready.

| # | Screen | Screen id | Milestone | Built |
| --- | --- | --- | --- | --- |
| 13 | [Query errors with fixes](Errors-and-Edge-States#13-query-errors-with-fixes) | `query-errors` | M1 | ✓ screenshot |
| 14 | [No results while indexing](Errors-and-Edge-States#14-no-results-while-indexing) | `no-results-while-indexing` | M4 | ✓ screenshot |

## [[Setup, Help and Settings|Setup Help and Settings]]

First run, opening results, the guide and settings.

| # | Screen | Screen id | Milestone | Built |
| --- | --- | --- | --- | --- |
| 15 | [First run: pick a shortcut, index repos](Setup-Help-and-Settings#15-first-run-pick-a-shortcut-index-repos) | `first-run` | M5 | ✓ screenshot |
| 16 | [Double-click opens the file at the match](Setup-Help-and-Settings#16-double-click-opens-the-file-at-the-match) | `opened-file` | M5 | VS Code's own UI |
| 17 | [Help guide](Setup-Help-and-Settings#17-help-guide) | `help-page` | M2 | ✓ screenshot |
| 18 | [Settings in VS Code](Setup-Help-and-Settings#18-settings-in-vs-code) | `settings` | M5 | VS Code's own UI |

## [[Value Suggestions|Value Suggestions]]

What autocomplete offers after each operator.

| # | Screen | Screen id | Milestone | Built |
| --- | --- | --- | --- | --- |
| 19 | [Values: every author for `author:`](Value-Suggestions#19-values-every-author-for-author) | `author-values` | M3 | ✓ screenshot |
| 20 | [Values: time windows for `since:`](Value-Suggestions#20-values-time-windows-for-since) | `since-values` | M2 | ✓ screenshot |
| 21 | [Values: file types and folders for `f:`](Value-Suggestions#21-values-file-types-and-folders-for-f) | `path-values` | M2 | ✓ screenshot |
| 22 | [Values: `repo:`, `lang:`, `type:`, `kind:`, `case:`, `word:`, `count:`, `order:`, `is:`, `sym:`, `msg:`](Value-Suggestions#22-values-repo-lang-type-kind-case-word-count-order-is-sym-msg) | `other-values` | M2 | ✓ screenshot |
