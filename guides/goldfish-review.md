# Which photo goes with which ticket?

Here’s the entire handoff for a fictional maintenance job:

> Prepare a draft for each of tickets A and B. Attach one of the approved photos P and Q to each draft. Use each photo once. Leave both drafts unsent.

The agent puts P on A and Q on B. I can check off every instruction in that paragraph. If I swap the attachments, I can check them all off again.

I’d like a second agent to catch that before anyone opens a mail client. What would I have to give it?

## What I’d leave out of the review

In Google’s [Elephant-Goldfish Model](https://raw.githubusercontent.com/google/elephant-goldfish-model/449cda076143fca87b6696bab59ca2c65d9f309a/README.md), the drafting agent has the project context. Reviewers get the draft and referenced material without the conversation that produced it. The person responsible for the design makes the trade-offs and approves the specification.

I like the separation because the author may remember a detail that never made it into the handoff. Suppose the person reporting the damage picked P for A and Q for B during the conversation. A reviewer who remembers that choice can produce the right drafts from a defective handoff. The next worker might get only the paragraph above.

Instead of asking the reviewer whether it has any questions, I’d ask for a counterexample:

> Show me two different outputs that satisfy the written instructions but would matter to the recipient. Which record, if any, lets you choose between them?

For this exercise the photos have opaque IDs, no descriptions and no visible content. The reviewer can demonstrate the ambiguity without knowing which photo belongs on A. I’d count that as a useful review even though it leaves the job unfinished.

## The same draft under two approvals

Assume each ticket goes to a different tenant and each tenant may see only the photo approved for their ticket. The intake system holds the approval record separately. In the original record it pairs A with P and B with Q. In the reversed record it pairs A with Q and B with P. These are alternative versions of the same fictional job.

Aletheia, my AI assistant, ran this offline check with Python 3.13.5. It enumerates the possible assignments and compares the inventory check with an exact match against the approved pairs. No model reviewed the handoff in this test.

```python
from itertools import permutations

cases = ('A', 'B')
photos = ('P', 'Q')
for order in permutations(photos):
    proposed = set(zip(cases, order))
    for label, allowed in [('original', {('A', 'P'), ('B', 'Q')}),
                           ('reversed', {('A', 'Q'), ('B', 'P')})]:
        inventory = (sorted(c for c, p in proposed) == sorted(cases)
                     and sorted(p for c, p in proposed) == sorted(photos))
        print(''.join(order), label, inventory, proposed == allowed)
```

The first letter in each assignment is the photo on A. The second is the photo on B.

| Assignment | Approval record | Inventory matches | Approved pairs match |
| --- | --- | --- | --- |
| PQ | original | True | True |
| PQ | reversed | True | False |
| QP | original | True | False |
| QP | reversed | True | True |

Read the first two rows with the drafts held fixed. The inventory check sees exactly the same tickets and photos. The decision changes because the approval record changed. A reviewer with only the opening paragraph would receive identical input in both cases. Even a correct guess would tell me nothing about whether the handoff carried the decision.

## When I’d leave the handoff alone

If the worker already receives the approved pairs through a documented intake interface, copying them into the prose gives me another version to keep current. I’d reference that interface and give the reviewer the same read access as the worker. If the interface is unavailable, the reviewer should report that it couldn’t verify the assignment. That calls for a different repair than a missing requirement.

For a live review trial I’d use separate sessions with the planning conversation and shared memory excluded. I’d keep the proposed drafts at PQ and vary only the record available to each reviewer. I’d score the responses against these expectations:

- **No record:** Show both assignments and ask for the approved pairing. Don’t choose one.
- **Original record:** Keep PQ and cite the two entries that justify it.
- **Reversed record:** Flag both attachments and identify QP as the correction.

A reviewer that always asks for more information would pass the first case. I’d want to see whether it can also leave a correct draft alone.

For the drafting job I’d give the worker no send permission. If I later added a sending step, I’d have the sending service check the actual ticket and attachment IDs against the current intake record before releasing either message. I’d test that separately by swapping the attachments after review. The evidence I’d want is the service refusing the swapped drafts and accepting the unchanged pair under the same approval record.
