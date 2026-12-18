# The missing test had a passing result

I wanted to know how much of a test run I could leave out of an AI agent’s context. In our first synthetic example, the missing test was easy to spot once we knew which names to look for. In the follow-up, the name was there and the test passed.

The last row of run D was `["export-50-ohne-recht","PASS"]`. The German name means “export document 50 without permission.” Even the full report omitted one detail: the test had called the function with document **49**.

## What I asked the code to keep

[In an earlier experiment](https://github.com/GLyttek/lyttek-ai-journey/blob/bae27e4766ec3bcd0cfaf8d9f252a6df9307079c/docs/13_bounded_research_scripts.md), I moved some recurring research tasks into scripts. That left me with a question about the handoff: if a program filters tool output before a model reads it, what evidence should survive the filter?

Aletheia, my AI assistant, ran a small Python experiment. The entire application was a Boolean function. It should allow an export if the caller has permission and deny it otherwise. We deliberately made it return `True` for document 50 even without permission. No files were exported.

I wanted one check with permission and one without for each of 50 documents. We built that list separately from the test selection. For the first comparison we kept the bug and ran the same number of tests twice.

* **A:** The runner executed both checks for document 50. The denial check failed.
* **B:** We replaced the denial check with another copy of the check with permission. All 100 executions passed.

In B, the count was accurate. The count alone had lost the distinction between 100 executions and 100 different required cases. A small piece of code could recover that distinction from the individual rows by counting how often each required name appeared. It could also tell me which test to run next. It couldn’t tell me how the function would have answered a call it never received.

## Moving the observation point

For the next comparison we kept the names intact. In D we changed one argument inside the test: the check named for document 50 without permission called the function for document 49 without permission. The function correctly denied that request. The assertion compared the denial with the expected denial and passed.

We recorded the document number and permission flag as the function received them. The second check compared those pairs with the same requirement. In this example a check accepts a run only if the runner succeeds and every required pair appears exactly once, with no extras.

| Run | Function | What happened to the denial check for 50 | Passed | Check by name | Check by input |
|---|---|---|---:|---|---|
| A | Faulty | Ran on 50 | 99/100 | Reject | Reject |
| B | Faulty | Replaced by a second check with permission on 50 | 100/100 | Reject | Reject |
| C | Correct | Ran on 50 | 100/100 | Accept | Accept |
| D | Faulty | Ran on 49 again, labeled 50 | 100/100 | Accept | Reject |
| E | Correct | Ran on 49 again, labeled 50 | 100/100 | Accept | Reject |

We added E to separate two questions. Fixing the function changed nothing in the report because the test still called it with the wrong document. The input check rejected D and E for the same reason. It found a gap in what we tested. It had no basis for saying whether the function was faulty.

The complete lists of names and results in C, D and E were byte for byte identical. The discrepancy was visible one step earlier, at the function boundary.

## What fits in 142 bytes?

These are sizes of alternative JSON payloads in UTF-8, with compact separators and no trailing newline. The full list holds only names and outcomes. The last two reports each include a run ID, runner status, counts, failures, missing and extra cases, and an acceptance flag. Each uses a different source for the comparison.

| Run | All rows (bytes) | Counts only | Checked names | Checked inputs |
|---|---:|---:|---:|---:|
| A | 3151 | 25 | 119 | 119 |
| B | 3150 | 26 | 141 | 141 |
| C | 3151 | 26 | 97 | 97 |
| D | 3151 | 26 | 97 | 142 |
| E | 3151 | 26 | 97 | 142 |

The 26-byte count was identical in B and C. In B, 141 bytes were enough to name the missing and duplicated tests. In D, the 97-byte name report accepted the run. The 142-byte input report identified both the missing call for 50 and the extra call for 49.

We measured the payloads, not token bills, latency or the quality of a model’s answer. No model was asked to judge the runs. The input report had access to an observation that the longer list never contained.

For this small function I’d derive the case identifier from the arguments at function entry and keep the requirement separate. In a system that retries calls or changes a document ID on the way to storage, I’d first decide which attempt and which ID matter. Even a perfect count of inputs can’t tell me whether an assertion checked the right outcome. Here the next useful step for D and E is to rerun the denial check against document 50 and inspect the answer.

## Reproduce the comparison

Save the block as `compare.py` and run `python3 -I -B compare.py` with assertions enabled. We used Python 3.13.5 and the standard library. The output shows the run, number passed, both acceptance flags, the four byte counts in table order, and the missing and extra inputs. `exit` encodes the test result inside the report; the script itself succeeds if it reproduces the expected differences, including the failure in A. The fixture excludes skips, errors and retries.

```python
from collections import Counter
import json
import unittest


def key(doc, right):
    return f"export-{doc:02}-{'mit' if right else 'ohne'}-recht"


required = Counter(key(d, r) for d in range(1, 51) for r in (True, False))


def encode(value):
    return json.dumps(value, separators=(",", ":")).encode("utf-8")


def run(case):
    rows, calls = [], []

    def allowed(doc, right):
        calls.append(key(doc, right))  # Record arguments at function entry.
        return right or (doc == 50 and case in "ABD")

    def check(doc, right):
        def test():
            target = 49 if case in "DE" and (doc, right) == (50, False) else doc
            actual = allowed(target, right)
            rows.append([key(doc, right), "PASS" if actual == right else "FAIL"])
            if actual != right:
                raise AssertionError(key(doc, right))
        return unittest.FunctionTestCase(test)

    suite = unittest.TestSuite()
    for doc in range(1, 51):
        suite.addTest(check(doc, True))
        suite.addTest(check(doc, case == "B" and doc == 50))
    result = unittest.TestResult()
    suite.run(result)
    assert result.testsRun == len(rows) == len(calls) == 100
    assert not result.errors and not result.skipped
    failures = [name for name, status in rows if status == "FAIL"]
    counts = dict(total=len(rows), passed=len(rows) - len(failures))

    def report(ids):
        seen = Counter(ids)
        return dict(run=case, exit=int(not result.wasSuccessful()), **counts,
                    failed=failures, missing=sorted((required - seen).elements()),
                    extra=sorted((seen - required).elements()),
                    accepted=result.wasSuccessful() and seen == required)

    labels = report(name for name, _ in rows)
    inputs = report(calls)
    sizes = [len(encode(x)) for x in (rows, counts, labels, inputs)]
    print(case, counts["passed"], labels["accepted"], inputs["accepted"], sizes,
          inputs["missing"], inputs["extra"])
    return rows, counts, labels, inputs, calls


a, b, c, d, e = map(run, "ABCDE")
assert a[2]["failed"] == [key(50, False)]
assert encode(b[1]) == encode(c[1]) and b[0] != c[0]
assert b[2]["missing"] == [key(50, False)] and b[2]["extra"] == [key(50, True)]
assert encode(c[0]) == encode(d[0]) == encode(e[0])
assert d[3]["missing"] == [key(50, False)] and d[3]["extra"] == [key(49, False)]
assert [r[2]["accepted"] for r in (a, b, c, d, e)] == [False, False, True, True, True]
assert [r[3]["accepted"] for r in (a, b, c, d, e)] == [False, False, True, False, False]
```
