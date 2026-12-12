# 18 — When the source changes

*28 November 2026 · A local CPU experiment with synthetic documents, SQLite full-text search and two small classifiers.*

An old document can give me a perfectly good answer to yesterday’s question. That's the part of memory I wanted to test after writing about [continuity and trust](15_questions_that_survived.md). What happens to an answer I had every reason to trust yesterday?

I made up a set of plants, depots and deadline codes. The first document tells me which depot is responsible for a plant. The second tells me which deadline code applies at that depot. Here are the actual identifiers from one test, with the wording translated.

| Document | What it says | Status after the change |
|---|---|---|
| `zuordnung-01-r1` | Plant `werk60908` uses `depot76856` | Replaced |
| `zuordnung-01-r2` | Plant `werk60908` uses `depot41644` | Current |
| `frist-01-r1` | `depot76856` uses `frist68950` | Current |
| `frist-05-r1` | `depot41644` uses `frist88876` | Current |

The old deadline document is still valid. Checking its revision date won't tell me that the plant changed depots. I have to follow the assignment again.

## Where I put the correction

I generated three collections with 108 questions in total. I gave the search routine the join in advance: find the plant, read the depot ID and search again with that ID. For the other version I trained two linear classifiers with a softmax output, one for each step. They answered from their weights without looking up a document. Both approaches got 108/108 right against the original collections, including the cases where no answer existed.

I then changed the documents. In 54 questions the expected answer changed too. I rebuilt the index and tested the classifiers twice: first with the old weights, then after further training on the revised collections, including explicit examples of withdrawn assignments.

| Change | Questions | Updated two-step search, correct | Old weights, correct | Updated weights, correct |
|---|---:|---:|---:|---:|
| New assignment | 18 | 18 | 0 | 18 |
| Different depot | 12 | 12 | 0 | 12 |
| Different deadline code | 12 | 12 | 0 | 12 |
| Assignment withdrawn | 12 | 12 | 0 | 12 |

The frozen classifiers gave 36 old answers and missed the 18 new ones. **Zero out of 54 is what I would expect from this design.** I deliberately selected the questions where the answer had changed and gave the old classifiers no way to see the change. On the other 54 questions they were still right.

For `werk60908`, both updated methods returned `frist88876`. The lookup also returned `zuordnung-01-r2` and `frist-05-r1`. I got both source IDs for all 42 changed questions that still had an answer. The classifiers supplied no document IDs. I'd have to build that part separately.

## Why asking for more search results stopped helping

A single full-text query for the plant ID was a very poor way to answer the same question. After the update it solved none of the 78 answerable questions with two hits. At three hits it solved 24. Asking for every match still only solved 24. Those were the cases where the deadline text happened to mention the plant too.

Giving the search routine the second lookup was a substantial advantage. I knew the structure of the records, and I wrote it into the test. This was a check of how updates travel through two small systems, without a language model. It doesn't settle how well anyone's retrieval or learned-memory product works on free text.

For work where I have to cite the applicable version, I keep the documents as the reference. If a plant changes depots, I'd want the person checking my answer to see the reassignment. Showing them the old depot's perfectly valid deadline would be a particularly convincing way to get it wrong.

[Previous: One minute early](17_one_minute_early.md) · [Next: A second reader](19_a_second_reader.md)
