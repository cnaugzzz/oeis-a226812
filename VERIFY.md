# Reproduce OEIS A226812

Requirements: Git, Python 3, Bash, [elan/Lean](https://github.com/leanprover/elan), and approximately 10 GB of disk space. Run these commands from the root of this showcase checkout in a Bash shell.

The commands follow the community project's [verification guide](https://github.com/cnaugzzz/open-math-agents/blob/83e1b0a460e9a2c26847312aa36baf1827ac9a60/VERIFY.md), pin the exact submitted revision, and compare this snapshot to the original before checking it.

```bash
set -e
git clone --filter=blob:none --no-checkout https://github.com/lefttosolve2/open-math-agents _verify
git -C _verify fetch origin pull/69653/head
git -C _verify checkout --detach 83e1b0a460e9a2c26847312aa36baf1827ac9a60
cmp proofs/oeis-a226812.lean _verify/proofs/oeis-a226812.lean
cd _verify
C=$(python3 -c "import json;print(json.load(open('data/catalog.json'))['meta']['upstreamCommit'])")
git clone https://github.com/google-deepmind/formal-conjectures .oma/formal-conjectures
git -C .oma/formal-conjectures checkout "$C"
(cd .oma/formal-conjectures && lake exe cache get)
tools/check.sh proofs/oeis-a226812.lean verdict.json && cat verdict.json
```

Use a fresh `_verify` directory. The checker generates the imported `OMAStatements.S_oeis_a226812` module from the pinned statement, checks that `OMA.solution` has exactly the target type, and audits its axiom dependencies. The expected verdict is acceptance with no axioms beyond `propext`, `Classical.choice` and `Quot.sound`.

The upstream statement templates contain placeholders by design. Acceptance concerns the solution's audited dependencies, not a text search over all upstream files.

This showcase packaging preserves the published proof bytes. It does not claim a new execution of Lean as part of packaging.
