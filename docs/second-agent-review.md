# What would a second AI agent have to check?

My reply started with “Perfekt!” Then I asked what the error message meant.

I had asked Aletheia, my AI assistant, to add a feed of vulnerabilities reported as exploited in the wild to my vulnerability tracker. I wanted the existing entries in the database, but I didn’t want to wake up to a list of old vulnerabilities presented as new. Once the first import was out of the way, I did want to hear about additions.

Aletheia reported that the service was running and had imported 104 entries. Hermes warned me that edits to two files had failed. They happened to be the configuration and the Python program that reads it.

The directory name appeared twice in the failed path. Aletheia was already in the project directory and had included it again in the patch. The tool rejected that attempt before writing either file. Aletheia then corrected the paths and applied the edits. I’d have liked that sequence in the completion report.

When I asked about the warning, Aletheia described its follow-up check as independent. It was the same assistant checking its own work. If I’d handed the review to a second agent, what could it have found out for itself?

## I could give it the checksums

Aletheia compared each file on the host with its counterpart in the running container. Both pairs of SHA-256 checksums matched. The program in the container matched the edited source. For the configuration, Docker exposed the host file inside the container through a bind mount.[1]
When Aletheia checked the mount for this write-up, both paths also returned the same device and inode numbers. We’d read the same file twice.

That helped establish which file the service could see. I could give a second agent a different model and a fresh conversation, and it could repeat the comparison perfectly without finding out whether the program used the new setting.

The more useful evidence was already there. In the first live run, the database marked all 104 entries as the baseline. The daily report credited the feed as an additional source on two existing CISA entries and raised no separate alerts for the backlog. I’d accept the initial import on that evidence. What would happen to the next entry?

## A fresh start can hide the failure

Aletheia ran a smaller test offline with the same collector code. The test supplied synthetic Atom feeds in place of HTTP responses and used temporary SQLite databases. It exercised the parser, storage and report generation. No second agent took part.

On day one the feed contains A and B. On day two it contains A, B and C. All three match the watchlist. None appears in the local CISA catalog for this test. By the rule I’d asked for, the second report should contain C alone.

The test closed the database after day one. In one run it reopened that file on day two. In the other it deliberately opened a new, empty database instead. The collector parsed the same feed inputs in both runs and generated the daily reports. The first-day results were identical, so I’ve shown them once.

| Day | Feed | Collector status | Rows stored | Baseline IDs | New IDs in report |
|---|---|---|---|---|---|
| 1 | A, B | ok | 2 | A, B | none |
| 2, reopen | A, B, C | ok | 3 | A, B | C |
| 2, start fresh | A, B, C | ok | 3 | A, B, C | none |

I could have asked another agent to check the collector’s return status and count the records. It would have had good evidence for both claims in either run. Even a check for C in the database would have passed twice.

In the fresh database the collector did what I’d asked it to do on first use: it quietly filed everything it saw. That included C. Switching databases was a deliberate fault in the test. I saw no evidence of that switch in the live service.

## The review I’d give the second agent

I want a fresh conversation for the reviewer. Giving the collector a fresh database is what lost me the alert.

I’d give the reviewer my original requirement and the two input snapshots before showing it Aletheia’s verdict. I’d ask it to name the IDs it expects in the second report, then read the stored baseline flags and the report for that run through a read-only channel. I’d keep the inputs and captured results outside the implementing agent’s write access. With only the row count, the reviewer should leave the decision open. With the reports, it should accept the run that listed C and flag the one that didn’t. An agent that objects to everything would fail this test too.

For this particular failure I’d add a regression test that closes and reopens the database. I don’t need a model to decide whether an empty list contains C. I’d rather ask the second agent to find another way the collector could pass my tests and still lose a report.

I’d call that a second technical review. If the first agent can ignore a rejection and ship anyway, the reviewer is an adviser. To make its verdict binding I’d have the release system require a passing result tied to the exact revision and configuration under review. I haven’t tested that gate here.

Where the four-eyes rule requires another person’s approval, I’d keep the release on hold until that person had reviewed the evidence. I’d want them to be able to ask a question the row counts alone don’t answer: why did the service think this was its first run again?

## Sources

[1] https://docs.docker.com/engine/storage/bind-mounts — Docker Docs: Bind mounts
