# Checked auxiliary results for OEIS A401895

**Status: the original conjecture and the all-sixes case (`oeis-a401895.R1.H3`) remain open.** This folder records reusable Lean certificates and independent checks, not a claimed solution or a solver pull request.

## Contents

- [A401895DigitObstructions.lean](A401895DigitObstructions.lean): necessary conditions for an actual decimal-reversal product consisting of `2*m` sixes. The unsigned digit-class norm is divisible by 111; the signed norm is divisible by 91. The corresponding spread bounds are 11 and 10. Pair congruences force factors 37, 7, and 13 in the input length. Combined with the existing factor 33, the stated pair conditions imply `111111 ∣ m`. These are conditional obstructions, not exclusions of every possible input.
- [A401895PeriodicBound.lean](A401895PeriodicBound.lean): a finite-block model implies `m ≤ 10*p + 3`. The model assumptions are explicit. A translation from arbitrary frontier paths to this model has **not** been proved, and unrestricted/nonperiodic paths are not covered. The underlying periodic-tail idea is credited to @physbuzz.
- The two `*Audit.lean` files print the axioms of the public results. All checked results use only `propext`, `Classical.choice`, and `Quot.sound`.
- [README.txt](README.txt) gives the complete mathematical scope, assumptions, attribution, and reproduction instructions.
- [verify.py](verify.py) checks the pinned environment and replays both certificates and their audits.
- [verification.json](verification.json) records exact environment pins and file hashes.
- [audits/](audits/) contains replay logs and checker verdicts.
- [a401895-checked-research.zip](a401895-checked-research.zip) is the complete standalone package.

## Independent checks of existing work

The project checker accepted the existing H1 and H2 proofs and the exact submitted snapshots of the Pell reduction in upstream PR #147467 (ordinarybob) and first-departure reduction in PR #151069 (intellicoins1). These remain those contributors’ work. A successful local check does not imply a reduction was merged or its child problems solved. Snapshot hashes and verdicts are included in the package.

## Reproduction

Lean 4.33.1; formal-conjectures commit `9097e2f90e66d2f6244209cb1c07f7120d17ec53`; Mathlib commit `0df444a360eaa60ab8c11dca51a86af692955474`. Use the instructions in README.txt. The script requires an already provisioned matching environment and does not fetch dependencies or modify that checkout.

Created on 2026-11-30 by ChatGPT with parallel Lean proof development and independent replay. Code and Lean files are provided under the repository’s Apache-2.0 license.
