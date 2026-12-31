# LLM Pricing API

Up-to-date pricing data for models from Anthropic, OpenAI, Google Gemini, and xAI.

Live at [llmpricingapi.com](https://llmpricingapi.com)

## API

```
GET https://llmpricingapi.com/api/models
```

Returns JSON with current pricing for all tracked models. Point your agents here when they need live LLM pricing data.

`intelligence_score` is the [Artificial Analysis](https://artificialanalysis.ai) Intelligence Index, on the version given in the response's `intelligence_index` field (currently v5.1). Models with `intelligence_score_provisional: true` carry an estimate because AA hasn't measured them on that version yet; `null` means unscored. Models are sorted by this score by default.

## Data freshness

Last audited: 2026-12-31

A scheduled Claude Code task re-audits every provider source page every 3 days. When it finds price drift or new models, it commits and pushes directly to main; when everything still matches, it just bumps the date above so you know the check ran.

### Recent audits

<!-- audit-history-start -->
- 2026-12-31: no changes — all four provider pages match stored pricing, no new models; AA on v5.1, same as stored (835 rows / 119 scored), all 15 real scores unchanged and no provisional scores resolved; Gemini 3.8/3.6 Flash still on promo rate through today (step-up to $1.50/$7.50 due next audit); 9 already-deprecated models absent from provider pages (rows kept); xAI batch/search columns absent (carried forward); manual review: Gemini 3.8/3.6 Flash step-up 2027-01-01, Gemini 4 cache-write charge 2027-01-12
- 2026-12-28: no changes — all four provider pages match stored pricing, no new models; AA still on v5.1 vs stored v5 (828 rows / 112 scored), so no scores rewritten; Gemini 3.8/3.6 Flash still on promo rate through 2026-12-31 (step-up applies next audit); Anthropic Haiku 3.5/3 still absent (already deprecated); xAI batch/search columns absent (carried forward); manual review: AA v5.1 rebase, Gemini 3.8/3.6 Flash step-up 2027-01-01, Gemini 4 cache-write charge 2027-01-12
- 2026-12-25: no changes — all four provider pages match stored pricing, no new models; AA still on v5.1 vs stored v5 (827 rows / 111 scored), so no scores rewritten; Anthropic Haiku 3.5/3, Google Argon/3.7 Flash/3.5 Flash/2.5 Pro/2.5 Flash, xAI 4.1 Fast/Build 0.1 still absent (all already deprecated, rows kept); xAI batch/search columns absent (carried forward); manual review: AA v5.1 rebase, Gemini 3.8/3.6 Flash step-up 2027-01-01, Gemini 4 cache-write charge 2027-01-12
- 2026-12-22: new models — added Claude Opus 5.6 ($4/$20, cache $0.20 at 0.05x, batch $2/$10, 1M/128K, provisional score 60.1 = Opus 5.5 + 1) and Claude Sonnet 5.6 ($2/$10, cache $0.10 at 0.05x, batch $1/$5, 1M/128K, provisional 55.7 = Sonnet 5.5 + 1); no price drift on any provider; AA still on v5.1 vs stored v5, so no scores rewritten (AA v5.1 has Opus 5.6 at 65, the top score); xAI batch/search columns absent (carried forward); manual review: AA v5.1 rebase, Gemini 3.8/3.6 Flash step-up 2027-01-01, Gemini 4 cache-write charge 2027-01-12
- 2026-12-19: new model — added Gemini Helium (google, $1.50/$7.50, cache $0.075, batch $0.75/$3.75, 1M context, provisional score 55.1 = Gemini 4 Hydrogen + 1; verbatim re-fetch); no price drift on any provider; AA Intelligence Index version changed 5 → 5.1, so no scores rewritten (rebase needs user sign-off); xAI batch/search columns absent (carried forward); manual review: AA v5.1 rebase, Helium predecessor, Gemini 3.8/3.6 Flash step-up 2027-01-01, Gemini 4 cache-write charge 2027-01-12
<!-- audit-history-end -->
