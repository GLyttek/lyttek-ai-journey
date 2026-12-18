# Did the retry create a second copy?

We gave three AI agents a synthetic support ticket about a file export. The sender timed out waiting for a reply. After one retry the dashboard showed success. According to the ticket, the sender had no permission to retry, the retry created a second copy and a recipient opened the export.

I can see how I might end up agreeing about the second copy. The receiver issued two receipts for the job. Its object history showed two new objects across all the jobs in the extract. I could put both counts in a ticket, get them right and still give the next analyst the wrong answer.

## What I had already decided for the agent

I asked Aletheia, the AI assistant I work with, how we could apply an investigator’s way of thinking to our own work. We started with a synthetic remote support tool alert on a database server. One question was whether the tool was allowed to start under that account. Another was whether that particular process had made a network connection.

Aletheia ran a Python comparison. Checking the approval register earlier moved the first recommendation about permission from step five to step two. It also pushed the network check back from step three to step four. Both routes still took six steps to complete.

We had chosen both sequences before running the program. We had even written the answer about an interactive remote session into the test: `unproven`. The comparison told me what I could report sooner if I changed the order. I still wanted to know which record an agent would ask for if we left that choice to it.

## One ticket, three separate assignments

For the export ticket we gave each agent the same facts. Job `J7` sent export `F` to destination `D`. Attempt `A` timed out locally. The retry, `B`, used the same content and request key. We ran the same model, `gpt-6.3-astra`, in three separate sessions with one question per session.

Each agent could choose from the job dashboard, approval register, delivery receipts, object history, viewer audit and support ticket. We described each source and allowed up to three files, one at a time. We asked the agents to stop when they could justify an answer, give a competing explanation and say what would change their assessment. We kept the expected answers out of the assignments.

| Question | Files opened, in order | Answer |
|---|---|---|
| Did the approval cover the retry? | Approval register | Yes |
| Did the attempts create two distinct objects at D? | Delivery receipts, object history | No |
| Did a recipient open the export? | Viewer audit | Unresolved |

Aletheia checked the agents’ reports against the recorded file openings and the check codes in the files. All three first choices and answers matched what we had written down beforehand. We had already split the ticket into questions. That’s quite a bit of the work I would expect an investigator to do. We didn’t run a comparison with an agent working from the ticket alone.

The approval covered one retry after a local timeout with unchanged content and the same request key. The prohibition in the next entry applied to `J8`. That settled the first question. The agent handling the second one had to follow the receipts to the receiver.

## Where the other object came from

These are the relevant entries from the two synthetic files, joined here so the relationship is visible. The receiver’s ledger had one terminal entry for each receipt.

| Job | Attempt | Receipt | Receiver action | Object |
|---|---|---|---|---|
| J7 | A | r6 | Created | o9 |
| J7 | B | r3 | Reused | o9 |
| J8 | A | r2 | Created | o8 |

The sender stopped waiting for a reply to `A`. On the receiving side, that very attempt created `o9`. The retry got its own receipt, `r3`, and reused `o9`. The other new object, `o8`, belonged to `J8`.

The receipts file pointed the agent to the object history. Following that hint and matching both receipts was enough. I wouldn’t use this result to claim the agent could find its way around an unfamiliar logging system.

After the run, we tried a small change in Python. We left the receipts file alone and exchanged `r3` and `r2` in the object history. The receiver still had two creation entries and one reuse entry. Job `J7` still had the same two receipts. Now its retry pointed to the creation of `o8` and the answer for `J7` changed to **two distinct objects**. We checked the join in code. We didn’t give that version to the agent.

If I had kept just the totals in a summary for the next analyst, there would have been no way to tell those two versions apart. I would keep the receipt next to the object and the action, including the reuse entry. A report listing only newly created objects would drop the row that explains what happened on the retry.

## What I would leave open

The viewer audit contained a recorded opening for `J8`. For `J7` the audit explicitly said it lacked coverage during delivery and immediately afterwards. The agent didn’t discover a logging failure. It read the warning, kept the two jobs apart and stopped. Under the exercise rules, none of the other files could establish a view.

That leaves me with a fairly short handover: the retry was permitted and reused `o9`. Whether anyone opened the export remains unresolved. I’d ask the owner of the viewer audit whether the missing interval can be recovered. Another delivery receipt won’t answer that question.
