[README.md](https://github.com/user-attachments/files/26618790/README.md)
# Standing Localization and the Structural Inevitability of Life

Standalone Lean snapshot for the manuscript:

`Standing Localization and the Structural Inevitability of Life`

## Contents

- `MaleyLean/Papers/StandingLocalizationLife/PaperStatements.lean`
  paper-facing Lean theorem surface
- `Checks/Axiom/StandingLocalizationLifeAxiomCheck.lean`
  dedicated axiom audit entry point
- `papers/standing_localization_life/main.tex`
  canonical manuscript source
- `reports/audits/standing_localization_life_axiom_audit.txt`
  human-readable audit note
- `reports/status/standing_localization_life_status.md`
  human-readable status note
- `reports/support_maps/standing_localization_life_support_map.txt`
  manuscript-to-Lean support map

## Build

This project uses Lean `v4.28.0` via `lean-toolchain`.

Build the extracted project with:

```text
lake build
```

Build just the dedicated axiom check with:

```text
lake env lean Checks\\Axiom\\StandingLocalizationLifeAxiomCheck.lean
```

## Scope

This repo packages the paper's current structural theorem spine in a standalone
form. It certifies the Lean paper surface as axiom-free.

It does not claim a complete low-level physical, dynamical, biochemical, or
computational realization theory beyond the explicit structural interface used
by the paper.
