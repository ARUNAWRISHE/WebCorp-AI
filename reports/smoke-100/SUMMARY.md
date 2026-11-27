# 100-company smoke test (revision 2, agent 1.1)

- **Batch:** `companies.jsonl`, selected with `uv run python select_entry_batch.py --universe <public universe> --count 100`
  (default seed `20260823`). The agent was not tuned on this batch; development used a separate set (see `docs/EVAL.md`).
- **Command:** `uv run python run_agent.py --input reports/smoke-100/companies.jsonl --output out/envelopes.jsonl`
  (defaults: 48 workers, budget `max(900, 2 × N)` = 900 s, `--llm auto`; cold state, no Ollama running, so the cited
  deterministic summary was used).
- **Machine:** Windows 11 laptop, 16 logical CPUs, residential broadband.

## Contract checks (run `smoke-100-final-v2`, file `run-report.json`)

| Check | Result |
|---|---|
| One terminal envelope per input, in input order | ✅ 100 / 100 |
| Unique organisation numbers, zero silent drops | ✅ |
| Schema-valid envelopes (Pydantic, plus every claim's evidence present) | ✅ 100 / 100 |
| Only the six contract states | ✅ |
| Within time budget | ✅ 200.5 s of 900 s (cold state) |
| Terminal status | 100 `completed` |
| Requests | 1,776 (14.4 per company + 335 background) |
| Per-company runtime | p50 26.2 s, p95 64.3 s, max 114.8 s |
| Third-party cost | **USD 0** |
| Peak memory | 709 MB |

## What was found

6,236 claims, of which 5,536 are `available`. **All 5,536 available claims carry evidence** (3,707 evidence
records with URL, retrieval time, SHA-256, span and snapshot). Non-available claims are explicit:
488 `not_available`, 189 `not_applicable`, 19 `ambiguous`, 4 `blocked` (rate-limited filing-years lane). There are
no zeros for missing data.

| Field family | Companies | Facts |
|---|---:|---:|
| Legal identity (name, form, status, address, NACE, registered activity, founded) | 100 | — |
| Annual accounts: 3 years, company and group, each with reporting period | 100 | 2,825 figures |
| Filing history (filed accounts + official copy links) | 100 | 277 |
| Roles (board, CEO, auditor, accountant) | 100 | 386 |
| Dated registry events (registration, articles, capital, role changes) | 100 | 915 |
| Registered workplaces | 74 | 77 |
| Registered employees | 10 | 10 |
| Group relations | 9 | 14 |
| Verified own website | 9 | 9 |
| Registry-declared website, shown only when it is the verified own site | 2 | 2 |
| Social profiles (verified site or Wikidata) | 3 | 7 |
| Dated company news published since 2024-01-01 | 4 | 63 |
| Food-safety inspection (Mattilsynet) | 1 | 1 |
| Public approvals (DiBK, Arbeidstilsynet) | 2 | 2 |
| Active NAV job postings (employer known for 9,426 of 9,426 active ads) | 1 | 1 |

**Synthesis:** all 100 profiles carry the cited deterministic summary, readable "what changed" sentences and the
deterministic list of unknowns.

Withheld (`ambiguous`, 19): candidate sites that could not be tied to the exact entity, such as franchise, chain or
group sites declared in the registry (`7-eleven.no` for a franchisee, `carlin.no`) and name matches without
organisation-number or contact proof. Each withheld site states its reason in plain language.

## Changes since revision 1 (same batch)

| | Revision 1 | Revision 2 |
|---|---:|---:|
| Verified own websites | 7 | 9 |
| Website fetches ending `failed` | 4 | 0 |
| Registry websites published although not the verified own site | 6 | 0 |
| Dated news items (published since 2024) | 27 | 63 |
| NAV active ads with known employer in a cold run | 1,805 of 9,425 (with the October seed) | 9,426 of 9,426 |

## Refresh check (same batch, second run)

| Run | Previous | Elapsed | Changes detected |
|---|---|---:|---|
| `smoke-100-final-v2` (cold) | none | 200.5 s | — (first seen) |
| `smoke-100-final-v2-rerun` (warm state, same code) | previous run | 176.1 s | **0 changes** across 100 companies |

Change detection, carry-forward and idempotency are also covered by the regression tests (`tests/test_agent.py`).

## Files

- `run-report.json`: report of the cold run above.
- `envelopes.jsonl.gz`: all 100 envelopes of that run.
- `viewer.html`: open in any browser for search, filters, compare, key facts with one-click sources (desktop and mobile).
- `example-envelope-827340162.json`, `example-envelope-926790137.json`: complete envelopes, pretty-printed.

See also [`../COST.md`](../COST.md). The 1,000- and 1,100-company reports (`../evaluator-1000/`, `../production-1000/`,
`../stress-1100/`) were produced with revision 1 code.
