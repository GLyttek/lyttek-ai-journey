# 11 — Production Reality Check: What failed when I ran the full pipeline

*February 2026 · Local pipeline test. I corrected the schema explanation and revisited the scores on 18 December 2026.*

> **Status:** Local case-study snapshot. Metrics and worker states are observations from the documented system at that time, not current service guarantees.

---

## The scores looked plausible

At the end of December 2025 the README said “Production Ready.” We had eight worker definitions, a queue for my approval and a vector store with roughly 195,000 chunks. When we fed real URLs into the queue, the videos came back with scores between 7.0 and 9.0.

The part of the program I thought was assigning those scores hadn’t run.

The other failures were easier to see. The database returned HTTP 500, workers started under the wrong Python interpreter, one worker couldn’t see a key the parent application could read, and a model endpoint returned 404.

We used Plan–Do–Check–Act (PDCA) to work through the failures. For each change, we identified a cause, made a small correction, followed an input through the affected steps and recorded the result. For the scorer, I needed to know which method ran and where the video ended up.

### Which code assigned the score?

In `youtube_processor_validated.py` we called `team_lead.validate_content_text(content)`. `ContentTeamLead` had no such method. Our exception handler caught the `AttributeError` and switched to a scorer that rewarded word count, headings and bullet points. A long document with plenty of headings could do well without anyone checking its claims.

We changed the call to:

```python
quality_score = team_lead.validate(
    worker_output=content,
    original_input=f"YouTube content analysis: {filename}",
    requirements={
        "brain_optimized_language": "Short sentences, active voice, concrete examples",
        "quality_minimum": "8.5/10 minimum for clarity, actionability, strategic value",
        "structure": "Metadata, Thesis, Synthesis, Implications, Critical Gaps",
        "actionability": "Clear next steps and concrete recommendations",
        "evidence": "All claims backed by source material"
    },
    worker_prompt="Content analysis following YT- Protocol v2.0"
)
```

This path sent the content to DeepSeek via OpenRouter for assessment of accuracy, completeness, actionability, structure and evidence. The returned scores ranged from 7.2 to 9.6. I had no independent quality scale against which to calibrate them.

One video scored 8.8/10 and went to `COO_REVIEW`. Another scored 9.4/10 and went to `CEO_QUEUE`. Both decisions matched the documented rule. I agreed with both, but neither example tested the cutoff at exactly 9.0.

### Which Python started the worker?

**Symptom**: `ModuleNotFoundError: No module named 'yt_dlp'` when processing YouTube URLs.

**Root cause**: All subprocess calls used `"python3"`, which resolved to the system Python at `/usr/bin/python3`. The actual working environment was a Miniconda installation with yt-dlp, chromadb, and all other dependencies. Three different files hardcoded `"python3"` in subprocess calls.

**Fix**: Replace `"python3"` with `sys.executable` in `youtube_processor_validated.py`, `content_queue_watcher_v2.py`, and `worker_controller.py`.

```python
# Before: resolves to wrong Python
cmd = ["python3", str(script), url]

# After: uses the same Python that's running the parent process
cmd = [sys.executable, str(script), url]
```

In this setup the parent process was already running in the environment I wanted for the worker.

### The key the worker couldn’t see

**Symptom**: HybridAI returned empty responses. No errors in logs.

**Root cause**: The key was available to the main application through its configuration loading path but was not present in the environment visible to the worker process. Python subprocesses normally inherit `os.environ` unless the caller supplies a replacement `env`; the original explanation incorrectly described non-inheritance as the default.

**Historical fix**: The worker-side module loaded the same `.env` file before making API calls. That restored service, but loading secrets implicitly during module import and manually parsing dotenv syntax created hidden coupling.

**Preferred durable pattern**: Load configuration once, pass only the variables required by that worker, and fail visibly when a required key is absent:

```python
child_env = {
    key: os.environ[key]
    for key in ("PATH", "HOME")
    if key in os.environ
}
child_env["OPENROUTER_API_KEY"] = settings.openrouter_api_key

subprocess.Popen(
    [sys.executable, str(worker_script)],
    env=child_env,
)
```

Today I’d use a maintained configuration library or a secret manager and check that the worker fails before sending a request if the required setting is missing.

### A 404 from the configured model

Requests to `mistralai/ministral-8b` returned 404. That was enough to stop this route. The response alone couldn’t tell me why the endpoint was unavailable.

We switched the default to `deepseek/deepseek-chat` and checked it with a direct API call. We also tried `google/gemma-3-27b-it:free` as a backup. I’d check where a fallback would send the data before enabling it.

### Which schema expected `topic`?

Our `/vector/stats` request failed with `sqlite3.OperationalError: no such column: collections.topic`.

I originally explained this backwards. The [0.4.24 schema](https://raw.githubusercontent.com/chroma-core/chroma/0.4.24/chromadb/migrations/sysdb/00001-collections.sqlite.sql) **created** `collections.topic`. A [later migration included in 1.4.1](https://raw.githubusercontent.com/chroma-core/chroma/1.4.1/chromadb/migrations/sysdb/00005-remove-topic.sqlite.sql) **dropped** it. An older client expecting that column against a migrated database fits the error. I can’t reconstruct the database’s migration history from the exception.

We upgraded the Python package from `0.4.24` to `1.4.1`. After the upgrade, the vector store served all 195,134 chunks again.

## Following a URL through the queue

This was the route we saw working after the changes:

```
URL in CONTENT_QUEUE.md
    ↓ content_queue_watcher_v2.py (detects new URLs, strips YouTube Radio params)
    ↓ youtube_processor_validated.py (yt-analyzer + 5min timeout)
    ↓ Team Lead Validation (OpenRouter/DeepSeek, 5-dimension scoring)
    ↓ Decision Gate:
        ≥9.0 → CEO_QUEUE (Pending_Approval/)
        7.0–8.9 → COO_REVIEW
        <7.0 → RETRY_QUEUE
    ↓ Audit Log: content_routing.jsonl
```

We also changed how the queue watcher handled three recurring problems:

- **Retry logic**: Persistent failure tracking per URL, max 3 attempts before permanent skip
- **YouTube Radio stripping**: `&list=RD*` parameters caused yt-dlp to hang; we stripped them before processing
- **Playlist skipping**: Standalone playlist URLs are flagged for manual handling instead of crashing the pipeline

## Metrics: Before and After

| Metric | Before Phase 11 | After Phase 11 |
|--------|-----------------|----------------|
| Workers listed as running | 4/8 | 7/8 (all seven daemons) |
| Content Validation | Basic heuristic (always) | LLM-based via OpenRouter |
| Vector DB | Broken (500 Error) | 195k chunks, serving |
| OpenRouter | 404 for the configured model | `deepseek-chat` responded |
| API Keys in Workers | Missing | Made available to workers; later review recommends explicit scoped passing |
| Content Queue Backlog | 90 URLs (stalled) | 79 URLs (processing) |
| CEO Documents in Root | 46 files | 12 strategic references |

## Worker Status After Hardening

| Worker | Type | Status | Function |
|--------|------|--------|----------|
| email_worker | daemon | running | Email classification + key points |
| content_worker | daemon | running | YouTube video analysis (YT- Protocol v2.0) |
| research_worker | daemon | running | Perplexity-based research |
| writer_worker | daemon | running | Content generation (LinkedIn, Blog, YouTube) |
| content_queue_watcher | daemon | running | Monitors CONTENT_QUEUE.md |
| writer_queue_watcher | daemon | running | Monitors Writer_Queue/ |
| action_executor | daemon | running | Executes approved actions |
| coo_secretary | one-shot | by design | Workspace cleanup (not a daemon) |

I’d have misread that last row if I’d used eight running processes as the target. `coo_secretary` ran on demand or on a schedule and exited after cleanup.

## What we deferred

At roughly 50 documents a week I wanted to record why I rejected a document before paying for a second model to challenge every output. A rejection log would tell me about my own decisions. It couldn’t tell me which errors both the first model and I had missed.

| Idea | Why Not Now |
|------|-------------|
| Adversarial validator | Record rejection reasons in `rejection_log.jsonl` first. We hadn’t measured the benefit of a second pass. |
| Failure simulation and automatic rule generation | We had logged fewer than twenty failures. I wanted more examples before deriving rules. |
| Emergency Autonomy Mode | System should pause on failure, not escalate autonomy |
| Needs_Review UI | Backend endpoints exist; UI can wait until the queue grows |
| Autonomy Score Display | Read-only metric, low urgency |

The database error would have stopped me. The scores might not have. If I repeated that February run, I’d deliberately break the validation call once and look for the fallback in the audit log. Could I tell from the record alone which scorer had handled my video?
