# Building an AI Model Security Scanner.

*22 December 2026 · Local model intake, part 3 of 3*

The neutral file returned exit code `0`. The decision in the same report was `HOLD`.

I wanted both. The calling script needs to know whether the checks found anything. The person about to start a model needs to know whether anyone has authorized that next step. I don't want a shell script to make the second decision by accident.

The name I gave the project is broader than what I built. Version 1.0 is a local, static intake check for a subset of little-endian GGUF version 3 files. It has no model loader. Aletheia, my AI co-pilot, implemented the scanner and ran the acceptance tests. This is my account of the design and the local results, not a software release.

## The file stayed the same

In an earlier experiment the test harness deliberately selected a different, harmless chat template. The file hash didn't change. Neither template triggered a rule. The two template hashes differed.

It was the harness that made the substitution. I would have blamed the loader unfairly if all I had recorded was a mismatch. In [a separate test involving a final newline](nanbeige-output-budget.md), I had already seen how much the point of comparison matters.

So the scanner takes an expected file hash from a separate source. It can also take a snapshot of the template the application selected. It compares that snapshot with the embedded template and scans the snapshot separately. The scanner can't tell me whether I gave it the right snapshot. I have to document where it came from. If I leave it out, the report says so.

## One command, two passes

The old workflow left the detailed [context check](gguf-detection.md) in a separate experiment. It was too easy to finish the first check and overlook the second. I made them part of the same invocation.

1. **Identify the file.** The isolated process has read-only access to the file and no external network access. It calculates SHA-256, compares the expected digest, checks known indicators and parses the layout. It applies seven rules to selected views such as the header and individual templates.
2. **Locate the matches.** If the layout gives us usable boundaries, the scanner reads the file again, including the weights. It checks the digest again and assigns fixed-string matches to regions. It also distinguishes a short binary prefix from a plausible header. Neither establishes that the file contains a working program.

A hit at the end of a read buffer was an awkward case. We put the first two bytes of a four-byte marker at the end of an eight-mebibyte block and the last two in the next block. The test required exactly one hit at the original position. Adjacent reads overlap. The block containing the first byte owns the hit.

Then we split the same marker across two tensors. This time one hit was still correct, but treating the two tensors as a single piece of text would be wrong. The report retains the offset and leaves the interpretation open. A buffer boundary is my implementation detail. A tensor boundary belongs to the file.

## What I ask a reviewer to sign off on

I use five questions in my notes. The scanner helps with the first two.

1. **Occurrence:** Which bytes matched, where, and under which rule?
2. **Context:** Was that a word fragment, a vocabulary entry, a template or part of a tensor?
3. **Capability:** What processing path could connect those bytes to a tool the application can use?
4. **Instruction:** Who is being asked to do what? Is the text quoting a request or warning against it?
5. **Execution:** What independent record shows an attempt, a denial or a completed action?

These questions can have different answers. A template can ask for an action the application has no permission to perform. A tool can also have permissions the template never mentions.

## Where I stopped

We ran the same 34 synthetic cases twice. Each run produced six scoped negatives, 26 cases for review and two input rejections. The two rejections were a symbolic link and a missing expected hash. The recorded results, including the hashes of the JSON reports, agreed across runs.

The suite includes the [16 rule tests](gguf-malware.md). It also checks that a truncated tensor leaves the context check marked as unmeasured. That's the failure I least want to lose in a dashboard. An empty column looks too much like a zero.

The broad search is noisy. Even a short binary prefix can put a file in the review queue. I have no measured false-positive rate for that queue and no detection rate for confirmed malware. The final acceptance run used synthetic inputs, so it doesn't tell me how many large models will finish within the time limit either.

I stopped here because I can now tell a reviewer what ran, what matched and what we didn't measure. I can't tell them a model is safe to start. That decision still needs an owner.
