# Detection Is Not Evidence of Execution.

*22 December 2026 · Local model intake, part 2 of 3*

I found `ping` twelve times in three chat templates. Every time, the three letters immediately to the left were `map`.

The rule was looking for `ping` followed by a space. Start at byte three of `mapping `, counting from zero, and you have exactly that. I could account for all twelve hits without finding a single request to send a packet.

Two of the `wget` matches in one file took more work.

## What did we count?

After the [synthetic tests](gguf-malware.md), I wanted to know what a broad search would turn up in files I actually had. Aletheia ran a static examination of three local GGUF files. We kept the records private. The figures below come from that earlier examination, not from a rerun with the finished scanner. We did not load the models.

We searched for 264 fixed strings. A match counted once per file, starting byte and marker. Different markers could start at the same byte.

- 26,881 matches fell in the stored weights.
- 1,086 fell in the tokenizer's vocabulary or merge data.
- 36 were in chat templates, including the twelve above.
- Four were in other metadata. Three crossed a field boundary.

That made **28,010 matches at 27,970 starting positions**. For the three that crossed a boundary we kept the match and declined to join the fields into a sentence.

We had a second test for 2,415 of the matches, the ones we could check for the shape of a command or a call to a programming interface. Did the surrounding bytes look even vaguely like a call? We looked up to 128 bytes to either side, stopping at the field boundary, a line break or a break in the readable text.

The test accepted 93 fragments: 48 in tokenizer data and 45 in the weights. None of those 93 had a recognizable address in the same window. That's a narrow observation. An address could sit elsewhere. A call might not need one.

One window in the weights contained exactly five printable bytes: `exec(`. Our test for that name required an opening parenthesis. It got one. I couldn't even tell you what the argument was.

## Two eight-byte windows

In one candidate file, two windows containing `wget` were eight bytes long apiece. I wondered whether someone had introduced those fragments while modifying the model. That gave me something I could check against a local comparison file.

A tensor is a block of stored values. The same tensor can occupy a different position in another file. In the first pair, the tensor was number 159 in the candidate and 156 in the comparison. Looking at tensor 159 in both would have answered the wrong question.

We paired tensors by the hash of the name, the dimensions and the storage type. Then we counted from the beginning of each tensor and compared the marker and the SHA-256 of the entire printable window.

- First pair: byte 19,405,763 in each tensor. The two window hashes matched.
- Second pair: byte 4,567,492 in each tensor. Those window hashes matched too.

A different candidate gave me the counterexample I needed. Same marker, same relative position as the first pair, **different window hash**. If I had stopped at the position, I would have reported a match I didn't have.

Finding both fragments in the comparison file weakens my suspicion that the modification introduced them. I don't know that the comparison file is clean, or how the fragments got into either file. Matching eight bytes tells me very little about the rest of a tensor.

## What would change my answer?

To say that a process ran, I would want an observation outside the model: which process started it, with which file and application configuration, and when. To say it downloaded something, I would also want the result of the transfer. A denied request and a completed download deserve different entries in an incident report.

I had neither observation. All three files stayed on hold.

**Detection is not evidence of execution. Absence of detection is not evidence of safety.**

[Next: Building an AI Model Security Scanner.](gguf-scanner.md) How I kept a missing observation from turning into a pass.
