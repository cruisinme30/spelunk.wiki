What autocomplete offers after each operator.

## 19 Values: every author for `author:`

<!-- screen:author-values -->
Screen id `author-values` · milestone M3

<a href="images/mocks/AuthorValues.png"><img src="images/mocks/AuthorValues.png" alt="Mock 19: Values: every author for author:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/author-values.png" alt="Built panel for author-values" width="900">

</details>

<!-- /screen -->

## 20 Values: time windows for `since:`

<!-- screen:since-values -->
Screen id `since-values` · milestone M2

<a href="images/mocks/SinceValues.png"><img src="images/mocks/SinceValues.png" alt="Mock 20: Values: time windows for since:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/since-values.png" alt="Built panel for since-values" width="900">

</details>

`until:` offers the same windows, each saying when it ends instead of when it starts: `2w` reads "More than 2 weeks
ago · Before Sat, Sep 19", with how many files haven't changed since, under the headings Calendar days, Hours ago and
Longer ago. Neither suggests dates; type one (`2026-09-30` or `2026-09`) and it's checked as you go.

<!-- /screen -->

## 21 Values: file types and folders for `f:`

<!-- screen:path-values -->
Screen id `path-values` · milestone M2

<a href="images/mocks/PathValues.png"><img src="images/mocks/PathValues.png" alt="Mock 21: Values: file types and folders for f:" width="900"></a>

<details><summary>The built panel</summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/path-values.png" alt="Built panel for path-values" width="900">

</details>

<!-- /screen -->

## 22 Values: `repo:`, `lang:`, `type:`, `kind:`, `case:`, `word:`, `count:`, `order:`, `is:`, `sym:`, `msg:`

<!-- screen:other-values -->
Screen id `other-values` · milestone M2

One board on the canvas, switched by its operator tweak. Each operator's values:

### `repo:`

<a href="images/mocks/OtherValues-repo.png"><img src="images/mocks/OtherValues-repo.png" alt="Mock 22: values for repo:" width="900"></a>

### `lang:`

<a href="images/mocks/OtherValues-lang.png"><img src="images/mocks/OtherValues-lang.png" alt="Mock 22: values for lang:" width="900"></a>

<details><summary>The built panel for <code>lang:</code></summary>

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/other-values.png" alt="Built panel for other-values" width="900">

</details>

### `type:`

<a href="images/mocks/OtherValues-type.png"><img src="images/mocks/OtherValues-type.png" alt="Mock 22: values for type:" width="900"></a>

### `kind:`

`kind:` offers its six kinds, each with what it covers.

<a href="images/mocks/OtherValues-kind.png"><img src="images/mocks/OtherValues-kind.png" alt="Mock 22: values for kind:" width="900"></a>

### `case:`

<a href="images/mocks/OtherValues-case.png"><img src="images/mocks/OtherValues-case.png" alt="Mock 22: values for case:" width="900"></a>

### `word:`

<a href="images/mocks/OtherValues-word.png"><img src="images/mocks/OtherValues-word.png" alt="Mock 22: values for word:" width="900"></a>

### `count:`

<a href="images/mocks/OtherValues-count.png"><img src="images/mocks/OtherValues-count.png" alt="Mock 22: values for count:" width="900"></a>

### `order:`

<a href="images/mocks/OtherValues-order.png"><img src="images/mocks/OtherValues-order.png" alt="Mock 22: values for order:" width="900"></a>

### `is:`

Each file state says how many files are in it now, and names the open and uncommitted ones; `test`, `generated` and
`vendored` say what counts instead. Outside Git, `changed` says "No Git repo".

<a href="images/mocks/OtherValues-is.png"><img src="images/mocks/OtherValues-is.png" alt="Mock 22: values for is:" width="900"></a>

### `owner:`

Each owner the open repos' CODEOWNERS files name, most files first, says whether it is a team, a person or an email,
how many files it owns and in which repos; `none` comes last, with how many files have no owner. What you type
narrows them, with or without the `@`. With no CODEOWNERS file open there is nothing to offer.

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/owner-values.png" alt="Built panel: values for owner:" width="900">

### `at:`

The open repos' tags come first, newest first, each with the day it was made and the repos that have it; then times
(`yesterday`, `2h`, `2w`, `6m`, `1y` …), each saying when it is: "Files as they were on Fri, Apr 10". What you type
narrows the tags anywhere in their name, and the times by how they start.

<img src="https://raw.githubusercontent.com/cruisinme30/spelunk/main/docs/dev/proof/past-revision-values.png" alt="Built panel: values for at:" width="900">

### `sym:`

<a href="images/mocks/OtherValues-sym.png"><img src="images/mocks/OtherValues-sym.png" alt="Mock 22: values for sym:" width="900"></a>

`ref:` offers the same definition names.

### `msg:`

<a href="images/mocks/OtherValues-msg.png"><img src="images/mocks/OtherValues-msg.png" alt="Mock 22: values for msg:" width="900"></a>

<!-- /screen -->
