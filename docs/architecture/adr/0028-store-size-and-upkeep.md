# ADR-0028: Store size and upkeep. One default, short slices, no setting

- Status: Accepted (2027-01-02). Built and on main: see Result.
- Issue: [#1424](https://github.com/mksglu/context-mode/issues/1424) (opt-in retention for the project `context.db`).
- Implementation record: [D-1424-UPKEEP-1](../DEVIATIONS.md) (files, causes, each case found in review). Module text: [02-store.md](../modules/02-store.md) §8.1. Code: `src/core/store/upkeep.ts`.
- Amends: ADR-0002 (decision Q7: age, live owner and size cap now also cover the journal's tool text, and the file gives its space back), ADR-0010 ("Content-store retention": the same rule, in short slices).
- Keeps: ADR-0008 (one OUTPUT_CAP), ADR-0009 (journal, state block, recall), ADR-0024 (tests by ADR area), ADR-0027 decision D1 (a short output reaches the agent whole), [NO-LOSSY-CUT.md](../NO-LOSSY-CUT.md), and the owner rules: no environment variable, no flag, no settings key; no TRUNCATE; the saving must not drop.

## Context

One user's `context.db` reached 1.2 GB in 22 days. Later reports name 6.4 GB with a 2.3 GB WAL file, and prompt hooks that ran out of time. The issue asks for an opt-in retention setting.

A store built with the old code showed four causes. Its counted text was 535 MB and its file 2791 MB.

1. **Dead index entries.** An FTS5 delete only adds an entry that says "deleted". The trigram index held 1166 MB for 214 MB of text.
2. **Free pages stay in the file.** `auto_vacuum` was never on, so no delete made the file shorter.
3. **The journal had no bound.** The 500 MB cap counted sources only. 402 MB of journal text was outside it.
4. **One long transaction.** All deletes ran in one write transaction. It held the lock for 3.9 to 5.9 s, and every hook of that time waited.

Only the third is about how much is kept. The other three are space and time that nobody gets anything for. So most of the fix deletes nothing.

## Decision

### D1. One default for every store and host, no setting

The rule below is the default and the only behaviour. There is no environment variable, flag or settings key for it. The MCP server runs it, and so do the in-process hosts (OpenCode, Pi), which had no retention before. It runs once per process and after each `ctx_purge`.

### D2. Sources go by the rule of before

A stored source goes 30 days after its last access. Then, while sources and their line units are over 500 MB, the source with the oldest access goes first, and no more go than the cap needs. Only sources of closed sessions go. Journal text never pushes a source out.

### D3. Over the cap, the oldest long tool text keeps its start and a note

While sources, line units and journal text together are over 500 MB, tool texts in the journal are shortened, the oldest first, and no more than the cap needs. This touches a text only when all of this is true:

- its row is a tool row (`cmd`, `toolerr`, `edit`, `index`);
- its session is closed;
- it is over 4096 B.

The text keeps its first 2048 characters, then one line: `[context-mode: the rest of this output is no longer stored, its size was N bytes]`. A text is never shortened twice, also when two servers run the job at once.

Two details for text that is not plain ASCII. A text of up to 8192 B with no more than 3072 characters stays whole, since its start is most of it. A text with a NUL in its start keeps its first 8192 B, because SQLite's text functions end at a NUL.

### D4. What stays whole

- Every journal row, with its key, path, counters and savings. The upkeep deletes no journal row.
- Every prompt and every decision, at any size and any age.
- Every tool text of 4096 B or less.
- Every text and every source of an open session. A session is open when a live host works in it, when this process serves it, or when it has a row since the oldest live server of the project started (in-process hosts write no owner file: a row in the last day). A session that is resumed while the job runs is open too.
- Under 500 MB, every journal text at any age. Age alone shortens nothing.

So recall, the state block and `ctx_search` answer as before. Recall never shows a row over its budget of 2048 B and ranks such a row by its first 2048 characters. The state block reads no tool text. `ctx_search` ranks sources; only `sort: "timeline"` shows the first line of a journal row, and it shows the note when that line was cut.

Two other rules can still delete a journal row, both unchanged: `ctx_purge`, which the user asks for, and the sweep of a whole project that has had no live server and no use for 14 days (ADR-0002).

### D5. Indexes and free pages give their space back

- **Indexes.** When the text of the sources deleted since the last merge is at least half of the text left, each FTS5 index is merged. A search gives the same rows and scores. A merge that the end of a session stopped goes on in the next session.
- **Free pages.** A new store has `auto_vacuum = INCREMENTAL`. Free pages go back to the disk once they are 32 MB and a quarter of the file. Below that the next writes use them again.

### D6. The one VACUUM of an old store

A store made before this decision needs one `VACUUM` to switch to `INCREMENTAL`. It holds the write lock for the whole file (9 to 14 s for 1.5 GB), so nobody may wait for it. It starts only when all of this is true:

1. the free pages are over the limits of D5;
2. no other server has the store (an in-process host cannot know this, so it never starts one);
3. there was no `ctx_*` reply for 20 s, and each reply starts that wait again;
4. the disk has three times the live size of the store free;
5. the last try was a day ago or more.

It runs in a child process. It ends at once, and the store is as it was, when a writer of this server waits, when another server starts, when a process with no owner file opens the store, when a hook must write what has no spool (a compaction, the resume hint, the labels of an offered option), when `ctx_doctor` heals the store, or when its own server ends, also by a signal. A store that did not get its `VACUUM` is asked again after a later reply.

### D7. Short slices after a reply, never in a hook

- The job runs on a worker thread after a `ctx_*` reply. No hook loads it, no reply waits for it, and it keeps no process alive.
- It is a list of slices, and each write slice is its own `BEGIN IMMEDIATE`. After a write slice the lock is free for as long as the slice held it. So a hook or another server waits for one slice at most. (The `VACUUM` of D6 is the one exception, and it ends for whoever waits.)
- The size of a slice is bounded: 4 MB of journal text, 128 KB of source text, 2000 free pages, or 250 index pages (one row that is larger is a slice of its own). A merge begins with 4 index pages and doubles; a slice of over 50 ms halves the next one.
- Checkpoints are PASSIVE only: they wait for no reader and no writer waits for them. A large WAL starts again from its first frame, and SQLite's `journal_size_limit` then cuts the `-wal` file to 16 MB. That is no TRUNCATE checkpoint and loses no frame.

These are bounds on size. A single source of 12 to 16 MB or a `ctx_purge` of 100 MB is still one transaction of seconds, as before.

### Constants

All of them are plain numbers in `src/core/contracts/constants.ts`. A test compares this table with the code.

| Constant | Value | Meaning |
|---|---|---|
| `RETENTION_IDLE_DAYS` | 30 | D2: days since the last access of a source |
| `RETENTION_SIZE_CAP_BYTES` | 524288000 | D2, D3: 500 MB of stored text per project |
| `UPKEEP_TEXT_MIN_BYTES` | 4096 | D3: a text up to this size stays whole |
| `UPKEEP_TEXT_KEEP` | 2048 | D3: characters that stay of a longer one |
| `UPKEEP_GONE_SHARE` | 2 | D5: deleted text times this is at least the text left: merge |
| `UPKEEP_FREE_MIN_BYTES` | 33554432 | D5: free pages in bytes |
| `UPKEEP_FREE_SHARE` | 4 | D5: free pages are at least 1 in this many |
| `UPKEEP_QUIET_MS` | 20000 | D6: time with no reply before a VACUUM |
| `UPKEEP_WATCH_MS` | 250 | D6: how often the VACUUM looks for what ends it |
| `UPKEEP_TEXT_SLICE_BYTES` | 4194304 | D7: journal text in one slice |
| `UPKEEP_SOURCE_SLICE_BYTES` | 131072 | D7: source text in one slice |
| `UPKEEP_ROW_COST` | 4096 | D7: bytes one row counts on top of its text |
| `UPKEEP_FREE_PAGES` | 2000 | D7: free pages in one slice |
| `UPKEEP_MERGE_PAGES` | 250 | D7: index pages in one merge slice, at most |
| `UPKEEP_MERGE_FIRST` | 4 | D7: index pages in the first merge slice |
| `UPKEEP_MERGE_MS` | 50 | D7: a slower merge slice halves the next one |
| `UPKEEP_FEW_UNITS` | 10000 | D7: a line-unit index this small is made again in one slice |
| `UPKEEP_WAL_FRAMES` | 4096 | D7: a WAL of this many frames is tried again |
| `UPKEEP_WAL_TRIES` | 5 | D7: how many times |
| `UPKEEP_WAL_BYTES` | 16777216 | D7: size of the `-wal` file afterwards |

## Relation to NO-LOSSY-CUT.md

That rule covers **replies**: a reply may be bounded only when the full content is stored first and the reply says how to get the rest. This decision does not touch any reply. The agent got the whole output, or a bounded reply with a pointer to the stored source, when the tool ran.

D3 is about **storage**, later: how long the journal keeps its own copy of an old output. Storage has to end somewhere, and sources already end by age and size (D2). D3 keeps the spirit of the rule: the cut is never silent. The row says that the rest is gone and how large it was, so an agent that reads it does not take the start for the whole. The price is real: `ctx_resume({seq})` of such a row gives the start and the note, and the rest cannot be read again. NO-LOSSY-CUT.md lists this cut.

## Options rejected

| Option | Why not |
|---|---|
| A setting (environment variable, flag, settings key), as the issue asks | Most users would never find it, and the default would stay broken. It breaks the owner rule. Three of the four causes are not a question of taste. |
| An age rule for journal text | It takes history from a user whose store is small. Under 500 MB there is no reason to take any. |
| Deleting old journal rows | They carry the savings, the counters and the history of the session, and they are small. |
| An empty text in place of the start | Recall ranks a long row by its start, so it gave other rows. |
| `wal_checkpoint(TRUNCATE)` | It waits for every reader, and the owner rule forbids it (D-NO-TRUNCATE-1). |
| A `VACUUM` of every store on start | It would hold the write lock for seconds while hooks and calls wait. |
| The upkeep in a hook | A hook has a budget of 15 ms of its own work (ADR-0019 D3). |

## Consequences

- The store stops growing with text nobody reads, and the file follows what is in it.
- A hook waits for some tens of milliseconds at most where it waited for seconds.
- Nobody has to know or set anything.
- An old tool output over 4096 B can lose its end, once its project holds over 500 MB.
- Journal rows and short texts have no bound, so a store still grows slowly.
- The sources of one session that is resumed for months have no bound either: a row stays while its session is open (PRD §4).

## Result (2027-01-02, measured on the repro store)

| | Before | After |
|---|---|---|
| `context.db` | 2791 MB | 1573 MB, same 6060 sources |
| Longest write lock of the upkeep | 3.9 to 5.9 s | 97 ms |
| UserPromptSubmit hook, warm | 618 ms | 365 ms |
| `ctx_search`, mean | 542 ms | 412 ms |

- 78 of 78 `ctx_search`, recall unit and state answers and 15 of 15 UserPromptSubmit answers were byte-identical before and after.
- The bytes the saving benchmark counts (`bench/fixtures`) did not change.

## Tests

Each decision has a describe block `ADR-0028 D<n>` (ADR-0024 decision 2). Most are in `tests/0002-store.test.mjs`. Those that need a built server, a hook, recall or the heal are in `tests/0007-mcp-server.test.mjs`, `tests/prd10-hooks-runtime.test.mjs`, `tests/0009-compaction-memory.test.mjs` and `tests/0010-doctor-upgrade.test.mjs`.
