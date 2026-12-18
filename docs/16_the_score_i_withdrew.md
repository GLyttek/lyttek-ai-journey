# 16 — The score I withdrew

*September and October 2026 · Lab captures and synthetic cases. The results below come from my local records. The captures, run logs and individual reviews are private.*

In September my second attempt at classifying five network captures scored 100%. By then I'd used the answers to decide which facts to give the model. When I went back to the captures, I also had to correct one of those answers.

## Five captures, five repetitions

I wanted to know whether I could take a small set of observations from a packet capture and use them to decide who should look at it. I used `tshark` locally. I asked Jev to classify each capture using only the flags, counts and case ID I supplied. It never saw the packets. It answered four questions about each case: malicious activity, escalation, risk class and which queue should receive it.

In one capture a connection attempt ended with a reset. I had taken a relative sequence number as evidence that someone had injected the reset. On review, that interpretation fell apart. The trace supported a technical anomaly. It didn't establish intent.

By the second iteration I had also added flags that carried part of the decision I was asking Jev to make. With those flags, the same five cases scored 100%. I kept the result in the run history and withdrew it as evidence of how the system would handle a new case.

After correcting the reference and the extraction logic, I submitted the same five cases in five identical batches. Of the 100 individual answers, 95 matched the revised reference. All five disagreements came from the risk label on the same connection. Each time, Jev called it suspicious while declining security escalation and sending it to a different queue. Under the definitions in this test, those answers were incompatible.

I could have counted 76 of the 100 answers as eligible for automatic use under the individual thresholds. Once I required all four answers to clear their thresholds and make sense together, only 15 of 25 case presentations qualified. That's three of the same five cases on each pass. No live queue received anything.

A repeatable disagreement is quite useful when I'm debugging. It gives me one case to work on. Counting it five times doesn't tell me how common the problem is.

*December follow-up:* In [another test with Jev](../field-notes/jev_de.md) the case names themselves gave away the answers. I wrote that field note in German.

## What I would have handed to an analyst

In October I tried a different task. I asked a local Qwen3.8-27B (`UD-Q3_K_XL`, thinking off) to draft an assessment of synthetic evidence. For instance, a record could show a permission without showing that anyone had used it. An answer had to preserve that distinction.

In a first exercise, adding definitions and preparing some of the evidence in code took the central judgment from zero correct out of three to three out of three. I then allowed one revision per case. Only one of the three resulting drafts met the criteria for passing it on to a person. I had changed more than the prompt, so I can't assign the improvement to the instructions alone.

For a separate comparison I used three already familiar cases, in German and English, with no reference cards, a fixed selection or cards returned by a local search. Each combination ran once. I kept the original answers.

| Reference material | German: central judgment | English: central judgment | Complete drafts meeting the review criteria, both languages |
|---|---:|---:|---:|
| None | 2/3 | 1/3 | 0/6 |
| Fixed selection | 2/3 | 2/3 | 0/6 |
| Retrieved | 2/3 | 3/3 | 0/6 |

All 18 answers parsed as JSON. Twelve got the central judgment right. The stricter assessment also checked the supporting statements, use of sources and output requirements. In one English answer the model allowed for a legitimate explanation, as requested, then added incorrect descriptions of two event types. An analyst would have had to check the extra detail before relying on the draft. Six answers also exceeded the word limit.

The reviews used AI assistance and a written rubric. Zero out of 18 refers to that rubric applied to the unchanged drafts. I didn't give 18 reports to analysts and measure how much time they saved or lost.

I still want a local model for this work. If it points me to an inconsistency I might have missed, I can go back to the record. Giving it the power to keep a case off my desk would require a very different test.

[Previous: Questions That Survived](15_questions_that_survived.md) · [Next: One minute early](17_one_minute_early.md)
