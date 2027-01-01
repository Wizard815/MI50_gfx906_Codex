# MI50 32GB

[Back to README](../README.md). The cards in PC1: **2x MI50 32GB**
(V420 BIOS, `113-D1640200-043`) and a Tesla P4 in an HPE ML350 Gen10. This page collects what is
specific to them; the deeper research lives in the linked docs.

## The card

- Same GPU as the 16 GB card: Vega 20 / gfx906, 60 CUs, 4096-bit HBM2 at about
  1 TB/s, PCIe 4.0 x16, passive cooling. Full table:
  [SPECS-AND-DIFFERENCES.md](../MI50-16GB/SPECS-AND-DIFFERENCES.md).
- PCI ID `1002:66a1` (same as the 16 GB card). `rocminfo` should show
  `gfx906:sramecc+`.
- 32 GB BAR on the V420, 274474 and Apple BIOSes. The original AMD 275395 BIOS
  only exposes 16 GB, which breaks Vulkan.
- Turn on Above 4G Decoding: one MI50 32GB needed it to POST in an HP box.

## BIOS

- In use: **V420** (lower TDP): https://katastrophos.net/downloads/InstinctMI50/V420.rom
- The 32 GB VBIOS matrix (V420, 274474, 275395, Apple), flashing commands and HBM
  overclock: [evilJazz gist](https://gist.github.com/evilJazz/14a4c82a67f2c52a6bb5f9cea02f5e13).
- Use the same BIOS on every card in a ROCm box. Never flash a 32 GB ROM onto a
  16 GB card ([BIOS.md](../MI50-16GB/BIOS.md)).

## Cooling and power

- iLO can't see the MI50 temperatures, so [fan-bridge](https://github.com/Wizard815/LLMExternalFanMontior)
  raises iLO's fan minimum from the GPU junction and HBM temperatures.
- Power caps per model are set from Argos (Profiles -> Power) through fan-bridge.
  The V420 BIOS loses about 1% at 178 W; rayakame benchmarks at 205 W with HBM
  pinned at 1180 MHz, which these cards must not copy (next point). See [findings: power](../docs/findings.md#power-profiles).
- **No HBM overclock on these cards.** It caused a PCIe abort and machine-check
  crashes on 2026-12-06 and 12-07. Both cards stay at stock clocks and the 178 W
  cap.
- One ducted fan cools both cards, at about 6,000 rpm flat out. Under a heavy test load on
  2027-01-01 they peaked at 85 and 83 °C. Before the duct they ran at 88-96 °C junction.
  The wiring, and a relay backup fan, are in the fan monitor's
  [TWO-FAN-RELAY.md](https://github.com/Wizard815/LLMExternalFanMontior/blob/ILO-AMD/docs/gpu-fans/TWO-FAN-RELAY.md).

## What runs on them

- **Engine:** [mx-llama.cpp-Rocm10](https://github.com/Wizard815/mx-llama.cpp-Rocm10)
  behind [Argos](https://github.com/Wizard815/argos), on ROCm 10 from
  [TheRock-gfx906](https://github.com/Wizard815/TheRock-gfx906) `main`.
- **Fits:** 64 GB VRAM across the two cards, plus system RAM for MoE experts
  (`--n-cpu-moe`, `--moe-cache-mib`). Qwen3.8-27B at Q6/Q8 fits with room for
  context. For 500B+ MoEs see Maya and colibri in
  [findings: engines](../docs/findings.md#engines-other-than-llamacpp).
- **Qwen4-35B-A3B (2026-12-10, mx PR 9):** best pick so far is `-sm tensor`, q8 KV,
  `-ot per_layer_token_embd=CPU`, one 512K slot, no MTP, `-ub 512`: about
  894-1036 tok/s prompt and 46-73 tok/s decode. MTP gains little there.
- **Long context (2026-12-28):** Qwen4 went from 36 to 52 tok/s at 64K and from 26 to 46 at 128K
  with sparse flash attention, on by default in mx `master`
  ([findings](../docs/findings.md#sparse-flash-attention-for-long-context-pr-25-and-27)).
- **MoE models:** `-ub 1024` read prompts fastest in Wizard's auto-tune run
  ([findings](../docs/findings.md#-ub-for-moe-models-argos-pr-14)).
- **Two cards:** layer split is the default choice. `-sm tensor` ran Qwen4 for about 2 h, but it is
  only at full speed with working P2P: see
  [findings: P2P](../docs/findings.md#multi-gpu-and-p2p).
- **Measured here (2026-11-27):** the FA tile rows / K/V prefetch A/B on
  Qwen3.8-27B ([findings](../docs/findings.md#fa-tile-rows-and-kv-prefetch-mx-llamacpp-rocm10-pr-7)).

## The 16 GB card

The MI50 16GB sits in PC2, not in this box. Argos reaches it through `argos-node`
and can split one model across both PCs over RPC: see
[findings: two PCs and RPC](../docs/findings.md#two-pcs-and-rpc). For putting a
16 GB card next to these, see
[MI50-16GB/SETUP.md](../MI50-16GB/SETUP.md#5-a-16-gb-card-next-to-the-32-gb-cards).

## Still to check

The running list is [docs/llm-checklist.md](../docs/llm-checklist.md), and the
merged-but-untested features are in
[findings](../docs/findings.md#merged-but-not-yet-tested-on-the-mi50s).
