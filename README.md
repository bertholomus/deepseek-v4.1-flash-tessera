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
| 2x&nbsp;DGX&nbsp;Spark, 256&nbsp;GB | [1214, EXLR8 k3](#2x-dgx-spark-256-gb-deepseek-v41-flash-1214-exlr8-k3) | **69.1** | **123.0**&nbsp;(8&nbsp;sessions) | **4,176** | 1M | 1,572,864&nbsp;nvfp4 |
| 4x&nbsp;DGX&nbsp;Spark, 512&nbsp;GB | [1214](#4x-dgx-spark-512-gb-deepseek-v41-flash-1214) | **122.7** | **747.6**&nbsp;(128&nbsp;sessions) | **12,645** | 1M | 20,971,520&nbsp;nvfp4 |
| Mac&nbsp;Studio, 256&nbsp;GB | [1214, EXLR8 k3](#mac-studio-256-gb-deepseek-v41-flash-1214-exlr8-k3) | **105.7** | **208.8**&nbsp;(8&nbsp;sessions) | **3,370** | 1M | 1,048,576&nbsp;nvfp4 |
| 4x&nbsp;RTX&nbsp;PRO&nbsp;6000, 384&nbsp;GB | [1214](#4x-rtx-pro-6000-384-gb-deepseek-v41-flash-1214) | **433.6** | **1,977.0**&nbsp;(64&nbsp;sessions) | **23,409** | 1M | 3,145,728&nbsp;nvfp4 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.27 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.27
```

Then copy the command for your hardware. The first start downloads 510 GB of weights, or 698 GB for 2x DGX Spark and the Mac Studio.

<!-- recipes:start -->
### 2x DGX Spark, 256 GB: DeepSeek V4.1 Flash 1214, EXLR8 k3

[![DeepSeek V4.1 Flash 1214, EXLR8 k3 on 2x DGX Spark, 256 GB: 69.1 tok/s for one session, 123.0 tok/s in total for 8 sessions, 4,176 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/deepseek-v4.1-flash-tessera#d18c9613c181abdc1718ce1ee4226312d0fb3897`.

Needs tesserax 0.8.26 or newer. Tested: 2026-12-31 with tesserax 0.8.26. 5-minute 4-session load test finished 66 of 66 requests with no errors, and the 256K needle and 3/3 vision checks passed. Known issues: the server crashed once after about two hours, and long chats can get stuck repeating one word.

**[Recipe and full results](dgx-spark-2x/)**

### 4x DGX Spark, 512 GB: DeepSeek V4.1 Flash 1214

[![DeepSeek V4.1 Flash 1214 on 4x DGX Spark, 512 GB: 122.7 tok/s for one session, 747.6 tok/s in total for 128 sessions, 12,645 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-4x.svg)](dgx-spark-4x/)

Needs 4 tesserax processes, one per machine or GPU. See [dgx-spark-4x/README.md](dgx-spark-4x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/deepseek-v4.1-flash-tessera#20cc32b4cf8e2962edfe33c91a12ff5c7a7d8afe`.

Needs tesserax 0.8.26 or newer. Tested: 2026-12-31 with tesserax 0.8.26. 10-minute 16/64-session soak finished 1,048 of 1,048 requests with no errors, 3/3 970K needles and 3/3 vision checks passed, and at least 6.75 GiB stayed free on rank 0 (+0 MiB swap). RealMark 1,473.6 (A), BusinessMark 93.63% (20 of 24 solved, 0 API errors).

**[Recipe and full results](dgx-spark-4x/)**

### Mac Studio, 256 GB: DeepSeek V4.1 Flash 1214, EXLR8 k3

[![DeepSeek V4.1 Flash 1214, EXLR8 k3 on Mac Studio, 256 GB: 105.7 tok/s for one session, 208.8 tok/s in total for 8 sessions, 3,370 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/deepseek-v4.1-flash-tessera#151e972cef695e2e7ec4620ebcb0f501a3fb3c71 serve
```

Needs tesserax 0.8.27 or newer. Tested: 2026-12-31 with tesserax 0.8.27. 6-minute load test (2 to 4 sessions) finished 121 of 121 requests with no errors, and the 128K needle and 3/3 vision checks passed. Peak RSS 219.5 GiB over 8 hours. RealMark 1,862.7 (A), BusinessMark 94.58% (19 of 24 solved, 0 API errors).

**[Recipe and full results](mac-studio-256gb/)**

### 4x RTX PRO 6000, 384 GB: DeepSeek V4.1 Flash 1214

[![DeepSeek V4.1 Flash 1214 on 4x RTX PRO 6000, 384 GB: 433.6 tok/s for one session, 1,977.0 tok/s in total for 64 sessions, 23,409 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-4x.svg)](rtx-pro-6000-4x/)

Needs 4 tesserax processes, one per machine or GPU. See [rtx-pro-6000-4x/README.md](rtx-pro-6000-4x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/deepseek-v4.1-flash-tessera#f4b24aff9af7083fb802a070a2ff69eaf41ea44a`.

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

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. Run on 4x DGX Spark (20 of 24 solved, 93.63% quality, Speed 8.8), 4x RTX PRO 6000 (18 of 24 solved, 94.63% quality, Speed 40.8) and one 256 GB Mac Studio with EXLR8 k3 (19 of 24 solved, 94.58% quality, Speed 14.5). All used NVFP4 KV and default low reasoning effort, with 0 API errors and 0% hard-fail across 72 runs each.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/ds41/)

| Weights | EXLR8 k3 |
| --- | --- |
| Used on | 2x DGX Spark, 256 GB Mac Studio |
| Bits per weight | 3.09 |
| Loaded size | 387 GiB |
| **Fidelity** | **96.6%** |
| in code | 97.2% |
| in agent work | 93.2% |
| in long text | 97.3% |
| in reasoning | 99.0% |
| in prose | 95.5% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**DeepSeek's release.** The 4x recipes use the files DeepSeek released, 510 GB in all. The experts keep the exact values from the release. On both 4x DGX Spark and 4x RTX PRO 6000, the output head is packed to 4-bit (int4_g32_bf16) at load time and the KV cache is stored in 4 bits (NVFP4).

**EXLR8 k3.** The 2x DGX Spark and Mac Studio recipes use [EXLR8](https://github.com/kindlingai/exlr8), Kindling AI's weight format. It stores the routed experts in 3 bits and the shared experts in 4 bits. The download is 698 GB. The loaded size in the table includes the Engram table, which is read from the drive, so the rest fits in 256 GB of memory. The full BusinessMark score for it comes from the Mac Studio, because the 2x DGX Spark server crashed during that test.

**BusinessMark.** On tesserax 0.8.26 with default low reasoning effort, 4x DGX Spark solved 20 of 24 office jobs all 3 times (63 of 72 runs passed, 93.63% quality, Speed 8.8, 0 API errors) and 4x RTX PRO 6000 solved 18 of 24 (65 of 72 runs passed, 94.63% quality, Speed 40.8, 0 API errors). On tesserax 0.8.27, EXLR8 k3 on a 256 GB Mac Studio solved 19 of 24 (65 of 72 runs passed, 94.58% quality, Speed 14.5, 0 API errors). On the [public leaderboard](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md), DeepSeek's own API at high reasoning effort solved 19 of 24 jobs (67 of 72 runs).
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214), a copy of [DeepSeek's release](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), and [EXLR8 k3](https://huggingface.co/kindlingai/deepseek-v4.1-flash-1214-exlr8) for 2x DGX Spark and the Mac Studio
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: [MIT](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214/blob/cee7d7dd30d26c2fba7d669c25918c563719a219/LICENSE), and [MIT](https://huggingface.co/kindlingai/deepseek-v4.1-flash-1214-exlr8/blob/9af161d19298d687fd5b577a726071fa0c26ea3a/LICENSE) for EXLR8 k3
