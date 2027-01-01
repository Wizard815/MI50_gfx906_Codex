# What we found

[Back to README](../README.md). Research and MI50 test results from November and
December 2026, newest first within each section. Checked against the repos on 2027-01-01. Each item links to the deeper doc or PR.

## ROCm: stay on TheRock main, not ROCm 10.2

- **ROCm 10.2.0 (2026-11-18) is older than TheRock-gfx906 `main`.** The 10.2 tag
  split from main on 2026-10-18 and lacks the amd-llvm scheduler spill-rejection
  fix (5eaa4e7e0). gfx906 spills much more on ROCm 10.x than on 7.2, so that fix
  matters. Nothing on `release/therock-10.2` is gfx906-specific.
- Keep the pin on `main`. The vega20 rocBLAS Tensile logic is intact.
- **Never put gfx906 in `ROCBLAS_TENSILE_ARCH_SKIPLIST`**: GEMMs would fall back to
  slow source kernels, since hipBLASLt has no gfx906 kernels.
- `main` is on compiler ww51 since 2026-12-24 (PR 5). No finished SDK build of it has
  been reported.
- **Pending, [PR 6](https://github.com/Wizard815/TheRock-gfx906/pull/6):** compiler ww53 (ROCm 10.4 dev), and a script
  that makes the SDK image from AMD's nightly gfx906 tarball (about 2.6 GB) instead of a
  day-long 250 GB build. Across 6,526 mx kernels, ww53 compiles to about the same code as
  ww51 (VGPR spills 3,156 to 3,173, size -0.15%). Nothing built with it has run on a card.
- If a new image hangs at the first kernel launch, try `HSA_ENABLE_SDMA=1`. An open AMD
  bug ([TheRock #10325](https://github.com/ROCm/TheRock/issues/10325)) reports that `0`
  can hang MI50s, and the Argos presets set `0`.
- Details: [TheRock-gfx906 GFX906.md](https://github.com/Wizard815/TheRock-gfx906/blob/main/GFX906.md#stable-vs-development-sources).

## mx-llama.cpp kernels

### Sparse flash attention for long context (PR 25 and 27)

[PR 25](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/25) reads only the K/V rows that a sparse attention
mask keeps, for f16 and q8_0 K/V. [PR 27](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/27) turns it on by
default; `GGML_FA_TILE_SPARSE=0` turns it off. Measured by Wizard on an MI50 with Qwen4
on 2026-12-28 (power cap not recorded):

| Context | Off | On |
|---|---|---|
| 64K | 36 tok/s | 52 tok/s |
| 128K | 26 tok/s | 46 tok/s |

- A second run on 2027-01-01 agreed: 36 to 48 tok/s at 64K, 25 to 43 at 128K.
- Only models with a sparse mask gain (Qwen4, for example), from about 8K context. Qwen3.x
  and Gemma run as before. The check for "no slowdown" on a normal model was too noisy to
  settle.
- On builds with PR 27, the Argos preset "Faster long context" is no longer needed.
- **Not measured:** `GGML_FA_TILE_QKV=N` (off), the same idea for dense models with a
  quantized K/V cache. Use 8, or 6 for Qwen3.8 27B.

### `-ub` for MoE models (Argos PR 14)

Argos auto-tune now tries larger `-ub` values for models with 128 or more experts. Wizard's
run on 2x MI50 32GB, 2026-12-28 (model and power cap not recorded):

| `-ub` | Prompt tok/s | Generation tok/s | First token, short prompt | VRAM GB, card 1 / 2 | Peak °C, card 1 / 2 |
|---|---|---|---|---|---|
| 512 | 1848 | 108.7 | 1.28 s | 14.4 / 12.1 | 60 / 68 |
| **1024** | **2102** | **114.2** | **1.01 s** | 15.2 / 12.5 | 60 / 66 |
| 2048 | 1911 | 107.6 | 1.11 s | 15.4 / 14.8 | 61 / 68 |
| 4096 | 1594 | 97.2 | 1.44 s | 16.8 / 15.3 | 60 / 66 |

**1024 is best here.** A hand check read an 8K prompt 11% faster than at 512. Going higher is
slower and takes more VRAM. With experts on the CPU it can differ: one 35B MoE went from 292
to 826 tok/s between 512 and 2048.

### MoE expert cache (PR 26, PR 31)

For MoE models that don't fit in VRAM. Wizard's runs with Qwen3.6 35B on 2026-12-28, where
"swap rule" is `LLAMA_MOE_CACHE_SWAP_GAIN`:

| Run | `--moe-cache-mib` | Swap rule | Generation | Prompt, 4.6K document | Peak |
|---|---|---|---|---|---|
| A1 | 4700 | off | 30.6 tok/s | 380 tok/s | 59 °C |
| B1 | 4700 | on | 34.2 tok/s | 390 tok/s | 63 °C |
| A2 | 4700 | off | 34.8 tok/s | 322 tok/s | 60 °C |
| B2 | 4700 | on | 34.3 tok/s | 379 tok/s | 62 °C |
| A | 9300 | off | 46.2 tok/s | 493 tok/s | 65 °C |
| B | 9300 | on | 46.0 tok/s | 490 tok/s | 66 °C |

- **A bigger cache is what helps:** 9300 MiB gave about 46 tok/s against about 34 at 4700.
- **Leave the swap rule off.** The two A runs at 4700 were 13% apart, so its difference is noise.
- **Pending, [PR 31](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/31):** the cache lookup runs on the GPU instead
  of going back to the host for every layer. Off by default, no speed measured.

### Checkpoint crash on two cards (PR 28, merged 2027-01-01)

Asking the same thing again could kill `llama-server` with "an illegal memory access" when a
model was split over two MI50s. [PR 28](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/28) sends batched uploads
through pinned memory. On 2x MI50 the old build crashed in 3 of 8 runs and the fixed one in
0 of 8. No independent re-test was found.

### Upstream syncs (PR 21 merged, PR 30 pending)

- PR 21 (merged 2026-12-24) passed on a 16 GB gfx906 card and fixes HTTP 500 errors when the
  shared KV cache fills up: 4 of 4 requests finished, where the old build failed all 4.
- **Pending, [PR 30](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/30):** 328 upstream commits, with faster MoE loading
  and new models. The GPU op tests passed on an MI50 on 2027-01-01. Speed, quality, two-card
  and crash tests have no results yet, so wait.

### Prefill and decode switches (PR 12 and 14, merged 2026-12-24)

- PR 12, one 16 GB card at 150 W: sharing converted activations +0.3 to 0.9% prefill, Q6_K
  tile change +2.7%. Skipping empty MoE columns was 2-3% slower and stays off.
- PR 14: `GGML_CUDA_REPACK_KQUANT_DENSE_FUSION=1` and `GGML_CUDA_RP_MMV1_LANES=16|32`, both
  off. No A/B result yet.

### Upstream v1.1.1 and Qwen4 (PR 9, merged 2026-12-10)

[PR 9](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/9) merges upstream
llama.cpp to v1.1.1 for Qwen4 support, plus a gfx906 wave kernel for 512-expert
top-10 MoE routing (with a switch to turn it off).

- Qwen4-35B-A3B ran about 2 h on 2x MI50 32GB with no crashes.
- It has 256 experts, top-8, so the 512x10 kernel never runs for it.
- Best pick: `-sm tensor`, q8 KV, `-ot per_layer_token_embd=CPU`, one 512K slot,
  no MTP, `-ub 512`: about 894-1036 tok/s prompt, 46-73 tok/s decode.
- With MTP under `-sm tensor` the log says "using CPU sampler". That is by design;
  `LLAMA_MTP_TENSOR_MIRROR=1` opts in to GPU sampling. Why MTP gains so little on
  Qwen4 is still open.
- Prompt speed is the reliable number; decode with MTP varies about ±15%.

### rayakame 64-row weight tiles (test branch only)

rayakame v0.8.0's "planes" weight tiles are ported on the test branch `Tiles-Test`, not on
master. On one 16 GB card (December 2026): prefill of 16 and 64 tokens 35 to 116% faster, Q6_K
generation +19%, Q4_1 +1%, and output is correct. Q8_0 tiles were 8 to 11% slower at 512
tokens, so they default to off. `GGML_CUDA_{Q4,Q8,KQUANT,IQ}_TILES=0` restores the old path,
and `scripts/gfx906-tiles-ab.sh` on that branch is the A/B. Still missing: the run on the two
32 GB cards. The branch now conflicts with master.

### FA tile rows and K/V prefetch (mx-llama.cpp-Rocm10 PR 7)

MI50 A/B on 2026-11-27 with `scripts/gfx906-fa-prefetch-ab.sh`, 2x MI50 32GB,
Qwen3.8-27B UD-Q6_K_XL (GQA 6):

- All 503 FA tests pass.
- Only win: 16 tokens / 32 columns, **-11% FA time**.
- GQA 2 with the tile rows: **5-33% slower** from 1024 K/V rows.
- `GGML_CUDA_FA_GQA_PAD=0`: decode **16-31% slower** at 16K+ rows, so padding stays on.
- End to end: within about 1%.

Result (merged): [PR 7](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/7) turns
`GGML_FA_TILE_GFX906` off by default and sets `GGML_FA_KV_PREFETCH=32`
(`62` gives the old behaviour). Don't turn the rows back on without a new MI50 A/B.

### Ports from llama-of-vega.cpp and slop.cpp (PR 8)

[PR 8](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/8) (merged) ports:

- vega 6943a105: HIP graph churn fix (2 lines).
- vega 210b13ec plus the IQ3_XXS vec-dot mask: IQ2_S / IQ3_XXS sign fix.
- slop's pinned async upload ring as `GGML_CUDA_UPLOAD_RING=1`, **off by default**.

Builds for gfx906; not GPU-tested yet. Still worth porting later from vega: MoE id
counting sort (also in PR 30). slop's Q8_0 MMVQ tuning conflicts
with the fork's fixed Q8_0 layout for exact MTP verify, so it isn't ported.

### Earlier (merged)

- PR 2: rayakame's MTP verify-pass row-group mat-vec, exact top-k sampler, padded
  MTP drafts. Compiled only; A/B it with `GGML_MMVQ_GCN_MC=0 GGML_MMVQ_GCN_TABLE=0
  LLAMA_SAMPLER_SPARSE_TOPK=0 LLAMA_ARG_SPEC_DRAFT_P_MIN_PAD=0`.
- PR 6: upstream ROCm fixes (FA head size 576 tile pick, MMF overflow, top-k MoE
  fusion) and tensor-split MTP (`--spec-type draft-mtp -sm tensor`), verified on CPU.
- Held back: upstream #32901 (FA refactor) and what builds on it; needs MI50 numbers.

## Engines other than llama.cpp

**llama.cpp (mx-llama.cpp-Rocm10 behind Argos) stays the daily engine** for
anything that fits 64 GB VRAM plus system RAM (`--n-cpu-moe`, `--moe-cache-mib`).

| Engine | Verdict |
|---|---|
| **Maya** (mw00/project-maya, built in [ML-gfx906/project-maya](https://github.com/Wizard815/ML-gfx906/tree/master/project-maya), image `mixa3607/maya-gfx906`) | Optional sidecar for 500B+ MoEs (DeepSeek V4.1 Flash, GLM, MiniMax) with experts read from disk and TP across GPUs. Upstream's DeepSeek engine wants V4.1-Flash (Maya-XS 277 GB); GLM-5.3-Flash Maya-S (96.5 GB) is the fallback that fits. **Measured 2026-12-21:** v1.2.22 with GLM-5.3-Flash Maya-S, 14.7 tok/s on 2x MI50, 29.3 GiB per card. Reported by others: ~19.5 tok/s on 2x MI50 for DS-V4-Flash IQ3_S on a community build. |
| **Strata** | Skip. mixa3607's build is back and v0.2.29 runs on 2x MI50, but it is slower than mx-llama on the same Qwen4-35B-A3B file (2026-12-21): 41.1 against 59.8 tok/s generation, 797 against 1905 tok/s prompt. |
| **colibri** ([colibri-gfx906](https://github.com/Wizard815/colibri-gfx906)) | CPU-first, about 10 GB resident for a 744B model. For "run a huge model at all", not for serving. HIP tier untested on MI50 (`make hip-test HIP=1 HIP_ARCH=gfx906`). |
| **gfx906-quartz** (iacopPBK) | Tiny 2-card engine, Q8_0 only, Qwen3.8-27B (MTP) and Inkling-2-Mini, one request at a time, no auth. ~62-138 tok/s decode reported at 135 W. Worth a sidecar test if you run Qwen3.8-27B Q8. No image: build on `mixa3607/rocm-gfx906:7.14-complete`. |
| **Llaminar** | Alpha multi-backend engine with gfx906 kernels, TP/PP, image `ghcr.io/llaminar/llaminar:master`. Watch it and maybe A/B it against mx-llama on Qwen3.8-27B; not a replacement yet. A P2P data-check patch for it is written and kept as a file; it has not run on a GPU. |
| **vLLM** | nlzy/vllm-gfx906 is archived. The maintained forks are the "mobydick" ones, listed in [gfx906-hub](https://github.com/hermesbradgharrison/gfx906-hub). |

## Multi-GPU and P2P

From the [DByte308/mi50-p2p-fixes](https://github.com/DByte308/mi50-p2p-fixes)
write-up and our own checks:

- **Keep the GPU BARs below 16 TiB.** With BARs placed above the 44-bit range,
  peer traffic fails. The fix there was a UEFI setting that moves the BARs below
  16 TiB.
- **Keep the native 44-bit DMA mask.** Don't force a wider mask to "fix" P2P.
- **`hipDeviceCanAccessPeer = 1` can still lie.** A pair can report peer access and
  still corrupt data or hang. Test with a real byte-for-byte copy check, not just
  the capability flag and bandwidth. RockComp's `bench p2p` does this since its PR 3
  (2027-01-01), in both directions and three ways. It has not run on the cards yet: want
  `ok / ok / ok` both ways.
- Check `iommu=pt` in `/proc/cmdline`: a missing `iommu=pt` is RCCL's documented
  cause of hangs, and RCCL only warns about it with `NCCL_DEBUG` set.
- When P2P works, tensor split gave +22-26% decode over layer split in that
  write-up. mx-llama's custom peer-write AllReduce (`GGML_ENABLE_CUSTOM_AR`) beats
  the RCCL ring over PCIe.
- RockComp's notes say direct P2P still fails between the two cards in the ML350. `-sm tensor`
  then runs over a slower path through the host.
- Before relying on `-sm tensor` speed on the ML350: run RockComp `bench info` (BAR size per
  GPU, topology, P2P matrix) and `rocm-bandwidth-test`, and check ACS.

## Two PCs and RPC

Added 2026-12-10. PC1 (runs Argos) has 2x MI50 32GB and a Tesla P4; PC2 has an
MI50 16GB and a T400.

- `argos-node` runs on each PC and reports its GPUs, CPU, memory, disk and GPU
  heat to Argos. NVIDIA cards are read with `nvidia-smi`, and a CUDA node compose
  covers the P4 and T400.
- A profile can pin a PC ("Runs on"), or let Argos pick one ("Any PC"), scored by
  speed, load and free VRAM.
- One model can be split across both PCs over RPC: mx-llama.cpp-Rocm10's Docker
  images now ship `ggml-rpc-server` and `--rpc`
  ([PR 10](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/10)).
- Since 2026-12-23 a PC or a single GPU can be taken offline, so nothing loads there (PR 9).
  Since 2026-12-28 a selector can fail over to another PC when the first is down (PR 15).
- The RPC split has no result from the real PCs yet. RPC goes over the network, so expect
  it to be slower than one box; use it only for models that don't fit on PC1.

## Power profiles

- Argos sets a **power cap and top SCLK per profile** (Profiles -> Power), with an
  idle setting and a main switch. Benchmarks save watts, tokens per watt and
  prompt tokens per watt.
- Argos's container has a read-only `/sys`, so the writes go through **fan-bridge**
  (`/api/power` in [LLMExternalFanMontior](https://github.com/Wizard815/LLMExternalFanMontior)),
  which needs its writable `/gpu/cardN` mounts.
- Junction guard 95 °C: the card halves SCLK above about 95 °C.
- Decode is bandwidth-bound, so the cap mostly costs prompt speed. The V420 32 GB
  BIOS loses about 1% at 178 W. Compare stock, 205 W, 180 W, 150 W and 135 W per model.
- **No HBM overclock on the 32 GB cards:** it caused a PCIe abort and machine-check
  crashes on 2026-12-06 and 12-07. Stay on stock clocks and 178 W.
- fan-bridge now eases heat itself: when the fans can't keep up it unpins clocks and
  drops any HBM overclock, and it keeps a crash-safe evidence log (2026-12-07).
- Merged 2027-01-01 (fan monitor PR 9, 10, 11): the fans fail safe when the control loop
  sticks, a card stops reporting or fan-bridge shuts down, and the power API no longer undoes
  heat ease. Chassis fans now run faster while fan-bridge is down. 201 tests pass against
  fakes; run the one-fan bench test before you deploy it.
- Still to measure: real tokens per watt per model, and whether the V420 default cap
  really is 178 W.

## Merged but not yet tested on the MI50s

In rough order of value, updated 2027-01-01.

1. mx-llama: `GGML_FA_TILE_QKV` for dense models at long context (PR 27).
2. mx-llama PR 14 decode switches, and PR 2 MTP verify-pass kernels (A/B switches above).
3. RockComp `bench info` and `bench p2p` with the data check (PR 3).
4. fan-bridge fail-safes (PR 9, 11) and the Tesla P4 chassis ramp (PR 8).
5. odysseus 1.0.4 on a test copy, with the MCP reconnect fix.
6. Argos RPC split across PC1 and PC2, and failover selectors.
7. rayakame 64-row tiles on the two 32 GB cards (test branch).
8. rayakame v0.8.0 vs our build, same GGUF, 205 W.
9. mx-llama PR 8: IQ2_S/IQ3_XXS signs, graph churn fix, upload ring.
10. whisper.cpp fork HIP path and `max-ilp`; colibri HIP tier.
11. mx-llama build-time A/Bs: `FA_VEC_MIN_BLOCKS`, `DPP_REDUCE`, `HIP_MAX_ILP`,
    GCN MMQ legacy.
12. Argos power cap writes on the real cards.

RockComp's README says turbo KV works on two cards with `-sm layer`; its speed is not
compared here. GDN `rs_replay` is hard-coded off in mx-llama and needs a switch before any
A/B. The running checklist is [llm-checklist.md](llm-checklist.md).
