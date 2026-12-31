# DeepSeek V4.1 Flash recipes for Tessera

<!-- banner:start -->
![DeepSeek V4.1 Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running DeepSeek-V4.1-Flash-1214 with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 16<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 4x&nbsp;DGX&nbsp;Spark, 512&nbsp;GB | [DeepSeek V4.1 Flash 1214](#4x-dgx-spark-512-gb-deepseek-v41-flash-1214) | **109.0** | **253.5** | **10,464** | 1M | 4,849,664&nbsp;nvfp4 |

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

Tested: 2026-12-25 with tesserax 0.8.20. 16 sessions ran for 40 minutes at 4,849,664 NVFP4 KV: 770 requests finished with no errors, 3/3 971K needles passed, and at least 5,081 MiB stayed free on rank 0. It reads text only.

**[Recipe and full results](dgx-spark-4x/)**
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

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

These are the files DeepSeek released, 510 GB in all. The experts keep the exact values from the release. One part gets smaller when it loads: the output head goes from BF16 to MXFP8, an 8-bit format. The KV cache is stored in 4 bits (NVFP4). We have not measured how much these two steps change the answers.

**BusinessMark.** On the [public leaderboard](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md), DeepSeek's own API got 19 of 24 office jobs right all 3 times and passed 67 of 72 tries. That run used high reasoning effort. This recipe starts at low effort, and we have not run BusinessMark on it yet.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214), a copy of [DeepSeek's release](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: [MIT](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214/blob/cee7d7dd30d26c2fba7d669c25918c563719a219/LICENSE)
