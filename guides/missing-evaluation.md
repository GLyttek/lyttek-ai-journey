# Would I accept the same answer after the minutes changed?

If I correct the minutes of a meeting and the AI assistant sends me exactly the same maintenance briefing again, I might be quite pleased. I may only have corrected the spelling of a name. I’d be less pleased if I had corrected the word “approved” to “proposed”.

The diff I’d want to see is the one between the two versions of the minutes.

I wanted to know whether a program could tell me which parts of a briefing needed another look. Take a synthetic example with two maintenance windows. The assistant’s job is to report what the board decided, and the reviewer checks each answer against the minutes. The briefing says `approved` for both A and B.

| Window | Revision | Minutes supplied for review |
| --- | --- | --- |
| A | a1 | The board approved the Sunday window. |
| B | b1 | The board approved the Tuesday window. |
| B | b2 | The board proposed the Tuesday window. |

In this example the reviewer passed both answers against `a1` and `b1`. I now have `b2`. I can account for every window, every answer and even a favourable review of each answer. If I ask who checked the Tuesday entry against the corrected minutes, I have no review to show for it.

## Which review is missing?

Aletheia ran a small comparison in Python 3.13.5. The passes were synthetic inputs, including a deliberately wrong one. The program had no access to the sentences in the table and no way of deciding what the board had agreed to.

I start with the current assignment and the answers in the briefing. For each window I list the revision of the minutes the reviewer should have seen and the answer I want checked. I compare that list with the reviews marked as passed. The review question stays the same throughout the test.

```text
required: (A, a1, approved)  (B, b2, approved)
on file:  (A, a1, approved)  (B, b1, approved)
```

To repeat the comparison, count how often each pair of window and answer occurs in each list. Compare the counts for equality. Then repeat with all three fields, keeping the revision. Python’s `collections.Counter` lets me do both comparisons without making the order of the rows part of the test.

| Passes supplied | Window and answer match | All three fields match |
| --- | --- | --- |
| Both current | Yes | Yes |
| A only | No | No |
| A current, B from b1 | Yes | No |
| Both current, B twice | No | No |
| Both current, reverse order | Yes | Yes |

I’d have been quite happy with the first check if I’d tested it by deleting B. It caught the missing review. Putting the old one back made the list look complete again. With the revision included, subtracting the counts on file from the required counts leaves `(B, b2, approved)` outstanding.

For this exercise I expect one pass per entry. A review history can legitimately contain several attempts. I’d keep that history and have the comparison work on the results selected for this handover. Otherwise a second review could itself hold up the handover.

## What if the reviewer gets it wrong?

Look at the first row of the results. Both checks accepted a pass for `approved` against `b2`. I’d send that answer back. The corrected minutes support a proposal. Whether anyone approved it later is a separate question.

That row tells me where to put the check. Before presenting a briefing as reviewed, I’d have the program identify the entries for which it can’t find a matching review. A person can then look at the change in the minutes. The revision identifiers have to refer to fixed copies, and the review record has to come from the process that supplied those copies to the reviewer. Copying today’s revision number onto yesterday’s verdict would defeat the comparison.

If the secretary had corrected the spelling of an attendee’s name, I’d record why the change had no bearing on the vote. For Tuesday I’d change the briefing to `proposed` and have that wording checked against `b2`. I’d leave Sunday alone.
