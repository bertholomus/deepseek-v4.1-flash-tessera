# DeepSeek V4.1 Flash recipes for Tessera

<!-- banner:start -->
<!-- banner:end -->

Tested settings for running DeepSeek-V4.1-Flash-1214 with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
<!-- speeds:end -->

## Run a recipe

The table shows the oldest tesserax each recipe works with. To install 0.8.20:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads 510 GB of weights on each Spark.

<!-- recipes:start -->
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `deepseek-v4.1-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
<!-- quality:end -->

<!-- weights:start -->
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214), a copy of [DeepSeek's release](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: [MIT](https://huggingface.co/kindlingai/DeepSeek-V4.1-Flash-1214/blob/cee7d7dd30d26c2fba7d669c25918c563719a219/LICENSE)
