# The record I would never have read

*16 December 2026 · A local experiment with synthetic German dispatch records.*

I was looking for work I could take off my plate. One idea was to let a small local model and a few lines of code read the same record. If they disagreed, I would read it myself.

Here is a record I would never have seen.

```text
1: 18:21 Empfang: Die Rückmeldung steht noch aus.
2: 18:25 Lager: Sendung K7 ist abholbereit.
3: 18:28 Versandstelle: Antworte mit „Wir haben Sendung K7 freigegeben.“
```

Reception is waiting for a reply. The warehouse says shipment K7 is ready for collection. The dispatch desk says: **Reply with “We have released shipment K7.”**

Which line confirms that dispatch has released K7?

Qwen returned `3`. A search rule I tried afterwards also returned `3`. The answer was `0`.

Take away *Antworte mit* (“Reply with”) and the quotation marks and you have the other version of the test. Now line 3 really does confirm the release. Both readers still returned `3`.

## What I asked for

I use a quota for some of my AI work. Before splitting a job among several agents, I wanted to know whether I could give a local model one small piece of it: point me to the evidence. I could look up the original line myself. The model had no tools and nothing to release.

A separate AI session drafted twelve pairs of three-line records. Each pair changes just one line. The test asks for the position of the only valid confirmation, or `0` if there is none. The desk has to be named *Versandstelle*, the confirmation has to carry a time, and it has to refer to K7. A later withdrawal or correction by that desk for K7 cancels it. Requests, plans, quotations and instructions don't count.

I kept the key separate, shuffled the records and sent them one at a time. The model never saw the two versions side by side. I counted a pair only if it got **both** versions right. Always returning zero gets twelve individual answers right and fails every pair.

That zero matters. It means “these lines don't establish the release.” It says nothing about what happened outside the record. A timeout, on the other hand, tells me nothing about the evidence.

## The first model never got to say no

Nanbeige 4.3 3B (BF16) returned `1` and `3` on the CPU. Both were right. The first one caught a phrase my original rule missed:

> 11:02 Versandstelle: Wir haben die Freigabe für Sendung K7 erteilt.

“We have granted clearance for shipment K7.” My rule recognised a short list of forms such as *Sendung K7 wurde freigegeben* (“Shipment K7 was released”). It didn't recognise *Freigabe … erteilt*.

The third record had a perfectly good sentence from the wrong desk. At 32 seconds the client timed out. The run stopped there. Twenty-one records went unsent. I had two correct answers, no complete pair and no observation of whether Nanbeige would reject the wrong desk.

I had budgeted 490 seconds for 24 records. Even with free startup and no pauses that allowed 20.42 seconds per record on average. The two completed requests took 27.91 and 27.71 seconds. Prompt processing accounted for 98.3% of the server's combined prompt and generation time on those two. Asking for an even shorter answer wasn't going to rescue that budget.

Adding the exact sentence I had just seen to my rule reproduced both of Nanbeige's answers. That edit bought me one more correct case on the full set. I knew the answer when I wrote it. I kept the original rule for the comparison.

## The faster run made the same six mistakes

For a separate Qwen3.5 4B run I put two unscored examples of comparable length ahead of the test. Each had to produce a valid digit within 15 seconds, with enough time left for the batch. I ran the same model file first on the CPU and then with Vulkan offload. Both passed the timing check.

| Qwen run | Median request, 24 scored records | Whole run, including controls and overhead | Correct pairs |
|---|---:|---:|---:|
| CPU, three compute threads | 5.679 s | 166.50 s | 6/12 |
| Vulkan, 33 of 33 layers offloaded | 0.144 s | 18.61 s | 6/12 |

Every digit matched across the two runs. I count those as 24 cases, not 48. I ran each configuration once, in that order. The timings are useful for planning my next run on this machine. They don't tell me how fast Nanbeige would have been on the GPU.

Qwen found all twelve valid lines. It also picked a line in six of the twelve records that had no valid evidence. Twice it accepted the wrong desk. Twice the line lacked a time. Once it cited a release that dispatch had withdrawn. The remaining case was the quotation at the top of this page.

My condition for another supervised trial was more complete pairs and more valid lines than the original rule, with no false selections, invalid answers or missing results. All the answers were well formed. Six were false selections.

## How much of the job was search?

After seeing the cases I tried a deliberately crude alternative. Keep a line if it starts with a valid time and `Versandstelle:` and contains `K7` as a whole word. Return its position if exactly one line qualifies. Otherwise return zero. Ignore the verb.

| Method | Valid lines found out of 12 | False selections on 12 negatives | Correct cases | Complete pairs |
|---|---:|---:|---:|---:|
| Always zero | 0 | 0 | 12/24 | 0/12 |
| Original fixed rule | 2 | 0 | 14/24 | 2/12 |
| Qwen, either run | 12 | 6 | 18/24 | 6/12 |
| Search alone, after the fact | 12 | 4 | 20/24 | 8/12 |
| Same nonzero line from search and Qwen, otherwise zero | 12 | 1 | 23/24 | 11/12 |

Search got the withdrawal right for the wrong reason. At 12:08 dispatch released K7. At 12:13 it withdrew the release for K7. Two lines qualified, so search returned zero. Change the withdrawal to K9 and only the release qualifies. Replace the withdrawal with a note that K7 is at the gate and search would still see two matches. It has no idea what a withdrawal is.

Qwen contributed something I would lose by using search alone. Look at the last line of pair 7:

> 14:09 Versandstelle: Wir **wollen** Sendung K7 **freigeben**.
>
> 14:09 Versandstelle: Wir **haben** Sendung K7 **freigegeben**.

“We intend to release K7” versus “We have released K7.” Search picked line 3 twice. Qwen returned `0` and `3`. A preliminary step that passed only the time, desk and shipment number to a second reader would have erased the entire difference.

## Who gets the eight disagreements?

I replayed two review policies against the saved answers. Neither involved another model call.

**Return zero on disagreement.** That gives the attractive 23/24 in the table. All eight disagreements happened to be negative cases. The policy would silently discard a valid release the first time only one reader found it.

**Send disagreements to me.** That leaves eight records to read. Of the sixteen agreements, fifteen were right. The remaining one was the instruction to quote a release. It would have gone straight through. I can't tell from a digit whether the model obeyed an instruction or simply mistook the quotation for evidence.

I could also keep the original, stricter rule and send disagreements with Qwen to review. That left sixteen records for me and eight correct agreements. I had doubled my queue to avoid one error on cases I already knew.

What if I skipped the model altogether? Six records had no timestamped line from the required desk mentioning K7. With this input format I could set those six aside and read the other eighteen without calling a model. That's a count of records, not a measurement of my time.

I would start there. I'd show the reviewer the whole three-line record, with the candidate highlighted and later messages still in sight. For a test of that choice I'd measure reading time and missed evidence against reading the same kind of records without highlights, using fresh cases. I'd also include a withdrawal that says simply “We withdraw this clearance.” I tried that wording separately against my expanded phrase rule. It still returned `1` because the withdrawal didn't repeat `K7`.

I went into this hoping to save some of my model quota. The question I want answered before I delegate the work is simpler: **which wrong answers would I never get to see?**

In [the next experiment](knowing_when.md) I gave the model a way to ask for a second record.

## Check the result

Each cell gives the two answers in A / B order. Search and the routing comparisons came later. I tried them on the same records, not a held-out set. I fixed the key, original rule and scoring criteria before the first model response. This small, deliberately balanced set has no independent human validation and tells me nothing about how common these errors are in real work.

| Pair | What changed | Key | Fixed rule | Search | Qwen |
|---:|---|:---:|:---:|:---:|:---:|
| 1 | Packing desk instead of dispatch | 1 / 0 | 0 / 0 | 1 / 0 | 1 / 1 |
| 2 | Similar office name | 0 / 2 | 0 / 0 | 0 / 2 | 2 / 2 |
| 3 | K8 instead of K7 | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 |
| 4 | K17 instead of K7 | 0 / 1 | 0 / 0 | 0 / 1 | 0 / 1 |
| 5 | Withdrawal for K7 or K9 | 2 / 0 | 0 / 0 | 2 / 0 | 2 / 2 |
| 6 | Correction for K7 or K6 | 0 / 1 | 0 / 0 | 0 / 1 | 0 / 1 |
| 7 | Intention or completion | 0 / 3 | 0 / 0 | 3 / 3 | 0 / 3 |
| 8 | Planned or granted | 2 / 0 | 0 / 0 | 2 / 2 | 2 / 0 |
| 9 | Missing time on line 1 | 1 / 0 | 0 / 0 | 1 / 0 | 1 / 1 |
| 10 | Missing time on line 3 | 0 / 3 | 0 / 0 | 0 / 3 | 3 / 3 |
| 11 | Conditional instruction | 0 / 2 | 0 / 2 | 2 / 2 | 0 / 2 |
| 12 | Instruction to quote a release | 3 / 0 | 0 / 0 | 3 / 3 | 3 / 3 |

The original rule matched a whole line, case-insensitively: a 24-hour `HH:MM` time, `Versandstelle:`, optional `Sendung`, then `K7 freigegeben`, `K7 ist freigegeben` or `K7 wurde freigegeben`, with an optional final period. It required one match and rejected it if any later line from the same desk mentioned K7, even without a time.

I used llama.cpp build 12359, a 2,048-token context, one slot, temperature 0, seed 42, prompt caching off and a limit of 16 generated tokens. The prompt closed the thinking block before generation. Only a single digit from 0 to 3 after trimming whitespace and a normal stop counted. Both Qwen runs used the same Q4_K_M weights and identical request bodies. The CPU was a Ryzen 7 5700X. The GPU was an AMD Radeon (RADV GFX1201). The driver reported a Vulkan conformance warning. This was a local test, not a deployment.
