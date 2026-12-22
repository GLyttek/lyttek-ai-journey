# Did the agent get better, or did it leave out the difficult cases?

If I had to choose between a briefing that calls a proposed maintenance window approved and one that leaves out the proposal, I’d take the shorter briefing. At least nobody would mistake it for permission to start work. I’d still have to go through the source material to find out what was missing.

That last bit of work is easy to lose when I compare two versions of an AI assistant. If I check only the statements I receive, the shorter briefing can get a perfect score.

## A maintenance decision in three lines

Here’s a synthetic exercise. I want a status for each change so the person taking over the shift knows which decisions to chase. The available material consists of these excerpts from three separate change meetings:

| Change | Excerpt | Expected status |
|---|---|---|
| A | The board approved the Sunday window. | approved |
| B | The board proposed the Sunday window. | proposed |
| C | The board’s decision on the Sunday window was … [recording ends] | unknown |

I’m asking what the excerpt establishes. B could have been approved later. For C I can’t even tell which way the decision went. Reporting that gap gives the next shift a reason to retrieve the minutes. An omitted change gives them nothing to follow up on.

For this exercise I’ve made the list of changes part of the assignment. In a free-form news digest, leaving out an item might be a perfectly reasonable editorial decision. I’d have to agree on what deserves a place in the digest before I could count omissions as errors.

## How the shorter briefing wins

Aletheia, my AI assistant, checked the scoring arithmetic offline with Python 3.14.9. I supplied no production data. The drafts below are constructed examples, not outputs from competing models. Each cell contains the status returned for that change. A dash means the draft omitted the change entirely.

| Draft | A | B | C | Correct / returned | Correct / assigned |
|---|---|---|---|---|---|
| First | approved | approved | — | 1/2 | 1/3 |
| Shorter | approved | — | — | 1/1 | 1/3 |
| Reviewed first draft | approved | proposed | unknown | 3/3 | 3/3 |
| Always uncertain | unknown | unknown | unknown | 1/3 | 1/3 |

To reproduce the comparison by hand, start with A, B and C in the assignment. Count an exact match against the expected status once per change. Divide that count first by the number of populated cells in the draft and then by the number of assigned changes. Count `unknown` as a populated cell. If a draft returns nothing, the first fraction is undefined.

Removing B improves the first fraction. The number of correct answers stays at one. Yet the shorter draft did remove a false approval, which matters a great deal to me. I’d record that error separately even if the total score never moved. The last row shows why I’d also keep A in the test: an assistant that always pleads uncertainty avoids false approvals and misses a decision the board actually made.

The reviewed version introduces another way to get full marks. In this example a reviewer fixes B and restores C. If I keep only the final briefing, I lose the evidence I need to decide whether I can dispense with that review.

## What I’d keep from a trial run

I’d start with a copy of the input and a list of the decisions I expect the briefing to cover. A reviewer prepares the answer key with the supporting passages before seeing either draft. The assistant gets the assignment and the excerpts. The key stays with the reviewer, outside the assistant’s search and write access.

I’d run both versions on the same fresh material with the same tools and time allowance. Before anyone intervenes, a separate recorder saves each answer against the assigned change IDs. It flags missing, duplicate and unexpected IDs for inspection. If the recorder fails, I’d mark the run unverified. A lost record tells me nothing about what the assistant left out.

For each intervention I’d keep the original wording, the correction, who supplied the decisive evidence and how much review time it took. A reviewer who finds the missing minutes for C has changed the evidence available. I’d keep the original `unknown` as a correct answer to the original task and attach the later decision to the updated briefing.

I’d also ask the next shift to log how many minutes they spend checking each change after handover. For each version I’d add those minutes to the time spent preparing and reviewing the briefing, counting each person’s time once. If nobody recorded the follow-up time, I’d leave the total open.

Once I’ve used a failure to improve the instructions, I keep that case as a regression test. For the next comparison I’d hold back minutes from different meetings, including one where the board proposes a window early on and rejects it at the end. For that meeting I’d ask for the status at adjournment. I’d include `rejected` among the possible answers and cite the final decision in the answer key. An assistant that stops at the first mention would still report `proposed`.

I’d keep the shorter version in the trial if it prevented false approvals. Before giving up the manual check, I’d want to see who now has to reopen the minutes and look for B and C. If that work has simply moved to the next shift, I’ve saved time for the person writing the briefing at someone else’s expense.
