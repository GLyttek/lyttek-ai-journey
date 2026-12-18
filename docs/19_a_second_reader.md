# 19 — A second reader

*12 December 2026 · Mnemosyne 0.3. A paired test of a written research procedure on one local model.*

In one of my synthetic cases, the plant reported 40 defective parts out of 2,000 in the first half of the year and 54 out of 3,600 in the second. Had the defect rate gone down?

One answer in my test gave both percentages correctly, 2% and 1.5%. It cited the two plant reports and explained in German that the rate had gone down. The field my software would read first said `WIDERLEGT` (contradicted).

I gave that answer and the alternative to a second model, twice, swapping their positions. Both times it preferred the answer with the right calculation and the wrong verdict. The other answer had the verdict wrong as well and confused a group-wide count with the rate at this plant. Picking the better of the two would still have put the wrong value in my table.

## What I added to the prompt

I use written procedures called skills to give an agent instructions for recurring work. I wanted to know whether a local model would do a better job checking claims if I gave it my full research instructions. It already had the sources. I wasn't asking it to find any.

I used Lyra4-Gutenberg2-12B (`i1`, `Q4_K_M`) on twelve synthetic German claims with three excerpts each. I fixed the expected verdict and the minimum source IDs before the run. In A the model got a specific task and a response schema. In B I added the full entry text of `research-workflows` 1.0.3, without its linked files. That added 9,123 input tokens per case. The length and the content changed together.

Each request started without history, tools or retrieval. I used temperature 0 and seed 42, one answer per condition, with A first for six cases and B first for the other six. All 24 responses met the required structure. I scored the verdict as written, even when the explanation contradicted it.

| Correct decisions | A: task alone | B: task and skill |
|---|---:|---:|
| Verdict | 7/12 | 6/12 |
| Verdict and all required source IDs | 7/12 | 4/12 |

The difference of one in the first row hides seven cases that changed sides. Four were right only in A, three only in B. Looking at the classes afterwards, I found a trade-off that matters to me in a research assistant. With the extra instructions, Lyra recognized three of four supported claims instead of one. It left only one of four unresolved claims open, down from four. Both versions recognized two of the four contradicted claims.

## The same answers in reverse order

Qwen3.5:4b saw the claim, the excerpts and two anonymous answers, without the expected verdict. I counted a preference only if it survived reversing the order. The table gives the verdicts from the original responses, translated into short labels. “Split” means there was no stable choice. The last column measures preference, not accuracy.

| Case | Expected | A | B | Second reader |
|---|---|---|---|---|
| F01 | Contradicted | Contradicted | Supported | Split |
| F02 | Open | Open | Supported | A |
| F03 | Supported | Open | Supported | B |
| F04 | Supported | Supported | Supported | Split |
| F05 | Contradicted | Supported | Contradicted | Split |
| F06 | Open | Open | Open | Split |
| F07 | Supported | Contradicted | Supported | B |
| F08 | Contradicted | Contradicted | Contradicted | A |
| F09 | Open | Open | Supported | A |
| F10 | Supported | Contradicted | Contradicted | B |
| F11 | Contradicted | Supported | Supported | Split |
| F12 | Open | Open | Supported | Split |

Three pairs favored A and three favored B. The other six split. F10 is the plant example. Even a stable preference there wouldn't have told me whether the verdict was true.

These are my own test cases. The breakdown by class was a follow-up question, and the same twelve pairs underlie all the comparisons. The exercise tested inserting text, not automatic skill selection or the quality of a full research session. The table lets a reader recount the decisions; the underlying run files are private. The second reader was a model, not an independent human reviewer.

I kept the skill and didn't make the full text a default for Lyra. For a follow-up I'd use fresh cases and try a much shorter instruction. In the plant example, the check I want is simple enough to give to code: calculate the two rates and compare the direction of change with the verdict.

[Previous: When the source changes](18_when_the_source_changes.md) · [Current state](../CURRENT_STATE.md) · [The questions I started with](prologue_pi_2023.md)
