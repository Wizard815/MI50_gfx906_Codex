# HANDOFF: MI50_gfx906_Codex (was Mi50)

State on 2026-12-24.

## What this is

The public documentation hub for the MI50 work: which repo does what, card setup, BIOS, findings, and `guardian/` (a command filter for AI agents). Default branch: `main`.

## State

- `main` = `62c68f4c7`. No open pull requests and no unmerged work.
- The hub's text dates from 2026-12-11, so it is behind the repos.
- License: stays Apache-2.0, so the findings are easy to share. Decided by the owner on 2026-12-24.

## Next tasks

1. Update `README.md` (repo status table) and `docs/findings.md` with what happened since:
   - mx-llama.cpp-Rocm10 PR 21 merged: upstream sync that also fixes failed requests when the KV cache is full.
   - TheRock-gfx906 PR 5 merged: compiler ww51, SDK build not confirmed yet.
   - ML-gfx906 PR 3 merged: maya v1.2.22 at 14.7 t/s on GLM-5.3-Flash. strata at 41 t/s against 60 for mx on the same model.
   - Tiles test: 64-row tiles gave 35 to 116% faster small-batch prefill on one card. Q8_0 tiles are slower at 512 tokens and stay off.
   - mx PR 12 merged: Q6_K prefill tile change, +2.7%. mx PR 14 merged: two decode switches, off by default. The merged pair has not run on a card.
   - odysseus PR 2 and fan monitor PR 4 merged, both waiting for a live test.
2. Tick off finished items in `docs/llm-checklist.md` as hardware tests come in.

## Rules

- Add a finding to `docs/findings.md`. Do not start a new page for each one.
- Say who measured a number, on what card and at what power cap.
- No HBM overclock advice for the 32 GB cards: it caused PCIe aborts and crashes.
- No IP addresses, server paths or tokens in this public repo.
