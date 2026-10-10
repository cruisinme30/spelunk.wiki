## Opening it

Press the key you picked on the welcome page: ⌘P (Ctrl+P) by default, or ⇧⌘F (Ctrl+Shift+F). The command
**Spelunk: Open** works too. The panel reopens with your last query and results.

## The empty box

<img src="images/mocks/EmptyState.png" alt="Empty box: recent queries on the left, the operator sheet on the right" width="900">

- **Recent queries** on the left: ↑ ↓ to pick, ↵ to run. Remove one with the **×** at the end of its row, or select it
  and press ⇧⌫. The panel remembers 20 by default (`ui.recentQueries`).
- **Pinned queries** above them: the **☆** on a recent query pins it and asks for an optional name (↵ saves it, Esc
  skips it). The pencil renames a pin, and the filled **★** or ⇧⌫ unpins it. Pins live in `ui.pinnedQueries`
  ([mock 31](Discovering-Operators#31-pinned-queries-star-a-recent-query-name-it-keep-it-on-top)).
- **The bell** on a pin that searches commits watches it: new commits by others that match count on the pin
  (**2 new**) and pop up, and are tagged **New** when the query runs; ⌥W toggles it on the selected pin
  ([mock 38](Discovering-Operators#38-query-watches-a-bell-on-a-pinned-history-query-new-matching-commits-get-a-count-a-notification-and-a-new-tag)).
- **The operator sheet** on the right, or below the recent queries in a narrow panel: click an operator to insert it.
  Press `?` in an empty box to scroll it into view.
- **The divider** between them: drag it, or focus it and press ← →. Double-click resets it. The width is remembered.

## While you type

| You see | What it does |
| --- | --- |
| **Suggestions** | From the first letter, matching operators (a one-letter short name lists its operator first). After an operator, up to 10 of its values: authors with commit counts and when they last committed, repos with their index state, languages, time windows with how many files changed, file types and folders, symbol names, commit-message words. Tab inserts one; `?` opens Help |
| **Chips** under the box | How the query was read, operator by operator, and whether it searches **Working tree**, **Commit history**, or the files at a revision (**At v1.0.0 · 3f9c2e1 · 14 Mar 2026**, once the search has read it) (`ui.showParsedQuery`) |
| **Aa**, **ab** and **.\*** | Toggle `case:yes`, `word:yes` (whole words only) and regex on the text. They edit the query text, so what you see is what runs. Under smart case (`case:smart`, or the setting) **Aa** carries a dot and is pressed when the query's capital letters made case match; clicking it writes `case:no` or `case:yes` |
| **All repos · N** | The repo menu: each repo with its index state. Pick one to scope the query (adds `repo:`); All repos removes it |
| **Errors and warnings** | What's wrong, with fixes. ⌘. applies the first one; ⌘Z undoes it |

## Results

<img src="images/mocks/PathScoped.png" alt="Results grouped into file names and code, with a preview on the right" width="900">

- Results are grouped: **file names**, **code** (grouped by file), **definitions**, or **commits**, each with a count.
- **Results stream in** as they're found. The first page holds 500 (`defaultCount`, or `count:`); **Load more**
  fetches the next.
- **File names by their letters.** A word also finds file names that have its letters in order, as Quick Open does,
  with the matched letters highlighted: `usrsvc` finds `UserService.ts`. Code lines still match exactly.
- **Best match first.** Files that define what you searched for, are open in the editor, or are named after it come
  first, then recently changed ones; tests, vendored and generated files come last. A badge says why, and
  `-is:generated -is:vendored` leaves the last two out altogether. `order:path` (or the `spelunk.results.order` setting) sorts by path
  instead. Commits are always newest first.
- **Context lines.** **Context 0 · ±1 · ±2 · ±3** in the Code heading shows up to three dimmed lines above and
  below each code match (`results.contextLines`, 0 by default). Matches close together share one run of lines, so
  none shows twice, and **⋯** marks the lines skipped between runs. ↑ ↓ still step from match to match. See
  [mock 36](Operators-in-Action#36-context-lines-a-few-lines-around-each-code-match-merged-when-they-touch).
- Files with uncommitted edits carry an **Uncommitted changes** badge, and `is:changed` keeps only them; a result
  whose file is gone shows **No longer exists**.
- **Owners.** In a repo with a CODEOWNERS file, each result's badge names its file's owner (`payments-core +1`), the
  preview says who owns the file and which CODEOWNERS line says so, and `owner:payments-core` keeps one team's files.
  See [mock 42](Operators-in-Action#42-owner-keeps-the-files-a-team-owns-in-codeowners).
- **Past revisions.** With `at:`, each result whose file was deleted or changed since carries a **deleted since** or
  **changed since** badge, a repo without the revision says why under the results, and the preview reads
  **v1.0.0 · read-only**. See [mock 41](Operators-in-Action#41-at-searches-the-files-as-they-were-at-a-tag-branch-commit-or-time).
- **Hidden notes** such as "3 commits hidden by `-file:vendor/` · Show them" say what each filter removed; the link
  removes the filter.
- **Facets** above the results count them by repo, language, CODEOWNERS owner and top folder (repo, author and month
  for commits).
  Click a bucket to keep only it, Alt-click to leave it out; click a pressed or struck-through bucket to take its
  filter back out. See [mock 30](Operators-in-Action#30-facets--counts-by-repo-language-and-folder-author-and-month-for-commits-narrow-the-results).

| To | Do |
| --- | --- |
| Preview a result | Click it, or ↑ ↓. Code previews highlight every term, and list the members of a class or interface defined on the match line, or else the file's definitions. Commit previews show the message and the diff, with files outside `file:` behind **Show all**; a commit that matched only in its message says so |
| Open it at the match | Double-click or ↵ (`open.trigger` can make it a single click). Commits open as a read-only diff, and a result at a revision (`at:`) as the file was then, read-only |
| See what changed since a revision | **Compare with now** in the preview of an `at:` result opens a diff of the file then against the file now. It's off when the file was deleted since, or is the same now |
| Open it beside the editor | ⌘↵. The panel stays open |
| Step through results later | F4 and ⇧F4. The status bar says "Opened from search · result 2 of 5"; click it to go back |
| Close the panel | Esc. The query and results are kept |

After you open a result the panel hides (`open.closeOnOpen`), except when opened to the side.

## Replace

<img src="images/mocks/Replace.png" alt="The Replace row, with each match shown struck out and replaced" width="900">

**⇄** beside **.\*** (or ⌥⌘F, or Ctrl+H) opens the Replace row. Type the replacement, and each code match shows
struck out with its replacement after it, in the results and the preview; the row counts the matches and files.
**Replace all** (⌘↵) then changes every one of them, not just the loaded page, as one edit:

- It changes **code matches in current files** only, never commits, file names, definitions, or files at a revision
  (`at:`).
- The query needs **exactly one search term**; filters such as `file:`, `lang:` or `-word` are fine. `a OR b`
  can't be replaced, since each term would need its own replacement, and nor can a regex with `\n`, whose matches
  span lines: Replace edits one line at a time. A `struct:` template can't be replaced either: nothing yet says what
  its holes become.
- With a `/regex/` term, `$1` or `${name}` in the replacement inserts what a group matched. Otherwise the
  replacement goes in as typed.
- Over 10,000 matches, narrow the search first: a replace is all or nothing.
- A file edited since it was indexed is **skipped whole**, and the row names it, so no edit lands on a line that
  moved. If the matches changed since the preview, nothing is replaced and the new preview shows.
- The files are left **unsaved**: ⌘Z in any of them undoes the whole replace, and **Save them** saves them.

Esc closes the row, and the results show the search again.

## Keys

| Key | Does |
| --- | --- |
| ⌘P or your chosen key | Open search |
| ↑ ↓ | Move through suggestions, pinned and recent queries, or results |
| Tab | Insert the selected suggestion |
| ↵ / ⌘↵ | Open the result / open it to the side |
| ⌘. | Apply the first suggested fix |
| ⌥⌘F or Ctrl+H | Open or close the Replace row |
| ⌘↵ (in the Replace row) | Replace all |
| ? | Show the operator sheet (in an empty box) |
| ⇧⌫ | Remove the selected recent query, or unpin the selected pin (in an empty box) |
| ⌥W | Watch the selected pin for new commits, or stop (in an empty box) |
| F4 / ⇧F4 | Next / previous result, without reopening the panel |
| Esc | Close the repo menu or suggestions, then close the panel |

On Windows and Linux, ⌘ is Ctrl and ⌥ is Alt.

## Help

**Spelunk: Open Help** opens a guide with every operator, worked examples (each with a **Try** button), keys
and settings. In a narrow editor the operator table turns into one card per operator, its **Try** button beside the
name.
