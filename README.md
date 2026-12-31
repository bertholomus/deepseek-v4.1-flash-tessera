# DeepSeek V4.1 Flash on four DGX Sparks

Runs DeepSeek-V4.1-Flash-1214 split across four DGX Sparks (512 GB total unified memory) with 20,971,520 tokens of NVFP4 KV shared by up to 128 sessions, and DeepSeek's built-in drafter. One session can use up to 1,048,576 tokens of context when the others are idle.

Supports text and image input.

## Run it

You need four DGX Sparks (128 GB each) joined by their fast ConnectX network ports through a switch, about 520 GB of free disk on each, and tesserax 0.8.26 or newer on all four.

**Driver note:** Tested on NVIDIA driver 580.178.04 (Linux kernel `7.0.0-1024-nvidia-64k`). On DGX Sparks running driver 595.112.07 with kernel `7.0.0-1028`, tesserax 0.8.20 crashed at startup (`Xid 31` / `cuMemsetD8 ILLEGAL_ADDRESS`); we have not separated driver vs kernel or tested newer tesserax releases on 595 yet.

Each Spark runs its own tesserax process with its own `--rank`: 0 on the first Spark, then 1, 2 and 3. From a clone of this repo on each Spark, pre-fetch the 510 GB of weights before starting `serve`:

```bash
# On every Spark
tesserax --recipe ./dgx-spark-4x fetch
```

Replace the four addresses with those of the fast network ports, then start all four ranks:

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

Multi-rank `serve` pauses at `sync peers` right after fetching small weight headers until all four Sparks join, then loads the model. Pre-fetching first keeps ranks from timing out while another Spark downloads.

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

Or run the managed recipe directly through the Kindling CLI (`kindling up`) once tesserax 0.8.26 is installed. Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

After `fetch` downloads 510 GB on each Spark, cold starts took 8.3 to 9.5 minutes in our tests.

The model thinks briefly before answering (`low` reasoning effort by default). Send `"reasoning_effort": "high"` for harder problems, or `"reasoning_effort": "none"` for fastest replies.

## Measured speed

4x DGX Spark (GB10), tesserax 0.8.26, 2026-12-31, low reasoning effort. One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 122.7 tok/s |
| One session, prose | 67.3 tok/s |
| One session, structured output | 109.5 tok/s |
| 2 / 4 / 8 / 16 / 32 / 64 / 128 sessions, total | 122.7 / 140.7 / 212.9 / 270.5 / 369.3 / 427.6 / 747.6 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 8,036 / 12,645 / 14,780 / 15,012 tok/s |

Counting to 200 ran at 120.0 tok/s (3 of 3 clean). Prompt cache reporting and the 128K needle check passed with zero suspect characters.

## Load test and quality

Tested on 2026-12-31 with tesserax 0.8.26 and 20,971,520 tokens of NVFP4 KV across 128 slots.

- A 10-minute soak (5 minutes at 16 sessions, 5 minutes at 64 sessions) finished 1,048 of 1,048 requests with zero errors and zero loops.
- At least 6.75 GiB (6,913 MiB) of available memory stayed free on rank 0 (8.27 to 8.62 GiB on ranks 1 to 3) with +0.0 MiB swap growth.
- Long-context needles passed 3 of 3 at 970,118 tokens in 72.1 s (13,453 tok/s), and vision checks passed 3 of 3.
- RealMark (thinking off) scored 1,473.6 (Grade A) across 1, 2, and 4 sessions (C=1 1,251.5, C=2 1,512.4, C=4 1,690.6) with 16 of 16 tasks completed and zero API errors.
- Full BusinessMark (24 tasks x 3 runs, default low reasoning effort) scored 93.63% (+/- 1.22%) quality and solved 20 of 24 tasks (63 of 72 runs passed). Speed was 8.8, with zero unsafe runs and zero API errors.
- Sampling sweep passed 10 of 10 profiles (100% JSON validity, 0% loops, 0% truncation).
- Coding agent tests passed 33 of 33 raw tasks and 77 of 77 core tasks with zero server errors.
