# Lyttek AI Journey

In a synthetic test, I moved the start of job V10 from 08:16 to 08:14 UTC. I left the approval at 08:15. Both local models still said the job had started after approval. They cited the two records that showed it hadn’t.

I work in IT security. Before I let a tool sort my work list, I want to see what it leaves out. In a second experiment, adding Bonsai to a fixed rule picked up three more reasons to investigate. The resulting list included all 18 cases, even the seven with nothing to report. [One minute early](docs/17_one_minute_early.md) has the synthetic records and a [scorecard you can check](field-notes/triage_scorecard.md).

My earliest surviving record is [a conversation with Pi](docs/prologue_pi_2023.md) in May 2023 about the kind of help I wanted from AI. I liked the idea of a ferryman who could help me cross without choosing the destination. By March 2024 I was publishing small Python experiments. In late 2025, when I started building queues and workers, I had to decide which choices I was prepared to hand over.

**[Current state · 12 December snapshot and 18 December follow-up](CURRENT_STATE.md)** · [Chapter index](#documentation) · [December experiments](#december-experiments) · [Practical guides](#practical-agent-security-guides)

## Where to start

- **Human judgment:** [The Ferryman Before the System](docs/prologue_pi_2023.md) → [Questions That Survived](docs/15_questions_that_survived.md) → [A second reader](docs/19_a_second_reader.md)
- **Security analysis:** [The score I withdrew](docs/16_the_score_i_withdrew.md) → [One minute early](docs/17_one_minute_early.md) → [Verifiable Control Points](guides/verifiable_control_points.md)
- **Local models and memory:** [Early LLM Patterns](docs/08_early_llm_patterns.md) → [Running Bonsai on AMD](docs/12_bonsai_1bit_local_deployment.md) → [When the source changes](docs/18_when_the_source_changes.md)
- **Running an agent:** [First Automation](docs/02_first_automation.md) → [Aletheia](docs/09_aletheia_local_agent.md) → [When Agentic Research Needed Less Agency](docs/13_bounded_research_scripts.md)
- **What I might miss:** [The record I would never have read](docs/one_digit.md) → [Should “I don’t know” trigger a lookup?](docs/knowing_when.md) → [When the second reader cited the correction](docs/second_reader_corrections.md)

## What you can check here

This is my engineering journal. It contains dated accounts, selected code excerpts and local experiments. I use Hermes Agent for day-to-day work. Aletheia is the co-pilot role I kept after retiring my own command center. I decide what gets published, which changes to authorize and what risks to accept. The [December snapshot](CURRENT_STATE.md) separates that working arrangement from the controls I still want to test.

The WhatsApp export stays private. The first public code I can point to is in [`GLyttek/myscripts`](https://github.com/GLyttek/myscripts). Its 2024 history includes:

- a [local-model comparison script](https://github.com/GLyttek/myscripts/commit/080422481e981934c573f36fb41d3624aa7900d9);
- a [Claude API document experiment](https://github.com/GLyttek/myscripts/commit/0b19f0669b38ef0de03352d0a76de269122d5f00);
- a [Groq/Mixtral chatbot](https://github.com/GLyttek/myscripts/commit/ef2bffa9de363ee6660221c37c57d8fbef98e5ab);
- a [local Whisper and API summarization pipeline](https://github.com/GLyttek/myscripts/commit/50e128f7453da379feda240ead4cb633688394fd).

I keep those scripts as learning artifacts. The `llm-experiments/` collection grew in 2026. Their presence now doesn't date them to 2024. The chapters are a reading order, not a release history.

## Evidence convention

I distinguish what I **observed** in a run from an **external** claim, my **interpretation** and a **recommendation**. A public commit can show you the code. A case table lets you check my arithmetic. Neither gives you my private run environment. When I rely on a retained local record or on recollection, I say so. I used AI assistance to prepare this documentation and to run or review parts of the experiments.

The July and August reviews corrected earlier claims. The December chapters add results and link back to the questions that led to them. Historical chapters keep their dates. The [previous snapshot](https://github.com/GLyttek/lyttek-ai-journey/blob/e1dbed75afc87ae8f454bde11b9ea4cbc7f1b7d0/CURRENT_STATE.md) preserves what I could say in August.

## Documentation

| Chapter | Period | Description | Status |
|---|---|---|---|
| [Prologue — The Ferryman Before the System](docs/prologue_pi_2023.md) | May 2023–Jan 2025 | Early conversations about trust, memory, care, and AI as a ferryman | Historical reflection |
| [00 — From Conversation to Code](docs/00_prequel_experiments.md) | Feb–Aug 2024 | Local models, APIs, RAG, and document-generation experiments | Historical evidence review |
| [01 — Genesis](docs/01_genesis.md) | Oct 2025 | How conversational coding became a file-based workflow | Historical account; claims corrected against retained artifacts |
| [02 — First Automation](docs/02_first_automation.md) | Nov–Dec 2025 | File-based workers, dashboards, queues, and early routing | Historical evidence review |
| [03 — Security Evolution](docs/03_security_evolution.md) | Jan–Feb 2026 | What PromptShield and the cost tracker actually controlled | Historical implementation review |
| [04 — Multi-Agent Architecture](docs/04_multi_agent.md) | Feb 2026 | Queues, model roles, approval gates, and failure propagation | Historical architecture review |
| [05 — Lessons Revisited](docs/05_lessons_learned.md) | Feb 2026 / Jul 2026 | What survived later operational use and what did not | Historical reflection with corrections |
| [06 — AI Agents Training](docs/06_ai_agents_training.md) | Feb 2026 / Jul 2026 | Reliability through evidence, bounded authority, and evaluation | Corrected training notes; original video remains historical |
| [07 — ACE Framework Exploration](docs/07_ace_framework_exploration.md) | Feb 2025 / Jul 2026 | What the retained six-layer prototype implemented and simulated | Historical code review |
| [08 — Early LLM Patterns Revisited](docs/08_early_llm_patterns.md) | Aug 2024–Feb 2025 | Prompt chains, RAG, tool loops, and routing under review | Historical pattern review |
| [09 — Aletheia](docs/09_aletheia_local_agent.md) | Feb 2026 / Aug 2026 | Standalone prototype, audit findings, and transition into Hermes | Historical architecture review |
| [10 — Novaterra Story Engine](docs/10_novaterra_story_engine.md) | Aug 2024 / Feb 2026 / Jul 2026 | A 12-chapter drafting engine, model comparison, and rule-based checks | Historical artifact review |
| [11 — Production Reality Check](docs/11_production_reality_check.md) | Feb 2026 | A silent fallback, the wrong Python and a schema mismatch | February run; December corrections |
| [12 — Bonsai 1-bit Local Deployment](docs/12_bonsai_1bit_local_deployment.md) | Apr 2026 / Oct follow-up | AMD ROCm deployment and a later check on units in a summary | Separate local tests |
| [13 — When Agentic Research Needed Less Agency](docs/13_bounded_research_scripts.md) | Jul 2026 | Replacing brittle model-driven research crons with bounded scripts | Verified local case-study snapshot |
| [14 — Pantheon Bounded Cognition](docs/14_pantheon_bounded_cognition.md) | Aug 2026 | How the bounded-cognition experiment differs from ACE and what a rejected extension showed | Bounded experiment note; separate from Pantheon Agent Room |
| [15 — Questions That Survived](docs/15_questions_that_survived.md) | May 2023–Aug 2026 | What the early Pi questions became after APIs, local models, Claude Code, agent experiments, and Hermes | August reflection; private archive and public links |
| [16 — The score I withdrew](docs/16_the_score_i_withdrew.md) | Sep–Oct 2026 | A bad reference answer, reused cases and the gap between a correct conclusion and a usable draft | Local pilot and correction |
| [17 — One minute early](docs/17_one_minute_early.md) | Nov 2026 | Two models cite the right records and get the time order wrong | Synthetic cases and [scorecard](field-notes/triage_scorecard.md) |
| [18 — When the source changes](docs/18_when_the_source_changes.md) | Nov 2026 | Following a corrected assignment through an index and trained weights | Synthetic CPU experiment, no LLM |
| [19 — A second reader](docs/19_a_second_reader.md) | Dec 2026 | A research skill, twelve paired decisions and a second model reading in both orders | Local A/B test with verdict table |

## December experiments

| Experiment | Period | Description | Status |
|---|---|---|---|
| [Can a GGUF Model Carry Malware?](docs/gguf-malware.md) | Dec 2026 | A campaign rule picked up a warning about the very indicator it was looking for. | Synthetic files; no malware samples |
| [Detection Is Not Evidence of Execution.](docs/gguf-detection.md) | Dec 2026 | Why I checked the position of two eight-byte fragments inside their tensors. | Three local files and a separate comparison |
| [Building an AI Model Security Scanner.](docs/gguf-scanner.md) | Dec 2026 | A file can pass the static checks and still be on hold. | 34 synthetic cases, two runs |
| [The record I would never have read](docs/one_digit.md) | Dec 2026 | A search rule and Qwen agreed on 16 records. One agreement turned a quotation into evidence. | 12 synthetic pairs, CPU and Vulkan |
| [Should “I don’t know” trigger a lookup?](docs/knowing_when.md) | Dec 2026 | When a model can request another record, does it ask? | Separate shipment and bike tests with synthetic records |
| [When the second reader cited the correction](docs/second_reader_corrections.md) | Dec 2026 | A second reader improved the score and cited a withdrawal as proof | Twelve synthetic records, paired decisions |
| [The newline that stopped my Nanbeige test](docs/nanbeige-output-budget.md) | Dec 2026 | Two one-byte edits to a chat template and what they changed in six prompts | Offline replay; no model answers |
| [Did the retry create a second copy?](docs/choosing_evidence.md) | Dec 2026 | Three sessions of the same model choose evidence for one synthetic export ticket | Receipt matching and a separate Python countercheck |
| [The missing test had a passing result](docs/the-missing-test.md) | Dec 2026 | A test for document 50 called the function with 49. Which report caught it? | Synthetic Python experiment with runnable example |
| [The comment that used to say “Thanks!”](docs/triage-cache-key.md) | Dec 2026 | Two caches return one review comment each, but only one returns the current report | Offline Python replay with fixed answers |
| [What survives a Hermes Kanban handoff?](docs/what-survives-the-handoff.md) | Dec 2026 | What happened to a research finding after I archived the task | Offline test with Hermes v1.0.4 |
| [Should a jump still count after I release the button?](docs/jump_before_landing.md) | Dec 2026 | Turning playtester feedback into a test for a coding agent | Synthetic input replay in Python, no engine or model |
| [What would a second AI agent have to check?](docs/second-agent-review.md) | Dec 2026 | The same three records, but only one run reported the new entry | Offline collector replay with synthetic feeds; no reviewer model |

## Practical agent-security guides

I use these as design and review notes. A control listed here still needs to be tested where it will run.

- [Secure Agent Control Plane](guides/secure_agent_control_plane.md) — separate model proposals from authorization, execution, egress and verification.
- [MCP Least Privilege and Tool Scoping](guides/mcp_least_privilege.md) — inventory servers, minimize tool exposure, protect credentials and control cross-server data flow.
- [Defensive Rules for Coding Agents](guides/defensive_coding_agent_rules.md) — repository instructions plus the deterministic controls that must enforce them.
- [API Security by Design](guides/api_security_by_design.md) — make actors, resources, relationships, states and negative authorization cases explicit before generation.
- [Verifiable Control Points](guides/verifiable_control_points.md) — define where a control runs, what it blocks and which evidence proves its operation.

### Worked examples

- [What seven sign-ins tell us about the ConnectWise incident](guides/connectwise_sign_ins.md) — follow a credential change across identities and check a Graph request against two synthetic sign-ins.
- [How one approved request turned into two HTTP POSTs](guides/http_redirects.md) — watch HTTPX follow a redirect offline and check what a single-use approval would have to cover.
- [Can blocking a model request stop a running export?](guides/honeytoken-stop.md) — a Python test of queued and running exports, cancellation and the timing of a worker’s permission check.
- [The next edit: what a pixel-perfect SVG can lose](guides/the_next_edit.md) — check which objects still change together before letting a tool replace the working file.
- [Can I tell which five videos were copied?](guides/which_five_videos.md) — how to check a report when the source has changed and two uploads share a title and view count.
- [What happens when the AI is right?](guides/review_practice.md) — a recovery exercise for reviewers who have to decide when to leave a report alone.
- [Did the agent get better, or did it leave out the difficult cases?](guides/agent_handoffs.md) — compare a briefing with the assigned cases before and after a reviewer intervenes.
- [Would I accept the same answer after the minutes changed?](guides/missing-evaluation.md) — check whether a review covers the source revision behind an unchanged answer.
- [Which photo goes with which ticket?](guides/goldfish-review.md) — test an agent handoff by finding two answers that both satisfy the written instructions.

### Field notes in German

- [Risk Tiering in der Praxis: Was funktioniert hat und was nicht](field-notes/risk_tiering_in_practice_de.md) — local successes, classification failures, approval fatigue and the boundary between recommendation and enforcement.
- [Nordlicht: Die richtige Quelle stand am falschen Punkt](field-notes/nordlicht_quellen_de.md) — how removing duplicate source lines changed which reference appeared under a study note.
- [Der Käsekuchen](field-notes/der_kaesekuchen_de.md) — what I would have lost if I’d asked Pi for a summary of our conversation about ISO 27001.
- [Shards. Aber wo ist dann das Modell?](field-notes/shards_de.md) — what I bring to a new chat when the model gets none of our previous conversation.
- [Wie wir Jev die Lösung mitgeschickt haben](field-notes/jev_de.md) — how our Jev test gave away the answers in the case names, and what the scores could no longer tell me.
- [Die Sekunde, mit der wir unseren eigenen Test sabotiert haben](field-notes/unser_eigener_test_de.md) — why I had a time limit for a pause confirmation but no idea how long it would take.

## Security notice

Some historical examples contain approaches that later proved incomplete:

- regex checks and prompt delimiters do not neutralize prompt injection;
- generated classifications and scores are not self-validating;
- local services still need deliberate binding, authentication, and browser-origin controls;
- tool-using agents need capability limits and commit-time approval for consequential effects;
- model and container examples need pinned sources, revisions, and reproducible tests.

Do not deploy excerpts unchanged in a sensitive environment.

## Training, research, and related work

- [AI Agents Workshop](workshops/AI_Agents_Workshop_Outline.md) — revised public outline with exercises, evidence boundaries, and facilitator guardrails
- [Training video](https://youtu.be/64qeuW15J8g) — unedited February 2026 presentation snapshot; later corrections live in Chapter 06 and the workshop outline
- [Redefining Efficiency in AI](whitepapers/Redefining%20Efficiency%20in%20AI%20The%20Impact%20of%201.58-bit%20LLMs%20on%20the%20Future%20of%20Computing.pdf) — canonical 2026 re-export of the 2024 paper text, with an evidence-based [2026 retrospective](whitepapers/1_58_bit_llm_retrospective_2026.md)
- [`GLyttek/myscripts`](https://github.com/GLyttek/myscripts) — the public starting point: early Python experiments, tools, and prototypes preserved as a historical workshop

External influences referenced in historical chapters include David Shapiro's [ACE Framework](https://github.com/daveshap/ACE_Framework), [OpenAI Agent Swarm / HAAS](https://github.com/daveshap/OpenAI_Agent_Swarm), and [GATO Framework](https://github.com/daveshap/GATO_Framework). I used `GOTCHA` for an internal checklist. [Chapter 03](docs/03_security_evolution.md) explains the gap in my notes.

## Repository checks

Run:

```bash
python3 scripts/check_docs.py
python3 scripts/check_docs.py --external
```

The default check validates local Markdown links and confirms that every numbered chapter is indexed here. The optional external pass probes external Markdown links, treating confirmed 404/410 responses as failures and reporting access blocks or transient network errors separately.

## License

MIT License — see [LICENSE](LICENSE).
