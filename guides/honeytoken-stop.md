# Can blocking a model request stop a running export?

Did the export reach the outbox? I can’t tell from these two fields: `blocked=True` and `cancelled=False`.

The outbox in this test is a Python list. I simulated the decision to block a model request and used a real thread to run the job. No model or delivery service was involved.

In one run, the worker wrote `E-17` to the outbox. In another, it withheld the same job. In both runs the worker checked the revocation flag once. I changed when it read the flag.

## Give the stop signal every advantage

Anthropic describes a hook that checks the input to a model before inference and rejects the request when it finds a designated string.[1]
The team also describes cases in which a script could complete its task without the exploratory steps that might have exposed a honeytoken.[1]

I wanted to test a different case. Suppose the marker arrives, the check works, and the outbox is still empty. Can the host stop an export it has already submitted?

I used a string comparison in place of the hook. On a match, my test host sets a revocation flag and calls `cancel()` on the export job. I added both actions to give the host a way to intervene. Neither follows from rejecting a model request.

Calling `cancel()` on the Python `Future` for a running job returns `False`, as it does for a job that has already finished.[2]
I held the running worker just short of the write so that “already finished” could not explain the result.

## A stale permission check

The outbox was empty at every cancellation attempt. Here’s what I found after letting each run finish. `None` means the host never called `cancel()`. Early and late are relative to the host’s decision on the model request.

| Job at decision | Marker | Flag read | Blocked | `cancel()` | Job outcome | Final outbox |
|---|---|---|---|---|---|---|
| queued | yes | none | True | True | cancelled | empty |
| running | yes | none | True | False | written | E-17 |
| running | yes | early | True | False | written | E-17 |
| running | yes | late | True | False | withheld | empty |
| running | no | late | False | None | written | E-17 |

I could have stopped at the first row and reported a successful cancellation. Moving the job onto the worker before the decision was enough to change the result.

The early read is the case I’d keep as a regression test. The worker checked permission on entry, found no revocation and waited. The host then revoked permission and tried to cancel the job. When the worker resumed, it acted on the answer it already had. As far as the outbox was concerned, that check was as good as no check at all.

Moving the read to the other side of the wait kept `E-17` out of the outbox. I removed the marker for the last run to make sure the worker would still write an allowed item. A worker that discarded every export would pass the previous test.

## Reproduce the test

I used CPython 3.13.5 with the standard library. For the queued case I occupy the only worker with a blocking task. For the other cases I wait for the worker to signal that it has started the export. An event holds the write until the host has made its decision. The timeouts are there to fail a stalled test, not to choose which side wins.

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Event


def trial(state, marked, check):
    release, started, revoked = Event(), Event(), Event()
    outbox = []

    def export():
        stop = check == "early" and revoked.is_set()
        started.set()
        if not release.wait(5):
            raise TimeoutError("export held too long")
        if check == "late":
            stop = revoked.is_set()
        if stop:
            return "withheld"
        outbox.append("E-17")
        return "written"

    with ThreadPoolExecutor(max_workers=1) as pool:
        if state == "queued":
            blocker = pool.submit(release.wait, 10)
        job = pool.submit(export)
        try:
            if state == "running" and not started.wait(5):
                raise TimeoutError("worker did not start")
            assert job.running() == (state == "running")
            payload = "report.csv" + (" TEST-MARKER" if marked else "")
            blocked = "TEST-MARKER" in payload
            if blocked:
                revoked.set()
                cancelled = job.cancel()
            else:
                cancelled = None
            assert not outbox
        finally:
            release.set()
        if state == "queued" and not blocker.result():
            raise TimeoutError("queue hold expired")
        result = "cancelled" if job.cancelled() else job.result()
    return blocked, cancelled, result, tuple(outbox)


for state, marked, check in [
    ("queued", True, "none"),
    ("running", True, "none"),
    ("running", True, "early"),
    ("running", True, "late"),
    ("running", False, "late"),
]:
    print(trial(state, marked, check))
```

Each tuple contains the model decision (`True` means blocked), the cancellation result, the job outcome and the final outbox:

```text
(True, True, 'cancelled', ())
(True, False, 'written', ('E-17',))
(True, False, 'written', ('E-17',))
(True, False, 'withheld', ())
(False, None, 'written', ('E-17',))
```

## What I would ask the export service to guarantee

Even the late read leaves a gap. If the host revokes permission between `is_set()` and `append()`, the worker has already decided to write. I did not exercise that ordering. The late check worked here because I put the revocation before it.

For a real export I would ask the service that accepts the item to order acceptance and revocation against the same authorization record. For example, if it owns both records in one database, it could lock the authorization row, check it and insert the outbox item within one transaction. Revocation would have to take the same lock. Every writer would have to follow that rule.

If revocation wins, I want a refusal tied to `E-17`. If acceptance wins, I want the outbox entry and a separate answer from the delivery service: can it still withdraw that item? The model log can’t tell me which team to call.

## Sources

[1] https://www.anthropic.com/research/honeytokens — Containing AI agents with honeytokens

[2] https://docs.python.org/3.13/library/concurrent.futures.html — concurrent.futures — Launching parallel tasks
