# DeepSeek V4.1 Flash on four RTX PRO 6000 GPUs

Runs DeepSeek-V4.1-Flash-1214 split across four NVIDIA RTX PRO 6000 Blackwell 96 GB GPUs (384 GB total VRAM) with 3,145,728 tokens of NVFP4 KV shared by up to 64 sessions, and DeepSeek's built-in drafter. One session can use up to 1,048,576 tokens of context when the others are idle.

## Run it

You need one machine with four NVIDIA RTX PRO 6000 (96 GB) GPUs with peer-to-peer access. You also need about 520 GB free on a fast local NVMe disk, the NVIDIA CUDA toolkit, and tesserax 0.8.26 or newer.

Keep the weights on a local NVMe disk. DeepSeek V4.1 Flash reads its Engram lookup tables from disk while it answers.

Each GPU runs its own tesserax process with `--rank` 0, 1, 2, and 3 on localhost peer ports, with all four GPUs visible so CUDA P2P transfers work across ranks. From a clone of this repo, download the weights once first:

```bash
tesserax --recipe ./rtx-pro-6000-4x fetch
```

Then start all four ranks:

```bash
PEERS=127.0.0.1:29520,127.0.0.1:29521,127.0.0.1:29522,127.0.0.1:29523

# Ranks 1, 2, and 3 in the background (check their logs if rank 0 stays on "sync peers")
for R in 1 2 3; do
  CUDA_VISIBLE_DEVICES=0,1,2,3 TESSERA_DEVICE="$R" \
    tesserax --recipe ./rtx-pro-6000-4x serve \
    --rank "$R" --peers "$PEERS" --join-timeout 1800 \
    > "/tmp/tesserax-rank$R.log" 2>&1 &
done

# Rank 0 answers OpenAI API requests on port 8000
CUDA_VISIBLE_DEVICES=0,1,2,3 TESSERA_DEVICE=0 \
  tesserax --recipe ./rtx-pro-6000-4x serve \
  --rank 0 --peers "$PEERS" --join-timeout 1800 --host 0.0.0.0 --port 8000
```

`TESSERA_DEVICE` binds each process to its own GPU during startup checks, while `CUDA_VISIBLE_DEVICES=0,1,2,3` keeps all four cards visible for P2P. Multi-rank `serve` pauses at `sync peers` after fetching small weight headers until all four ranks connect. If rank 0 stays on `sync peers`, inspect `/tmp/tesserax-rank1.log` through `/tmp/tesserax-rank3.log` for errors.

Or run the managed recipe directly through the Kindling CLI (`kindling up`) once tesserax 0.8.26 is installed.

The `fetch` step downloads 510 GB of weights once on the host. The first `serve` compiles GPU kernels (~17 minutes cold on first start).

The model thinks briefly before answering (`low` reasoning effort by default). Send `"reasoning_effort": "high"` for harder problems, or `"reasoning_effort": "none"` for fastest replies.

## Measured speed

4x RTX PRO 6000 Blackwell Max-Q, tesserax 0.8.26, 2026-12-30, low reasoning effort, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 433.6 tok/s |
| One session, prose | 226.1 tok/s |
| One session, structured output | 393.4 tok/s |
| 2 / 4 / 8 / 16 / 32 / 64 sessions, total | 406.2 / 552.4 / 855.9 / 1,037.1 / 1,443.3 / 1,977.0 tok/s |
| Reading an 8K / 32K / 128K prompt | 16,003 / 23,409 / 33,239 tok/s |

The built-in drafter averaged 75.4% acceptance in single-session decode (64.9% across the full suite). Counting to 200 ran at 436.4 tok/s.

## Load test and quality

Tested on 2026-12-30 with tesserax 0.8.26 and 3,145,728 tokens of NVFP4 KV across 64 slots.

- A 4-session soak finished 893 of 893 requests in 260.8 s with zero errors and at least 3.09 GiB (3,163 MiB) of GPU memory free on rank 0 (60 to 61 C).
- Long-context needles passed 3 of 3: 128K in 3.7 s, 512K in 15.2 s, and 930,682 tokens in 26.3 s.
- RealMark (thinking off) scored 2,072.9 (Grade A) across 1, 2, and 4 sessions (C=1 2,081.7, C=2 2,126.5, C=4 2,012.0) with zero API errors.
- Full BusinessMark (24 tasks x 3 runs, default low reasoning effort) scored 94.63% (+/- 0.37%) quality and solved 18 of 24 tasks (65 of 72 runs passed). Speed was 40.8, with zero unsafe runs and zero API errors.
- Sampling sweep passed 10 of 10 profiles (100% JSON validity, 0% loops, 0% truncation).
- Coding agent tests passed 33 of 33 raw tasks and 77 of 77 core tasks with zero protocol or tool errors.
