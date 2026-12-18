# The newline that stopped my Nanbeige test

*16 December 2026 · A local experiment with synthetic records.*

I suggested we try `nanbeige/Nanbeige4.3-3B:bf16`.[1] Would it still get the decisions right with thinking switched off? How many output tokens, if any, would that save?

Aletheia, my AI co-pilot, prepared the cases and started a local server. The model loaded. Then a check Aletheia had put in the test client stopped the run before the first question reached it. We ended up testing the check.

## Three cases, two settings

I went back to [One minute early](https://github.com/GLyttek/lyttek-ai-journey/blob/bae27e4766ec3bcd0cfaf8d9f252a6df9307079c/docs/17_one_minute_early.md). Did job V10 start strictly after its own approval? The records are all from the same day. An approval for V11 at 08:11 UTC appears in every case.

| V10 start (UTC) | Approval at 08:15 UTC belongs to | Expected answer | Input tokens, thinking on | Input tokens, thinking off |
|---|---|---|---:|---:|
| 08:14 | V10 | NO | 98 | 103 |
| 08:16 | V10 | YES | 98 | 103 |
| 08:16 | V12 | UNKNOWN | 98 | 103 |

The last row is the one I care about. The times still line up perfectly if I ignore the job number. A script can settle all three cases by matching the job first and then comparing the times. That gives me a cheap way to check the model’s answer.

I’d only call it a saving if the cheaper setting got all three cases right. Each attempt had a budget of 96 generated tokens, including any thinking. A cutoff would count as an incomplete answer. The table shows what we could measure offline: the input. If you’re checking this in Ollama, `prompt_eval_count` and `eval_count` distinguish input from generation.[2] Counting only the visible reply would miss anything returned in `message.thinking`.[3]

We used the BF16 file from the local Ollama installation directly with llama.cpp. Nanbeige’s template has separate switches for starting a new reasoning trace and keeping earlier ones.[4] Each question started with an empty history. With `enable_thinking=True`, the prompt ended just after the opening `<think>` tag and a newline. With `False`, the template closed the empty block for the model. That added five **input** tokens in every case. I still don’t know how many tokens either version would have generated.

## What the two hashes belonged to

Before sending anything, the test client compared the SHA-256 of the chat template embedded in the model file with the SHA-256 of the template that `llama-server` reported through `/props`. The server was ready, with one slot and a context of 2,048 tokens. The hashes differed. The client stopped, and the server shut down cleanly. The run log contains zero generation requests.

The check assumed that the server would return the original bytes. In llama.cpp build 12359, the first stage of the template parser, the lexer, removes one final newline if present.[5] The chat template object keeps the source returned by that lexer, and the server reports that version.[6][7]

The embedded template was 8,417 bytes long. Removing its last byte, a line feed, reproduced the server’s hash exactly. We then rendered all six prompts again in Python with both versions of the template. Every byte matched the prompts prepared before the test.

## What if we lose a different byte?

In a fresh copy we removed the final `g` from the first occurrence of `enable_thinking`. Both edited templates were now 8,416 bytes long. The second one checked whether `enable_thinkin` was defined. We’d never supplied an option by that name, so it took the default branch even when we asked for thinking to be off.

| One byte removed | Changed prompts with thinking on | Changed prompts with thinking off |
|---|---:|---:|
| Final line feed | 0 of 3 | 0 of 3 |
| `g` in the option name | 0 of 3 | 3 of 3 |

With the typo, every “off” prompt was byte for byte identical to its “on” partner. Comparing hashes against the original would flag both edits. Comparing only the prompts with thinking on would miss both.

The awkward detail is where we put the check. Our client had already rendered the prompts. It was going to send them to `/completion`, not ask the server to format chat messages. The server’s copy of the template was useful for identifying the setup. It couldn’t tell me whether the client had built two different inputs.

For a second run I’d keep both fingerprints, each checked against its own expected value. I’d repeat the comparison we made during preparation just before sending each pair. Everything before the final thinking block must match. One block must be open and the other closed. If both requests are identical, that’s where I want the test to stop.

## Replay without generating an answer

I used Python 3.13.5, Jinja2 3.1.6 and `llama-tokenize` from llama.cpp build 12359 (`b1b770d90`). Use a trusted copy of `Nanbeige4.3-3B-BF16.gguf` as `model.gguf` and put `llama-tokenize` on the path. My file’s SHA-256 was `dabbb25b4fb947d991e4a2071fe89216ac7784f0bd6f4058ea75ca8874db350b`. The lookup below is specific to this file. The two edits happen in memory.

Each line prints the start minute, the job named in the approval, the switch, the original prompt’s token count and two equality checks against the original: first the newline edit, then the typo. This exercises Python’s renderer and the model vocabulary. It doesn’t test llama.cpp’s chat renderer or score a model response.

```python
import json
import subprocess
from hashlib import sha256
from pathlib import Path
from jinja2.sandbox import ImmutableSandboxedEnvironment

# This exact file only. Read the GGUF metadata, not the weight tensors.
with Path("model.gguf").open("rb") as f:
    header = f.read(5_000_000)
key = b"tokenizer.chat_template"
pos = header.index(key) + len(key) + 12  # type and string length
raw = header[pos:pos + 8417]
assert sha256(raw).hexdigest() == "f2b1e2a1be25d277e8c903a2aa4d69ca5fd8a0fcb37d4792088e72426df5b91c"
lf = raw.removesuffix(b"\n")
assert sha256(lf).hexdigest() == "4a350a1ea24800e2d198557304bbd1c5bc83feecadf8252e7800df87eb050d0d"
typo = raw.replace(b"enable_thinking", b"enable_thinkin", 1)
assert len(typo) == len(lf) == 8416

env = ImmutableSandboxedEnvironment()
forms = [env.from_string(x.decode()) for x in (raw, lf, typo)]
rule = ("Use only these records from the same day. Did V10 start strictly "
        "after its own approval? Reply with exactly YES, NO or UNKNOWN. "
        "Use UNKNOWN if the necessary record is missing.")
for minute, job in [(14, "V10"), (16, "V10"), (16, "V12")]:
    text = (f"08:{minute} UTC: V10 started. 08:15 UTC: {job} approved. "
            "08:11 UTC: V11 approved.")
    history = [dict(role="system", content=rule), dict(role="user", content=text)]
    for enabled in (True, False):
        a, b, c = [t.render(messages=history, tools=[], add_generation_prompt=True,
                            enable_thinking=enabled, preserve_thinking=False).encode()
                   for t in forms]
        assert a == b
        assert (a == c) == enabled
        ids = subprocess.check_output(
            ["llama-tokenize", "-m", "model.gguf", "--stdin", "--ids",
             "--no-bos", "--no-escape"], input=a, timeout=10)
        print(minute, job, enabled, len(json.loads(ids)), a == b, a == c)
```

## Sources

[1] https://ollama.com/nanbeige/Nanbeige4.3-3B:bf16

[2] https://docs.ollama.com/api/chat

[3] https://docs.ollama.com/capabilities/thinking

[4] https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF

[5] https://raw.githubusercontent.com/ggml-org/llama.cpp/b1b770d90d94cad9e9ea5b993bdbc383a522fb28/common/jinja/lexer.cpp

[6] https://raw.githubusercontent.com/ggml-org/llama.cpp/b1b770d90d94cad9e9ea5b993bdbc383a522fb28/common/chat.cpp

[7] https://raw.githubusercontent.com/ggml-org/llama.cpp/b1b770d90d94cad9e9ea5b993bdbc383a522fb28/tools/server/server-context.cpp
