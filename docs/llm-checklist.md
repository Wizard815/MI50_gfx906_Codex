# MI50 LLM: what's still left to check

[Back to README](../README.md). Status on 2027-01-01 for the 2x MI50 32GB in PC1 and the
MI50 16GB in PC2. Tick these off on the real hardware. Results go in
[findings.md](findings.md).

Ground rules: stock clocks, the 178 W cap on the 32 GB cards, no HBM overclock there, one test
at a time, stop at 95 °C junction.

## Before merging something that is open

- [ ] **mx-llama [PR 30](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/30), upstream sync.** The op tests passed on an
      MI50. Left: same greedy output with MTP on and off, `llama-bench` before and after, two
      cards with `-sm layer` and then `-sm tensor`.
- [ ] **mx-llama [PR 31](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/31), MoE cache lookup on the GPU.** A model that
      doesn't fit in VRAM, `LLAMA_MOE_CACHE_IN_GRAPH=0`, `1` and `2`, with `-lm none`.
- [ ] **TheRock [PR 6](https://github.com/Wizard815/TheRock-gfx906/pull/6), nightly SDK.** `rocminfo`, `test-backend-ops`,
      then `llama-bench` against today's image.

## Merged, waiting for a run

- [ ] `GGML_FA_TILE_QKV`: 0 against 8 (or 6 for Qwen3.8 27B), q8_0 K/V, at 0/16K/64K/128K.
      Commands in [GFX906-ROCM10.md](https://github.com/Wizard815/mx-llama.cpp-Rocm10/blob/master/GFX906-ROCM10.md).
- [ ] mx-llama PR 14 on a dense Q6_K model: `GGML_CUDA_REPACK_KQUANT_DENSE_FUSION=1`, then
      `GGML_CUDA_RP_MMV1_LANES=16` and `32`.
- [ ] RockComp `bench info`, then `bench p2p`: want `ok / ok / ok` both ways. Also check ACS and
      `iommu=pt`.
- [ ] fan-bridge: `tools/gpufans_test.py` over USB before deploying the newest `ILO-AMD`, with
      someone watching temperatures.
- [ ] fan-bridge writable `/gpu/cardN` mounts, and that an Argos power cap really applies.
- [ ] odysseus `dev` (1.0.4) on a test copy.
- [ ] `Tiles-Test` on the two 32 GB cards. It needs the conflicts with master fixed first.
- [ ] One model split over both PCs with RPC.
- [ ] whisper.cpp fork and colibri on a GPU.

## Still open from earlier research

- [ ] Real tokens per watt per model at stock, 180 W and 150 W (Argos Profiles -> Power), and
      whether the V420 default cap is really 178 W.
- [ ] A/B rayakame v0.8.0 (`ghcr.io/rayakame/llama.cpp-gfx906`) against our build on one card:
      same GGUF, 205 W, same flags.
- [ ] GDN replay vs the fork's snapshot ring (`rs_replay`): VRAM and speed.
- [ ] Bonsai in one binary: run the Q2_0 files on current master with `-sm layer -fa on`
      first. The branch `mx-llamacpp-bonsai-wip` does not build.
- [ ] Upstream's FA refactor (#32901) needs MI50 numbers before it is merged.

## Done

- [x] Sparse flash attention: 36 to 52 tok/s at 64K, 26 to 46 at 128K (PR 25, on by default
      since PR 27).
- [x] Auto-tune with larger `-ub`: 1024 is best, 11% faster on an 8K prompt than 512.
- [x] MoE cache swap rule: no gain, leave off. A bigger cache helps.
- [x] FA tile rows and K/V prefetch: no gain end to end, rows off by default.
- [x] Maya v1.2.22: 14.7 tok/s on GLM-5.3-Flash Maya-S. Strata v0.2.29: slower than mx-llama.
- [x] ROCm 10.2: don't pin to it.
- [x] HBM overclock on the 32 GB cards: don't. It crashed the server.

## The 16 GB card

See [MI50-16GB/SETUP.md](../MI50-16GB/SETUP.md). Check `sramecc+`, `pp_dpm_mclk`,
`power1_cap_max`, and the blower speed: the card has no fan of its own.
