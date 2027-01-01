# DeepSeek V4.1 Flash on a 256 GB Mac Studio

Runs DeepSeek-V4.1-Flash-1214 in EXLR8 k3 on one Mac Studio with DeepSeek's built-in drafter. Up to 8 sessions share 1,048,576 tokens of NVFP4 KV, and one session can use all of it when the others are idle.

Supports text and image input.

## Run it

You need a Mac Studio with Apple M5 Ultra and 256 GB of unified memory, about 700 GB of free disk, and tesserax 0.8.27 or newer. Close other large programs first, because the model uses most of the memory.

The main [README](https://github.com/bertholomus/deepseek-v4.1-flash-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line raises the macOS open-file limit so that loading the weights does not stop with "Too many open files".

The first start downloads 698 GB. After that, the server was ready in 80 seconds in our test. Add `--host 0.0.0.0 --port 8000` to reach it from other machines.

Keep the weights on the internal drive. The model reads its Engram table from there while it runs.

The model thinks briefly before answering (`low` reasoning effort by default). Send `"reasoning_effort": "high"` for harder problems, or `"reasoning_effort": "none"` for fastest replies.

## Measured speed

Mac Studio with Apple M5 Ultra (256 GB), tesserax 0.8.27, 2026-12-31, low reasoning effort.

| Test | Result |
|---|---|
| One session, code | 105.7 tok/s |
| One session, prose | 64.5 tok/s |
| One session, structured output | 124.0 tok/s |
| 2 / 4 / 8 sessions, total | 127.4 / 151.8 / 208.8 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 2,376 / 3,370 / 3,494 / 3,167 tok/s |

Counting to 200 ran at 298.2 tok/s (3 of 3 clean). The 128K needle check passed at 131,111 tokens.

## Load test and quality

Tested on 2026-12-31 with tesserax 0.8.27 and 1,048,576 tokens of NVFP4 KV across 8 slots. One server start ran every test below and stayed up for more than 8 hours.

- A 6-minute load test at 2 to 4 sessions finished 121 of 121 requests with zero errors, and swap did not grow.
- The server's own memory (RSS) peaked at 219.5 GiB, and wired memory for the whole Mac peaked at 226.1 GiB. macOS reported normal memory pressure the whole time.
- RealMark (thinking off) scored 1,862.7 (Grade A) across 1, 2 and 4 sessions, with 16 of 16 tasks done at each level.
- Full BusinessMark (24 tasks x 3 runs, default low reasoning effort) scored 94.58% (+/- 0.85%) quality and solved 19 of 24 tasks (65 of 72 runs passed). Speed was 14.5, with zero unsafe runs and zero API errors.
- One BusinessMark task, `bm-sec-04`, failed all 3 times because the model used up its answer limit while thinking. The two 4x recipes in this repo fail it the same way.
- Sampling sweep passed 10 of 10 profiles, and vision checks passed 3 of 3.
- Coding agent tests passed 33 of 33 raw tasks and 77 of 77 core tasks.

On two DGX Sparks, this model sometimes repeats one word in long chats. We found no repeats in the replies saved from the Mac tests. In BusinessMark, 16 replies hit the answer limit and were not saved, so we could not check those. Set `max_tokens` in your app to be safe.
