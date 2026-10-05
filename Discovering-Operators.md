How you learn the language without leaving the box.

## 4 Empty box: recent queries + operator sheet

Screen id `empty-box` · milestone M2

<a href="images/mocks/EmptyState.png"><img src="images/mocks/EmptyState.png" alt="Mock 4: Empty box: recent queries + operator sheet" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/empty-box-recent-and-operators.png" alt="Built panel for empty-box" width="900">

</details>

## 5 Autocomplete: operators

Screen id `operator-suggestions` · milestone M2

<a href="images/mocks/OperatorSuggest.png"><img src="images/mocks/OperatorSuggest.png" alt="Mock 5: Autocomplete: operators" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/operator-suggestions.png" alt="Built panel for operator-suggestions" width="900">

</details>

## 6 Autocomplete: author values

Screen id `value-suggestions` · milestone M3

<a href="images/mocks/ValueSuggest.png"><img src="images/mocks/ValueSuggest.png" alt="Mock 6: Autocomplete: author values" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/value-suggestions.png" alt="Built panel for value-suggestions" width="900">

</details>

## 31 Pinned queries: star a recent query, name it, keep it on top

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
