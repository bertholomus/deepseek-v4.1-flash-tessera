# DeepSeek V4.1 Flash on four DGX Sparks

Runs DeepSeek-V4.1-Flash-1214 split across four DGX Sparks with 3,145,728 tokens of NVFP4 KV shared by up to 16 sessions, and DeepSeek's built-in drafter. One session can use up to 1,048,576 tokens of context when the others are idle.

It works with text only, no pictures.

## Run it

You need four DGX Sparks (128 GB each) joined by their fast network ports (ConnectX) through a switch, about 520 GB of free disk on each, and tesserax 0.8.20 or newer on all four.

**Driver note:** Tested on NVIDIA driver 580.178.04 (Linux kernel `7.0.0-1024-nvidia-64k`). On DGX Sparks running driver 595.112.07 with kernel `7.0.0-1028`, tesserax 0.8.20 crashed at startup (`Xid 31` / `cuMemsetD8 ILLEGAL_ADDRESS`); we have not separated driver vs kernel or tested newer tesserax releases on 595 yet.

Each Spark runs its own tesserax process with its own `--rank`: 0 on the first Spark, then 1, 2 and 3. Replace the four addresses with those of the fast network ports. From a clone of this repo on each Spark:

```bash
# The same on every Spark
PEERS=<spark1-ip>:9010,<spark2-ip>:9010,<spark3-ip>:9010,<spark4-ip>:9010

# On Sparks 2, 3 and 4, with --rank 1, 2 and 3
tesserax --recipe ./dgx-spark-4x serve --rank 1 --peers $PEERS \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --join-timeout 1800

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-4x serve --rank 0 --peers $PEERS \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --join-timeout 1800 --port 8000
```

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-4x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/deepseek-v4.1-flash-tessera#readme). Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

The first start downloads 510 GB on each Spark. Later starts took about 7 minutes in our tests.

The model thinks a little before it answers (low reasoning effort). For hard problems, send `"reasoning_effort": "high"` with your request.

## Measured speed

tesserax 0.8.20, 2026-12-24, low reasoning effort. One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 109.0 tok/s |
| One session, prose | 65.6 tok/s |
| One session, structured output | 122.3 tok/s |
| 2 / 4 / 8 / 16 sessions, total | 122.0 / 152.3 / 198.7 / 253.5 tok/s |
| Reading an 8K / 32K / 128K prompt | 6,839 / 10,464 / 12,739 tok/s |

Follow-up messages are quick, because the server keeps what it has already read: when we sent the same 128K prompt again, the answer started in 0.07 seconds instead of 10. This run also passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load test

16 sessions ran at once for 40 minutes with prompts from 4K to 128K tokens.

- 750 requests finished with no errors.
- At least 6.6 GiB of memory stayed free on every Spark.
- Half of the answers took under 44 seconds. The slowest took 2.5 minutes.
- In a separate test it found all 3 hidden facts in a 970,900-token prompt. Reading that prompt took 79 seconds.

The load test also had the `attic` option on. The recipe leaves it out, and the speeds above were measured without it.
