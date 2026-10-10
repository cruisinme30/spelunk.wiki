A query is words and operators. Results update as you type.

## Words

| Write | Matches |
| --- | --- |
| `retry policy` | Files that contain **both** words, anywhere in the file or its name |
| `usrsvc` | Also file names that have its letters in order, like `UserService.ts` (see [Fuzzy file names](#fuzzy-file-names)) |
| `"read timeout"` | The exact phrase, spaces included |
| `/Retry(Policy\|Config)/` | A regular expression (RE2: no backreferences or lookaround) |
| `/except TransientError:\n\s*delay/` | A regex with `\n` in it: matches across lines (see [Regexes across lines](#regexes-across-lines)) |
| `struct:"backoff(:[call], tries=:[n])"` | Code shaped like the template, however it is laid out (see [Code by its shape](#code-by-its-shape)) |

Matching ignores case unless you add `case:yes`, press **Aa**, or turn on the Case Sensitive setting; `case:smart`
matches case only when the query has a capital letter. A word also
matches inside longer words (`retry` finds `retryCount`) unless you add `word:yes`, press **ab**, or turn on the Whole
Word setting.

### Regexes across lines

A regex matches one line at a time, as in ripgrep, so `\s` and `[^x]` never run onto the next line. A regex with
`\n` in it (or `\x0a`) is the exception, as in VS Code's search: it is matched against the whole file, so
`/except TransientError:\n\s*delay/` finds an `except` whose next line sets a delay. `^` and `$` still mean the start
and end of a line, and lines that end in `\r\n` match the same as ones that end in `\n`. Each match is one result on
the line it starts, showing every line it spans (up to ten, then "14 more lines, to line 25"); matches that share a
line, or another term's match on one of its lines, join it. The preview marks the whole match and opening it selects
all of it.

It works in current files only: a commit search matches each changed line on its own, so such a regex warns there,
and Replace can't change a match across lines.

### Smart case

With `case:smart`, or the Case Sensitive setting on `smart`, case matches only when what you search for has a capital
letter: `retry` finds `retry`, `Retry` and `RETRY`, but `RetryPolicy` finds only `RetryPolicy`. As in ripgrep's
`--smart-case`, only the text terms and the values of `symbol:`, `ref:` and `message:` count, not filters such as `file:` or
`repo:`. In a regex only literal letters count, so `/\W+retry/`, `/\p{Lu}/`, `/[A-Z]/` and letters after `(?i)` don't
make it match case. When smart case matches case, the panel says what that hid ("18 matches hidden by `case:smart` ·
Ignore case").

### Whole words

With `word:yes`, a word, phrase or regex matches only where it is a whole word: `retry` finds `retry()` and
`(retry)` but not `retryCount`, `autoretry` or `retry_policy`. Letters, digits and `_` make up words, in any
language. As in VS Code, an end of the term that is itself punctuation needs no boundary, so `word:yes foo.` finds
`foo.bar` and `word:yes ->` finds `a->b`. It applies to the words of the query wherever they match: code lines, file
names, and a commit's changed lines and message. Operator values such as `file:`, `symbol:` and `message:` are not
affected.

### Fuzzy file names

A word also finds file names that have its letters in order, as VS Code's Quick Open does: `usrsvc` finds
`UserService.ts`, `rtrypol` finds `retry_policy.py`, and `cfg` finds `config.py`. The first letter must start a word
of the name (the name's start, after `_`, `-` or `.`, a capital after a lower-case letter, or a digit after a letter),
so letters scattered through unrelated names don't match. A word without a `/` matches the file's name; one with a
`/` matches the whole path, so `pay/rtry` finds `payments/retry_policy.py`. The matched letters are highlighted, and
in best-match order such a name comes after the names that contain the word, best fuzzy match first.

Only file names match this way: code lines still need the exact text. A `"phrase"`, a `/regex/`, a `-word` and any
word under `word:yes` match exactly, and `case:yes` (or smart case) makes the letters match case.

### Definitions and uses

`symbol:` finds where things are defined; `kind:` keeps one kind of definition. The kinds are what Spelunk's
per-language rules tell apart: `function` (top-level functions, and functions assigned to a name), `method` (functions
inside a class, struct or interface), `class` (classes, and structs, enums and objects in languages that call them
classes), `interface` (interfaces, traits and protocols), `type` (type aliases, and structs, enums and unions in Go,
Rust and C) and `other` (Ruby modules). `kind:` returns definitions on its own too, so `kind:class file:models/` lists
the classes under `models/`, and `-kind:method` leaves methods out. When `kind:` hides definitions the panel says how
many, with **Show every kind**.

`ref:RetryPolicy` finds the lines that use a name: it matches `RetryPolicy` as a whole word, whatever `word:` says,
and leaves out the lines that define it, so `class RetryPolicy:` is not a result but `RetryPolicy(max_attempts=3)` is.
It matches by name, not by meaning, unlike VS Code's Find All References: a different `RetryPolicy` in another repo
counts too, and so does the name in a comment or a string.

## Logic

| Write | Means |
| --- | --- |
| `a b` or `a AND b` | Both must match |
| `a OR b` | Either matches |
| `( … )` | Group terms |
| `-word`, `-"phrase"`, `-file:vendor/` | Exclude a word, a phrase, or anything an operator matches |
| `NOT word`, `NOT file:vendor/` | The same as `-`, spelled as GitHub and Sourcegraph do |

**AND binds tighter than OR:** `a b OR c` means `(a b) OR c`. Use parentheses whenever you mix them. A pipe inside a
plain word is just a character, and lowercase `and`, `or` and `not` are words to search for: `daemon|search` matches the text `daemon|search`, and the panel warns and offers
`daemon OR search` or `/daemon|search/` instead.

## Operators

Every operator has a full name and a one-letter short name; they mean the same thing. `lang:`, `sym:` and `msg:` also
still work, and so does `path:` for `file:`, as GitHub and Sourcegraph spell it. `content:` has no short name, since
`c:` is `case:`, and neither has `owner:`, `struct:` or `at:` (`a:` is `author:`).

| Full | Short | Takes | Example | Searches |
| --- | --- | --- | --- | --- |
| `file:` | `f:` | A regex on the path (`\.go$`) or a glob (`*.go`, `src/**/*.ts`) | `file:_test\.py$ timeout` | Both |
| `repo:` | `r:` | A regex (`^web`) or a glob (`web-*`) on the repo name | `repo:payments retry` | Both |
| `language:` | `l:` | A language or alias: `python`, `py`, `ts`, `golang` | `language:python retry` | Both |
| `since:` | `d:` | `today`, `yesterday`, a number + `min`, `h`, `d`, `w`, `m` (months), `y`, or a date: `2026-09-30` (from that day's midnight) or `2026-09` (from the 1st) | `since:2w timeout` | Both |
| `until:` | `u:` | `since:`'s values; keeps what is before the end of the day or month (`until:2026-09` is before October), or older than the length of time (`until:2w`) | `since:2026-09 until:2026-09 timeout` | Both |
| `type:` | `t:` | `file` (names only), `code` (lines only), `commit` (switches to history), or `added` or `removed` (history, only the lines commits added or removed) | `type:file retry` | Both |
| `symbol:` | `s:` | Part of a definition's name, or a `/regex/`; returns definitions only | `symbol:RetryPolicy` | Files only |
| `kind:` | `k:` | `function`, `method`, `class`, `interface`, `type` or `other`; returns definitions of that kind only | `kind:class symbol:Retry` | Files only |
| `ref:` | `x:` | A name, or a `"quoted name"`; returns the lines that use it as a whole word, without the lines that define it | `ref:RetryPolicy` | Files only |
| `content:` | | A word, a `"phrase"` or a `/regex/` matched in file text only, never in file names or commit messages | `content:retry` | Both |
| `struct:` | | A `"quoted template"`: code with `:[holes]`, matched by its shape in file text (see [Code by its shape](#code-by-its-shape)) | `struct:"backoff(:[call], tries=:[n])"` | Files only |
| `is:` | `i:` | `open` (open in an editor tab), `changed` (uncommitted: edited, added or staged), `test` (a test file), `generated` (written by a tool) or `vendored` (someone else's code, or a build's) | `RetryPolicy -is:generated -is:vendored` | Both (`test`, `generated`, `vendored`); files only (`open`, `changed`) |
| `owner:` | | An owner in the repo's CODEOWNERS file: a team (`@acme/payments-core`, or `payments-core` alone), a person (`@jane` or `jane`) or an email, matched whole and ignoring case; or `none`, for files no line gives an owner | `owner:payments-core retry` | Files only |
| `author:` | `a:` | Part of a name or email (`jane`, `@acme.dev`), or an exact name in quotes (`"Jane Doe"`, not compared with emails), after `.mailmap` | `author:jane timeout` | Commits only |
| `message:` | `m:` | Words, a `"phrase"` or a `/regex/` on the commit message | `message:"fix flaky"` | Commits only |
| `case:` | `c:` | `yes`, `no`, or `smart` (match case only when the query has a capital letter) | `case:yes RetryPolicy` | Both |
| `word:` | `w:` | `yes` (whole words only) or `no` (parts of words too) | `word:yes retry` | Both |
| `count:` | `n:` | A positive number (capped at 50,000), or `all` | `count:all retry` | Both |
| `order:` | `o:` | `best` (best match first, the default) or `path` (by repo, path and line) | `order:path retry` | Files only |
| `at:` | | A tag, branch or commit (`v1.0.0`, `main`, `3f9c2e1`, `HEAD~10`), or a time as `until:` takes it (`6m`, `2026-01-31`): the files as they were then (see [Past revisions](#past-revisions)) | `at:v1.0.0 retry_after` | Files only |

`type:`, `case:`, `word:`, `count:`, `order:` and `at:` apply to the whole query, so each may appear once, outside
parentheses, `OR`, `-` and `NOT`.

### Text only

A word matches file names as well as the text inside files. `content:retry` matches only the text: it lists the lines
that mention `retry` but not `retry.ts` as a file name, and in a commit search it matches the changed lines but not
the message. It is a word in every other way: it takes a `"phrase"` or a `/regex/`, counts for smart case, gets its
own highlight color, and `word:yes` applies to it. Its value is searched as written, so `content:"type:file"` finds
that text instead of reading it as an operator.

### Code by its shape

`struct:` takes a template: code with holes. `struct:"backoff(:[call], tries=:[n])"` finds every call of `backoff`
whose last argument is `tries=`, however it is laid out, so a call over three lines is found as well as one on a single
line. The template and each file are read as tokens by the file's language: words, punctuation, brackets and whole
strings.

- A hole, `:[name]`, takes any code whose brackets pair up, so `:[call]` takes `lambda: send(event.url, event.body)`
  whole, brackets and commas and all. It takes as little as it can: in `f(:[a], :[b])`, `:[a]` ends at the first
  comma outside brackets. It may take nothing, so `f(:[args])` finds `f()`.
- Inside the template's brackets a hole may run over lines; outside them it stays on the line where it starts, so
  `return :[x];` can't take the rest of a file without semicolons.
- Spaces and line breaks don't matter, except between two words: `foo(a,b)` finds `foo( a ,\n b )`, and `return x`
  doesn't find `returnx`. Punctuation written together stays together: `a == :[b]` doesn't find `a = = 1`.
- Code in comments and strings never matches, by each language's rules (Python's `#` and triple quotes, Go's raw
  strings, Rust's lifetimes, SQL's `--`, and so on); a hole may take a string or a comment whole. A file in no known
  language reads `"…"` as a string and has no comments.
- A name used twice must take the same code, spaces aside: `if :[x] == :[x]` finds a value compared with itself.
  `:[_]` takes anything and is never compared.
- A template's brackets needn't pair up (`if err != nil {` is a template), but it must start and end with code, and
  two holes need code between them, or the query says what's wrong.

Each match is one result on the line it starts, showing every line it spans like a [regex across
lines](#regexes-across-lines): the template's code is marked in the term's color and each hole's code in its own
paler, underlined color, and a chip under the result says what each hole took (`:[call] lambda: send(event.url,
event.body)`), its spaces squeezed and cut after 80 characters. Matches don't overlap, and a call inside another's hole
is part of it. `case:` applies to the template's words and strings; `word:yes` changes nothing, since words already
match whole. It never matches file names, works in current files only, and Replace can't change it.

### Past revisions

`at:` searches the files as they were at a revision instead of today's: `at:v1.0.0 retry_after` finds `retry_after`
in the code you released as v1.0.0, including in files deleted since. It takes a tag, a branch or a commit, in full or
in part (`3f9c2e1`), or one of those with `~` or `^` after it (`HEAD~10`), or a time as `until:` takes it: `at:6m` is
the newest commit made six months ago, `at:2026-01-31` the newest by the end of that day, on the first-parent line of
the branch you have checked out. A value that reads as a time is one, unless it's quoted: `at:"6m"` is a branch or tag
called `6m`. Each repo reads its own commit of that name; one
without it, or outside Git, is left out, and a note under the results says why ("v1.0.0 isn't a tag, branch or commit
in web-checkout").

Nothing is indexed ahead of time: the first search of a revision reads its files from Git (the ones the index would
hold: `index.exclude` and `index.maxFileSizeKB` apply) and keeps them in memory for the next search and for previewing
and opening its results, the two newest revisions at a time. Everything that searches current files works there: words, regexes, `file:`, `symbol:`, `kind:`,
`ref:`, `struct:`, `is:test`, best-match order, facets and context lines. Each result whose file was deleted since, or
changed since, says so, and the mode chip names the commit read and its date ("At v1.0.0 · 3f9c2e1 · 14 Mar 2026").
A result opens read-only as the file was, and **Compare with now** in its preview shows what changed since as a
diff.

`is:open`, `is:changed`, `since:`, `until:` and `owner:` describe files as they are now, or when they last changed,
which a past revision's files can't answer, so they're errors beside `at:`, each with a fix that removes it. `at:`
searches files, not commits, so a commit search can't have it, and Replace changes current files only.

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

`until:` is the other end of `since:`: `since:` keeps changes from when its value starts, `until:` keeps changes before
its value ends. A day or a month counts in full, so `until:2026-09-30` and `until:2026-09` both keep everything
before October 1, `until:yesterday` everything before today and `until:today` everything up to now. A length of
time ends where `since:` would start: `until:2w` keeps what is older than two weeks. Together they make a range:
`since:2026-09 until:2026-09` is September 2026. Dates and `today` are in your time zone, and a date that doesn't
exist (`2026-02-30`) is an error that offers the nearest real one. `is:test`, `is:generated` and `is:vendored` keep
commits' changes to those files too.

A test file is one in a `test/`, `tests/`, `__tests__/`, `spec/`, `e2e/` or `testdata/` folder, or one named the
way its language names tests: `client_test.go`, `test_client.py`, `client_test.py`, `conftest.py`,
`client.test.ts`, `client.spec.js`, `client_spec.rb`, `ClientTest.java`, `ClientTests.swift`. Outside Git nothing
is uncommitted, so `is:changed` matches no files.

A generated file is one a tool wrote: named like generated code (by default `*.pb.go`, `*_gen.go`, `*.gen.go`,
`*.gen.ts`, `*_pb2.py`, `*_pb2_grpc.py`, `*_pb2.pyi`, `*.min.js`, `*.min.css`; `spelunk.index.generatedSuffixes` sets
the endings), or with `@generated`, or `DO NOT EDIT` beside the
word "generated", in its first kilobyte, as Go's `Code generated … DO NOT EDIT.` and protoc's header put it. A
commit's files have no header to read, so in a commit search `is:generated` goes by the name alone. A vendored file
is one in a `vendor/`, `node_modules/`, `third_party/` or `dist/` folder, or the folders `spelunk.index.vendoredFolders`
names instead; `index.exclude` leaves the first two out of the index by default. These are the files best-match ranking puts last, so `-is:generated -is:vendored` keeps a search
or a replace to code people wrote, and a note under the results says how many matches each one left out.

### Owners

`owner:` asks each repo's CODEOWNERS file who owns a file, the way GitHub does: the first of `.github/CODEOWNERS`,
`CODEOWNERS` and `docs/CODEOWNERS` (or the places `spelunk.index.codeownersFiles` names) that exists counts, and the last line whose pattern matches the file decides. A file reached through a symlink doesn't count, since it could point outside the repo.
Patterns match like `.gitignore`'s: one with a slash at its start or in its middle matches from the repo root, one
without matches at any depth, one ending in `/` takes a folder's files at every depth, `docs/*` only the folder's own
files, and `**` spans folders. A line with a pattern and no owners leaves its files unowned, which `owner:none` finds.
Lines GitHub skips are skipped: `!` patterns, `[ ]` ranges, and owners that aren't a `@user`, an `@org/team` or an
email. A repo without a CODEOWNERS file matches no owner (so `-owner:@acme/platform` keeps all its files), and when no
open repo has one, or none names the owner you typed, the panel warns and offers the nearest owners. The file is read
again whenever you save it.

`symbol:`, `kind:`, `ref:`, `owner:`, `at:`, `is:open` and `is:changed` only work on current files, and `author:` and `message:` only
on history, so the panel flags `author:jane symbol:Foo` and offers to remove `symbol:Foo`. For the same reason both sides of an `OR` must search the
same thing: `author:jane OR file:x` is an error.

## Worked examples

| Find | Query |
| --- | --- |
| Tests Jane changed this month that mention a timeout | `author:jane since:30d file:_test\.py$ timeout` |
| Where `RetryPolicy` is defined | `symbol:RetryPolicy` |
| Every interface whose name has "Retry" | `kind:interface symbol:Retry` |
| Where `RetryPolicy` is used, not defined | `ref:RetryPolicy` |
| Retries outside the tests | `retry -is:test` |
| Rename `RetryPolicy` without touching generated or copied-in code | `RetryPolicy -is:generated -is:vendored` |
| Retries in the files the payments team owns | `retry owner:payments-core` |
| Files nobody owns yet | `type:file owner:none` |
| Lines that mention retry, without the files named after it | `content:retry` |
| Every call of `backoff`, however its arguments are laid out | `struct:"backoff(:[call], tries=:[n])"` |
| Where `retry_after` was used in the v1.0.0 release, deleted files included | `at:v1.0.0 retry_after` |
| TODOs in what you haven't committed yet | `is:changed TODO` |
| Python files with "retry" in the name | `type:file language:python retry` |
| Flaky-test fixes in the checkout repo | `message:"fix flaky" repo:web` |
| Timeouts outside vendored code, either spelling | `(timeout OR time_out) -file:vendor/` |
| Jane's Python test changes in six months, about timeouts or retries, outside vendor | `author:jane file:.*test\.py$ (timeout OR retry) -file:vendor/ since:6m` |

See every operator's value list on the [[Value Suggestions]] screens.
