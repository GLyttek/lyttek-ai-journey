# The comment that used to say “Thanks!”

*16 December 2026 · A local Python test with two synthetic pull request review comments.*

I wouldn't wake a coding agent for “Thanks!” A reviewer can go back to the same comment a few minutes later and add a sentence:

> Thanks! The CSV still drops the last row.

In one version of this test, the script read the new text and left the comment off the work list. It found an earlier decision under the same comment ID, so it never passed the second sentence to the classifier.

## Which part of the skill decides what gets read?

If I were writing a skill for pull request triage, I'd give a language model a fairly narrow job: tell me whether the reviewer is asking for a change or reporting a problem. I'd let a script collect the comments and build the work list for the coding agent. As soon as I let that script reuse previous answers, I'm also letting it decide which comments the model gets to read.

For comments on a pull request's diff, the GitHub Actions event `pull_request_review_comment` covers `created`, `edited` and `deleted` by default.[1]
GitHub's REST API lets an authorized caller change the `body` of an existing review comment by addressing it with its `comment_id`.[2]

A workflow that filters this event to `types: [created]` won't start on the edit.[1]
I wanted to check the other case, where the collector has already done its job.

## One item on each list

I used a table of fixed answers in place of the model. I wanted to see whether the work list could be wrong even if the classifier was right every time the script asked.

| Comment | Original | After the edit |
|---|---|---|
| A | Thanks! | Thanks! The CSV still drops the last row. |
| B | The preview cuts off the header. | My mistake. I had hidden the header. |

Only B needs attention at first. I then changed A, leaving both reports open, and finally withdrew B. Each scan reads both comments and builds the list from scratch. In the table, `A, B / 1` means both comments made the list and the script asked for just one fresh decision.

| Scan | Ask every time | Reuse by ID | Reuse by ID and exact text |
|---|---|---|---|
| First read | B / 2 | B / 2 | B / 2 |
| Read again | B / 2 | B / 0 | B / 0 |
| Edit A | A, B / 2 | B / 0 | A, B / 1 |
| Edit B | A / 2 | B / 0 | A / 1 |
| Read again | A / 2 | B / 0 | A / 0 |

On the last scan both versions with a cache gave me one item and needed no new decisions. One list sent me looking for a header the reviewer had hidden. The other sent me to the CSV export.

Across the five scans, checking the text took four lookups in the answer table instead of ten. Reusing the first answer for each ID took only two. It saved the two lookups that would have changed my list.

## Replaying the edits

This ran with Python 3.13.5. Each mode starts with an empty cache. `calls` counts reads from `follow_up`, so the test measures neither inference cost nor model accuracy.

```python
a0 = "Thanks!"
a1 = "Thanks! The CSV still drops the last row."
b0 = "The preview cuts off the header."
b1 = "My mistake. I had hidden the header."
follow_up = {a0: False, a1: True, b0: True, b1: False}

first = {"A": a0, "B": b0}
last = {"A": a1, "B": b1}
scans = [first, first, {"A": a1, "B": b0}, last, last]

def replay(mode, scans):
    cache = {}
    for comments in scans:
        queue, calls = [], 0
        for cid, body in comments.items():
            key = (cid, body) if mode == "text" else cid
            if mode == "off" or key not in cache:
                cache[key] = follow_up[body]
                calls += 1
            if cache[key]:
                queue.append(cid)
        yield f"{', '.join(queue)} / {calls}"

for mode in ("off", "id", "text"):
    print(mode, *replay(mode, scans), sep=" | ")
```

As a separate check, I gave the uncached version the original snapshot in place of the final one. `list(replay("off", [first]))` returned `['B / 2']`. With `[last]` it returned `['A / 2']`. If the collector is still handing me the old text, I can pay for a fresh decision every time and keep getting B.

## What I'd keep with the answer

I'd be quite happy to use the comment ID as a database key. Within one repository I could keep a single row per comment, store a fingerprint of the input alongside the answer and compare it on every read. That would let me replace the row on an edit without keeping every version of the conversation.

The text was the entire input to this classifier. If I ask whether the latest commit fixes the reported problem, the commit under review has to be part of the comparison too. A changed instruction for what counts as a problem would also invalidate the old answer.

For an acceptance test I'd ask the script to account for the comments it left out. I'd compare the fingerprint of the text it fetched with the one stored when it made the decision. On the scan where the ID-only version missed the edit to A, the first would belong to a report about a missing CSV row and the second to “Thanks!” Both would carry the same comment ID.

## Sources

[1] https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows — GitHub Actions: Events that trigger workflows

[2] https://docs.github.com/en/rest/pulls/comments — GitHub REST API: Pull request review comments
