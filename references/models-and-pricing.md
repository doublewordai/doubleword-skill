# Doubleword Models and Pricing

This skill embeds no model IDs or prices. The model list changes and models get
retired, so always read the live sources below. Never reuse an ID from memory
or from an old run.

## Live sources

1. **Model IDs: `GET /v1/models`.** This is the only source of valid IDs for
   API, CLI, SDK and JSONL requests. It works with any Doubleword key:

   ```bash
   curl -sf -H "Authorization: Bearer $DOUBLEWORD_API_KEY" \
     https://api.doubleword.ai/v1/models
   ```

   Add `?include=pricing` to get prices for each model as `tariffs`. Each
   tariff has a `completion_window` (for example `1h` for async, `24h` for
   batch) and per-token prices: `input_price_per_token` and
   `output_price_per_token`. Multiply by 1,000,000 for the price per 1M tokens.
   `cache_pricing.enabled` says whether the model supports prompt caching.

   With full `dw login`, `dw models list` and `dw models get <id>` give the
   same information (see `cli-recipes.md`).

2. **Guidance, pricing and retirements: the models page.**
   `https://docs.doubleword.ai/inference-api/models.md` shows the model
   catalogue with realtime, async and batch prices, and its "Model deprecations"
   section lists retirement dates and replacement models. Each catalogue entry
   links to a model page with more detail; append `.md` to any of those links.

## Choosing a model

- Respect the user's choice if it is in `GET /v1/models`.
- If the user names a model that is not listed, check the deprecations section
  of the models page. If it was retired or is being retired, use the listed
  replacement and tell the user.
- Do not choose a model that the models page says is being retired when an
  active replacement exists, even if the model still appears in
  `GET /v1/models`.
- Use specialised models for OCR and embeddings; their model pages say what
  they are for.
- Otherwise choose the cheapest model that can do the task, using the
  `include=pricing` prices for the tier you will submit on. Choose larger models
  for hard reasoning, long-form generation, difficult extraction or eval
  judging.
- Check the live prices before quoting costs or starting a large job.

## Batch limits

- Maximum batch file size: 200 MB.
- Maximum requests per batch file: 50,000.
- Split larger workloads into numbered shards and submit each shard separately.
