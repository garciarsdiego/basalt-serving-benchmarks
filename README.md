# Basalt benchmark report

Qwen3.8-Flash-Next Shockem on Colab G4 and a dual-RTX 5060 Ti workstation. Basalt v0.6.1 · December 2026.

## Executive summary

The G4 served a **511,119-token cold prompt** and retrieved three exact codes twice, including a follow-up that reused 511,114 tokens. Cold API completion time was **56.32 s**, versus **27.51 s** at 255K. With a warm prefix, the difference was **0.82 s**. Peak VRAM increased by **3.82 GiB**.

On the G4, **eight clients delivered the most aggregate throughput** at both 32K and 128K. At 128K, four clients delivered **97.5%** of eight-client throughput with about half the p95 latency. Sending sixteen clients increased queueing and lowered throughput.

For the same four-file repair, the fastest division changed with prompt size. **Four agents won on short prompts, two at 32K, and one at 128K**. Every configuration passed every hidden check. Giving each agent a copy of a cold 128K prompt raised the median time from **39.50 s to 69.31 s** between one and four agents.

The agentic Terminal-Bench pilot went from **0/5 to 3/5** after changing the agent and expanding its budget. The largest request in the second run remained below the previous 128K limit.

## What the Basalt repository already measures

**Closest match for engine throughput.** The community protocol starts its own engine, uses fixed fixtures, and reports prefill and decode. It combines conversation, structured output and prose decode by token count over total decode time. Community runs exclude SSD-resident experts. Our remote tests use the serving API with different prompts, different output budgets and network overhead. We did not submit these observations as a community benchmark row.

**Closest match for scheduling and cache.** The running guide documents parallel slots, queued requests, prompt processing alongside decode, and JSON and Prometheus telemetry. The Flash-Next model guide documents the one-to-eight slot limit and elastic KV. These describe the mechanism behind the measured queue and cache behavior, while the exact 1/2/4/8/16-client bursts in this report are our workload.

**Closest match for long context and quality.** Basalt documents long prompts, YaRN and accuracy checks for the Flash-Next family. Its quality suite compares logits against reference weights under defined fixtures. Our synthetic code-retrieval check measures exact recall in two turns. Our repair checks measure whether returned code passes tests. These answer different questions than perplexity, KLD or top-1 agreement.

**Published comparator on a similar GPU.** An upstream issue reports a single RTX PRO 6000 Blackwell at 600 W with about **250 tok/s** median in live agent traffic at 22–44K context, **498.3 tok/s** on the community decode preset, and **10,385 / 12,232 tok/s** prefill at 16K/64K. The pack family and GPU class are close, though the fixture, configuration and request lengths differ.

[Community protocol](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/community.md) · [Flash-Next guide](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/models/qwen38-flash-next.md) · [Scheduling and metrics](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/running.md) · [Precision](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/precision/qwen38-flash-next.md) · [Quality suite](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/precision/quality.md) · [PRO 6000 measurements](https://github.com/jesdga95/basalt/issues/228)

## Setup and measurement

- **Engine and pack:** Basalt 0.6.1 and the Shockem Flash-Next GSQ-RCO abliterated IQ3_S Q8PLE pack, 113.49 GB in decimal units. SHA-256 was verified on Windows and on the G4. The file includes the draft and vision sections; the Q8PLE table is distinct from routed experts.

- **G4:** one NVIDIA RTX PRO 6000 Blackwell Server Edition, approximately 95.59 GiB usable VRAM, a 600 W power limit, AMD EPYC 9B45 with 24 cores and 48 threads, and 176.9 GiB RAM. The private HTTPS Tailscale Serve route forwarded to Basalt on loopback. The client ran on Windows.

- **Workstation:** Ryzen 9 9950X, two RTX 5060 Ti 16 GB, 64 GiB installed RAM, DDR5-4800 for the reported tests. The Shockem used peer mode and INT8 KV. The Inkling and Qwen 27B used layer split.

- **Metrics:** engine generation comes from Basalt's per-request timings. Batch throughput is total completion tokens divided by elapsed client wall time from burst start to last completion. Client latency includes transport, queue, prefill and generation. Completion-token usage can include reasoning. VRAM and queue values are observed sample peaks, from /metrics, rather than a continuous trace.

- **Test controls:** greedy requests used temperature zero. Cold starts were checked by server token accounting. Short, 32K and 128K agent inputs correspond to actual API prompt tokens. The 512K configuration is 524,288 positions with YaRN factor two and original context of 262,144.

[Shockem model card](https://huggingface.co/Shockem/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-IQ3_S-Q8PLE-Basalt) · [Basalt configuration](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/configuration/index.md)

## Context length and cache

Cold prompts at 124K, 255K and 511K contained three identifiers at separate positions. The first turn had to return them in order; the follow-up repeated them in reverse and added a short explanation. Each pair returned the exact codes and finished the SSE response. At 511K, 511,114 of 511,181 follow-up tokens were reused.

Changing the configured window from 128K to 256K had little observed effect when the actual input was held at 124K. Expanding actual input from 255K to 511K increased engine prefill from **23.25 s to 51.80 s**, and the G4 continued to return roughly **319–350 tok/s** in decode. The latter comparison changes both input length and YaRN; their effects cannot be isolated from these runs.

### Cold prompts dominate long-context latency

![Cold reads dominate long-context latency](images/context-latency.svg)

Each request starts at the Windows client and ends at SSE completion. The warm path reuses the prior prefix.

### Engine generation at 124K, 255K, and 511K

![Engine generation at 124K, 255K, and 511K](images/context-decode.svg)

All shown points use a G4, MTP 8, and INT8 KV. YaRN is active at 511K.

### Context and memory measurements

| Run | Cold input | Cached follow-up tokens | Prefill tok/s | VRAM GiB | KV GiB | Cold API wall time (s) | Cached API wall time (s) | Cold tok/s | Cached tok/s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 124K · MTP 3 | 124,119 | 124,114 | 11,380.7 | 54.459 | 1.91 | 14.39 | 4.26 | 335.2 | 320.4 |
| 124K · MTP 8 | 124,119 | 124,114 | 11,390.8 | 54.52 | 1.91 | 14.41 | 4.25 | 396.1 | 363.8 |
| 124K · MTP 8 · 256K | 124,119 | 124,114 | 11,457.2 | 54.752 | 2.143 | 14.4 | 4.39 | 383.9 | 365.4 |
| 255K · MTP 8 | 255,119 | 255,114 | 10,974.1 | 56.455 | 3.846 | 27.51 | 4.89 | 396.3 | 348.8 |
| 511K · MTP 8 · YaRN | 511,119 | 511,114 | 9,867.6 | 60.276 | 7.666 | 56.32 | 5.71 | 350.2 | 318.8 |

## Speculative decoding

At a matched 124K workload, MTP 3 delivered **335.2 / 320.4 tok/s** (cold / cached) and MTP 8 delivered **396.1 / 363.8 tok/s**. MTP 6, 7 and 8 clustered around **360–364 tok/s cached**. MTP 7 had the highest cold point at 424.1 tok/s. Each setting has one comparable cold/warm observation, so the ordering of close values remains uncertain.

The accepted-draft fraction did not determine task latency by itself. Our earlier short code generation test had **24/24 checks per profile**. In the harder four-file repair comparison, MTP 6, 7 and 8 again passed **24/24** and returned matching code hashes for every module. Their generation medians were **350.7, 349.1 and 352.2 tok/s** respectively. That workload had a ceiling effect in correctness; it did not rank programming ability.

### Cached decode clusters near 360 tok/s at MTP 6–8

![Cached decode clusters near 360 tok/s at MTP 6–8](images/mtp-decode.svg)

One comparable matched pair per MTP setting with the same 124K input demand.

### MTP acceptance and end-to-end time

| MTP spec | Cold acceptance % | Warm acceptance % | Cold API s | Warm API s | Peak VRAM GiB | Cold tok/s | Cached tok/s |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | 78.2 | 100 | 14.39 | 4.26 | 54.459 | 335.2 | 320.4 |
| 6 | 81.7 | 98.7 | 14.7 | 4.04 | 54.475 | 399.5 | 362 |
| 7 | 83.7 | 97.4 | 14.73 | 4.63 | 54.487 | 424.1 | 359.8 |
| 8 | 80.7 | 100 | 14.41 | 4.25 | 54.52 | 396.1 | 363.8 |
| 12 | 78.8 | 100 | 14.64 | 4.51 | 54.492 | 378.1 | 351 |
| 16 | 78.8 | 100 | 14.73 | 4.76 | 54.492 | 378.8 | 351.3 |

## Concurrent API requests

The client released 1, 2, 4, 8 or 16 requests together. Unique prefixes prevented cache reuse. Each request asked for its own identifier and a long numbered list; all recovered their identifiers and reached the planned 512-output-token cap. There was one batch per level and prompt size.

At 128K, four clients delivered **37.52 tok/s** aggregate vs **38.47 tok/s** with eight, while p95 completion latency was **54.48 vs 105.93 s**. At sixteen clients, p95 reached **257.90 s**. Prefill dominates much of this time. The median **engine** generation rate at eight clients was **80.4 tok/s per call**, above the full-batch rate once prefill and queueing are included.

The API exposed eight slots. Sampled active slots peaked at five in the 128K eight- and sixteen-client bursts. The client saw seven overlapping content streams in the sixteen-client burst; client stream overlap and sampled active slots measure different intervals. The queue reached 15 in the sixteen-client bursts.

### Aggregate throughput peaks at eight submitted requests

![Aggregate throughput peaks at eight submitted requests](images/batch-throughput.svg)

Output tokens divided by elapsed burst wall time. Includes queueing, prefill and transport.

### Long prompts raise tail latency under contention

![Long prompts raise tail latency under contention](images/batch-tail.svg)

p95 is calculated within each single batch. With few requests it is descriptive.

### Queue, latency, and memory by burst

| Input | Clients | Median engine tok/s | p50 API s | p95 first token s | Queue observed | Peak slots sampled | Peak VRAM GiB | Aggregate tok/s | p95 API s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 32K | 1 | 289.7 | 7.78 | 5.31 | 0 | — | 57.11 | 65.8 | 7.78 |
| 32K | 2 | 253.4 | 10.53 | 8.65 | 1 | — | 60.22 | 92.44 | 11.02 |
| 32K | 4 | 116.75 | 18.46 | 16.03 | 3 | — | 61.93 | 104.19 | 19.49 |
| 32K | 8 | 93.5 | 31.66 | 30.75 | 7 | — | 62.36 | 117.82 | 34.49 |
| 32K | 16 | 119.85 | 68.47 | 72.13 | 15 | — | 62.36 | 92.43 | 88.56 |
| 128K | 1 | 336.9 | 15.84 | 14.24 | 0 | 1 | 61.45 | 32.32 | 15.84 |
| 128K | 2 | 293.3 | 28.45 | 26.19 | 1 | 2 | 66.47 | 35.44 | 28.85 |
| 128K | 4 | 118.7 | 48.09 | 50.76 | 3 | 3 | 71.81 | 37.52 | 54.48 |
| 128K | 8 | 80.4 | 96.67 | 99.35 | 7 | 5 | 73.15 | 38.47 | 105.93 |
| 128K | 16 | 98.55 | 175.01 | 233.13 | 15 | 5 | 73.15 | 31.76 | 257.9 |

## Coding task split across one, two, or four agents

The input was the same four prewritten defective Python modules: free-slot calculation, transactional rollback, cursor pagination and recursive template expansion. With one agent, a single call received all files. With two agents, each received two. With four, each received one. The driver collected full-file responses with explicit ownership and ran the same 24 hidden checks. All configurations passed every check in all three rounds.

The short-prompt workload took **27.83 → 21.09 s** from one to four agents. At 32K per agent, two was fastest at **28.53 s**. At 128K per agent, one was fastest at **39.50 s**; four consumed more than half a million total tokens and finished in **69.31 s**. The outputs stayed near 7.8K tokens; the increase came from duplicated input.

Long prompts were made by adding synthetic archive padding to the same repair inputs. The agent was told to ignore it. This isolates the cost of cold input volume in this workload. The experiment does not model an agent navigating a repository, resolving merge conflicts or iterating with a terminal.

### Long cold inputs reverse the advantage of four agents

![Long cold inputs reverse the advantage of four agents](images/agent-time.svg)

Three repetitions per group, with launch order rotated. All cells passed all hidden cases.

### Independent copies of long context dominate the token bill

![Independent copies of long context dominate the token bill](images/agent-tokens.svg)

Median total prompt plus completion tokens across all agents in the round.

### Task split, input load, and correctness

| Input tier | Agents | Median input tokens | Median total tokens | Median seconds | Checks passed per run | Runs |
| --- | --- | --- | --- | --- | --- | --- |
| Short | 1 | 665 | 8,489 | 27.828 | 24 | 3 |
| Short | 2 | 782 | 8,623 | 23.141 | 24 | 3 |
| Short | 4 | 1,011 | 8,837 | 21.094 | 24 | 3 |
| 32K | 1 | 32,075 | 39,874 | 30.093 | 24 | 3 |
| 32K | 2 | 63,597 | 71,406 | 28.532 | 24 | 3 |
| 32K | 4 | 126,645 | 134,512 | 32.687 | 24 | 3 |
| 128K | 1 | 128,075 | 135,860 | 39.5 | 24 | 3 |
| 128K | 2 | 255,599 | 263,380 | 46.938 | 24 | 3 |
| 128K | 4 | 510,648 | 518,485 | 69.312 | 24 | 3 |

## Terminal-Bench 4.1 pilot

The same five public tasks were pinned to v4.1.0 (commit 4070d6cef56a7d20cb5dc98d5e10ada88a6b9440). Agent actions ran in offline rootless Podman containers; the original graders ran separately on the submitted artifacts. The earlier run used a custom terminal loop, 128K, MTP 8, 24 calls and 4,096 output tokens per call. The repeat used mini-SWE-agent 2.1.0, 262,144 context, MTP 8, 60 calls, 8,192 output tokens per call and a 150K output-token task budget checked between calls.

Strict task pass rate moved from **0/5 to 3/5**. Session windows went from 6/9 to 8/9 hidden checks and remained a task failure. MVCC, WAL recovery and embedding drift passed. VF2++ failed and exhausted the expanded output budget. Total agent time rose from **12:12 to 30:00** and output tokens from **124,265 to 410,954**.

The largest prompt in the repeat was **115,626 tokens**, within the earlier cap. The three new passes used 26, 29 and 36 calls, above the earlier 24-call ceiling. The change in agent and budget was simultaneous; neither receives causal credit on its own. Agent times exclude verification.

Operational differences matter. Podman could not apply the requested cgroup resource limits. The earlier unscored infrastructure attempt failed on artifact transfer, and verified artifacts were retained for regrading. Two earlier graders were rerun without asking the model to solve again. The later VF2++ startup needed an empty /app created before model calls. The five-task result is a pilot pass rate; Artificial Analysis uses a larger dataset with multiple repeats and a composite index.

[Pinned Terminal-Bench release](https://github.com/harbor-framework/terminal-bench/releases/tag/v4.1.0) · [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking)

### Official verifier outcomes and agent effort

| Task | Pilot pass | Mini-SWE pass | Pilot s | Mini-SWE s | Pilot output tokens | Mini-SWE output tokens |
| --- | --- | --- | --- | --- | --- | --- |
| Session windows | 0 | 0 | 217.73 | 294.08 | 51,011 | 78,105 |
| MVCC / LSM | 0 | 1 | 77.3 | 278.52 | 12,255 | 34,335 |
| WAL recovery | 0 | 1 | 36.78 | 226.48 | 7,863 | 57,783 |
| VF2++ | 0 | 0 | 84.83 | 499.69 | 17,293 | 151,249 |
| Embedding drift | 0 | 1 | 315.28 | 501.2 | 35,843 | 89,482 |

![Terminal-Bench pilot output tokens](images/terminal-tokens.svg)

## Windows workstation baselines

With the Qwen Shockem pack on two RTX 5060 Ti cards, the first peer-mode code trial generated **14.5 tok/s** while 18.4 GiB of experts remained on SSD. After freeing RAM and enabling peer-exclusive, the same short code prompt ran at **39.8 tok/s** and initial SSD expert placement reached zero. The more aggressive drafting configuration later encountered a peer synchronization timeout. MTP 3 passed the matched two-turn 124K trials used in the RAM budget sweep.

The 16→36 GiB sweep reduced initial SSD expert placement from **10 GiB to zero** (zero first observed at 26 GiB). File accesses continued after initial placement reached zero; the cold request logged **11,281, 3,982, 18 and 1 block reads** at requested budgets of 30, 32, 34 and 36 GiB. The 36 GiB request had a calculated usable cap of 35.54 GiB, with a measured minimum of 3.7 GiB system RAM available. The 34 and 36 GiB generation results were close, illustrating the trade-off after disk reads became rare.

The Inkling Unbound and Qwen 27B both passed 124K retrieval and basic code and vision checks in split mode. On the Inkling, the forced layer-18 cut failed admission at 128K with either FP8 or NVFP4 KV; the NVFP4 attempt needed 15.2 GiB against 14.4 GiB free on the receiving device. With automatic split, NVFP4 saved 0.8 GiB of reported layer-and-cache allocation. On the Qwen 27B, spec 16 was about 10% faster in decode than spec 8 in the matched long-context repeat.

[Inkling 2 Mini split and cache documentation](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/models/inkling2.md) · [Qwen 27B drafting and split documentation](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/models/qwen38-27b.md)

### Workstation Shockem peer mode with MTP 3 at 124K

| Requested RAM GiB | Initial SSD GiB | Cold tok/s | Warm tok/s | Final free RAM GiB | Cumulative model-file reads |
| --- | --- | --- | --- | --- | --- |
| 16 | 10 | 40.4 | 42.9 | 9.6 | — |
| 20 | 6 | 62.2 | 70.2 | 11.1 | — |
| 24 | 2 | 74.9 | 79.5 | 7.9 | — |
| 26 | 0 | 75.5 | 81.2 | 6.1 | 25,318 |
| 28 | 0 | 81.9 | 90.4 | 9 | 18,458 |
| 30 | 0 | 86.4 | 89.2 | 7.5 | 11,281 |
| 32 | 0 | 82.6 | 87 | 7 | 3,982 |
| 34 | 0 | 81.8 | 88 | 5.6 | 18 |
| 36 | 0 | 81.5 | 84.9 | 5.2 | 1 |

![Initial SSD placement by workstation RAM budget](images/local-ssd.svg)

### Alternative model profiles in split mode

| Profile | Cold tok/s | Warm tok/s | Engine cold TTFT s | Reported allocation GiB |
| --- | --- | --- | --- | --- |
| Inkling Unbound · FP8 | 107.4 | 99.9 | 41.4 | 24.2 |
| Inkling Unbound · NVFP4 | 112.6 | 86.3 | 41.4 | 23.4 |
| Qwen 27B · spec 16 | 56 | 54.6 | 37.1 | — |
| Qwen 27B · spec 8 | 50.7 | 49.6 | 37.3 | — |

## Interpretation and reproducibility

- For independent coding work, pass narrowly scoped context to each agent. Cold duplication can cost more than the time saved by splitting generation. Keep burst throughput and per-task tail latency visible together.

- For repeated turns at large context, measure warm-prefix reuse under concurrent production traffic before assuming the cache hit rate seen in the isolated experiment. Earlier concurrent Hermes traffic displaced the benchmark prefix on two MTP 8 attempts.

- Cold vs cached latency is measured at the Windows client, whereas engine decode excludes prefill and network transport. Per-request SSD readings are not attributed to the model; the hardware disk counter covers the VM. The API burst tests intentionally used just one batch at each load. MTP ranking and exact saturation thresholds require repeat runs.

- The linked data file provides the reviewed numeric rows. Request shapes are OpenAI chat completions with temperature zero, unique identifiers for fresh bursts, streaming on for latency and throughput tests, and completion usage returned by the engine. Agent file repair uses non-streaming calls and a predeclared file partition. No client queue time is subtracted from API latency.

- For an upstream-compatible performance claim, run the pinned community preset separately on idle hardware, publish the exact engine revision, package identity and fixture results, and distinguish it from the end-to-end serving workload. For practical coding outcomes, preserve task revisions, verifier version, agent, budgets and per-task artifacts. The Sybil methodology illustrates interleaved controls and repeated medians for future tuning.

[Basalt community protocol](https://github.com/jesdga95/basalt/blob/v0.6.1/docs/community.md) · [Inference optimisation methodology](https://github.com/sybil-solutions/inference-optimisation-skill)

## Data

[Reviewed benchmark data (JSON)](benchmark-data.json). The snapshot contains the numeric rows used for all tables and figures. A dash denotes an unavailable measurement.
