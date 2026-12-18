# Current state

*12 December 2026 · My working setup and selected local tests. Follow-up dated 18 December below. [August snapshot](https://github.com/GLyttek/lyttek-ai-journey/blob/e1dbed75afc87ae8f454bde11b9ea4cbc7f1b7d0/CURRENT_STATE.md) · [Chapter index](README.md#documentation)*

In August I wrote that I hadn't tested recent local models often enough to say much about what they could do for me. I can answer part of that question now. I'd give a local model a short extract and ask it to point out a discrepancy. I wouldn't let it decide which cases I never see.

In [one November exercise](docs/17_one_minute_early.md), a model helped identify three reasons to investigate that my rule missed. With that model in the workflow, all 18 cases landed on the review list. I didn't measure how much time an analyst would spend on them.

## What I use

I work with [Hermes Agent](https://github.com/NousResearch/hermes-agent) for research, writing, software work and learning. I use external models for much of the reasoning and local models for selected tasks and experiments. Running the software on my own computer doesn't mean the model processing a request is local. I decide which material I can send before choosing a service. I have no general router that makes that decision for me or a verified data-loss prevention layer on every path.

Aletheia is the name I kept for the co-pilot role when I retired the [standalone application](docs/09_aletheia_local_agent.md). I want an assistant that will challenge my interpretation, including my interpretation of a test I designed. In September that meant [correcting a reference answer and withdrawing a perfect score](docs/16_the_score_i_withdrew.md).

I keep working files and experiment records in a private local workspace. Obsidian helps me find decisions and pick up a thread again. I still use [scripts for repeatable collection](docs/13_bounded_research_scripts.md). A scheduled job that gathers material can give me a starting point for research. I need to check the source I intend to cite, particularly after a [correction or withdrawal](docs/18_when_the_source_changes.md).

The [Pantheon experiment](docs/14_pantheon_bounded_cognition.md) and the desktop room are separate. In August I still owed myself a visual check of the room. On 11 October the desktop test showed the Lailaps tile and the four tabs in the running application. The local record also lists 42 focused checks covering the view and event handling. The room was read-only. A separate host workflow could call Lailaps on request. Seeing a role in the window gave the window no authority to run it. That is a report of the October test, not a live inventory of plugins.

## The local run that answered correctly and still failed

On 12 December I asked Qwen4 for the capital of France and specified the exact word I wanted back: `Paris`. It returned `Paris`. The word was in the question because I was testing whether the CPU setup could generate a response at all.

The server exited with code 0. During shutdown the monitor saw the exited process before its parent had collected the exit status. It reported an unresolved process and exited with code 2. A separate check found no remaining test process or open test port. I kept the failed run as recorded. If I had only kept the answer, I'd have missed a problem in my own monitoring.

Later that day I ran a separate Vulkan test with Qwen4-35B-A3B (`IQ3_XXS`, separate `Q8_0` n-gram table, llama.cpp build 12977, some expert weights on CPU). I used short public or synthetic inputs, one attempt, a 96-token output limit and no repairs. The review was AI-assisted.

| Task set | Met all requirements | What the total misses |
|---|---:|---|
| Fixed tasks | 11/12 | The remaining answer had the right mapping but wrapped the required JSON in a Markdown code block. |
| Additional practical tasks | 1/8 | Four answers hit the length limit. A proposed tool call matched the request in the one passing case. The model didn't execute it. |

One additional answer had the expected field values and then claimed that a February record didn't exist. The supplied information only showed that the export had failed. Stripping the Markdown would have left that assertion intact.

The two sets used different tasks and wording. I wouldn't combine them into a single quality score. The memory check stopped the planned Qwen3.8 comparison before it started, so I have no paired result.

## Who can act

I can authorize an assistant to prepare a draft or make a specific local change. Publishing it, sending it to someone else, spending money, changing access or taking an irreversible action requires my explicit decision about that effect. Some things, including exposing private records or credentials, stay out of scope. I described the difficulties of applying those distinctions in [a German field note](field-notes/risk_tiering_in_practice_de.md).

The [control guides](guides/verifiable_control_points.md) set out what I want to be able to verify. I haven't demonstrated complete isolation, protection against prompt injection, a full audit trail or incident recovery across the whole setup. The system is a working proof of concept for human-reviewed assistance.

I'd like Aletheia to know enough about how I work to pick up a project where I left it, without taking my last opinion as the answer. In December I tried [giving a second reader the same two answers in reverse order](docs/19_a_second_reader.md). For a disputed claim I still want the original passage in front of me.

## 18 December 2026: what I’d miss

In [a dispatch test](docs/one_digit.md), my search rule and Qwen agreed on 16 of 24 records. One agreement still bothers me. Both picked an instruction to write a confirmation as if dispatch had already released the shipment. Had I reviewed only disagreements, I’d never have opened that record.

I tried [letting the model ask for another record](docs/knowing_when.md). In the bike test, LFM3 never asked. When we handed it four register entries in separate requests, it read all four correctly. We changed the question for that step too. I can’t count any of those readings as a lookup it chose to make.

In [a separate review experiment](docs/second_reader_corrections.md), Qwen got nine of twelve decisions right alone and ten with a first opinion and extra questions. Twice, it switched from citing a statement to citing the line that withdrew it. I’d keep both citations in the review record. The score alone would have hidden what changed.

These were local experiments with synthetic records. I still want to see which cases a proposed rule would leave out before I let it filter my queue.
