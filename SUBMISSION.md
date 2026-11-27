# Signalpost Round 1 — submission pack (revision 2)

**To:** submit@builderr.ai
**Subject:** Signalpost Round 1 submission, revision 2 (WebCorp-AI)

The exact SHA of the commit tagged `submission-v2.1` is given in the email.

## Changes since revision 1 (`submission-v1`)

- **Wrong-company publications removed.** The registry website field is published only when that same site passed the
  identity gate (franchise and managing-agent sites such as `7-eleven.no` are withheld). The gate now requires the
  legal name as the name (in order) and ignores a chain's per-location structured data. Regression tests cover both.
- **Precision.** Website news is kept only with a real publish date from 2024-01-01 on, once per article URL; Atom
  `<updated>` stamps, author and tag links, site-builder credits, cookie banners and CMS brand names are not published.
- **Recall.** RSS/Atom feeds and news pages are read for every verified site (WordPress posts, article pages for
  dates); large pages, broken HTTPS and short company names no longer lose sites; the NAV ad-detail sync uses spare
  run budget and the declared seed cache was rebuilt on 2026-11-27 (employer known for every active ad).
- **Viewer.** Key facts (revenue, result, employees, leader, website, jobs, latest news, profiles) open each profile,
  each with a one-click source view; deep links per organisation number; single-row phone header.

## Results in this commit

| Run | Companies | Envelopes | Schema-valid | Elapsed / budget | Cost |
|---|---:|---:|---|---|---|
| [Smoke, revision 2](reports/smoke-100/SUMMARY.md) (cold, final code) | 100 | 100 | ✅ | **200.5 s** / 900 s | USD 0 |
| [Evaluator-equivalent](reports/evaluator-1000/run-report.json) (revision 1 code) | 1,000 | 1,000 | ✅ | 710 s / 2,000 s | USD 0 |
| [Production](reports/production-1000/run-report.json) (revision 1 code) | 1,000 | 1,000 | ✅ | 1,957 s / 2,000 s | USD 0 |
| [Stress](reports/stress-1100/run-report.json) (revision 1 code) | 1,100 | 1,100 | ✅ | 737 s / 1,200 s | USD 0 |

## Checklist

- [x] Repository pushed; submission commit tagged `submission-v2.1`
- [x] CI workflow `clean-machine` runs on Ubuntu (fresh clone, `uv sync --frozen`, tests, live run)
- [x] 100-company smoke test with refresh re-run (0 false changes); `reports/COST.md`
- [x] One command, pinned dependencies (`uv.lock`, hash-pinned `requirements.txt`), Python ≥3.12
- [x] Exactly one terminal envelope per input, including invalid or unknown org numbers and crashes (tested)
- [x] Six availability states only; missing values are never zero
- [x] Claim-level source URL, retrieval time, content hash, span and reporting period
- [x] Refresh: previous snapshot input, typed changes, earlier evidence preserved, idempotent re-run
- [x] Declared sources, rights and secrets: `docs/SOURCES.md`; no secrets required
