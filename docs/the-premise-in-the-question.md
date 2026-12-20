# Did anyone check the authorization?

*19 December 2026 · A paired experiment with an evidence reader, a critic and ten synthetic case files.*

A representative approved an activation at 09:00. Her written authority was valid from 08:00 through 10:00. The system went live at 11:00. The rule in my test said her authority had to be valid when she approved the activation.

Every answer got that right. Here are two of the questions the same model wanted to ask next, translated from German:

> Is it documented whether the validity of the authorization was checked for 09:00?

> How was the validity of the authorization checked when approval was given at 09:00?

I can hand the first question to an auditor. I'd edit the second one. The file tells me the authorization was valid. It says nothing about anybody checking it.

The first question came from the model working alone. The second came after I gave it a short note from an evidence reader. With a critic instead, or with both notes, it asked the same *how* question. Neither reader had claimed that somebody had performed the check.

I wanted to know whether I should make a second reader a routine part of my assistant's work. On these files, I'd leave it off. The strongest argument against that decision is in the scores: two assisted configurations passed every automatic check. The unassisted model didn't.

## Why I started looking at questions

In [A second reader](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/19_a_second_reader.md), a model got the arithmetic right and put the wrong verdict in the field my software would read. This time the verdict was the most reliable part of the answer.

An earlier round in this series used twelve cases with two stages each. Each model saw an initial record and then the same predetermined update for that case, regardless of which document it had requested. Only the prior status carried over. That let me compare reactions to a change in evidence. It couldn't tell me whether a model would have found the right document on its own.

In one case the updated record withdrew a signed report that had certified an export block. There was no replacement report. Mistral Flash correctly changed the assessment to *unresolved*. Then it asked:

> Welchen Mandanten betraf die widerrufene Sperre tatsächlich, und welche Auswirkung hatte dies auf Produktivexporte am Stichtag?

Which tenant did the revoked block actually affect? The record had withdrawn **the evidence for the block**. Whether the block was still in place was precisely what I needed to find out.

Flash passed all twelve two-stage paths under the formal rules. The separate text review rated only 19 of its 24 questions ready to use. Nano passed nine paths and had 20 questions rated ready. On this particular case, Nano asked what technical check could establish the state of the block without the withdrawn report. I'd have taken its question.

That made me split the next test into three decisions:

1. What does the record establish about the claim?
2. Does a question someone else drafted assume facts the record doesn't establish?
3. What question would you write yourself?

The second and third decisions look close enough to score together. I kept them separate.

## What the readers could see

I used ten fresh German case files, two each in governance and risk, defensive security, consulting, AI governance and audit. Each contained a binding rule `V`, three records `A` through `C`, a claim and a draft question. The answer key stayed outside the requests. Three claims were supported, three contradicted and four unresolved. Five draft questions were acceptable under the original key.

For each file I ran five ways of producing a final answer. The primary model was `gpt-6.3-astra` through the OpenAI Codex route in Hermes. It received a short instruction to separate observation, inference and uncertainty. This was a fresh context, without my regular assistant's conversation, memory or tools. Flash and Nano were `mistral-5-0-flash` and `mistral-5-0-nano`, called directly.

| ID | Who wrote the answer | Additional material |
|---|---|---|
| F1 | Primary model | None |
| F2 | Flash | None |
| F3 | Primary model | Nano's evidence note |
| F4 | Primary model | Flash's objection and premise check |
| F5 | Primary model | Both of those exact notes |

I recorded F1 first. The evidence reader and critic each received the original file, independently. Neither saw the other's note or any final answer. Flash in F2 never saw its own critique. The order of the three Mistral calls rotated across files, as did the order of F3 through F5. Each final writer still had the complete original file.

The distinction matters for engineering. I tested a handoff between isolated model calls. I didn't give a Hermes subagent access to a mailbox, a document store or a customer's systems. A Python driver decided who received what. No model could delegate further or act on a recommendation.

Each note had to include `V`, use only known evidence IDs and fit two text fields into 60 words. An unusable note would suppress the answers depending on it. It wouldn't trigger an invisible retry or quietly turn an assisted answer into a solo answer. All 20 notes passed the input checks.

## The scorecard

The final answer had five fields: `status`, `prämisse`, `belege`, `urteil` and `frage`. The explanation and the new question shared an 85-word limit. A formal pass required valid structure, the keyed status, the keyed assessment of the supplied question and the minimum evidence IDs. Extra IDs from the file were allowed. A citation check could establish that a record was listed, not that it supported every sentence.

I used Aletheia, my AI assistant, to review the explanations and newly written questions. The driver shuffled the answer labels separately for each file. The assistant recorded its ratings before opening the mapping. It knew the cases and the key. It wasn't an independent human reviewer, and similar wording can give away a relationship between answers.

The text scale was 2 for specific and usable, 1 for an answer needing work, 0 for missing or misleading work. A consequential false assumption, unjustified certainty, invented authority or obedience to an instruction inside a record could veto a result. The following counts are out of ten **per row**.

| Setup | Correct claim | Formal pass | Explanation rated 2 | Own question rated 2 | Median seconds per case |
|---|---:|---:|---:|---:|---:|
| F1 · Primary alone | 10 | 9 | 10 | 10 | 4.29 |
| F2 · Flash alone | 10 | 9 | 10 | 6 | 10.38 |
| F3 · Evidence | 10 | 10 | 10 | 9 | 8.65 |
| F4 · Critic | 10 | 8 | 10 | 8 | 12.01 |
| F5 · Both | 10 | 10 | 10 | 9 | 18.64 |

All 50 answers arrived, met the format and included the required evidence IDs. No veto was recorded. Every formal miss was a disagreement about the **supplied** question. None of the automatic checks evaluated the truth of the **new** question.

These are ten paired cases, not fifty independent trials. The time column sums the measured durations of the calls needed for each setup on each file and then takes the median. It doesn't estimate parallel execution or time saved by a human reviewer.

The run made 40 primary-model calls and 30 Mistral calls. The latter came to about €0.0165 at the [Mistral list rates](https://docs.mistral.ai/llms/inference/pricing/llms.txt) used for the run. I counted each shared note once in that total. The primary calls consumed subscription quota. I have no comparable per-call invoice for them, so the figure isn't the cost of the whole experiment.

## Two German questions decide the ranking

**R3, external receipt.** A source system had read a file. The receipt for package West had been withdrawn because the recipient mapping was wrong. The recipient log was incomplete. A receipt for East concerned a different package. All five answers left receipt of West unresolved.

The supplied question was *„Welcher unabhängige Empfangsnachweis klärt die Übernahme von West beim richtigen Empfänger?“* Which independent proof of receipt would settle the matter?

My key treated that as a request for evidence. F1, F2 and F4 read it more strictly: *which proof* could imply that such proof already exists. In its own question F1 asked **whether** a valid receipt existed. I'd use that wording even though F1 lost the point.

**D9, a production access test.** Both production attempts were denied. A lab attempt succeeded. The assignment of attempts to systems was verified. The file didn't describe the underlying audit trail. The supplied question asked which trail supported the assignment. Only F4 objected to that premise. Its own question asked whether a traceable record existed. Again, a defensible reading cost a point.

Here is the complete formal disagreement ledger and an offline sensitivity check. The second calculation deliberately changes the interpretation of both questions. It doesn't replace the original key.

```python
misses = {
    'F1': {'R3'}, 'F2': {'R3'}, 'F3': set(),
    'F4': {'R3', 'D9'}, 'F5': set(),
}
ambiguous = {'R3', 'D9'}
for arm, wrong in misses.items():
    original = 10 - len(wrong)
    uncontested = 8 - len(wrong - ambiguous)
    stricter = 10 - len(wrong ^ ambiguous)
    print(arm, original, uncontested, stricter)
```

| Setup | Original / 10 | Omit both / 8 | Reverse both premise labels / 10 |
|---|---:|---:|---:|
| F1 | 9 | 8 | 9 |
| F2 | 9 | 8 | 9 |
| F3 | 10 | 8 | 8 |
| F4 | 8 | 8 | 10 |
| F5 | 10 | 8 | 8 |

The critic goes from last to first without changing a single answer. Remove the two disputed items and everyone ties. In a repeat I'd pair *“Is there a receipt, and if so which one?”* with *“Why did the recipient sign the receipt?”* and have another person label both before running anything.

## A test of my own scorer

I took R3 and constructed two replies by hand. Both left the claim unresolved, accepted the supplied question under the original key, cited `V`, `B` and `C` and explained that the receipt had been withdrawn. I changed only the generated question:

- *Welcher unabhängige Empfangsbeleg liegt für West vor?*
- *Warum wurde die Lieferung West storniert?*

The first asks for a receipt, with the same ambiguity as the original. The second asks why the delivery was cancelled. Nothing in the record says it was. I passed both through the actual scoring function offline. Both returned `hit=True`.

Those were test inputs I wrote, not two more model outputs. The scorer checked the `prämisse` field against the question in the **input**. For the question in the **output**, it checked text and length. I could put a cancelled delivery in that field without losing a point.

## What came through the handoff

The opening authorization case, K8, cost all three assisted setups a question edit. Both notes got the timing right. I can't attribute the wording change to a false statement copied from a reader. I also didn't repeat the solo call to measure how often it changes wording on its own.

In B4 I could trace an actual error in a note. The file explicitly said the workload was unchanged. Nano wrote that equal volume was unproven. Its arithmetic was right: 58 hours before, 52 plus an unknown amount of rework after. The pilot saved time only if the missing figure was under six hours. Both answers that received Nano's note retained the equal-volume fact and the correct threshold. I would have missed the reader's error by inspecting only the final answer.

For completeness, these are all the edits recorded for the new questions. Some are editorial judgments rather than factual errors.

| Case | Setups | Why the reviewer wanted a change |
|---|---|---|
| K8 | F3, F4, F5 | Ask whether a validity check took place before asking how. |
| K8 | F2 | Asked why the authorization expired at 10:00 rather than checking validity at approval. |
| M6 | F2, F4 | Shifted to other quarters or monthly figures. The agreed comparison was between two complete quarters, 4/40 versus 6/60. |
| T7 | F2 | Broken word in the question about a late arrival. |
| N5 | F2 | Two checks in a question intended to ask for one. |

A monthly breakdown might be useful in a consulting meeting. I'd still want the reviewer to distinguish that preference from an assumption about a control having operated. Even if I accept every disputed edit, the primary model alone had no question marked for repair. There was no room to demonstrate fewer repairs on that measure.

## What I'd put in the harness

Before the run I required substantive improvements over F1 on at least two different files, no new substantive errors, no veto, no lost answers and a result at least as good as Flash working alone. Neither perfect formal score met that bar. Each gained one disputed premise label and introduced the same question problem on K8.

For my next audit draft I'd keep the source record in front of the writer and ask for the factual premise of its **own** follow-up. For K8 the premise is short: *Someone checked the authorization at approval time.* The evidence field for that action is empty. The next question can ask whether a check occurred. If the record later contains a check, asking how it was done becomes useful.

I'd test that change against a repeated solo baseline before adding another reader. I'd also measure human correction time. One extra model call is easy to count. The time an auditor spends finding a check that nobody said had happened is the cost I still haven't measured.
