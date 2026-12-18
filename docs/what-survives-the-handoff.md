# What survives a Hermes Kanban handoff?

In a synthetic literature search, five papers turn up. Two of them describe the same trial. If I ask an agent to write a report, I want that second sentence in the brief.

In one run the same agent profile checked for overlap and wrote the report. I archived the check. Four unrelated jobs later the writer could still see the warning. After the fifth, it was gone.

One reason I like a queue, as I wrote in [Chapter 04](04_multi_agent.md), is the pause it gives me between collecting material and writing about it. I might use that time to tidy up the board. What happens if I archive a finished check before the writer picks up the report?

## Two ways to get the same brief

I set up three tasks using the Kanban code from Hermes Agent v1.0.4. I linked the search (A) and the overlap check (B) to the report (C) as prerequisites. Each task had a different agent profile to start with.

Here are the complete summaries for the case where both researchers finished:

> A: The search returned five papers.
>
> B: P3 and P5 describe the same trial.

The Python example below supplies synthetic task and run records in an in-memory SQLite database. It calls the actual Hermes functions that update the queue, archive a task and assemble the text for the writer. I compared that text while C was still unclaimed. No dispatcher or language model ran.

| What happened to B | Status of C | Where B’s sentence appeared in C’s brief |
|---|---|---|
| Completed | `ready` | Parent task results |
| Archived after completion | `ready` | Absent |
| Still waiting to start | `todo` | Absent |
| Archived without starting | `ready` | Absent |

The two archived cases produced **byte-for-byte identical briefs**. A’s sentence was there in both. The database still linked C to A and B.

What I’d do next depends on which history I’m looking at. When I archived the completed check, I could still retrieve the warning from B’s run. When I archived the pending check, there was no run to read. I’d have to get the check done or leave the number of independent trials open.

## Where the two rules differ

The Kanban overview describes a task moving from `todo` to `ready` when all its parents are `done`.[1]
In v1.0.4, `archive_task()` changes the status and calls `recompute_ready()`, which accepts both `done` and `archived` for this dependency check.[3]

The gateway calls `build_worker_context()` when it prepares a claimed task.[5]
For the *Parent task results* section, that function calls `_ctx_parent_results()`, which skips a parent unless its current status is `done`.[3][4]
B’s summary was still in `task_runs`. The renderer had already skipped B by the time it would have looked up the summary.

I wouldn’t automatically put every archived result back in the report. I might have archived B because I’d found a mistake in the check. The writer needs to know whether I withdrew the finding or just tidied up the board.

## How the sentence got back in

I repeated the test with the checker also assigned to write the report. This time the warning was in the brief even after I archived B.

It was under `Recent work by @checker`.
The renderer includes the assignee’s five most recent completed runs on other tasks, with up to 200 characters from the first nonblank line of each summary.[3][4]
I added unrelated completed runs for that profile, all newer than B, and rendered the brief again.

| B’s status | Newer runs by the checker | Status of C | Where B’s sentence appeared |
|---|---:|---|---|
| `archived` | 0 | `ready` | Recent work |
| `archived` | 4 | `ready` | Recent work |
| `done` | 5 | `ready` | Parent task results |
| `archived` | 5 | `ready` | Absent |

The last two rows have exactly the same recent work. All five slots are full. Leaving B in `done` still gets the warning to the writer through the dependency link.

A test that assigned B and C to the same profile on a quiet board and looked for `P3` would have passed for the wrong reason.

## Would I give this report to a team?

If I want to finish in one sitting, I’d keep the draft with one agent.
Hermes can delegate the overlap check to a temporary subagent and return its summary to the same conversation.[1]
If the draft needs another pass, `/goal` lets a judge check progress against an objective across turns in that session.[2]
I’d rather give the judge a specific test than ask for another round of editing: *For every trial counted, can I see which papers report it?*

I’d use a board if I wanted to stop here, review the papers myself and leave the writing to someone else tomorrow. Before splitting up the work, I’d put one line in C:

> Use A for the paper count. Check B before counting independent trials. If B is missing or withdrawn, report the paper count only.

That line is my proposed instruction. It wasn’t in the test. I’d keep B in `done` until the writer has read it. For an archived check I’d want the run record and the reason for archiving it. A writer with access to the board could look beyond the brief. Whether an agent would actually do that is still open.

On A’s evidence I’d accept “the search returned five papers.” I’d send “five independent trials” straight back.

## Reproducing the comparison

I used Python 3.11.15 and SQLite 3.53.1 with the Hermes source at `3158e0779add50282a6fa69e16e4eb2a26a9a623`.[3][4]
The example needs that revision’s Python environment with `hermes_cli` importable. It uses internal functions, creates a fresh `:memory:` database for each comparison and never opens a live board. Run with assertions enabled.

<details>
<summary>Python replay and output</summary>

The rows follow the two tables in order. `parent` and `recent` identify the section containing the exact sentence. The byte comparison covers the entire string returned by `build_worker_context()`, including the headings.

```python
import sqlite3
import time
from hermes_cli import kanban_db as kb

papers = "The search returned five papers."
overlap = "P3 and P5 describe the same trial."
t = int(time.time()) - 10


def replay(checked, writer="writer", newer=0):
    db = sqlite3.connect(":memory:", isolation_level=None)
    db.row_factory = sqlite3.Row
    db.executescript(kb.SCHEMA_SQL)

    def task(key, title, role, status, note=None, end=t):
        db.execute(
            "INSERT INTO tasks(id,title,assignee,status,created_at,completed_at) "
            "VALUES(?,?,?,?,?,?)", (key, title, role, status, t - 2, end if note else None),
        )
        if note:
            db.execute(
                "INSERT INTO task_runs(task_id,profile,summary,status,outcome,started_at,ended_at) "
                "VALUES(?,?,?,'done','completed',?,?)", (key, role, note, end - 1, end),
            )

    task("A", "Search", "collector", "done", papers)
    task("B", "Check overlap", "checker", "done" if checked else "ready",
         overlap if checked else None)
    task("C", "Draft report", writer, "todo")
    db.executemany("INSERT INTO task_links VALUES(?, 'C')", [("A",), ("B",)])

    def snapshot():
        text = kb.build_worker_context(db, "C")
        assert set(kb.parent_ids(db, "C")) == {"A", "B"}
        assert papers in text
        stored = [r.summary for r in kb.list_runs(db, "B") if r.outcome == "completed"]
        assert stored == ([overlap] if checked else [])
        parents, _, history = text.partition("## Recent work by @")
        location = "recent" if overlap in history else "absent"
        if overlap in parents:
            location = "parent"
        return kb.get_task(db, "C").status, location, text

    kb.recompute_ready(db)
    for i in range(newer):
        task(f"X{i}", "Other work", "checker", "done", "Unrelated.", t + i + 1)
    before = snapshot()
    if not kb.archive_task(db, "B"):
        raise RuntimeError("Archive failed")
    assert kb.get_task(db, "B").status == "archived"
    after = snapshot()
    db.close()
    return before, after


completed, archived = replay(True)
pending, unchecked = replay(False)
_, shared = replay(True, "checker")
_, four = replay(True, "checker", 4)
kept, five = replay(True, "checker", 5)
assert archived[2].encode() == unchecked[2].encode()
rows = (completed, archived, pending, unchecked, shared, four, kept, five)
for status, location, _ in rows:
    print(status, location)
```

```text
ready parent
ready absent
todo absent
ready absent
ready recent
ready recent
ready parent
ready absent
```

</details>

## Sources

[1] https://hermesagent.com/docs/user-guide/features/kanban — Hermes Agent: Kanban (Multi-Agent Board)

[2] https://hermesagent.com/docs/user-guide/features/goals — Hermes Agent: Persistent Goals

[3] https://github.com/NousResearch/hermes-agent/blob/3158e0779add50282a6fa69e16e4eb2a26a9a623/hermes_cli/kanban_db.py — Hermes Agent v1.0.4: kanban_db.py

[4] https://github.com/NousResearch/hermes-agent/blob/3158e0779add50282a6fa69e16e4eb2a26a9a623/hermes_cli/kanban_db_context.py — Hermes Agent v1.0.4: kanban_db_context.py

[5] https://github.com/NousResearch/hermes-agent/blob/3158e0779add50282a6fa69e16e4eb2a26a9a623/gateway/session_kanban.py — Hermes Agent v1.0.4: session_kanban.py
