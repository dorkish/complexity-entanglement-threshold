# The Complexity-Entanglement Threshold

**Paper:** [complexity_entanglement_threshold_v1.0.pdf](paper/complexity_entanglement_threshold_v1.0.pdf)
**Author:** James W. Morris, FOK R&D LLC
**Status:** Preprint — March 2026

---

## What This Is

This paper identifies a previously unrecognized connection between two independent
empirical findings from separate fields and proposes they describe instances of a
general threshold phenomenon.

**Finding 1 (Thompson, 1996):** An evolutionary algorithm operating on a physical
FPGA chip produced a tone-discriminating circuit using 37 gates (vs. hundreds of
thousands for human design). Five cells in the circuit had no digital pathway to
the output yet were functionally necessary — they participated through electromagnetic
coupling. The circuit worked only on the specific chip it evolved on and only within
the 10°C temperature range present during evolution.

**Finding 2 (Cronin et al., 2021):** Molecules with a molecular assembly index (MA)
above ~15 are only found in samples from living or technological systems — never in
abiotic chemistry. Below the threshold, random chemistry suffices. Above it, some
form of informational control is required.

**The proposed connection:** These findings describe the same general threshold —
a complexity level above which solutions become *entangled* with their implementation
substrate. Below the threshold: solutions are algorithmic, portable, substrate-independent.
Above the threshold: solutions are *embodied* — the substrate is constitutive of the
solution, not merely its medium.

---

## Three Testable Predictions

**Prediction 1:** Substrate dependence should increase nonlinearly with solution
complexity, exhibiting a characteristic crossover region. In evolvable hardware:
circuits optimized beyond a complexity threshold should show sharp drops in
cross-chip transfer performance.

**Prediction 2:** Multi-substrate evolution (alternating between chip instances
during optimization) should produce less substrate-entangled and less efficient
solutions than single-substrate evolution.

**Prediction 3:** A positive correlation should exist between molecular assembly
index and environmental sensitivity among biological molecules. High-MA molecules
should show greater sensitivity to temperature, pH, solvent, and cofactor conditions.

---

## Supporting Data

The `data/` directory contains results from a related empirical study on scaling
laws in neural language models (`scaling_summary.csv`). The scaling results are
not reported in this paper but are included as supporting evidence for the broader
argument: architectural specificity increases with model scale in ways that
parallel the substrate-entanglement phenomenon described here. Full analysis
in the companion paper (*Scaling Laws as Architectural Artifacts*, Morris 2026).

---

## Repository Contents

```
paper/
  complexity_entanglement_threshold_v1.0.pdf

data/
  scaling_summary.csv     — 36 training runs across 7 model sizes × 5 data ratios
  data_README.md
```

---

## Citation

```
Morris, J.W. (2026). The Complexity-Entanglement Threshold: Why Evolved Solutions
Become Inseparable From Their Substrates. FOK R&D LLC. Preprint.
```

---

## Contact

James W. Morris
FOK R&D LLC
[Contact for collaboration or replication]
