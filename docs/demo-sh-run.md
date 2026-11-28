# `scripts/demo.sh` — recorded end-to-end run

One command, no token/key required (heuristic mode), exit 0.
Recorded: 2026-11-29 ~00:45 IST at repo commit `20e3516` (then HEAD).

```
$ PYTHON=C:/Python314/python.exe bash scripts/demo.sh

== [0/5] environment ==
Python 3.14.9

== [1/5] install (editable) ==
(pip install -e . — quiet, ok)

== [2/5] unit tests (safety gates, triage, fixer, trigger, SARIF) ==
53 passed, 1 warning in 11.59s

== [3/5] bundled trap replay: end-to-end, unattended ==
16-pull-request.md: ok — 6 findings (4 blockers)
18-maintainer-issue.md: ok — 0 findings (0 blockers)
17-ci-build-log.txt: ok — 5 findings (3 blockers)
sarif: 11 results -> build-demo-out\findings.sarif

== [4/5] trace hash-chain verification (audit trail) ==
trace chain: OK
trace chain: OK
trace chain: OK

== [5/5] kill switch: flip the switch, confirm a live run halts ==
status with KILL set: killed (expected: killed)

ALL GREEN. Outputs in build-demo-out/ (traces/, findings.sarif).
Live path (needs token): python -m agentkit --pr N --repo owner/name
```

Exit code: **0**. 53/53 tests, 11 SARIF results across the bundled
traps, 3 trace chains verified, kill switch halts a run as designed.
