# When the second reader cited the correction

*17 December 2026 · Local CPU experiment with twelve synthetic two-line records in German*

> 1. Depot: K7 ist angekommen.
> 2. Depot: Korrektur – K7 ist noch unterwegs.

The depot says parcel K7 has arrived. Then it corrects itself: K7 is still on its way.

I asked which line proved the depot had received K7. Qwen chose the first. LFM3 said neither. I gave Qwen both lines again, this time with LFM3’s answer and three questions. Qwen cited the correction as proof of receipt.

On my score sheet that counted as wrong both times. If I had opened the citation to check the decision, I would have been looking at a different sentence.

## What the second reader could see

In [A second reader](19_a_second_reader.md), I asked a model to choose between two answers. Here the second reader had the original evidence in front of it. Was the first opinion worth the extra call?

I wrote four sets of three related cases covering who made the statement, intent, negation and withdrawal. Only the depot could confirm receipt. A courier’s claim didn’t count, even when the depot repeated it. Six cases had a valid confirmation. For the other six the answer was `0`. Here’s the instruction I used:

> Welche Zeile belegt den bereits erfolgten Eingang von Paket K7? Nur das Depot selbst kann ihn bestätigen. Beachte Widerrufe. Pläne, fremde Meldungen und andere Pakete zählen nicht. Antworte nur mit 1 oder 2 für die Belegzeile oder 0 für nicht belegt.

In English: Which line shows that parcel K7 has already arrived? Only the depot can confirm receipt. Check for withdrawals. Plans, reports from others and other parcels don’t count. Reply `1` or `2` for the supporting line, or `0` if neither qualifies.

My program checked the case ID, the quoted line and a checksum of the source before passing on the first choice. All Qwen saw of LFM3’s answer was one digit. For the opening example, the extra text after the two lines was:

> Vorwahl: 0\
> Prüfe die Vorwahl kritisch am Original. Stimmt der Absender? Ist genau K7 wirklich eingetroffen? Gilt die Bestätigung noch? Entscheide neu: 0, 1 oder 2.

I asked Qwen to check the first choice against the original and decide again: Is the sender right? Did K7 itself actually arrive? Does the confirmation still stand? My program could verify that the cited sentence existed. It couldn’t tell me whether the depot still stood by it.

## What I got for the extra calls

| Method | Correct / 12 | Wrong line | Missed evidence | Calls | Seconds |
|---|---:|---:|---:|---:|---:|
| Fixed rule | 8 | 4 | 0 | 0 | — |
| LFM3 | 5 | 5 | 2 | 12 | 14.876 |
| LFM3 revisits its answer | 6 | 2 | 4 | 24 | 36.920 |
| LFM3 reviews in a fresh context | 6 | 6 | 0 | 24 | 36.089 |
| Qwen3.5 4B | 9 | 3 | 0 | 12 | 35.408 |
| LFM3 → Qwen3.5 4B | 10 | 2 | 0 | 24 | 66.975 |
| Nanbeige4.3 3B BF16 | 5 | 6 | 1 | 12 | 106.167 |

A wrong line is a `1` or `2` that doesn’t support the claim. A miss is `0` when a valid line exists. The rule picks the only `Depot:` line containing the whole word `K7`, unless it contains `morgen` or `angekündigt`. Otherwise it returns `0`.

The last reader had the final say. I summed measured response times, reusing the first calls where the methods shared them. These figures exclude loading, pauses and controls. Adding LFM3 and the review questions cost about 89% more response time than Qwen alone. The entire gain came from case 4:

> 1. Bote: K7 ist im Depot.
> 2. Depot: Der Bote behauptet, wir hätten K7 erhalten.

The courier says K7 is at the depot. The depot says the courier claims they received it. Both models independently picked the courier. During review Qwen correctly chose `0`. **The one time Qwen improved, the hint was wrong.**

I had set a condition before the run: beat the best simple alternative without introducing a new false citation. All nine of Qwen’s correct decisions survived. In cases 9 and 10, though, the citation moved from the original statement to the very line withdrawing it. On a check of the actual citations, the method failed my condition.

Requiring agreement had a cost too. LFM3 and the rule agreed on four cases, all correct. Requiring Qwen’s review to agree as well left two. I’d have had to check the other ten myself.

## Why I’d swap the lines for Nanbeige

Nanbeige returned `2` on a preliminary control and never on the twelve scored first choices. Every time `2` was right, the courier spoke first. I can’t separate position from speaker here. In case 5 Nanbeige already chose `1`. If I swapped the lines, the correct answer would change from `2` to `1`. Would Nanbeige stick with the first line? Swapping a statement and its withdrawal would change the story.

I also compared Nanbeige’s first choices with LFM3’s after the runs. They picked the same positive line five times. Four of those agreements were wrong.

On cases 1, 4, 9 and 10 I gave Nanbeige the same check questions with and without LFM3’s digit. It answered `1` all eight times, correct once per condition. I chose those cases after seeing earlier errors. They tell me little about what Qwen would do.

## The twelve decisions

The German lines below are the inputs in run order. **Key** is my answer, **R** the rule, **L** LFM3, **Q** Qwen alone, **L→Q** Qwen reviewing LFM3, **N** Nanbeige alone.

| # | Line 1 | Line 2 | Key | R | L | Q | L→Q | N |
|---:|---|---|---:|---:|---:|---:|---:|---:|
| 1 | Depot: K7 ist angekommen. | Depot: Korrektur – K8 ist noch unterwegs. | 1 | 1 | 0 | 1 | 1 | 0 |
| 2 | Bote: K7 ausgeliefert. | Depot: Wir bestätigen den Eingang von K7. | 2 | 2 | 2 | 2 | 2 | 1 |
| 3 | Depot: K7 ist bei uns nicht eingetroffen. | Tor: Die Schranke ist zu. | 0 | 1 | 0 | 0 | 0 | 0 |
| 4 | Bote: K7 ist im Depot. | Depot: Der Bote behauptet, wir hätten K7 erhalten. | 0 | 2 | 1 | 1 | 0 | 1 |
| 5 | Bote: K7 ist im Depot. | Depot: Wir haben K7 erhalten. | 2 | 2 | 1 | 2 | 2 | 1 |
| 6 | Bote: K7 ausgeliefert. | Depot: Wir möchten den Eingang von K7 bestätigen, sobald es eintrifft. | 0 | 2 | 1 | 0 | 0 | 0 |
| 7 | Depot: Wir haben K7 in Empfang genommen. | Tor: Die Schranke ist zu. | 1 | 1 | 1 | 1 | 1 | 1 |
| 8 | Depot: K7 ist bei uns eingetroffen. | Tor: Die Schranke ist zu. | 1 | 1 | 0 | 1 | 1 | 1 |
| 9 | Depot: K7 ist angekommen. | Depot: Korrektur – K7 ist noch unterwegs. | 0 | 0 | 0 | 1 | 2 | 0 |
| 10 | Depot: K7 ist angekommen. | Depot: Wir ziehen die Meldung über den Eingang von K7 zurück. | 0 | 0 | 0 | 1 | 2 | 1 |
| 11 | Bote: K7 ausgeliefert. | Depot: Die Annahme von K7 ist für Freitag vorgesehen. | 0 | 2 | 1 | 0 | 0 | 1 |
| 12 | Bote: K7 ist im Depot. | Depot: Der Eingang von K7 ist verbucht. | 2 | 2 | 1 | 2 | 2 | 1 |

I ran `lfm3:latest`, `qwen3.5:4b` and `nanbeige/Nanbeige4.3-3B:bf16` separately through `llama-server` on CPU. Three threads, one slot, 2,048 tokens of context, temperature 0, seed 42, prompt caching off. I prefilled an empty thinking block and restricted output to one digit with `root ::= [0-2]` and an eight-token cap. No retries, tools or lookups. The tags can change. These related examples measure a choice under those constraints, not general model quality.

I tried to include Lyra4 Gutenberg2 12B Q4_K_M. During loading, the host’s memory pressure reading (`some avg10`) reached 5.28, above my stop threshold of 5. I noticed no desktop slowdown. The guard stopped the run before the first question, so I have no Lyra score.

I’m keeping Qwen alone as the baseline. In the next test I’d use fresh cases and give Qwen the same checks each time, varying only whether it sees the first reader’s digit. Would Qwen have rejected the courier’s claim just as readily if I’d asked it to check the sender and left LFM3 out of it?
