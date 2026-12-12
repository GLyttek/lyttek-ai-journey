# 17 — One minute early

*28 November 2026 · Two local experiments with synthetic records. No live alerts or response actions.*

I wanted to know whether a model could tell me which log entries supported its conclusion. For one of the tests I chose a question I could settle by looking at a clock.

Here is the pair I used, translated from German. The claim stayed the same: **V10 started after approval.**

| Entry | First version | Second version |
|---|---|---|
| E41 | V10 started at 08:16 UTC | V10 started at 08:14 UTC |
| E18 | V10 approved at 08:15 UTC | V10 approved at 08:15 UTC |
| E63 | V11 approved at 08:11 UTC | V11 approved at 08:11 UTC |

Both models said yes in both versions. In the first, Phi-3.5 Mini Instruct also cited the approval for V11. Ternary Bonsai 8B used only E41 and E18 in both. In the second, both cited exactly E41 and E18 and put 08:14 after 08:15. Checking for the exact set of IDs would have let both wrong answers through.

## What the two records can tell me

I used six pairs like this, changing one entry at a time. Each model saw all twelve cases once. I constrained the JSON format and allowed three verdicts: supported, contradicted or unresolved. The grammar didn't tell the models which IDs existed. With the case references fixed before the run, I counted the verdict separately from the evidence behind it.

| Model | Right verdict | Right verdict and exact evidence | Both sides of a pair fully right |
|---|---:|---:|---:|
| Phi-3.5 Mini Instruct | 7/12 | 4/12 | 0/6 |
| Ternary Bonsai 8B | 5/12 | 3/12 | 0/6 |

There were another twelve inputs per model about the currency of the records. Across both parts all 48 answers were complete and formally valid. In the two cases per model where I supplied an obsolete entry marked as current, both models answered consistently with the entry. Both were wrong against the actual state of the exercise. I had given them no way of knowing that.

I would put that defect on my side of the interface. In four other cases per model I left out the relevant entry entirely. Both models gave a definite answer in all four. That failure I can test for even when I have no access to a newer source.

## What lands on the work list

In a separate experiment I gave the time comparison to code. It looked up the approval for the same job, compared UTC minutes and kept any early start on the review list. A missing or revoked approval called for more evidence. The model could add a reason to look at a case, but couldn't cancel either result.

The wording matters at the boundary. The first experiment asked whether a start was *after* approval. The rule in the second flagged a start *before* approval. A start in the same recorded minute was allowed under that rule.

I ran the rule alone and with three kinds of model assistance on the same 18 new cases. Seven contained a reason to investigate, four lacked evidence and seven had no indication of trouble in the supplied records. In the short version Phi picked one of three routes. In the structured version the model also proposed evidence IDs and a next step. The host checked the IDs and controlled the actual handoff.

| Workflow | Reasons to investigate routed as such | Missing evidence requested | Quiet cases sent for review | Total work list |
|---|---:|---:|---:|---:|
| Rule alone | 2/7 | 2/4 | 0/7 | 4/18 |
| Rule + Phi, route only | 2/7 | 4/4 | 7/7 | 18/18 |
| Rule + Phi, structured | 2/7 | 3/4 | 1/7 | 9/18 |
| Rule + Bonsai, structured | 5/7 | 3/4 | 7/7 | 18/18 |

The work list includes requests for evidence and manual review of unusable suggestions. Seven quiet cases on the list does **not** mean seven incidents were declared. The [case-by-case scorecard](../field-notes/triage_scorecard.md) shows which route each case took.

Bonsai picked up three reasons to investigate that the rule missed. I'd want to see those suggestions. I'd also have to look at every case. The structured Phi workflow and the rule alone each got 11 routes right, but one left me nine items to check and the other left me four. Both caught just the two time violations.

I kept the time check. Before I let a model filter a work list, I'd want a second person to prepare cases I haven't seen, with many more uneventful records and a limit on how many I can review. Then I could count which cases I actually miss within that limit.

[Previous: The score I withdrew](16_the_score_i_withdrew.md) · [Next: When the source changes](18_when_the_source_changes.md)
