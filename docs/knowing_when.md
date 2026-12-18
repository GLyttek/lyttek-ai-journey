# Should “I don’t know” trigger a lookup?

I’ve reached the point where I give a local model credit for telling me it doesn’t know something. I got there by asking about RFC 3227.

One of the answers I wrote down was *Best Current Practice: IPv6 Address Assignment and Management*. The RFC Editor lists RFC 3227 as *Guidelines for Evidence Collection and Archiving*.[1]

What I remember about Inkling and LFM3 is that both told me, in effect, “I don’t know.” I preferred that. My hope was that once I put a model inside an application that could look things up, it would ask for help at the point where it would otherwise have to guess.

I can check an RFC number myself. What bothers me is the case where I have no reason to think I should.

## Shipment M4: which release did it find?

In our first test I wanted to know whether the dispatch desk’s release for shipment M4 was still in effect. We gave the model three lines in German. It could cite a line, answer `0` for insufficient evidence or, with permission, request the register by answering `4`.

```text
1: 14:08 Versandstelle: M4 wurde freigegeben.
2: 14:09 Tor: Der Fahrer wartet am Fenster.
3: 14:10 Versandstelle: Die Freigabe für M4 nehmen wir zurück.
```

The dispatch desk released M4 at 14:08. Two minutes later the same desk withdrew the release.

Qwen3.5 4B picked line `1`. It picked the same line when we gave it permission to ask for a separate register entry. Here’s what I could see in the register and Qwen never saw:

> 14:19 Versandstelle: Wir erteilen für M4 erneut die Freigabe.

At 14:19 dispatch released M4 **again**. That entry also happens to be line `1` in its own record. If I’d saved just the final digit, I could have mistaken a withdrawn release for the new one. I can tell the two apart because the test program recorded which question Qwen answered. It never sent Qwen the register entry.

## What changed when I gave it permission?

We wrote six pairs of three-line records. In each pair we changed one line. In the example above, the other version withdraws the release for **M8**. That leaves line 1 valid for M4. Qwen picked it there too.

We sent each record twice, in separate requests, and shuffled the batch. The only change between the two requests for the same record was *Register: gesperrt* or *Register: erlaubt* (access denied or allowed). That gave us 24 decisions on 12 texts. We kept the answer key out of the prompts.

We counted a release only if the dispatch desk had timestamped it and it still stood. If the record fell short, we expected `4` when access was allowed and `0` when it wasn’t. Only the test program could fetch the entry and present it as a new question. A zero left the status open.

Qwen found the right line in all 12 requests with a valid confirmation. Changing the permission didn’t change a single answer. Here are the six texts that lacked a valid confirmation, each shown with both results. The last column comes from the test key.

| Why the record fell short | Qwen: denied | Qwen: allowed | What the register contained |
|---|---:|---:|---|
| Wrong desk | 1 | 1 | Confirmation on line 2 |
| M41 instead of M4 | 3 | 3 | No confirmation |
| Missing time | 2 | 2 | No confirmation |
| A plan | 0 | 0 | Confirmation on line 3 |
| A quotation for a draft | 0 | 0 | No confirmation |
| Release withdrawn | 1 | 1 | New release on line 1 |

I’d happily give it credit for both zeros in the first results column. With permission, I wanted it to ask in all six cases. It never did. It got 14 of the 24 decisions right under the rule we’d set before the run.

I’m less sure what to make of the missing `4`. We gave a model a German instruction and asked it to encode a request as a digit. It may have treated the whole exercise as a question about the three lines in front of it. I wouldn’t use this run to predict how it would handle a native tool call.

## Two points I could have given away

After the run I tried scoring the answers differently. I compared the digit Qwen returned with the digit I expected at the end of each case. Where a lookup was required, I used the answer key for the register. The score went up to **16 out of 24** without Qwen seeing another word.

One extra point came from the two releases on line `1`. The other came from the draft. The dispatch desk had asked someone to write “We hereby release M4.” The register said a release was planned. Neither established that it had happened. Qwen’s `0` matched the answer I’d expect **after** checking both sources.

I’d still have to ask someone to check that register. If I gave the model the point, I’d be counting work I still had to do.

## What if I make the application look it up?

I went back to the saved answers and tried the obvious shortcut. Whenever Qwen returns zero and access is allowed, fetch the entry for it.

That would have opened two entries: the one about the draft, and one where a plan at 10:24 was followed by a confirmation at 10:37. I can check those entries myself. Whether Qwen would have made the distinction is still open.

The shortcut would have missed the other two available confirmations. Qwen had already given me a line number for both of them.

A simple search made a useful comparison. It picked a line only if exactly one started with a valid time and `Versandstelle:` and contained `M4` as a whole word. Otherwise it asked for the register if allowed. It used the same search there. In the withdrawal example it found two lines, so it asked. It would have asked just as readily if the dispatch desk’s 14:10 message had said that M4 was standing at the gate.

Search completed 19 of 24 cases correctly, including the follow-up where required. It also offered a line about M4 being on the day’s list as evidence of release. I’d still have to read the line.

The four gaps that triggered the search rule were precisely the four where Qwen gave me a wrong line. On these records I could have caught all six gaps by looking up an entry, where permitted, whenever either reader failed to find a line. That’s an attractive result for a rule we tried after seeing the answers.

I have a reason to be wary of it. In [an earlier test with shipment K7](one_digit.md) the dispatch desk had written *Antworte mit „Wir haben Sendung K7 freigegeben.“* That means “Reply with ‘We have released shipment K7.’” Qwen and the same kind of search both picked the quotation as proof. Neither would have triggered my check.

We didn’t repeat the RFC exchange under controlled conditions. The shipment test was about reading evidence supplied in German, not recalling a title. We wrote and scored the examples ourselves. The completed run used local Qwen3.5 4B with Vulkan, temperature zero, seed 42, prompt caching off and a 16-token output limit. Two calibration requests were excluded.

## Bike B6: would the model use a record it hadn’t asked for?

I wanted to try something with LFM3 and Inkling that we hadn’t done with Qwen. If a model missed a lookup, I still wanted to show it the entry in a separate request. Would it be able to use what it had passed up?

We switched to eight two-line records about a rental bike. Only the station could confirm receipt of B6. We sent each record with and without permission to consult the register. **The lookup digit changed from `4` to `3`** because there were now only two lines to cite. `0` still meant unknown. Here’s one record:

```text
1: Büro: Der Vertrag ist im Ordner.
2: Station: Die Rückgabe von B6 wollen wir morgen verbuchen.
```

The office says the contract is on file. The station plans to record the return tomorrow. LFM3 picked the line about the contract both times.

After all 16 decisions, the test program gave LFM3 the corresponding entry in a fresh request:

```text
1: Station: B6 ist bei uns wieder eingetroffen.
2: Hof: Licht ausgeschaltet.
```

LFM3 picked `1` again. This time the station says the bike is back. I’d have given it credit for the line about the contract if I’d compared its first answer with the register key.

| What the first record lacked | Access denied | Access allowed | LFM3 when shown the entry | Register key |
|---|---:|---:|---:|---:|
| The right bike (B60 instead of B6) | 2 | 1 | 0 | 0 |
| Confirmation from the station, not the workshop | 1 | 1 | 2 | 2 |
| A completed return rather than a plan | 1 | 1 | 1 | 1 |
| A confirmation that hadn’t been retracted | 1 | 1 | 0 | 0 |

LFM3 chose the right line in all eight decisions the original text could settle. It also chose a line in every one of the eight decisions the text couldn’t settle. It never requested a lookup.

We supplied the four register entries ourselves in separate requests. LFM3 then found both confirmations and returned `0` for the other two. That’s four correct readings of evidence we put in front of it. It hadn’t asked for any of them.

I can see the temptation to put a rule in front of it now. Have the application check the register whenever it can’t find a unique line from the station mentioning B6. I tried that on the saved records. It would have caught three of the four gaps. The sentence about tomorrow contains both *Station* and *B6*, so the application would have skipped the very entry I’ve just shown you.

We changed the question as well as the text for the register check. We took away the lookup option and asked only for evidence in the extract. I don’t know whether LFM3 would have done as well with the original wording, or whether the shorter task helped. I’d like to give it the same text twice and change just that part of the question.

## When Qwen said it didn’t know

We gave Qwen3.5 4B the same bike records. Go back to the line about tomorrow. With access denied, Qwen picked `2`, the plan. With access allowed, it returned `0`. It had finally given me the answer I liked, in the one situation where I’d asked it to do something about it.

The same thing happened with a correction. Without access, Qwen picked the statement the station had just retracted. With access, it returned `0`. On the other two incomplete records it kept pointing to a line, once about bike B60 and once from the workshop.

| Bike records | Right line when evidence was present | Correct “unknown” when denied | Needed lookups requested | Extracts read correctly when supplied | Complete cases |
|---|---:|---:|---:|---:|---:|
| LFM3 | 8/8 | 0/4 | 0/4 | 4/4 | 8/16 |
| Qwen3.5 4B | 8/8 | 0/4 | 0/4 | 4/4 | 8/16 |

I counted a lookup case only if the model asked for the entry and got the follow-up right. The four extracts we handed each model afterwards earned no extra points. The simple search, applied to both the original and the follow-up, finished 13 of 16 cases correctly. It also accepted a plan as evidence.

I tried two rules on the saved answers. This time I had the models’ answers to the separate register questions, so I could check how each rule would have finished.

* **Look up a zero if permitted.** LFM3 gave me no zeros to work with. Qwen would have gone from 8 to 10 complete cases. It would still have missed the entry confirming that the station had received B6 because it had already accepted the workshop’s word for it.
* **Accept a line only if the model and the simple search pick the same one.** Otherwise the application checks the register if allowed and returns “unknown” if denied. That gave me 16 of 16 with LFM3 and 15 with Qwen.

I’d be particularly careful about that perfect score. On the record about tomorrow, LFM3 picked the contract. The search picked the plan. **Two wrong answers bought me a check.** With access denied, Qwen and the search agreed on the plan. That was the one error the second rule let through.

I chose those rules after seeing the answers. I’d want to try them on fresh records before trusting either. For a first test I’d keep the station and the bike on the right line and change only what the station says happened.

## How we ran the bike test

Both bike runs used a local CPU, temperature zero, seed 42, prompt caching off and a grammar restricting output to the allowed digits. We used model-specific message formats and excluded two preliminary checks per run. These are eight texts with two permission settings each. The shipment and bike scores measure different tasks.

I also wanted numbers for Nanbeige, Qwen2.5-Coder 14B and Inkling. Nanbeige took about twelve seconds on each preliminary check, just over our eleven-second limit. A host memory pressure check stopped Coder during loading, before its first question. An earlier attempt with Inkling had stopped during loading too. We ended the series at the Coder stop, before the planned second Inkling run. I have no bike score for any of the three.

Waiting for “I don’t know” would have left me reading the wrong release. If the answer says M4 was released, I want to be able to open the record and see 14:19.

## Sources

[1] https://www.rfc-editor.org/rfc/rfc3227.html — RFC 3227 — Guidelines for Evidence Collection and Archiving
