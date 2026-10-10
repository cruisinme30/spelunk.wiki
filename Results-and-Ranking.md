What comes back and in what order: best match first, path order, how many results, the facet row that narrows
them, and the lines shown around each match.

## Best match first

Results from current files come best match first: files that define what you searched for, are open in the editor,
or are named after it come first, then recently changed ones; tests, vendored and generated files come last. Commits
are always newest first. How the order is kept stable from page to page is on [Search Flow](Search-Flow#what-keeps-it-correct).

<!-- screen:ranked-results -->
**Screen 24: Best match first: definitions and names first, tests last** · Screen id `ranked-results` · milestone 1.1

Results from current files come best match first: `http/retry.py` defines `retry` and is named after it, so it leads
both sections, files open in the editor come next, and the tests sink to the bottom. Each section title says the
order, and a badge says why a file moved: **definition**, **open**, or **test**, **vendored** or **generated**, whose
path reads dimmer.

<a href="images/mocks/Ranking.png"><img src="images/mocks/Ranking.png" alt="Mock 24: Best match first: definitions and names first, tests last" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/ranked-results.png" alt="Built panel for ranked-results" width="900">

</details>

<!-- /screen -->

## `order:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `o:` | `best` (best match first, the default) or `path` (by repo, path and line) | Current files only | `order:path retry` |

<!-- screen:path-order -->
**Screen 25: `order:path` keeps path order** · Screen id `path-order` · milestone 1.1

`order:path`, or the `spelunk.results.order` setting, sorts by repo, then path, then line, as before ranking.

<a href="images/mocks/PathOrder.png"><img src="images/mocks/PathOrder.png" alt="Mock 25: order:path keeps path order" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/path-order.png" alt="Built panel for path-order" width="900">

</details>

<!-- /screen -->

## `count:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `n:` | A positive number (capped at 50,000), or `all` | Current files and commits | `count:all retry` |

The first page holds 500 results (`spelunk.results.count`); **Load more** fetches the next. Any count over
50,000 stops there, and the results say they were truncated.

A note that counts what a filter hid ("18 matches hidden by `case:yes`") shows only when every one could be counted:
a search that runs out of time, or whose count without the filter passes 50,000, leaves the note out rather than
show a number too small.

## Facets

<!-- screen:result-facets -->
**Screen 30: Facets — counts by repo, language and folder (author and month for commits) narrow the results** · Screen id `result-facets` · milestone 1.1

A row between the query chips and the results counts every result the search found, not just the page shown: by repo,
language and top folder for file names and code, and by repo, author and month (newest first) for commits. Each facet
shows its five biggest buckets, then **+N**, which shows the rest until the next search. Click a bucket to keep only its
results: it adds that bucket's filter to the query, such as `repo:^payments-api$`, `lang:python`, `f:^src/`,
`author:"Jane Doe"` or, for a month, `since:2026-09 until:2026-09`. Alt-click (or Alt+Enter) adds the filter that leaves
it out instead (`-repo:^shared-libs$`, or `-(since:2026-09 until:2026-09)`). A query with OR at its top level goes in
parentheses first, as `(retry OR timeout) lang:python`, since AND binds tighter than OR and the filter would otherwise
narrow only the last branch. A bucket the query keeps shows pressed; one it leaves out stays in the row, struck through,
though it no longer finds anything. Clicking either takes its filter back out. The row hides when there's nothing to
choose between, such as one repo and one language.

<a href="images/mocks/Facets.png"><img src="images/mocks/Facets.png" alt="Mock 30: Facets — counts by repo, language and folder (author and month for commits) narrow the results" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/result-facets.png" alt="Built panel for result-facets" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/result-facets-commits.png" alt="Built panel for result-facets: commits, with an author kept and a repo left out" width="900">

</details>

<!-- /screen -->

## Context lines

<!-- screen:context-lines -->
**Screen 36: Context lines: a few lines around each code match, merged when they touch** · Screen id `context-lines` · milestone 1.2

With **±2** pressed in the Code heading, each match of `_retry` shows two dimmed lines above and below it. The
matches on lines 14 and 17 of `client.py` share one run from 12 to 19 instead of repeating lines 15 and 16, and
**⋯** marks the jump to the run around line 31. A run drops only the indentation all its lines share, so the code
keeps its shape. ↑ ↓ step from match to match, skipping the dimmed lines, and **0** (the default) shows only the
matching lines. The buttons save `spelunk.results.contextLines`.

<a href="images/mocks/ContextLines.png"><img src="images/mocks/ContextLines.png" alt="Mock 36: Context lines: a few lines around each code match, merged when they touch" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/context-lines.png" alt="Built panel for context-lines: f:http/ retry with ±2" width="900">

</details>

<!-- /screen -->

---

**Next:** [[Error index|Error Index]]: what each error and warning means, and the fix it offers.
