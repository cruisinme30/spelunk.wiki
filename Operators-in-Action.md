Each operator family on real results.

## 7 AND / OR / ( ) / - / `since:` in history

Screen id `boolean-history` · milestone M3

<a href="images/mocks/BooleanLogic.png"><img src="images/mocks/BooleanLogic.png" alt="Mock 7: AND / OR / ( ) / - / since: in history" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/boolean-history.png" alt="Built panel for boolean-history" width="900">

</details>

## 8 `case:` + `/regex/` + `lang:`

Screen id `case-regex-language` · milestone M1

<a href="images/mocks/Matching.png"><img src="images/mocks/Matching.png" alt="Mock 8: case: + /regex/ + lang:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/case-regex-language-results.png" alt="Built panel for case-regex-language" width="900">

</details>

## 9 `sym:` definitions

Screen id `symbol-definitions` · milestone M4

<a href="images/mocks/Symbols.png"><img src="images/mocks/Symbols.png" alt="Mock 9: sym: definitions" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/symbol-definitions.png" alt="Built panel for symbol-definitions" width="900">

</details>

## 10 `since:` on current files

Screen id `since-on-files` · milestone M4

<a href="images/mocks/SinceWorkingTree.png"><img src="images/mocks/SinceWorkingTree.png" alt="Mock 10: since: on current files" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/since-on-files.png" alt="Built panel for since-on-files" width="900">

</details>

## 11 `msg:"phrase"` + `repo:` + `count:`

Screen id `message-repo-count` · milestone M3

<a href="images/mocks/MessageCount.png"><img src="images/mocks/MessageCount.png" alt="Mock 11: msg:"phrase" + repo: + count:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/message-repo-count.png" alt="Built panel for message-repo-count" width="900">

</details>

## 12 `type:file` + `lang:`

Screen id `file-names-only` · milestone M2

<a href="images/mocks/TypeFile.png"><img src="images/mocks/TypeFile.png" alt="Mock 12: type:file + lang:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/file-names-only.png" alt="Built panel for file-names-only" width="900">

</details>

## 23 Bare words match commit messages too

Screen id `words-in-messages` · milestone M3

<a href="images/mocks/MessageWords.png"><img src="images/mocks/MessageWords.png" alt="Mock 23: Bare words match commit messages too" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/words-in-messages.png" alt="Built panel for words-in-messages" width="900">

</details>

## 24 Best match first: definitions and names first, tests last

Screen id `ranked-results` · milestone 1.1

Results from current files come best match first: `http/retry.py` defines `retry` and is named after it, so it leads
both sections, and the tests sink to the bottom. Each section title says the order, and a badge says why a file moved:
**definition**, or **test**, **vendored** or **generated**, whose path reads dimmer. The design also boosts the file
open in the editor (**open**), which comes with `is:open`.

<a href="images/mocks/Ranking.png"><img src="images/mocks/Ranking.png" alt="Mock 24: Best match first: definitions and names first, tests last" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/ranked-results.png" alt="Built panel for ranked-results" width="900">

</details>

## 25 `order:path` keeps path order

Screen id `path-order` · milestone 1.1

`order:path`, or the `spelunk.order` setting, sorts by repo, then path, then line, as before ranking.

<a href="images/mocks/PathOrder.png"><img src="images/mocks/PathOrder.png" alt="Mock 25: order:path keeps path order" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/path-order.png" alt="Built panel for path-order" width="900">

</details>
