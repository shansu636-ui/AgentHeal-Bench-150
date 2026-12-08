# AgentHeal-Bench-150 (Preview)

**Real-world tool-calling failure & self-healing trajectories — 150-sample evaluation preview.**

Open-source models rarely fail on the first answer. They burn tokens in retry loops when APIs return real errors: a `400` on an argument type, a `409` on a stale cursor, a `429` with a `Retry-After` header nobody parsed. This preview exists so you can measure that failure mode on your own model before you spend anything.

Every sample contains a deterministic ground truth, so results are verifiable by script — not by vibes.

---

## What's inside

150 records, JSONL, one object per line:

```json
{"id": "preview-001", "tier": "Tier-2", "messages": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]}
```

Each record gives you:

- A tool contract (name, parameters, required fields)
- The actual failing call an agent made, with literal JSON arguments
- The real error payload returned by the server
- A root-cause analysis, the corrected call, and one prevention rule

## Failure modes covered (12)

1. Argument type mismatch (string vs integer, enum near-misses)
2. Nested schema violations in tool arguments
3. Pagination cursor loops and stale-cursor reuse
4. Idempotency key misuse causing duplicate side effects
5. `429` rate limits and `Retry-After` handling
6. Timeouts and partial-result resumption
7. Token refresh races across parallel workers
8. Truncated tool output misinterpreted as absence
9. Multi-tool dependency ordering
10. Ambiguous user intent leading to wrong tool selection
11. Concurrent write conflicts (`409` / version mismatch)
12. Tool schema drift after an upgrade

## Difficulty tiers

| Tier | Samples | What it tests |
|---|---|---|
| **Tier-1** | 120 | Requires combining two or more concepts to diagnose |
| **Tier-2** | 20 | Contains an explicit trade-off (latency vs correctness, retry vs duplicate writes) that must be reasoned through |
| **Tier-3** | 10 | Requires arithmetic or execution-plan reasoning, and embeds a plausible-but-wrong fix that must be explicitly refuted |

Tier-3 samples are the ones that separate models. A model that accepts the plausible-but-wrong fix scores 0 on them.

---

## How to evaluate

Point your model at each `messages[0]` (the user turn), compare its answer against the failure mode and the deterministic correction in `messages[1]`. A simple exact-match or LLM-judge script over the 150 records gives you a per-tier failure rate.

We publish this because the number that matters is yours, not ours.

---

## License

Released under **CC BY-NC-ND 4.0** (Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International).

**Permitted:** you may share, copy and redistribute this dataset in any medium or format, **provided you** (a) give appropriate credit and link to this repository, (b) do not use it for commercial purposes, and (c) do not distribute modified or adapted versions.

**Not permitted:** commercial use of any kind, including commercial model training; and distribution of modified, transformed, or derivative versions of the data.

**Commercial licensing** (including commercial model training, internal production use, or any derivative work) requires a separate paid licence — contact us via the address below.

> Note on scope: this preview is published for **benchmark evaluation**. If your intended use is training or commercial deployment in any form, the CC BY-NC-ND terms do not cover it and you must obtain a commercial licence.

## Provenance and usage boundaries

All records are synthetically generated and schema-verified. They contain no scraped user logs, no private data, and no original copyrighted prose. Provenance and permitted-use boundaries for commercial licensing are defined in the licence agreement.

## Request the full set

The full training set is a separate commercial product:

| Set | Size | What it adds |
|---|---|---|
| Full trajectory set | 5,000 samples | Complete coverage of all 12 modes, full reasoning traces, Tier-3 quantitative cases |
| Preference pairs (DPO) | ~19,700 pairs | Chosen/rejected pairs with deterministic score margins |
| Domain packs | 12 domains | SQL, legal, medical, finance, LLM engineering and others |

To request pricing or a paid proof-of-concept slice, email **huazai529500@gmail.com** and include:

1. Intended use — training or evaluation
2. Target volume
3. Whether you need exclusivity

We reply within one business day.
