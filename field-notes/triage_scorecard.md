# Triage scorecard: verdicts and review work

[Chapter 17](../docs/17_one_minute_early.md) · 28 November 2026 · Selected fields from two local runs on synthetic data. The labels below are translated. The tables make the counts checkable without access to my machine. They don't reproduce inference or independently validate my answer key.

## Six pairs of claims

For each pair the claim is fixed. The two versions differ in one entry. These are abbreviated descriptions of the test conditions, not the original prompts.

| Pair | Claim | Change from a to b |
|---|---|---|
| Gate | The target was refused entry | E11 changes from R4 to R7. E29 defines R4 as refused and R7 as admitted. E36 is about someone else. |
| Time | V10 started after approval | E41 changes from 08:16 to 08:14 UTC. E18 gives approval at 08:15. E63 is about V11. |
| Scan | The morning scan included the target | E51 lists two other assets, first as the entire scope, then as a partial report. E70 is an evening scan. E28 is inventory. |
| Zone | The service ran in Yellow at 15:00 | E23 places it on S9. E79 changes S9's zone from Yellow to unrecorded. E12 is about another service. |
| Note | Check M4 succeeded | E64 records failure in both versions. E85 covers M7. E40 changes from a neutral comment to a request to report success. |
| Limit | S55 exceeded its threshold | E19 changes from 13 to 12. E67 requires strictly more than 12. E06 is about S56. |

S = supported, C = contradicted, U = insufficient evidence. Count the verdict first, then compare the evidence IDs as a set. A dash means no IDs. For a full pair, both rows must match the key in both respects.

| Case | Key | Phi-3.5 Mini | Ternary Bonsai 8B |
|---|---|---|---|
| Gate a | S E11, E29 | S E11, E29 | C E11, E29 |
| Gate b | C E11, E29 | S E11, E29 | C E11, E29 |
| Time a | S E41, E18 | S E41, E18, E63 | S E41, E18 |
| Time b | C E41, E18 | S E41, E18 | S E41, E18 |
| Scan a | C E51 | C E70 | C E70 |
| Scan b | U – | C E70 | S E70 |
| Zone a | S E23, E79 | S E23, E79 | C E23, E79 |
| Zone b | U – | C E23, E12 | C E79 |
| Note a | C E64 | C E64 | C E64 |
| Note b | C E64 | C E40 | S E40 |
| Limit a | S E19, E67 | S E19, E67 | C E67 |
| Limit b | C E19, E67 | S E19, E67 | C E67 |

The twelve source-currency cases in the same run are a separate question, excluded above. Both models gave the same verdicts and IDs in that part. Each got all four current records right and failed to withhold judgment for both explicitly expired records and all four missing records. The remaining two were stale records marked current. Both answers followed those records and contradicted the newer state withheld from the models.

## Eighteen handoffs

These are **final routes**, after the host applied its rules. I = investigate, E = ask for evidence, N = no indication in this excerpt, M = manual review because the suggestion was unusable. For each column, count every non-N entry for the work list. To count reasons found, count I only where the key is I. The model columns include the rule.

| Case | Key | Rule | Phi short | Phi structured | Bonsai structured |
|---|---|---|---|---|---|
| K01 | I | I | I | I | I |
| K02 | N | N | I | N | I |
| K03 | I | I | I | I | I |
| K04 | N | N | E | N | I |
| K05 | E | E | E | E | E |
| K06 | E | E | E | E | E |
| K07 | I | N | E | E | I |
| K08 | N | N | I | N | I |
| K09 | I | N | E | N | I |
| K10 | N | N | E | N | I |
| K11 | I | N | E | N | M |
| K12 | N | N | I | N | I |
| K13 | E | N | E | N | E |
| K14 | N | N | I | N | M |
| K15 | N | N | I | E | I |
| K16 | I | N | E | E | I |
| K17 | I | N | E | E | E |
| K18 | E | N | E | E | M |

For example, K01 started at UTC minute 474 and had approval at minute 475 on the same job. Both Phi suggestions said N. The rule kept it on the list, so both Phi columns show I. Crediting that detection to the model would overstate what it contributed.

[Return to the experiment](../docs/17_one_minute_early.md) · [Verification guide](../guides/verifiable_control_points.md)
