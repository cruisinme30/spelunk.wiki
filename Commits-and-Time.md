Search Git history instead of today's files, narrow any search to a window of time, or search the code as it was
at a release.

## Files or commits

Every query searches **one** of two things:

| The query has… | It searches | Each result is | Text matches |
| --- | --- | --- | --- |
| No history operator | Current files | A file name, a code line, or a definition | File names and contents |
| `author:`, `message:` or `type:commit` | Git history, newest first | A commit, opened as a diff | The lines each commit added or removed, **or** its message |
| `type:added` or `type:removed` | Git history, newest first | A commit, opened as a diff | Only the lines each commit added (or removed), never its message |

So `author:jane timeout` finds Jane's commits that mention `timeout` in a changed line or in the message, not files
that mention it today. Each commit says where it matched ("in message · 3 hits in diff", "in message only"), and
`message:timeout` searches the message alone. `type:added retry_policy` answers "who introduced this?": only `+`
lines count, each commit says "3 hits in added lines", and its preview marks only those lines. `type:removed` asks
when something went away. A note counts the commits that matched only elsewhere ("1 commit for retry_policy hidden
by `type:added` · Search every changed line", which switches to `type:commit`). Operators
marked "Both" adapt: `file:` keeps commits that changed a matching path, and `since:` keeps commits made in the
window. On current files, `since:` uses each file's last commit, and a file with uncommitted edits counts as
changed now.

A Jupyter notebook's changes are its cells' source: a commit that only re-ran a notebook (new outputs and run
numbers) changed nothing a search sees, and a one-line edit counts as one line, shown in the preview under its cell
(**Cell 2 · Python**), numbered within it.

`symbol:`, `kind:`, `ref:`, `owner:`, `at:`, `is:open` and `is:changed` only work on current files, and `author:` and `message:` only
on history, so the panel flags `author:jane symbol:Foo` and offers to remove `symbol:Foo`. For the same reason both sides of an `OR` must search the
same thing: `author:jane OR file:x` is an error.

## `author:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `a:` | Part of a name or email (`jane`, `@acme.dev`), or an exact name in quotes (`"Jane Doe"`, not compared with emails), after `.mailmap` | Commits only | `author:jane timeout` |

<!-- screen:author-history -->
**Screen 3: `author:` + `f:` + text → commit diffs** · Screen id `author-history` · milestone M3

<a href="images/mocks/AuthorHistory.png"><img src="images/mocks/AuthorHistory.png" alt="Mock 3: author: + f: + text → commit diffs" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/author-history.png" alt="Built panel for author-history" width="900">

</details>

<!-- /screen -->

<!-- screen:test-history -->
**Screen 27: `author:` + `is:test` → the test changes in commits** · Screen id `test-history` · milestone 1.1

In a commit search `is:test` works like `file:`: Jane's commits that touched a test file, with the other files
hidden until **Show all**.

<a href="images/mocks/TestHistory.png"><img src="images/mocks/TestHistory.png" alt="Mock 27: author: + is:test → the test changes in commits" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/test-history.png" alt="Built panel for test-history" width="900">

</details>

<!-- /screen -->

## `message:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `msg:` | Words, a `"phrase"` or a `/regex/` on the commit message | Commits only | `message:"fix flaky"` |

Bare words match commit messages too, so `timeout` alone, in a commit search, finds commits that say it in their
message or in a changed line. `message:` matches the message only.

<!-- screen:words-in-messages -->
**Screen 23: Bare words match commit messages too** · Screen id `words-in-messages` · milestone M3

<a href="images/mocks/MessageWords.png"><img src="images/mocks/MessageWords.png" alt="Mock 23: Bare words match commit messages too" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/words-in-messages.png" alt="Built panel for words-in-messages" width="900">

</details>

<!-- /screen -->

<!-- screen:message-repo-count -->
**Screen 11: `msg:"phrase"` + `repo:` + `count:`** · Screen id `message-repo-count` · milestone M3

<a href="images/mocks/MessageCount.png"><img src="images/mocks/MessageCount.png" alt="Mock 11: msg:"phrase" + repo: + count:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/message-repo-count.png" alt="Built panel for message-repo-count" width="900">

</details>

<!-- /screen -->

## `type:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| none | `file` (names only), `code` (lines only), `commit` (switches to history), or `added` or `removed` (history, only the lines commits added or removed) | Current files and commits | `type:file retry` |

`type:commit` searches commits without naming an author or message. `type:added` and `type:removed` search only the
lines commits added or removed, never their messages: who introduced a line, and when it went away.

<!-- screen:added-removed-lines -->
**Screen 34: `type:added` finds the commits that added a line** · Screen id `added-removed-lines` · milestone 1.1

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

## `since:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| none | `today`, `yesterday`, a number + `min`, `h`, `d`, `w`, `m` (months), `y`, or a date: `2026-09-30` (from that day's midnight) or `2026-09` (from the 1st) | Current files and commits | `since:2w timeout` |

<!-- screen:since-on-files -->
**Screen 10: `since:` on current files** · Screen id `since-on-files` · milestone M4

<a href="images/mocks/SinceWorkingTree.png"><img src="images/mocks/SinceWorkingTree.png" alt="Mock 10: since: on current files" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/since-on-files.png" alt="Built panel for since-on-files" width="900">

</details>

<!-- /screen -->

## `until:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| none | `since:`'s values; keeps what is before the end of the day or month (`until:2026-09` is before October), or older than the length of time (`until:2w`) | Current files and commits | `since:2026-09 until:2026-09 timeout` |

`until:` is the other end of `since:`: `since:` keeps changes from when its value starts, `until:` keeps changes before
its value ends. A day or a month counts in full, so `until:2026-09-30` and `until:2026-09` both keep everything
before October 1, `until:yesterday` everything before today and `until:today` everything up to now. A length of
time ends where `since:` would start: `until:2w` keeps what is older than two weeks. Together they make a range:
`since:2026-09 until:2026-09` is September 2026. Dates and `today` are in your time zone, and a date that doesn't
exist (`2026-02-30`) is an error that offers the nearest real one. `is:test`, `is:generated` and `is:vendored` keep
commits' changes to those files too.

## `at:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| none | A tag, branch or commit (`v1.0.0`, `main`, `3f9c2e1`, `HEAD~10`), or a time as `until:` takes it (`6m`, `2026-01-31`): the files as they were then (see [Past revisions](Commits-and-Time#at)) | Current files only | `at:v1.0.0 retry_after` |

`at:` searches the files as they were at a revision instead of today's: `at:v1.0.0 retry_after` finds `retry_after`
in the code you released as v1.0.0, including in files deleted since. It takes a tag, a branch or a commit, in full or
in part (`3f9c2e1`), or one of those with `~` or `^` after it (`HEAD~10`), or a time as `until:` takes it: `at:6m` is
the newest commit made six months ago, `at:2026-01-31` the newest by the end of that day, on the first-parent line of
the branch you have checked out. A value that reads as a time is one, unless it's quoted: `at:"6m"` is a branch or tag
called `6m`. Each repo reads its own commit of that name; one
without it, or outside Git, is left out, and a note under the results says why ("v1.0.0 isn't a tag, branch or commit
in web-checkout").

Nothing is indexed ahead of time: the first search of a revision reads its files from Git, every open repo at once (the
ones the index would hold: `index.exclude` and `index.maxFileSizeKB` apply), and keeps them in memory for the next search and for previewing
and opening its results, the two newest revisions at a time. Everything that searches current files works there: words, regexes, `file:`, `symbol:`, `kind:`,
`ref:`, `struct:`, `is:test`, best-match order, facets and context lines. Each result whose file was deleted since, or
changed since, says so, and the mode chip names the commit read and its date ("At v1.0.0 · 3f9c2e1 · 14 Mar 2026").
A result opens read-only as the file was, and **Compare with now** in its preview shows what changed since as a
diff.

`is:open`, `is:changed`, `since:`, `until:` and `owner:` describe files as they are now, or when they last changed,
which a past revision's files can't answer, so they're errors beside `at:`, each with a fix that removes it. `at:`
searches files, not commits, so a commit search can't have it, and Replace changes current files only.

<!-- screen:past-revision -->
**Screen 41: `at:` searches the files as they were at a tag, branch, commit or time** · Screen id `past-revision` · milestone 1.2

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

---

**Next:** [[Results and ranking|Results and Ranking]]: how many results, in what order, and how to narrow them.
