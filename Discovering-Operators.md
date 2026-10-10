How you learn the language without leaving the box.

## 4 Empty box: recent queries + operator sheet

<!-- screen:empty-box -->
Screen id `empty-box` · milestone M2

<a href="images/mocks/EmptyState.png"><img src="images/mocks/EmptyState.png" alt="Mock 4: Empty box: recent queries + operator sheet" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/empty-box-recent-and-operators.png" alt="Built panel for empty-box" width="900">

</details>

<!-- /screen -->

## 5 Autocomplete: operators

<!-- screen:operator-suggestions -->
Screen id `operator-suggestions` · milestone M2

<a href="images/mocks/OperatorSuggest.png"><img src="images/mocks/OperatorSuggest.png" alt="Mock 5: Autocomplete: operators" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/operator-suggestions.png" alt="Built panel for operator-suggestions" width="900">

</details>

<!-- /screen -->

## 6 Autocomplete: author values

<!-- screen:value-suggestions -->
Screen id `value-suggestions` · milestone M3

<a href="images/mocks/ValueSuggest.png"><img src="images/mocks/ValueSuggest.png" alt="Mock 6: Autocomplete: author values" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/value-suggestions.png" alt="Built panel for value-suggestions" width="900">

</details>

<!-- /screen -->

## 31 Pinned queries: star a recent query, name it, keep it on top

<!-- screen:pinned-queries -->
Screen id `pinned-queries` · milestone 1.1

<a href="images/mocks/PinnedQueries.png"><img src="images/mocks/PinnedQueries.png" alt="Mock 31: Pinned queries: star a recent query, name it, keep it on top" width="900"></a>

The star on a recent query pins it under **Pinned**, above the recent queries, and opens a name field: type a name
and press ↵, or press Esc to leave it unnamed. A named pin shows its name, then the query. The pencil renames a pin;
the filled star, or ⇧⌫ on the selected row, unpins it. ↑ ↓ and ↵ go through the pins first, and a pinned query isn't
listed again under **Recent**.

Pins are kept in `spelunk.ui.pinnedQueries`, so they sync with your settings. A workspace that sets it in its own
settings shares those pins with everyone who opens it, and pinning there saves to the workspace.

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/pinned-queries.png" alt="Built panel for pinned-queries" width="900">

</details>

<!-- /screen -->

## 38 Query watches: a bell on a pinned history query; new matching commits get a count, a notification and a New tag

<!-- screen:query-watches -->
Screen id `query-watches` · milestone 1.2

<a href="images/mocks/QueryWatches.png"><img src="images/mocks/QueryWatches.png" alt="Mock 38: a watched pin with 2 new commits, and the notification" width="900"></a>

<a href="images/mocks/QueryWatches-results.png"><img src="images/mocks/QueryWatches-results.png" alt="Mock 38a: the watched query's results with its new commits tagged New" width="900"></a>

A pinned query that searches commits (it has `author:`, `msg:` or `type:commit`) gets a bell. Click it, or press ⌥W
on the selected pin, to watch the query: the bell stays lit, and whenever the history index takes in new commits (a
commit, pull or merge, checked every few seconds) the daemon runs the query over just those commits. If any match,
the pin counts them (**2 new**) and VS Code says so, naming the newest: **Show** runs the query, **Stop watching**
turns the bell off. When the query runs, by Show or from the empty box, the commits it found are tagged **New**,
and the count clears.

Only commits you haven't seen count: not your own (by the repo's `user.email`), not a repo's first read, and not the
older commits a branch switch brings back. A pin over current files gets a crossed-out bell that says why it can't be
watched. `spelunk.watch.notify` turns the notification off and keeps the count; the bell is saved as `watch: true` in
`spelunk.ui.pinnedQueries`, and the counts live in the workspace's state.

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/query-watches.png" alt="Built panel for query-watches: the empty box with a watched pin's count" width="900">

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/query-watches-results.png" alt="Built panel for query-watches: the watched query's new commits tagged New" width="900">

</details>

<!-- /screen -->
