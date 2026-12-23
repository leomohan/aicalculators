# AI Calculators

Eleven planning calculators for AI work, in a single HTML file. Each one shows its formula in plain English, with your own numbers filled in.

## Use it

Download `ai-calculators.html` and open it in a browser. There is nothing to install or build, and it works offline.

Your settings are saved in your own browser. The page sends no data anywhere.

## The calculators

| # | Calculator | What it answers |
|---|---|---|
| 1 | Model Size & VRAM | Will this model fit on that GPU or Mac? |
| 2 | Training & Fine-tuning | How long will training take, on how many GPUs, at what cost? |
| 3 | RAM Calculator | How much memory do CPU inference, full training or LoRA need? |
| 4 | Storage Calculator | How much disk do datasets, checkpoints and embeddings take? |
| 5 | Token Estimator | How many tokens is a document, and does it fit the context window? |
| 6 | Image Tokens | How many tokens does an image use, and what does it cost? |
| 7 | Speed, Latency & Concurrency | How fast is a reply, and how many GPUs does the load need? |
| 8 | API Cost | What does a feature cost per request, month and user? |
| 9 | RAG Planner | How many chunks, how much embedding cost and vector storage? |
| 10 | Power, Download & Running Cost (UAE) | What does the hardware cost to run, in dirhams? |
| 11 | Video Calculator | What tokens, time, file size and cost does AI video involve? |

## Main formulas

- **Weights:** parameters × bytes per parameter
- **KV cache:** 2 × layers × KV heads × head dimension × context × batch × bytes
- **Training compute:** 6 × parameters × tokens
- **Full Adam training memory:** 16 bytes per parameter, plus activations
- **RAG chunks per document:** (tokens − overlap) ÷ (chunk size − overlap), rounded up, at least 1
- **GPUs for a load:** prompt tokens/sec ÷ prefill speed + output tokens/sec ÷ decode throughput, rounded up

GB means decimal gigabytes (10⁹ bytes). The GPU fit-check allows for cards being measured in GiB (2³⁰ bytes).

## Limits

Results are planning estimates, not benchmarks. Default prices, electricity tariff, CO₂ and tokens-per-word figures are editable assumptions, not live data. Replace them with your own, then measure the real system before spending money.

## For developers

The calculation functions sit at the top of the script and do not touch the page, so they can be tested separately. Each calculator is one entry in the `CALCULATORS` array, holding its fields, defaults and `compute` function.

Corrections to formulas or defaults are welcome. Please include a source.

## Licence

[MIT](LICENSE) © 2026 Mohan Krishnamurthy · [www.leomohan.net](https://www.leomohan.net)
