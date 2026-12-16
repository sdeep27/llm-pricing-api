# LLM Pricing API

Up-to-date pricing data for models from Anthropic, OpenAI, Google Gemini, and xAI.

Live at [llmpricingapi.com](https://llmpricingapi.com)

## API

```
GET https://llmpricingapi.com/api/models
```

Returns JSON with current pricing for all tracked models. Point your agents here when they need live LLM pricing data.

`intelligence_score` is the [Artificial Analysis](https://artificialanalysis.ai) Intelligence Index, on the version given in the response's `intelligence_index` field (currently v5). Models with `intelligence_score_provisional: true` carry an estimate because AA hasn't measured them on that version yet; `null` means unscored. Models are sorted by this score by default.

## Data freshness

Last audited: 2026-12-16

A scheduled Claude Code task re-audits every provider source page every 3 days. When it finds price drift or new models, it commits and pushes directly to main; when everything still matches, it just bumps the date above so you know the check ran.

### Recent audits

<!-- audit-history-start -->
- 2026-12-16: no changes — all four provider pages match stored pricing, no new models; AA v5 still integer-only (23 diffs within ±0.5, not applied, pending user decision); Gemini 4 Argon section now gone from Google's page (already deprecated, row kept); Anthropic Haiku 3.5/3 still absent (already deprecated); xAI batch/search columns absent (carried forward); manual review: AA score precision, Gemini 3.8/3.6 Flash step-up 2027-01-01, Gemini 4 cache-write charge 2027-01-12
- 2026-12-13: new model — added GPT-6.3 Astra ($8/$40, cache $0.40 at 0.05x, batch $4/$20, real AA v5 score 64); no price drift on any provider; AA v5 still integer-only (25 diffs within ±0.5, not applied, pending user decision); xAI batch/search columns absent (carried forward); manual review: AA score precision, Gemini 4 Argon removal 2026-12-15, Gemini 3.8/3.6 Flash step-up 2027-01-01
- 2026-12-10: no changes — all four provider pages match stored pricing, no new models; AA v5 still integer-only (same 23 diffs within ±0.5, not applied, pending user decision); xAI batch/search columns absent (carried forward); new out-of-scope OpenAI healthcare variants noted; manual review: AA score precision, Gemini 4 Argon removal 2026-12-15, Gemini 3.8/3.6 Flash step-up 2027-01-01
- 2026-12-07: no changes — all four provider pages match stored pricing, no new models; AA v5 still integer-only (23 diffs all within ±0.5, not applied, pending user decision); xAI batch/search columns absent (carried forward); manual review: AA score precision, Gemini 4 Argon removal 2026-12-15, Gemini 3.8/3.6 Flash step-up 2027-01-01
- 2026-12-04: Gemini 4 Argon flagged deprecated (Google's page: requests route to Gemini 4 Carbon at Carbon rates from 2026-12-15; verbatim re-fetch); no price changes, no new models; AA free API now returns whole-number scores (all 23 diffs within ±0.5 rounding, not applied, manual review); Gemini 2.5 Pro/Flash sections removed from Google's page (already flagged, rows kept); xAI batch/search columns absent (carried forward); manual review: AA score precision, Gemini 3.8/3.6 Flash step-up 2027-01-01
<!-- audit-history-end -->
