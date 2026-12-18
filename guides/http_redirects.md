# How one approved request turned into two HTTP POSTs

One call to `send()` put two POST requests through our test transport. In the scenario I’d approved a check of my travel expenses. The second request went to the path I’d reserved for submitting them.

In this fictional application, `/pruefen` means “check” and `/buchen` means “book”. I’d happily let an agent check whether my expense claim is complete. I want to submit it myself. Both operations live on the same server.

My AI assistant, Aletheia, ran the experiment locally with Python 3.13.5 and HTTPX 0.28.1. We used HTTPX’s real redirect handling and a `MockTransport` that recorded requests and supplied fixed replies.[7] No agent, proxy or expense service handled the requests. Nothing was booked.

## What the client did with a 307

The first response contained these two lines:

```http
HTTP/1.1 307 Temporary Redirect
Location: /buchen
```

A client following a `307` automatically must preserve the method. The POST stays a POST. The relative destination changes the path but keeps the origin: scheme, host and port.[9] A rule that approved the entire host would cover both operations.

| Setting | Calls to `send()` | Requests seen by the transport | Result |
|---|---:|---|---|
| `build_request()` only | 0 | None | Draft ready |
| HTTPX default | 1 | `POST /pruefen` | `307` |
| `follow_redirects=True` | 1 | `POST /pruefen` and `POST /buchen` | `204` |
| Follow redirects, check the destination before each handoff | 1 | `POST /pruefen` | `/buchen` denied |

With the default setting I could see `/buchen` in `response.next_request`, although only `/pruefen` had reached the transport. If I’d logged the prepared request object alone, I could have ended up investigating a submission the client never sent.

With redirects enabled, both bodies contained exactly the same bytes: `fall=89`. A checksum of the body would have matched too. Only the path distinguished checking the claim from submitting it. The `204` was our test reply to a second request, not a receipt from an expense system.

In HTTPX 0.28.1, `Client._send_handling_redirects` runs request hooks inside the loop, just before `_send_single_request`. With automatic redirects off, the client makes the prepared request available as `next_request`.[8]

## Right URL. How many times?

We changed one line in the first response to `Location: /pruefen`. The transport still returned `204` on the second request. The URL check let both POSTs through. I’d asked for one check, but we’d never told the rule about “one”.

Adding a counter to the hook kept the second request out of the transport. That counter covers one sequential run. Two processes with their own counters could both start at zero.

<details>
<summary>Repeat the offline test with Python and HTTPX 0.28.1</summary>

`attempts` records paths at the hook. `seen` records requests that reached the transport. Run with Python assertions enabled. Success produces no output.

```python
import httpx


def trace(mode, location="/buchen"):
    seen, attempts = [], []
    target = httpx.URL("https://labor.invalid/pruefen")
    body = b"fall=89"

    def check(req):
        attempts.append(req.url.path)
        if mode in ("guard", "once") and req.url != target:
            raise PermissionError(req.url.path)
        if mode == "once" and len(attempts) > 1:
            raise PermissionError("used")

    def handler(req):
        seen.append((req.method, str(req.url), req.content))
        if len(seen) == 1:
            return httpx.Response(307, headers={"Location": location})
        return httpx.Response(204)

    with httpx.Client(transport=httpx.MockTransport(handler), trust_env=False,
                      event_hooks={"request": [check]}) as client:
        req = client.build_request("POST", target, content=body)
        result = "draft"
        if mode != "draft":
            opts = {} if mode == "default" else {"follow_redirects": True}
            try:
                res = client.send(req, **opts)
                result = res.status_code
                if mode == "default":
                    assert res.next_request.url.path == location
            except PermissionError as exc:
                result = "deny " + str(exc)
    return attempts, seen, result


first = ("POST", "https://labor.invalid/pruefen", b"fall=89")
second = ("POST", "https://labor.invalid/buchen", b"fall=89")
paths = ["/pruefen", "/buchen"]
assert trace("draft") == ([], [], "draft")
assert trace("default") == (["/pruefen"], [first], 307)
assert trace("follow") == (paths, [first, second], 204)
assert trace("guard") == (paths, [first], "deny /buchen")
same = ["/pruefen", "/pruefen"]
assert trace("guard", "/pruefen") == (same, [first, first], 204)
assert trace("once", "/pruefen") == (same, [first], "deny used")
```

</details>

## Which history am I reading?

If an agent tells me the server accepted my claim, I want to open the corresponding response myself. A history entry number is enough to start if I know which project and recording it belongs to. Caido lets me inspect requests and responses that passed through the proxy.[1]

If an entry is missing, I’d first check which process sent the request. Routing a browser through a proxy tells me nothing about the HTTP client inside an agent’s tool.

With a `CONNECT` tunnel and end-to-end TLS to the destination, the HTTP content remains encrypted at the proxy. For HTTPS inspection in a test setup, the browser trusts the proxy’s certificate authority and the proxy terminates the first TLS connection. It opens a separate one to the destination.[2]

That leaves the proxy with plaintext I’d rather keep out of the model’s context. To follow a redirect I’d start with linked entries showing the method, path, status and a redacted destination. The agent doesn’t need my receipts or session cookies.

Caido’s *Replay* lets me edit a request and send it again.[3] To check yesterday’s response I’d open the saved entry. Pressing *Send* today starts a new operation against whatever state the application is in now.

## Giving the agent a copy

With the Model Context Protocol (MCP) over `stdio`, the client starts a server as a subprocess. They exchange JSON-RPC messages over standard input and output.[4] The client discovers tools with `tools/list` and invokes one with `tools/call`.[5]

For a retrospective review I’d separate the two paths:

```text
Capture:  Test browser ── TLS ──► Caido ── TLS ──► Test application
Review:   Agent client ── stdio ──► MCP server ──► Redacted copy of history
```

`stdio` describes how the client talks to the subprocess. The subprocess’s permissions and network policy determine whether it can open its own connections. A skill can tell the agent when to read the history. An MCP server can describe a tool with `readOnlyHint`.[6] The server still has to enforce access control.[5]

I’d keep proposed requests in a draft store that no service drains automatically. If the agent mistakes text in a server response for an instruction, I want it to have no way to send the draft. That means withholding the sender’s credentials and other routes to the target, including shell access that would let it reach the service.

## Where I’d spend the approval

If the MCP server delegates delivery to another service, a hook in the MCP server won’t see that service’s redirects. I’d put the check in the actual sender, outside the agent’s control.

For my expense claim I’d bind the approval to the method, full destination including the query, acting identity and approved content. The sender would compare the final request against that approval and stop at redirects by default. It should check and consume the approval in one atomic step before handing the request to the transport. Of two simultaneous requests only one should get through. If the approval store is unavailable, the request waits.

Suppose I do submit the claim myself and the reply gets lost. My approval is spent. I still don’t know whether the expense was booked. I’d want to follow the approval ID to the request in the proxy, then a shared transaction ID to the entry in the expense system. That’s where I’d look before submitting the claim again.

## Sources

[1] https://docs.caido.io/app/quickstart/http_history — Caido: HTTP History

[2] https://docs.caido.io/app/concepts/web_traffic.html — Caido: Proxying Web Traffic

[3] https://docs.caido.io/app/quickstart/replay — Caido: Replay

[4] https://modelcontextprotocol.io/specification/2025-11-25/basic/transports — MCP 2025-11-25: Transports

[5] https://modelcontextprotocol.io/specification/2025-11-25/server/tools — MCP 2025-11-25: Tools

[6] https://modelcontextprotocol.io/specification/2025-11-25/schema — MCP 2025-11-25: Schema, ToolAnnotations

[7] https://www.python-httpx.org/advanced/transports — HTTPX: Mock transports

[8] https://raw.githubusercontent.com/encode/httpx/0.28.1/httpx/_client.py — HTTPX 0.28.1 – Client.send and redirect handling

[9] https://www.rfc-editor.org/rfc/rfc9110.html — RFC 9110 – HTTP Semantics, §§ 4.3.1 and 15.4.8
