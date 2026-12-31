# DeepSeek V4.1 Flash recipes for Tessera

<!-- banner:start -->
![DeepSeek V4.1 Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running DeepSeek-V4.1-Flash-1214 with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | Many sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 4x&nbsp;DGX&nbsp;Spark, 512&nbsp;GB | [1214](#4x-dgx-spark-512-gb-deepseek-v41-flash-1214) | **109.0** | **253.5**&nbsp;(16&nbsp;sessions) | **10,464** | 1M | 4,849,664&nbsp;nvfp4 |
| 4x&nbsp;RTX&nbsp;PRO&nbsp;6000, 384&nbsp;GB | [1214](#4x-rtx-pro-6000-384-gb-deepseek-v41-flash-1214) | **433.6** | **1,977.0**&nbsp;(64&nbsp;sessions) | **23,409** | 1M | 3,145,728&nbsp;nvfp4 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.26 or newer (0.8.20+ for 4x DGX Spark). If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.26
```

Then copy the command for your hardware. The first start downloads 510 GB of weights.

<!-- recipes:start -->
### 4x DGX Spark, 512 GB: DeepSeek V4.1 Flash 1214

[![DeepSeek V4.1 Flash 1214 on 4x DGX Spark, 512 GB: 109.0 tok/s for one session, 253.5 tok/s in total for 16 sessions, 10,464 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-4x.svg)](dgx-spark-4x/)

Needs 4 tesserax processes, one per machine or GPU. See [dgx-spark-4x/README.md](dgx-spark-4x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/deepseek-v4.1-flash-tessera#f1178047c17bdd050f2bb16e9443ee61a587f7ee`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-25 with tesserax 0.8.20. 16 sessions ran for 40 minutes at 4,849,664 NVFP4 KV: 770 requests finished with no errors, 3/3 971K needles passed, and at least 5,081 MiB stayed free on rank 0. It reads text only.

**[Recipe and full results](dgx-spark-4x/)**

### 4x RTX PRO 6000, 384 GB: DeepSeek V4.1 Flash 1214

[![DeepSeek V4.1 Flash 1214 on 4x RTX PRO 6000, 384 GB: 433.6 tok/s for one session, 1,977.0 tok/s in total for 64 sessions, 23,409 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-4x.svg)](rtx-pro-6000-4x/)

Needs 4 tesserax processes, one per machine or GPU. See [rtx-pro-6000-4x/README.md](rtx-pro-6000-4x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/deepseek-v4.1-flash-tessera#5bf204b8ee28f23e33e9256308503d5ed323708e`.

Needs tesserax 0.8.26 or newer. Tested: 2026-12-30 with tesserax 0.8.26. 4-session load test finished 893 of 893 requests with no errors, 3/3 needles passed up to 930K tokens, and at least 3.09 GiB of GPU memory stayed free on rank 0. RealMark 2,072.9 (A), BusinessMark 94.63% (18 of 24 solved, 0 API errors).

**[Recipe and full results](rtx-pro-6000-4x/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `deepseek-v4.1-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. Run on 4x RTX PRO 6000 with NVFP4 KV and default low reasoning effort (0 API errors, 0% hard-fail across 72 runs; Speed 40.8).

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

These are the files DeepSeek released, 510 GB in all. The experts keep the exact values from the release. On 4x RTX PRO 6000, the output head is packed to 4-bit (int4_g32_bf16) at load time and the KV cache is stored in 4 bits (NVFP4). On 4x DGX Spark, the output head is packed to 8-bit (MXFP8) and the KV cache is stored in NVFP4.

**BusinessMark.** On 4x RTX PRO 6000 with tesserax 0.8.26 and default low reasoning effort, this recipe solved 18 of 24 office jobs all 3 times (65 of 72 runs passed, 94.63% quality, Speed 40.8, 0 API errors). On the [public leaderboard](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md), DeepSeek's own API at high reasoning effort solved 19 of 24 jobs (67 of 72 runs).
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214), a copy of [DeepSeek's release](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: [MIT](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214/blob/cee7d7dd30d26c2fba7d669c25918c563719a219/LICENSE)
