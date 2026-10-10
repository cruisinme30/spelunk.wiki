Narrow a search to some files: by path, repo, language, file state (open, uncommitted, tests, generated, vendored)
or CODEOWNERS owner. Each of these works on current files, and most also keep the commits that changed those files.

## `file:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `f:` | A regex on the path (`\.go$`) or a glob (`*.go`, `src/**/*.ts`) | Current files and commits | `file:_test\.py$ timeout` |

`path:` is the same operator, as GitHub and Sourcegraph spell it. A value with `*` is a glob (`src/**/*.ts`); anything
else is a regex on the path (`_test\.py$`). In a commit search `file:` keeps the commits that
changed a matching path, and the preview hides the other files until **Show all**.

<!-- screen:path-scoped-search -->
**Screen 2: `f:` path regex + text** · Screen id `path-scoped-search` · milestone M1

<a href="images/mocks/PathScoped.png"><img src="images/mocks/PathScoped.png" alt="Mock 2: f: path regex + text" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/path-scoped-results.png" alt="Built panel for path-scoped-search" width="900">

</details>

<!-- /screen -->

## `repo:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `r:` | A regex (`^web`) or a glob (`web-*`) on the repo name | Current files and commits | `repo:payments retry` |

The repo menu (**All repos · N**) and the repo facet write it anchored to the whole name, `repo:^api$`, so picking
`api` doesn't also search `payments-api`. See [Using the Panel](Using-the-Panel#while-you-type).

## `language:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `l:` | A language or alias: `python`, `py`, `ts`, `golang` | Current files and commits | `language:python retry` |

## Names only or code only

`type:file` returns file names only, and `type:code` code lines only. The other values of [`type:`](Commits-and-Time#type)
switch the search to commits.

<!-- screen:file-names-only -->
**Screen 12: `type:file` + `lang:`** · Screen id `file-names-only` · milestone M2

<a href="images/mocks/TypeFile.png"><img src="images/mocks/TypeFile.png" alt="Mock 12: type:file + lang:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/file-names-only.png" alt="Built panel for file-names-only" width="900">

</details>

<!-- /screen -->

## `is:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| `i:` | `open` (open in an editor tab), `changed` (uncommitted: edited, added or staged), `test` (a test file), `generated` (written by a tool) or `vendored` (someone else's code, or a build's) | Both (`test`, `generated`, `vendored`); files only (`open`, `changed`) | `RetryPolicy -is:generated -is:vendored` |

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

<!-- screen:test-files -->
**Screen 26: `is:test` keeps test files** · Screen id `test-files` · milestone 1.1

`is:test` keeps the test files, here the two that mention `retry`; `-is:test` leaves them out instead. `is:open`
keeps the files open in editor tabs and `is:changed` the ones with uncommitted changes.

<a href="images/mocks/TestFiles.png"><img src="images/mocks/TestFiles.png" alt="Mock 26: is:test keeps test files" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/test-files.png" alt="Built panel for test-files" width="900">

</details>

<!-- /screen -->

<!-- screen:generated-vendored -->
**Screen 37: `-is:generated` / `-is:vendored` leave tool-written and third-party files out** · Screen id `generated-vendored` · milestone 1.2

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

## `owner:`

| Short | Takes | Searches | Example |
| --- | --- | --- | --- |
| none | An owner in the repo's CODEOWNERS file: a team (`@acme/payments-core`, or `payments-core` alone), a person (`@jane` or `jane`) or an email, matched whole and ignoring case; or `none`, for files no line gives an owner | Current files only | `owner:payments-core retry` |

`owner:` asks each repo's CODEOWNERS file who owns a file, the way GitHub does: the first of `.github/CODEOWNERS`,
`CODEOWNERS` and `docs/CODEOWNERS` (or the places `spelunk.index.codeownersFiles` names) that exists counts, and the last line whose pattern matches the file decides. A file reached through a symlink doesn't count, since it could point outside the repo.
Patterns match like `.gitignore`'s: one with a slash at its start or in its middle matches from the repo root, one
without matches at any depth, one ending in `/` takes a folder's files at every depth, `docs/*` only the folder's own
files, and `**` spans folders. A line with a pattern and no owners leaves its files unowned, which `owner:none` finds.
Lines GitHub skips are skipped: `!` patterns, `[ ]` ranges, and owners that aren't a `@user`, an `@org/team` or an
email. A repo without a CODEOWNERS file matches no owner (so `-owner:@acme/platform` keeps all its files), and when no
open repo has one, or none names the owner you typed, the panel warns and offers the nearest owners. The file is read
again whenever you save it.

<!-- screen:owner-filter -->
**Screen 42: `owner:` keeps the files a team owns in CODEOWNERS** · Screen id `owner-filter` · milestone 1.2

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

---

**Next:** [[Definitions and code shape|Definitions and Code Shape]]: find where things are defined and used.
