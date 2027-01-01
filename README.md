# MI50_gfx906_Codex

One place for everything about running AMD Instinct **MI50** (gfx906, Vega 20)
cards for local AI: the repos, the Docker images, the 16 GB and 32 GB card
research, and what has been learned so far.

Two PCs, both managed by Argos:

- **PC1**, an HPE ML350 Gen10 that runs Argos: **2x MI50 32GB** (V420 BIOS) and a
  Tesla P4. See [MI50-32GB/](MI50-32GB/README.md).
- **PC2**: **1x MI50 16GB** and a T400 (4 GB). See [MI50-16GB/](MI50-16GB/README.md).

Argos runs a model on either PC, or splits one model across both over RPC.

Status on 2027-01-01. Anything called open or pending below is not merged yet.

## Start here

| I want to... | Go to |
|---|---|
| Know what the 32 GB cards in this server run and how they're tuned | [MI50-32GB/README.md](MI50-32GB/README.md) |
| Run LLMs on the 16 GB card | [MI50-16GB/SETUP.md](MI50-16GB/SETUP.md) |
| Compare MI50 16GB / 32GB / MI60 / Radeon VII / Pro VII | [MI50-16GB/SPECS-AND-DIFFERENCES.md](MI50-16GB/SPECS-AND-DIFFERENCES.md) |
| Flash a BIOS | [MI50-16GB/BIOS.md](MI50-16GB/BIOS.md), [evilJazz 32GB gist](https://gist.github.com/evilJazz/14a4c82a67f2c52a6bb5f9cea02f5e13) |
| Read what we found (ROCm version, kernels, engines, P2P, power) | [docs/findings.md](docs/findings.md) |
| See what still needs testing on the real cards | [docs/llm-checklist.md](docs/llm-checklist.md), [findings: untested](docs/findings.md#merged-but-not-yet-tested-on-the-mi50s) |
| Split one model across both PCs | [findings: two PCs and RPC](docs/findings.md#two-pcs-and-rpc) |
| Find a Docker image | [Docker images](#docker-images) below |
| Run AI agents safely on the box | [docs/agent-stack.md](docs/agent-stack.md), [guardian/](guardian/README.md) |

## The stack

```
 Odysseus (chat, agents, tools) ──► Argos /v1 ──► mx-llama.cpp-Rocm10 llama-server
                                     │   │            (also whisper.cpp, Kokoro, sd.cpp)
                                     │   ├─ power profiles ──► fan-bridge /api/power
                                     │   │                       (LLMExternalFanMontior)
                                     │   └─ argos-node on PC2 ──► llama-server / ggml-rpc-server
                                     ▼
                   ROCm 10 for gfx906, built from TheRock-gfx906
                   (zenth815/rocm10-gfx906 image; RockComp builds on it)
```

## Repos

| Repo | What it is for | Status |
|---|---|---|
| [argos](https://github.com/Wizard815/argos) | One OpenAI-compatible `/v1` endpoint for all local models. Replaces llama-swap: launch command builder, profiles, GPU scheduler, benchmarks, per-profile power caps. | Daily driver. Since 2026-12-11: take a PC or GPU offline (PR 9), auto-tune tries larger `-ub` for MoE models (PR 14, [measured](docs/findings.md#-ub-for-moe-models-argos-pr-14)), failover selectors (PR 15), profile variables reach the engine (PR 16), API key limits tightened (PR 19), several training nodes (PR 20). Open: [PR 17](https://github.com/Wizard815/argos/pull/17) schedule rules, [18](https://github.com/Wizard815/argos/pull/18) hold requests, [21](https://github.com/Wizard815/argos/pull/21) training node fix, [22](https://github.com/Wizard815/argos/pull/22) Models page, [23](https://github.com/Wizard815/argos/pull/23) llama-swap v287 and bug fixes. |
| [mx-llama.cpp-Rocm10](https://github.com/Wizard815/mx-llama.cpp-Rocm10) | llama.cpp fork (mx-llama.cpp base) with gfx906 kernel tuning: weight repack, MMQ/MMVQ tuning, MTP verify-pass mat-vec, tensor parallel, custom P2P AllReduce, turbo KV, sparse flash attention. See [GFX906-ROCM10.md](https://github.com/Wizard815/mx-llama.cpp-Rocm10/blob/master/GFX906-ROCM10.md). | Daily engine behind Argos. `master` has faster long context for Qwen4, on by default ([PR 25](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/25), [27](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/27), [measured](docs/findings.md#sparse-flash-attention-for-long-context-pr-25-and-27)), a fix for a two-card checkpoint crash ([PR 28](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/28)) and the KV-cache-full fix (PR 21). Open: [PR 30](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/30) upstream sync (MI50 test not finished), [PR 31](https://github.com/Wizard815/mx-llama.cpp-Rocm10/pull/31) MoE cache lookup on the GPU (not run on a card). |
| [LLMExternalFanMontior](https://github.com/Wizard815/LLMExternalFanMontior) (was ilofanmonitorgpu; branch `ILO-AMD`) | **fan-bridge**: drives HPE iLO fans from GPU temperatures (iLO can't see the MI50s), runs the MI50 duct fans and JBOD fans on ESP32s, and writes power caps for Argos. | In use on iLO 5 / ML350 Gen10. Since 2026-12-11, merged on `ILO-AMD`: duct fan with a relay backup (PR 4, 7), Tesla P4 on the chassis fans (PR 8), fail-safes for a stuck loop, a lost card and shutdown (PR 9, 11), dashboard hardening (PR 10). The newest fail-safes are tested against fakes only. |
| [odysseus](https://github.com/Wizard815/odysseus) | Self-hosted AI workspace (chat, agents, research, docs, mail). Fork of odysseus-dev/odysseus with an Argos connection suite. | In use; `docker-compose.argos.yml` points it at Argos. `dev` is at upstream 1.0.4 (PR 6) with the MCP reconnect fix (PR 5) and a wider "ask before delete" check (PR 7). **Test `dev` on a copy before deploying**: 1.0.4 changes the agent permission settings. The last proven commit is `730382e6c`. |
| [whisper.cpp-rocm10-gfx906](https://github.com/Wizard815/whisper.cpp-rocm10-gfx906) | whisper.cpp fork for gfx906 / ROCm 10 with a llama-server-style model lifecycle (`--lazy-load`, `/unload`, `--idle-timeout`). | Work in progress. Lifecycle verified on CPU; HIP path and `max-ilp` not benchmarked on the MI50s. Open: [PR 4](https://github.com/Wizard815/whisper.cpp-rocm10-gfx906/pull/4) fixes `/load`, `/unload` and shutdown. |
| [colibri-gfx906](https://github.com/Wizard815/colibri-gfx906) | Mirror of JustVugg/colibri: CPU-first pure-C engine that streams MoE experts from disk to run very large models at all. | No fork-only code, at v2.4.0. HIP tier untested on MI50. Open: [PR 3](https://github.com/Wizard815/colibri-gfx906/pull/3) syncs to v2.5.0 and makes the DeepSeek V4 GPU engine compile for gfx906. See [verdict](docs/findings.md#engines-other-than-llamacpp). |
| [ML-gfx906](https://github.com/Wizard815/ML-gfx906) | Fork of mixa3607/ML-gfx906: ROCm, PyTorch, vLLM, ComfyUI, llama.cpp and Project Maya builds for gfx906. | No fork-only code. Level with upstream on 2027-01-01 (maya v1.2.22, strata v0.2.29; both ran on 2x MI50). Source of the `mixa3607/*-gfx906` images. |
| [RockComp](https://github.com/Wizard815/RockComp) | Build/deploy recipe for mx-llama.cpp on the ROCm 10 image, plus the `bench/` container (GPU/BAR/P2P report, llama-bench sweeps, rocBLAS tuning). | Private repo. PR 3 (merged 2027-01-01) makes `bench p2p` check the copied data and fixes the image build, the compose start and `bench sweep`. The data check has not run on the cards yet. |
| [TheRock-gfx906](https://github.com/Wizard815/TheRock-gfx906) | ROCm/TheRock fork that builds ROCm 10 for gfx906 only. Recipe in [GFX906.md](https://github.com/Wizard815/TheRock-gfx906/blob/main/GFX906.md). | `main` is on compiler ww51 (PR 5). No finished ww51 SDK build has been reported. Open: [PR 6](https://github.com/Wizard815/TheRock-gfx906/pull/6) moves to ww53 and can make the SDK image from AMD's nightly gfx906 tarball in minutes. Don't pin to the 10.2 release. |

## Docker images

Images the repos above actually pull or build. Tags are the ones the compose files
and docs use.

**Our gfx906 stack (Docker Hub)**

| Image | What | Built from / used by |
|---|---|---|
| [zenth815/rocm10-gfx906](https://hub.docker.com/r/zenth815/rocm10-gfx906) `:sdk`, `:runtime` | ROCm 10 for gfx906: full toolchain / libs only | Built from TheRock-gfx906. Base for RockComp, whisper.cpp fork, mx-llama self-build |
| [zenth815/mx-llama-rocm10-gfx906](https://hub.docker.com/r/zenth815/mx-llama-rocm10-gfx906) `:latest` | mx-llama.cpp on a trimmed ROCm 10 runtime (4.8 GB download) | RockComp `Dockerfile`. Default base in mx-llama.cpp-Rocm10 `docker-compose.yml` (`GFX906_BASE_IMAGE`) and `deploy/` |
| [mxxm/mx-llama.cpp](https://hub.docker.com/r/mxxm/mx-llama.cpp) | Upstream mx-llama.cpp images | Linked from the mx-llama.cpp-Rocm10 banner |

The published `zenth815` images date from September 2026, so they have none of the work
described here. Build from the repos to get it.

To build these yourself instead of pulling: [mx-llama.cpp-Rocm10 deploy/self-build](https://github.com/Wizard815/mx-llama.cpp-Rocm10/blob/master/deploy/self-build/README.md)
and the [TheRock-gfx906 SDK image](https://github.com/Wizard815/TheRock-gfx906/blob/main/GFX906.md#sdk-image-from-the-build).

**Community gfx906 images (mixa3607, built in ML-gfx906)**

| Image | What |
|---|---|
| [mixa3607/rocm-gfx906](https://hub.docker.com/r/mixa3607/rocm-gfx906) | ROCm base (TheRock 7.x/10.x); quartz builds on `7.14-complete` |
| [mixa3607/rocm-toolkit-gfx906](https://hub.docker.com/r/mixa3607/rocm-toolkit-gfx906) | ROCm toolkit |
| [mixa3607/pytorch-gfx906](https://hub.docker.com/r/mixa3607/pytorch-gfx906) | PyTorch |
| [mixa3607/llama.cpp-gfx906](https://hub.docker.com/r/mixa3607/llama.cpp-gfx906) | Upstream llama.cpp |
| [mixa3607/vllm-gfx906](https://hub.docker.com/r/mixa3607/vllm-gfx906) | vLLM |
| [mixa3607/comfyui-gfx906](https://hub.docker.com/r/mixa3607/comfyui-gfx906) | ComfyUI |
| [mixa3607/maya-gfx906](https://hub.docker.com/r/mixa3607/maya-gfx906) | Project Maya (giant-MoE engines). Newest tag on 2027-01-01: `v1.2.48-rocm-10.1`; v1.2.22 is the one tested here |
| [mixa3607/vega20-metrics-exporter](https://hub.docker.com/r/mixa3607/vega20-metrics-exporter) | Prometheus metrics for Vega 20 |

**Other images in the stack**

| Image | Where |
|---|---|
| `ghcr.io/rayakame/llama.cpp-gfx906` | rayakame's gfx906 llama.cpp (v0.8.0 is current), for the A/B in the [checklist](docs/llm-checklist.md) |
| `ghcr.io/llaminar/llaminar:master` | Llaminar engine ([verdict](docs/findings.md#engines-other-than-llamacpp)) |
| `ghcr.io/odysseus-dev/odysseus:latest` | Default `ODYSSEUS_IMAGE` in the odysseus compose files |
| `fan-bridge:latest`, Argos, `rockcomp:gfx906` | Built locally from LLMExternalFanMontior, argos and RockComp; not published |

## Basics

BIOS upgrades
- 32 GB: https://gist.github.com/evilJazz/14a4c82a67f2c52a6bb5f9cea02f5e13
  (personally using lower TDP): https://katastrophos.net/downloads/InstinctMI50/V420.rom
- 16 GB: [MI50-16GB/BIOS.md](MI50-16GB/BIOS.md). Never flash a 32 GB ROM onto a 16 GB card.

Guide (6/1): https://youtu.be/xcI0pyE8VN8?si=-sa-YsBmRRSWKBRL

Ubuntu: https://ubuntu.com/download/server (22.04)

## Licenses

This hub is Apache-2.0. argos, RockComp and LLMExternalFanMontior (`ILO-AMD`) are under
PolyForm Shield 1.0.0. The forks keep their upstream licenses.

## Outside trackers worth watching

- [hermesbradgharrison/gfx906-hub](https://github.com/hermesbradgharrison/gfx906-hub): bot-updated list of gfx906 forks, and the maintained vLLM forks
- [rayakame/llama.cpp-gfx906](https://github.com/rayakame/llama.cpp-gfx906): the most active gfx906 llama.cpp fork
- [mixa3607/ML-gfx906](https://github.com/mixa3607/ML-gfx906) and its [wiki](https://arkprojects.space/wiki/AMD_GFX906)
