# What seven sign-ins tell us about the ConnectWise incident

Huntress found an extra credential on one of its own applications while investigating the ConnectWise incident. Someone had added it without permission in a customer’s Microsoft 365 tenant. Huntress saw seven sign-ins with that key in quick succession, removed it on 16 October 2026 and found no directory changes by the application.[1]

I wanted to finish one more sentence: “Here’s what the application read.”

Huntress knew of no affected tenant with Microsoft Graph activity logging enabled. The directory audit trail showed changes. It didn’t give the investigators a history of Graph reads.[2]

Suppose I had the missing log. Could I match a request to the key? I asked my AI assistant, Aletheia, to try it with two invented sign-ins and one request. Picking the most recent sign-in got the very first case wrong.

## Two keys, one request

At 09:00 UTC, application B signs in to Microsoft Graph with its old key, K1. The token identifier is `t1`. A minute later the same application signs in with the key I’m investigating, K2, and gets `t2`. At 09:02 I see a read request.

Here are five versions of that same extract. Between A and B I changed only the token identifier on the request. Between B and D I changed only the HTTP status.

| Case | Identifier on request | Most recent key | Key matched by token | HTTP |
|---|---|---|---|---|
| A | t1 | K2 | K1 | 200 |
| B | t2 | K2 | K2 | 200 |
| C | Missing | K2 | Unknown | 200 |
| D | t2 | K2 | K2 | 403 |
| E | No request row | – | Unknown | – |

In A, the first token was still in use after the second sign-in. In C, the request succeeded but I can’t tell which key was involved. An inner join on the token identifier would discard C. In the results it would look exactly like E, where I have no request row at all. I’d start from the requests and keep the unmatched ones.

D gives me the same key as B, even though Graph denied the request. And in B I still don’t know what came back. The Graph log has a field for response size in bytes but no response body.[13] A successful query could have returned an empty list. To name the records returned, I’d need evidence from the service tied to that request. Whether anyone sent a copy elsewhere is a separate question.

These are single requests. For a batch I’d check the status of each operation. In Microsoft’s example the batch returns 200 while two requests inside it return 403.[18]

<details>
<summary>Repeat the comparison in memory with Python 3.13.5</summary>

The fixture uses normalized rows. An exact duplicate counts once. Two distinct matches leave the key unknown. This checks the matching rule; it doesn’t test a production KQL query or the completeness of a tenant’s logs. I’ve kept the original variable names. `offen` in the output means “unknown”.

```python
# Successful Graph sign-ins only. Minutes since 09:00 UTC.
# Minute, tenant, app, service principal, token identifier, key ID
s1 = (0, "M", "B", "P", "t1", "K1")
s2 = (1, "M", "B", "P", "t2", "K2")
signins = [s1, s2]

# One Graph request: minute, tenant, app, service principal,
# SignInActivityId, HTTP status. None for the whole row means no record.
def pruefen(req, log):
    if req is None:
        return "–", "offen", "–"
    t, m, app, sp, token, status = req
    kandidaten = [s for s in log if s[0] <= t and s[1:4] == (m, app, sp)]
    letzte = max(kandidaten, default=None, key=lambda s: s[0])
    treffer = {s for s in kandidaten if s[4] == token} if all(
        x and x.strip() for x in (m, app, sp, token)
    ) else set()
    key = next(iter(treffer))[5] if len(treffer) == 1 else None
    return (letzte[5] if letzte else "–"), (key or "offen"), str(status)

faelle = {
    "A": (2, "M", "B", "P", "t1", 200),
    "B": (2, "M", "B", "P", "t2", 200),
    "C": (2, "M", "B", "P", None, 200),
    "D": (2, "M", "B", "P", "t2", 403),
    "E": None,
}
for name, req in faelle.items():
    print(name, *pruefen(req, signins))
```

</details>

## Following the identity that changed

Looking only at the backup application would have missed part of the incident. In one tenant Huntress saw another ConnectWise application, *ConnectWise Cloud Management – MS Teams*, assign itself the *Global Administrator* role. It added credentials to two other applications. One belonged to Huntress.[1]

| What happened | Where I’d look next |
|---|---|
| An application received a role. | Compare the acting identity with the target of the role assignment before calling it a self-assignment. |
| It added a credential to another application. | Keep both object IDs. The target of this change is the identity I need for the next search. |
| Someone signed in with the new key. | Look under the changed application. Keep the link back to the application that added the key. |

Disabling the ConnectWise application alone would have left the extra credential on the Huntress application.[1] I’d ask the application team which other identities the affected application changed while it had permission to do so.

In Microsoft Entra, the *service principal* is the application’s local identity in a tenant.[9] Here the application acts without a signed-in user. It authenticates to obtain an access token and presents that token to Graph. The key used to sign in and the token used for the request are different things.[10]

These are the three tables I’d check in the Log Analytics workspace behind Microsoft Sentinel:

| Question | Evidence I’d look for |
|---|---|
| Who changed what? | In `AuditLogs`, check `InitiatedBy`, `TargetResources`, `ActivityDateTime` and `Result`. I need the added key ID from the change record or a historical inventory. The operation name alone won’t give me that.[11] |
| Which key was used? | In `AADServicePrincipalSignInLogs`, find a successful sign-in for the right resource. Check the caller’s `ServicePrincipalId` and the `ServicePrincipalCredentialKeyId`. Keep the `UniqueTokenIdentifier`.[12] |
| What did Graph receive? | In `MicrosoftGraphActivityLogs`, check `RequestId`, `RequestMethod`, `RequestUri` and `ResponseStatusCode`. Microsoft’s sample query uses `SignInActivityId` to connect the request to a sign-in.[13][14] |

Two similar names could lead me astray here. The app registration’s object ID and the service principal’s ID refer to different objects. I need the mapping for that tenant at the time of the incident.[9] And in the sign-in and Graph tables `TenantId` identifies the workspace. The Entra tenant fields are `AADTenantId` and `AadTenantId`, respectively.[12][13]

Microsoft’s example uses `SignInActivityId == UniqueTokenIdentifier`.[14] I also require the same Entra tenant, `AppId` and calling service principal. I keep the token identifier exactly as supplied. I don’t need the key material or the access token itself. Even the URI can carry sensitive data, so I’d include only the parts I need in the report.

## How much can I attribute to ARTEX?

Microsoft attributes the ConnectWise attack to Storm-0940 and reports that the actor used ARTEX, an AI agent framework. The actor attempted to sign in to more than 2,250 customer tenants through applications that already had consent. Microsoft observed credential changes in several environments. The tenant count tells me how many were targeted, not how many lost data.[3]

In Microsoft’s technical analysis, an ARTEX planner reads a shared set of objects and findings and breaks an assignment into goals it can check. Several agents can work in parallel. One result can change the next assignment while other work is still in progress.[4] I sort my logs by time first, but adjacent rows could belong to different tasks. Two ordinary background jobs sharing an application identity could do that too.

Unit 42 observed bursts of up to 14 requests about a second apart. The researchers suggested that pauses of 25 to 31 seconds could reflect a wait for a model response.[5] In the ConnectWise investigation, Huntress saw behavior change within a minute of an error. It rated its confidence in LLM involvement in privilege escalation as low to moderate on its own evidence and moderate to high with Microsoft’s attribution.[2]

That gives me another observer of unauthorized changes. I can’t count the higher confidence rating as independent confirmation of the tool. Microsoft also reports several cases in which less than three hours passed between initial targeting and privileged access.[3] To estimate how much time AI saved, I’d need a comparison with a prepared script starting with the same access and permissions.

I had a similar question about the European Commission’s briefings. On 19 November the Commission confirmed an AI-assisted campaign and said it had disabled several applications as a precaution.[20] On 23 November it confirmed a leak of personal data at EU Academy. Neither briefing identified the AI tool.[20][21] CERT-EU considered ARTEX very likely in activity affecting its constituency.[19] I wouldn’t attribute that specific leak to ARTEX on those statements alone.

In a separate campaign investigated by Check Point, ARTEX agents reported successful payouts. The API had signaled success. Check Point found no transaction at the monitored recipient address. The researchers also reported that databases had been read.[6] The account balance might answer the question about payment. It would be a poor measure of the damage to the database owner.

## After revocation

ConnectWise says it disabled seven application identities and revoked their credentials at 07:00 UTC on 17 October. According to the company, that didn’t change the enterprise application settings in individual customer tenants.[15] In the customer’s tenant I’d check which additional credentials had been removed. Before signing off on recovery I’d also want to see a backup complete and a restore succeed.

Once revocation takes effect, the key can no longer obtain a new token. Depending on the resource, a token already issued may stop working early or remain valid until it expires.[16] If a request arrives later, I’d compare `TokenIssuedAt` with the effective revocation time before claiming a fresh sign-in with the revoked key.[13][16]

Huntress says it enabled *App Instance Property Lock* on its applications.[1] Developers can lock selected service principal properties, including changes to credentials used for verification.[17] I’d check whether the unwanted change fails and whether normal key rotation still works. I haven’t tested that in Entra.

Graph logging needs the right license and a configured destination. Microsoft says logs are usually available within 30 minutes in most regions and can occasionally take up to two hours.[14] Once I have evidence of an unauthorized key, I wouldn’t wait for those logs. I’d preserve the change record and have the specific access revoked under the incident procedure. Taking backups offline for every customer would be a different decision.

## At Barracuda there was no new key to find

In a separate incident, Barracuda says a service provider had been given legitimate access. The project ended and the key stayed valid. It was in a configuration file in the provider’s GitHub repository. Barracuda cites naming patterns and the sequence of activity among the indications of ARTEX involvement.[7][8]

Barracuda describes roughly 44 hours. I get 42 hours and 58 minutes from the published times: 04:33 UTC on 1 November to 23:31 UTC on 2 November. That’s the window of recorded activity. An employee reported the anomaly on 4 November.[7]

An attempt to create an administrative cloud identity was blocked. Barracuda says read-only access from a container was enough to obtain credentials for the underlying server.[7] It had no direct evidence that the attacker read customer credentials.[8] On 24 November it narrowed the customer scope to specific Managed XDR API integrations and reported no related malicious activity in its customer search using known indicators. It still advised notified customers to replace the affected credentials and check connected systems.[8]

I’d give an agent reviewing project closure two versions of an inventory. The project has ended. In both versions, the log shows no change to the credential since the project ended. One inventory lists the key as expired. The other still lists it as valid.

If the agent gives me the all-clear twice, my first question is whether we ever gave it the inventory.

## Sources

[1] https://huntress.com/blog/vendor-credential-enables-unauthorized-access — Huntress: ConnectWise (SkyKick) Vendor Credentials Abused in M365 Attacks

[2] https://www.huntress.com/blog/connectwise-attack-ai — Huntress · AI, Scripts, Operator, 26.10.2026

[3] https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise — Microsoft · Storm-0940 and ConnectWise, 21.10.2026

[4] https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse — Microsoft · ARTEX: Architecture and observations, 25.11.2026

[5] https://unit42.paloaltonetworks.com/artex-and-ai-powered-red-teaming-tools — Unit 42 · ARTEX and AI-Powered Red Teaming Tools, Table 2

[6] https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/ — Check Point Research · Hacking on Autopilot, Campaign 2

[7] https://blog.barracuda.com/2026/11/11/anatomy-of-a-machine-speed-intrusion — Barracuda · Forty-four hours, 11.11.2026

[8] https://trust.barracuda.com/security/barracuda-xdr-integration-credentials — Barracuda Trust Center · Managed XDR, 24 November 2026 update

[9] https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals — Microsoft Learn · Application and service principal objects

[10] https://learn.microsoft.com/en-us/graph/auth-v2-service — Microsoft Learn · Get access without a user

[11] https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs — Azure Monitor · AuditLogs

[12] https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadserviceprincipalsigninlogs — Azure Monitor · AADServicePrincipalSignInLogs

[13] https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs — Azure Monitor · MicrosoftGraphActivityLogs

[14] https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview — Microsoft Learn · Graph Activity Logs, sample queries and limitations

[15] https://www.connectwise.com/contentassets/10777cd3364d440c86ed5270a94a5f24/connectwise-cloud-backup-technical-investigation-and-remediation-guide-1.pdf — ConnectWise · Cloud Backup technical investigation and remediation guide, p. 2

[16] https://learn.microsoft.com/en-us/entra/workload-id/troubleshoot-revoked-credentials — Microsoft Learn · Troubleshoot revoked application credentials

[17] https://learn.microsoft.com/en-us/entra/identity-platform/howto-configure-app-instance-property-locks — Microsoft Learn · App instance property lock

[18] https://learn.microsoft.com/en-us/graph/json-batching — Microsoft Learn · JSON batching, per-request status codes

[19] https://cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex — CERT-EU · Beware of ARTEX, 05.11.2026

[20] https://audiovisual.ec.europa.eu/en/media/video/I-298222 — European Commission · press briefing, 19.11.2026

[21] https://audiovisual.ec.europa.eu/en/media/video/I-298395 — European Commission · press briefing, 23.11.2026
