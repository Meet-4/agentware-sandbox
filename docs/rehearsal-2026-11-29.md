# Judge rehearsal #1 — cold start, 2026-11-29 00:5x IST (main session)

Method: fresh `git clone` into an empty directory, virgin `python -m venv`,
then follow README.md "Quick start" EXACTLY as a judge would. No inherited
state, no pre-installed packages.

## Results

| Step | Time | Outcome |
|---|---|---|
| `git clone` (public URL, no auth) | 3 s | ✓ 20e3516 |
| `python -m agentkit --demo` in venv **without install** | — | ✗ `No module named agentkit` — **README bug found** |
| `pip install -e .` (stdlib-only, venv) | 8 s | ✓ |
| `python -m agentkit --demo` (venv, no keys) | instant | ✓ 6 findings/4 blockers · 0/0 · 5/3 (matches committed evidence) |
| **Total cold-start clock** | **~15 s** | « 15-min limit |

## Bug found and fixed in the same hour

The quick start omitted the install step; it only worked on machines that
already had the package installed. Fix: `pip install -e .` added to
README.md quick start (this commit). Re-proven above: fails without it,
green with it, on a virgin interpreter.

## Also verified in the cold clone

- `.devcontainer/` present (devcontainer.json + Dockerfile) — Codespaces route.
- `scripts/demo.sh` present; one-command judge demo (verified end-to-end by
  the overnight shift; receipt in shift report).
- Evidence links resolve: traces/ and tests/trap_pack/ committed in-repo —
  a judge sees every claim without leaving the repo.
- Honest-gaps section reads correctly for a stranger; mode labelling
  (heuristic vs LLM) present per organizer Q&A.

## Punch list (non-blocking)

- README evidence section links PRs #1–#3 which are CLOSED — links still
  render all comments/traces, but consider one word "(closed)" per link so
  judges don't read the closed state as broken.
- Demo PR for judges to re-run live is #4 (open, CI green).

Next rehearsal: Sunday afternoon, after the freeze-dress pass.
