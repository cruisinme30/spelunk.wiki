Each workspace root has two indexes, both built in-house on trigram posting lists
([ADR 0003](https://github.com/cruisinme30/spelunk/blob/main/docs/adr/0003-in-house-trigram-index.md), [ADR 0004](https://github.com/cruisinme30/spelunk/blob/main/docs/adr/0004-in-house-history-index.md)).

| Index | Package | Holds | Powers |
| --- | --- | --- | --- |
| Working tree | `daemon/internal/trigram` | Shards of file contents and paths | Text, `file:`, `language:`, `symbol:`, `kind:`, `ref:`, `type:file` |
| History | `daemon/internal/history` | Segments of commits: author, date, message, changed lines with their `+` or `-` | `author:`, `message:`, `type:commit`, `type:added`, `type:removed`, `since:`, `until:` |

```mermaid
flowchart TB
  subgraph Indexer["indexer (only writer)"]
    TW["Tree worker"] --> TS["New shard"]
    HW["History worker<br/>git log -p -U0, newest first"] --> HS["New segment"]
    SAVE["Saved file"] --> OV["Overlay shard<br/>masks old copies"]
    HEAD["HEAD poll"] --> HW
  end
  TS -- "publish in one step" --> SNAP["Published snapshot"]
  HS -- "publish in one step" --> SNAP
  OV --> SNAP
  SNAP --> ENG["Engines read"]
```

## Keeping it fresh

| Event | What happens |
| --- | --- |
| A file is saved | Re-read into a small overlay shard that masks its old copy, until the next build folds it in |
| A folder is created, copied in, renamed or deleted | The editor reports only the folder: the files now in it are read into the overlay, and the indexed files of a folder that is gone are masked |
| New commits | HEAD is polled; new commits become searchable within seconds, as a small segment that merges with the ones before it (at most 2,000 commits each), so a day of commits leaves a few segments, not one apiece |
| A folder becomes a Git repo, or stops being one | Noticed at the next HEAD poll: history is read or turned off, and the files are rebuilt with or without `.gitignore` |
| Time passes | Each update drops commits made before the `index.historyDepth` window, which moves on with the clock |
| First build of history | Read newest first; a 200-commit segment is searchable within a second, later ones hold 2,000 |
| Next window opens | Indexes saved under `index.location` give results at once. One saved by a version with another format, or under another `index.historyDepth` or `index.exclude`, is read again from scratch, once |

## Matching

The history engine reuses the working tree's line matcher (`trigram.LineFinder`), so a term, a regex and case
rules mean the same thing on current files and on commits. Regexes are RE2: linear time, no query can hang the daemon.

---

**Next:** [[Protocol]]: the messages between the processes.
