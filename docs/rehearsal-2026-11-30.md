# Judge rehearsal #2 — freeze-day HEAD, 2026-11-30 ~09:2x IST

Method: fresh clone of origin/main @ dd8ca8a into an empty directory, virgin
`python -m venv`, then the judge paths end to end. No inherited state.

## Cold-start clock (README quick start as written)

| Step | Time | Outcome |
|---|---|---|
| `git clone` (public URL) | — | ✓ dd8ca8a |
| `python -m venv` + `pip install -e .` | 41 s total with clone | ✓ |
| `python -m agentkit --demo` | instant | ✓ 6 findings/4 blockers · 0/0 · 5/3 (matches committed evidence) |
| **Cold clock total** | **~41 s** | « 15-min limit |

## One-command judge demo (scripts/demo.sh)

Exit 0, ALL GREEN: [1/5] install → [2/5] pytest → [3/5] SARIF export →
[4/5] hash-chain verify ×3 OK → [5/5] live kill-switch halt
(killed, as expected). Outputs in build-demo-out/ (traces/, findings.sarif).

## Gap found + fixed in the same hour

`python -m pytest` failed in the virgin venv: test deps were not declared
(only scripts/demo.sh self-installed pytest). Fix: pyproject.toml gained
`[project.optional-dependencies] test = ["pytest>=8"]` (this commit).
Re-proven in a second clean venv: `pip install -e ".[test]"` →
**53 passed in 12.15 s**.

## State at rehearsal end

- Repo HEAD: dd8ca8a + this commit — demo_video.mp4 = the submitted 2:29 cut
  (byte-matches the YouTube submission youtu.be/-qgwvpTzsqY).
- Submission #1 already in (insurance, Nov 29); final resubmission ~22:00 IST today.
- Freeze 23:30 IST. Freeze-guard fires 21:00 IST.
