Each operator family on real results.

## 7 AND / OR / ( ) / - / `since:` in history

<!-- screen:boolean-history -->
Screen id `boolean-history` · milestone M3

<a href="images/mocks/BooleanLogic.png"><img src="images/mocks/BooleanLogic.png" alt="Mock 7: AND / OR / ( ) / - / since: in history" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/boolean-history.png" alt="Built panel for boolean-history" width="900">

</details>

<!-- /screen -->

## 8 `case:` + `/regex/` + `lang:`

<!-- screen:case-regex-language -->
Screen id `case-regex-language` · milestone M1

<a href="images/mocks/Matching.png"><img src="images/mocks/Matching.png" alt="Mock 8: case: + /regex/ + lang:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/case-regex-language-results.png" alt="Built panel for case-regex-language" width="900">

</details>

<!-- /screen -->

## 9 `sym:` definitions

<!-- screen:symbol-definitions -->
Screen id `symbol-definitions` · milestone M4

<a href="images/mocks/Symbols.png"><img src="images/mocks/Symbols.png" alt="Mock 9: sym: definitions" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/symbol-definitions.png" alt="Built panel for symbol-definitions" width="900">

</details>

<!-- /screen -->

## 10 `since:` on current files

<!-- screen:since-on-files -->
Screen id `since-on-files` · milestone M4

<a href="images/mocks/SinceWorkingTree.png"><img src="images/mocks/SinceWorkingTree.png" alt="Mock 10: since: on current files" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/since-on-files.png" alt="Built panel for since-on-files" width="900">

</details>

<!-- /screen -->

## 11 `msg:"phrase"` + `repo:` + `count:`

<!-- screen:message-repo-count -->
Screen id `message-repo-count` · milestone M3

<a href="images/mocks/MessageCount.png"><img src="images/mocks/MessageCount.png" alt="Mock 11: msg:"phrase" + repo: + count:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/message-repo-count.png" alt="Built panel for message-repo-count" width="900">

</details>

<!-- /screen -->

## 12 `type:file` + `lang:`

<!-- screen:file-names-only -->
Screen id `file-names-only` · milestone M2

<a href="images/mocks/TypeFile.png"><img src="images/mocks/TypeFile.png" alt="Mock 12: type:file + lang:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/file-names-only.png" alt="Built panel for file-names-only" width="900">

</details>

<!-- /screen -->

## 23 Bare words match commit messages too

<!-- screen:words-in-messages -->
Screen id `words-in-messages` · milestone M3

<a href="images/mocks/MessageWords.png"><img src="images/mocks/MessageWords.png" alt="Mock 23: Bare words match commit messages too" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/words-in-messages.png" alt="Built panel for words-in-messages" width="900">

</details>

<!-- /screen -->

## 24 Best match first: definitions and names first, tests last

<!-- screen:ranked-results -->
Screen id `ranked-results` · milestone 1.1

Results from current files come best match first: `http/retry.py` defines `retry` and is named after it, so it leads
both sections, files open in the editor come next, and the tests sink to the bottom. Each section title says the
order, and a badge says why a file moved: **definition**, **open**, or **test**, **vendored** or **generated**, whose
path reads dimmer.

<a href="images/mocks/Ranking.png"><img src="images/mocks/Ranking.png" alt="Mock 24: Best match first: definitions and names first, tests last" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/ranked-results.png" alt="Built panel for ranked-results" width="900">

</details>

<!-- /screen -->

## 25 `order:path` keeps path order

<!-- screen:path-order -->
Screen id `path-order` · milestone 1.1

`order:path`, or the `spelunk.results.order` setting, sorts by repo, then path, then line, as before ranking.

<a href="images/mocks/PathOrder.png"><img src="images/mocks/PathOrder.png" alt="Mock 25: order:path keeps path order" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/path-order.png" alt="Built panel for path-order" width="900">

</details>

<!-- /screen -->

## 26 `is:test` keeps test files

<!-- screen:test-files -->
Screen id `test-files` · milestone 1.1

`is:test` keeps the test files, here the two that mention `retry`; `-is:test` leaves them out instead. `is:open`
keeps the files open in editor tabs and `is:changed` the ones with uncommitted changes.

<a href="images/mocks/TestFiles.png"><img src="images/mocks/TestFiles.png" alt="Mock 26: is:test keeps test files" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/test-files.png" alt="Built panel for test-files" width="900">

</details>

<!-- /screen -->

## 27 `author:` + `is:test` → the test changes in commits

<!-- screen:test-history -->
Screen id `test-history` · milestone 1.1

In a commit search `is:test` works like `file:`: Jane's commits that touched a test file, with the other files
hidden until **Show all**.

<a href="images/mocks/TestHistory.png"><img src="images/mocks/TestHistory.png" alt="Mock 27: author: + is:test → the test changes in commits" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/test-history.png" alt="Built panel for test-history" width="900">

</details>

<!-- /screen -->

## 28 `word:yes` keeps whole words

<!-- screen:whole-words -->
Screen id `whole-words` · milestone 1.1

`word:yes` keeps only the matches that are whole words: `retry()` and `import retry`, but not `retry_policy.py`,
`RetryPolicy` or `autoretry`. **ab** is pressed, and a note counts the matches that were only parts of words, with
**Match parts of words** to show them.

<a href="images/mocks/WholeWords.png"><img src="images/mocks/WholeWords.png" alt="Mock 28: word:yes keeps whole words" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/whole-words.png" alt="Built panel for whole-words" width="900">

</details>

<!-- /screen -->

## 29 `case:smart` matches case when the query has a capital

<!-- screen:smart-case -->
Screen id `smart-case` · milestone 1.1

`case:smart Retry` matches case because `Retry` has a capital letter: `RetryPolicy` and `RetryConfig`, but not
`retry_policy` or `retry()`. **Aa** is pressed and carries a dot, which means smart case decided; its tooltip says
which way. A note counts the matches that differed only in case, with **Ignore case**, which writes `case:no`. With
the Case Sensitive setting on `smart`, a plain `Retry` looks the same, without the `case smart` chip.

<a href="images/mocks/SmartCase.png"><img src="images/mocks/SmartCase.png" alt="Mock 29: case:smart matches case when the query has a capital" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/smart-case.png" alt="Built panel for smart-case" width="900">

</details>

<!-- /screen -->

## 30 Facets — counts by repo, language and folder (author and month for commits) narrow the results

<!-- screen:result-facets -->
Screen id `result-facets` · milestone 1.1

A row between the query chips and the results counts every result the search found, not just the page shown: by
repo, language and top folder for file names and code, and by repo, author and month (newest first) for commits.
Each facet shows its five biggest buckets, then **+N** for the rest. Click a bucket to keep only its results: it adds
that bucket's filter to the query, such as `repo:payments-api`, `lang:python`, `f:^src/`, `author:"Jane Doe"` or, for a
month, `since:2026-09 until:2026-09`. Alt-click (or Alt+Enter) adds the filter that leaves it out instead
(`-repo:shared-libs`, or `-(since:2026-09 until:2026-09)`). A bucket the query keeps shows pressed; one it leaves out
stays in the row, struck through, though it no longer finds anything. Clicking either takes its filter back out. The
row hides when there's nothing to choose between, such as one repo and one language.

<a href="images/mocks/Facets.png"><img src="images/mocks/Facets.png" alt="Mock 30: Facets — counts by repo, language and folder (author and month for commits) narrow the results" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/result-facets.png" alt="Built panel for result-facets" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/result-facets-commits.png" alt="Built panel for result-facets: commits, with an author kept and a repo left out" width="900">

</details>

<!-- /screen -->

## 32 Replace in current files: preview every edit, then one undoable change

<!-- screen:replace-in-files -->
Screen id `replace-in-files` · milestone 1.1

**⇄** (or ⌥⌘F) opens the Replace row under the box. As you type `BackoffPolicy`, every code match of
`RetryPolicy` shows struck out with its replacement after it, in the results and the preview, and the row counts
**5 matches in 3 files**. The file names that match are listed but never renamed. **Replace all** (⌘↵) changes the
code matches in one undoable edit; the files stay unsaved.

<a href="images/mocks/Replace.png"><img src="images/mocks/Replace.png" alt="Mock 32: Replace in current files: preview every edit, then one undoable change" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/replace-in-files.png" alt="Built panel for replace-in-files" width="900">

</details>

<!-- /screen -->

## 33 Bare words find file names by their letters in order

<!-- screen:fuzzy-file-names -->
Screen id `fuzzy-file-names` · milestone 1.1

`cfg` finds `http/config.py` and `http/config.yaml`, whose names have c, f and g in order from the start of a word,
the way Quick Open finds files; each matched letter is highlighted. Code still needs the exact text, so the code
section lists only the lines that say `cfg`. A name that contains the word itself, like `cfg.py`, would come first.

<a href="images/mocks/FuzzyNames.png"><img src="images/mocks/FuzzyNames.png" alt="Mock 33: Bare words find file names by their letters in order" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/fuzzy-file-names.png" alt="Built panel for fuzzy-file-names" width="900">

</details>

<!-- /screen -->

## 34 `type:added` finds the commits that added a line

<!-- screen:added-removed-lines -->
Screen id `added-removed-lines` · milestone 1.1

`type:added retry_policy` lists the commits whose added lines mention `retry_policy`: who introduced it, and where.
Each commit counts its hits "in added lines", and the preview marks the term only on `+` lines, so the `-` line
that `Name max_attempts…` replaced stays unmarked. Messages aren't searched. A note counts the commit that only
removed `retry_policy` lines, with **Search every changed line**, which writes `type:commit`. `type:removed` is the
same for `-` lines: when something went away.

<a href="images/mocks/AddedLines.png"><img src="images/mocks/AddedLines.png" alt="Mock 34: type:added finds the commits that added a line" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/added-removed-lines.png" alt="Built panel for added-removed-lines" width="900">

</details>

<!-- /screen -->

## 35 `kind:` keeps one kind of definition; `ref:` finds a name's uses

<!-- screen:symbol-kinds -->
Screen id `symbol-kinds` · milestone 1.1

`sym:retry kind:class` keeps the classes whose names contain `retry`, `RetryPolicy` and `RetryConfig`, and a note
counts the definitions of other kinds it hid (the `retry` functions), with **Show every kind**, which removes
`kind:class`. `ref:RetryPolicy` finds the lines that use `RetryPolicy` as a whole word: the import, the calls and the
return annotation, but not `class RetryPolicy:`, which defines it, nor `RetryPolicyError` or `retry_policy`.

<a href="images/mocks/SymbolKinds.png"><img src="images/mocks/SymbolKinds.png" alt="Mock 35: kind: keeps one kind of definition; ref: finds a name's uses" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/symbol-kinds.png" alt="Built panel for symbol-kinds: sym:retry kind:class" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/references.png" alt="Built panel for symbol-kinds: ref:RetryPolicy" width="900">

</details>

<!-- /screen -->

## 36 Context lines: a few lines around each code match, merged when they touch

<!-- screen:context-lines -->
Screen id `context-lines` · milestone 1.2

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

## 37 `-is:generated` / `-is:vendored` leave tool-written and third-party files out

<!-- screen:generated-vendored -->
Screen id `generated-vendored` · milestone 1.2

Renaming `RetryPolicy` to `BackoffPolicy` would also edit protoc's `retry_pb2.py`, a copy of someone else's code in
`third_party/` and a bundle in `dist/`. `-is:generated -is:vendored` leaves those files out, so **Replace all** only
touches the code people wrote, and a note under the code says how many matches each filter left out, with **Show
them**. `is:generated` and `is:vendored` keep only those files instead, and in a commit search they keep the commits'
changes to them. Typing `is:` lists both, with how many files are in each and what counts. The mock's first panel
shows 1.1, before the two filters, when `retry_pb2.py` wasn't even recognised as generated.

<a href="images/mocks/GeneratedVendored.png"><img src="images/mocks/GeneratedVendored.png" alt="Mock 37: -is:generated / -is:vendored leave tool-written and third-party files out" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/generated-vendored.png" alt="Built panel for generated-vendored: RetryPolicy -is:generated -is:vendored, replaced with BackoffPolicy" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/generated-vendored-values.png" alt="Built panel for generated-vendored: RetryPolicy -is:" width="900">

</details>

<!-- /screen -->

## 39 Multiline regex: a regex with `\n` matches across lines, one result per match

<!-- screen:multiline-regex -->
Screen id `multiline-regex` · milestone 1.2

`/@retry\(.*\)\n\s*async def/` finds the async functions decorated with `@retry`: the decorator on one line, `async
def` on the next. In 1.1 every regex matched one line at a time, so the panel said "No results". Now each match is
one result that shows both lines under their numbers, with a bar beside them, the matched part of each marked but not
its indentation, and **3 in 2 files** counts matches, not lines. The preview's header says **lines 29–30** and marks
both, and opening the result selects the whole match. A longer match shows ten lines after its first and then "⋯ 14
more lines, to line 25"; with context lines, they sit above its first line and below its last.

<a href="images/mocks/MultilineRegex.png"><img src="images/mocks/MultilineRegex.png" alt="Mock 39: Multiline regex: a regex with \n matches across lines, one result per match" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/multiline-regex.png" alt="Built panel for multiline-regex: /for attempt in .*:\n\s*try:/ with ±1" width="900">

</details>

<!-- /screen -->

## 40 `struct:` finds code by its shape: a template's holes take any code, over lines

<!-- screen:structural-search -->
Screen id `structural-search` · milestone 1.2

`struct:"backoff(:[call], tries=:[n])"` finds the three calls of `backoff` in `http/webhooks.py`: one over three
lines, one over two and one on a single line. In 1.1 the nearest search was `/backoff\(.*tries=/`, which found only
the one-line call, and the comment and the string that look like one (below). Now each match is one result showing
every line it spans: `backoff(`, the `,`, `tries=` and `)` are marked in the term's color, what `:[call]` took in blue
and what `:[n]` took in green, each underlined, and a chip under the result lists what each hole took. The comment on
line 6 and the string on line 18 aren't code, so they don't match. The preview's header says **lines 7–9** and marks
the same, and opening the result selects the whole call.

<a href="images/mocks/Structural.png"><img src="images/mocks/Structural.png" alt="Mock 40: struct: finds code by its shape: a template's holes take any code, over lines" width="900"></a>

<details><summary>In 1.1: a regex finds the one-line call, the comment and the string</summary>

<img src="images/mocks/Structural-today.png" alt="Mock 40a: in 1.1, /backoff\(.*tries=/ finds a comment, a string and the one call on one line" width="900">

</details>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/structural-search.png" alt="Built panel for structural-search: struct:&quot;backoff(:[call], tries=:[n])&quot;" width="900">

</details>

<!-- /screen -->

## 41 `at:` searches the files as they were at a tag, branch, commit or time

<!-- screen:past-revision -->
Screen id `past-revision` · milestone 1.2

`at:v1.0.0 retry_after` searches each repo's files as they were at its v1.0.0 tag. In payments-api, `backoff.py`
defined `parse_retry_after` then and was deleted since, so its result says **deleted since** in red; `client.py`
called it then and reads differently now, so it says **changed since**. The mode chip after the query's chips names
the commit read and its date, **At v1.0.0 · 3f9c2e1 · 14 Mar 2026**, and the notes under the results say why the other
repos weren't searched: web-checkout has no v1.0.0, and shared-libs isn't a Git repository. The preview reads the file
from the commit and says **v1.0.0 · read-only**; **Open** shows it as it was, read-only, and **Compare with now**
opens a diff of `client.py` then against `client.py` now. For a file deleted since, or the same now, Compare is off.
Nothing was indexed for this: the first search of v1.0.0 read its files from Git and kept them for the next one.

<a href="images/mocks/PastRevision.png"><img src="images/mocks/PastRevision.png" alt="Mock 41: at: searches the files as they were at a tag, branch, commit or time" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/past-revision.png" alt="Built panel for past-revision: at:v1.0.0 retry_after" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/past-revision-values.png" alt="Built panel for past-revision: retry_after at: lists the tags, then times" width="900">

</details>

<!-- /screen -->

## 42 `owner:` keeps the files a team owns in CODEOWNERS

<!-- screen:owner-filter -->
Screen id `owner-filter` · milestone 1.2

payments-api's `.github/CODEOWNERS` gives `src/payments/` and `tests/` to `@acme/payments-core`, so
`retry owner:payments-core` keeps the matches in that team's files and a note under the code says how many it left
out, with **Show them**. Each result's badge names its file's owner (a team by its name alone, `payments-core +1`
when there are more; the tooltip names them all), the facet row counts the results by owner, and the preview says
which line of CODEOWNERS decided. Typing `owner:` lists the owners the CODEOWNERS files name, with how many files each
has, and `none`; an owner no file names gets a warning that offers the nearest one.

<a href="images/mocks/OwnerFilter.png"><img src="images/mocks/OwnerFilter.png" alt="Mock 42: owner: keeps the files a team owns in CODEOWNERS" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/owner-filter.png" alt="Built panel for owner-filter: retry owner:payments-core" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/owner-values.png" alt="Built panel for owner-filter: retry owner: lists the owners" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/owner-warning.png" alt="Built panel for owner-filter: retry owner:payment-core warns and offers owner:@acme/payments-core" width="900">

</details>

<!-- /screen -->
