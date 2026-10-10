What the panel does in each situation, and what you can do about it.

## As you type

- Each keystroke waits 120 ms (`typingDelayMs`), then cancels the previous search and starts a new one. Results from
  an older keystroke are never shown over newer ones.
- While you're still typing an operator or value, the results stay on the finished words. ↵ or Esc searches the word
  as typed.

## When the query has a mistake

The panel underlines the problem, says what's wrong, and offers a fix (⌘. applies the first). **The last good results
stay on screen**, under "Showing results for the last query that worked", until the query is fixed.

<img src="images/mocks/ParseError.png" alt="A query error with suggested fixes, over the last good results" width="900">

| You type | The panel says | Fix it offers |
| --- | --- | --- |
| `author:jane (timeout OR retry -f:vendor/` | Unclosed parenthesis | Closes it after the OR: `(timeout OR retry) -f:vendor/` |
| `a ) b` | Unmatched `)` | Remove it |
| `a () b` | Empty parentheses | Remove them |
| `a OR` | OR with nothing after it | Remove the OR |
| `a NOT` | NOT with nothing after it | Remove the NOT |
| `x "abc` / `x /abc` | Unclosed quote / regex | Close it |
| `sinse:6m timeout` | Unknown operator | The nearest one: `since:6m` |
| `wibble:x y` | Unknown operator, nothing close | Quote it: `"wibble:x"` |
| `since:6x`, `count:-1`, `lang:pyhton` | Bad value | A valid one: `since:30d`, `count:50`, `lang:python` |
| `since:2026-02-30`, `until:2026-13` | Not a date: February 2026 has 28 days; months go from 01 to 12 | The nearest date: `since:2026-02-28`, `until:2026-12` |
| `author:` | `author:` needs a value | |
| `author:/j.*/` | `author:` takes a name, not a regex | |
| `(case:yes a) OR b` | `case:` applies to the whole query | Move it out: `case:yes ((a) OR b)` |
| `case:yes a case:no` | Given twice | Remove the second |
| `author:jane OR f:x` | Both sides of OR must search the same thing (commits or files) | |
| `author:jane sym:Foo` | `sym:` searches current files, but this query searches commits | Remove `sym:Foo` |
| `sym:Retry kind:func` | Bad value for `kind:` | The nearest kind: `kind:function` |
| `ref:/Retry.*/` | `ref:` takes a name, not a regex | |
| `struct:retry` | `struct:` takes a template in quotes, as in `struct:"retry(:[args])"` | |
| `struct:":[fn](:[args])"`, `struct:"f(:[a]:[b])"` | A template can't start or end with a hole, and two holes need code between them | |
| `author:jane struct:"retry(:[a])"` | `struct:` searches current files, but this query searches commits | Remove it |
| `at:v1..v2 retry`, `at:HEAD:README.md retry` | `at:` takes a tag, branch or commit, or a time | |
| `at:v1.0.0 author:jane retry` | `at:` searches the files of one revision, but this query searches commits | Remove `at:v1.0.0` |
| `at:v1.0.0 since:30d retry`, `at:v1.0.0 is:open retry` | `since:` picks files by when they last changed (`is:` describes files as they are now), but `at:v1.0.0` searches the files as they were then | Remove it |
| `/Retry(/`, `f:a[b` | Invalid regular expression | |
| `-timeout`, `NOT timeout` | Nothing to search for: every term is excluded | |
| A query over 1,000 characters | Too long | |

## Warnings

Warnings don't stop the search; they flag something you probably didn't mean.

| You type | Warning | Fix it offers |
| --- | --- | --- |
| `daemon\|search` | The pipe is matched literally | `daemon OR search`, or `/daemon\|search/` |
| `since:30m` | `m` means months (warned above 12m) | `since:30min` |
| `since:2026-09 until:2026-08` | `until:` ends before `since:` starts, so nothing can match both | None |
| `type:commit /\d+/` | The regex has no 3-character literal, so every commit is scanned | None; add `author:`, `since:`, `until:` or `file:` to narrow it |
| `author:jane /except\n\s*raise/` | A regex with `\n` matches across lines only in current files; commits are searched one changed line at a time | None |

## When nothing is found

The panel says "No results" (or "No symbol is named …" for `symbol:`) and why:

- `case:yes` is on, so capital letters have to match;
- smart case matches case when the query has a capital letter;
- `word:yes` is on, so only whole words match;
- or filters hid results, listed below with their counts ("3 commits hidden by `-file:vendor/` · Show them");
- otherwise, try fewer terms.

`symbol:` with no match also offers to search the name as text, with how many matches that finds.

## While a repo is indexing

You can search at once. A repo still indexing returns what's indexed so far, and a banner says which repos are still
indexing. Recent history is searchable first: Git is read newest commit first.

<img src="images/mocks/NoResults.png" alt="No results yet, with an indexing banner" width="900">

## Keeping up with your edits

| You | Searchable within |
| --- | --- |
| Save, create or delete a file | About a second, without a rebuild |
| Commit, pull or merge | About 5 seconds (HEAD is checked every 5 s, or as often as `spelunk.index.commitCheckSeconds` says) |

## Folders, Git and files

| Situation | What happens |
| --- | --- |
| A folder isn't a Git repository | Files are searched; commit searches find nothing there, `since:` uses each file's modification time, and `at:` leaves it out with a note. The welcome page says "not a Git repository, so no history" |
| Git isn't installed | Same: files only |
| Several repos in the workspace | All are searched together; each result shows its repo. Scope with `repo:` or the repo menu |
| Nested repos, submodules | Indexed |
| Symlinks | A symlinked root is indexed where it points; symlinks inside a root are skipped |
| Files in `.gitignore` | Skipped, unless `index.includeIgnored` is on |
| `vendor/`, `node_modules/`, `*.min.js` | Skipped by default (`index.exclude`). History keeps their line counts, not their lines |
| Files over 1 MB, or binary | Skipped (`index.maxFileSizeKB`) |
| UTF-16 files, byte order marks, CR line endings | Searched as the editor shows them |
| History older than 2 years | Not indexed unless `index.historyDepth` is `all` |
| Merge commits | History follows first parents only, so a merge shows as one commit with its first-parent diff |

## Limits

| Limit | Value |
| --- | --- |
| Query length | 1,000 characters; a longer query is flagged as an error and not run |
| Results per page | 500 by default; `count:all`, or any larger number, is capped at 50,000 |
| Regular expressions | RE2: linear time, no backreferences or lookaround, so no query can hang the search |
| A match across lines | Shows its first line and up to 10 more, then where it ends; the preview shows up to 200 more |
| `at:` | A revision's files are read from Git the first time it is searched, which takes longer the bigger the repo, and kept for the next search: the two newest revisions at a time, in memory only |
| A `struct:` template | A result lists up to 80 characters of what each hole took. A template whose holes could split a line in very many ways stops trying in that file after a bounded amount of work (two million steps, and more for a bigger file), so no template can hold the search; the search goes on in other files, and its results are marked truncated |

## If something goes wrong

| Problem | What happens | What you can do |
| --- | --- | --- |
| The search process crashes | Restarted automatically, after a pause that starts at 200 ms and doubles each time up to 30 s, at most 3 times a minute. The panel shows "Search restarting…", then "Search stopped" if it keeps failing | Click **Restart** in the panel, or run **Spelunk: Restart Search** |
| A saved index is damaged | That repo is rebuilt; others keep working | Nothing |
| The disk is full | The new index is used for this session but not saved ("Index not saved") | Free space, then **Rebuild Index** |
| Anything else | Details are in the **Spelunk** output channel (View → Output) | **Spelunk: Rebuild Index** starts the index from scratch |

Indexes stay on your machine under `index.location`. Nothing is sent anywhere.
