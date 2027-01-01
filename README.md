# DeepSeek V4.1 Flash on two DGX Sparks

Runs DeepSeek-V4.1-Flash-1214 in EXLR8 k3 split across two DGX Sparks (256 GB total unified memory) with DeepSeek's built-in drafter. Up to 8 sessions share 1,572,864 tokens of NVFP4 KV, and one session can use up to 1,048,576 tokens of context when the others are idle.

Supports text and image input.

## Known issues

Both are under investigation. Neither is fixed in this recipe.

- **The server can crash under sustained load.** It crashed once with a GPU memory fault (`Xid 31`) after about two hours, 26 minutes into a test with 8 agent sessions at once. Restart both ranks if this happens.
- **Long chats can get stuck on one word.** At about 80K tokens of context, a reply sometimes repeats one word until it reaches the answer limit. Two of our four RealMark runs stopped for this reason. Set `max_tokens` in your app.
- **Memory is tight.** Free memory fell to 612 MiB on the first Spark during testing, and swap grew by several GiB. Close other programs on both Sparks.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast ConnectX network ports, about 700 GB of free disk on each, and tesserax 0.8.26 or newer on both.

**Driver note:** Tested on NVIDIA driver 580.178.04 with CUDA toolkit 13.0.88. We also saw GPU memory errors with CUDA toolkit 13.5.79 on the same driver. The crash listed above happened on 13.0.88, so using that version does not rule it out.

Each Spark runs its own tesserax process with its own `--rank`: 0 on the first Spark and 1 on the second. From a clone of this repo on each Spark, pre-fetch the 698 GB of weights before starting `serve`:

```bash
# On both Sparks
tesserax --recipe ./dgx-spark-2x fetch
```

Replace the two addresses with those of the fast network ports, then start both ranks:

```bash
# The same on both Sparks
PEERS=<spark1-ip>:9010,<spark2-ip>:9010

# On the second Spark
tesserax --recipe ./dgx-spark-2x serve --rank 1 --peers $PEERS \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --join-timeout 1800

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-2x serve --rank 0 --peers $PEERS \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --join-timeout 1800 --port 8000
```

Multi-rank `serve` pauses at `sync peers` right after fetching small weight headers until both Sparks join, then loads the model. Pre-fetching first keeps one rank from timing out while the other downloads.

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

Or run the managed recipe directly through the Kindling CLI (`kindling up`) once tesserax 0.8.26 is installed. Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

After the download, starts took 10 to 29 minutes in our tests.

The model thinks briefly before answering (`low` reasoning effort by default). Send `"reasoning_effort": "high"` for harder problems, or `"reasoning_effort": "none"` for fastest replies.

## Measured speed

2x DGX Spark (GB10), tesserax 0.8.26, 2026-12-31, low reasoning effort. One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 69.1 tok/s |
| One session, prose | 49.2 tok/s |
| One session, structured output | 83.5 tok/s |
| 2 / 4 / 8 sessions, total | 77.5 / 92.4 / 123.0 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 1,556 / 4,176 / 5,508 / 5,097 tok/s |

Counting to 200 ran at 90.2 tok/s (3 of 3 clean). The 128K needle check passed with zero suspect characters.

## Load test and quality

Tested on 2026-12-31 with tesserax 0.8.26 and 1,572,864 tokens of NVFP4 KV across 8 slots. These results come from several starts of the same recipe.

- A 5-minute load test at 4 sessions finished 66 of 66 requests with zero errors and zero loops.
- The lowest free memory was 0.60 GiB on the first Spark and 1.03 GiB on the second. Swap grew by 4.3 GiB and 3.0 GiB.
- A needle in a 288,698-token prompt was found, and vision checks passed 3 of 3.
- RealMark (thinking off) finished in one of four runs, scoring 717.1 (Grade A) across 1, 2 and 4 sessions. Two runs stopped on repeated words, and one stopped on two replies slower than 60 seconds.
- BusinessMark Light scored 95.84% and passed 5 of 6 tasks. The full BusinessMark did not finish because of the crash above, so there is no full score.
- Sampling sweep passed 10 of 10 profiles.
- Coding agent tests passed 33 of 33 raw tasks and 77 of 77 core tasks.
