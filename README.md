# Quantum and AI-Assisted Discovery of Battery and Crystal Material Candidates

> **Status:** Preliminary research. Results were obtained computationally (ML models and quantum hardware experiments). **No DFT or experimental validation has been performed.** Structures called "candidates" here are not proven materials.

**Date:** 7 December 2026
**Hardware:** IBM Quantum (`ibm_fez`, `ibm_marrakesh`, 156 qubits) and CUDA GPU (Google Colab)
**Methods:** Qiskit VQE, convex hull decomposition analysis, Bayesian active learning (Gaussian Process, Matern kernel, LCB), CHGNet v0.3.0, Materials Project API, pymatgen PhaseDiagram

## Goal

To screen for compounds and crystal structures that may be stable and useful for next-generation energy storage (solid-state and sodium-ion batteries), hydrogen storage and semiconductors, using quantum computing and artificial intelligence.

## Stages

1. **Li/Na compound tournament:** active-space VQE (4-6 qubits, 6-31g, ParityMapper) for binding energy and dipole moment of 6 compounds (LiF, NaF, LiCl, NaCl, LiH, NaH).
2. **Real QPU validation:** compact circuits run on IBM processors and compared with simulator results.
3. **Ternary systems:** 8 elements, 28 clusters, 84 isomers; hull filter against binary decomposition channels.
4. **Active learning:** 16 elements, 287 clusters, 861 isomers; GP + LCB guided screening.
5. **Four-element crystal screening:** CHGNet structure relaxation and `e_above_hull` against Materials Project phases.

## Results

### Real QPU deviations (relative to simulator)

| Compound | Processor | IBM Job ID | Deviation |
|---|---|---|---|
| H-Mg-F | ibm_fez | dcbged86hquc73a9283g | 0.114 eV |
| Li-N-C | ibm_marrakesh | dcbgo1co36ts73d5m4m0 | 0.160 eV |
| LiF (2 qubits) | ibm_marrakesh | dcbdfico36ts73d5hhu0 | 0.197 eV |
| NH3 | ibm_marrakesh | dcbdfl86hquc73a8u6u0 | 0.367 eV |
| HeH+ | ibm_fez | dcbcumko36ts73d5gpjg | 0.592 eV |
| LiF (6 qubits, 1687 layers) | ibm_marrakesh | dcbddt4o36ts73d5hfog | 87.549 eV |

Note: deviations are measured against the simulator in the same active space, not against exact (FCI) or experimental values. Chemical accuracy (~0.043 eV) was not reached. Takeaway: as circuit depth grows, NISQ noise destroys the result.

### Crystal candidates (CHGNet, vs. Materials Project phase diagram)

| Candidate | Entry in Materials Project | e_above_hull | Status |
|---|---|---|---|
| **LiBOF2** (polymorph P19) | not found | +0.0741 eV/atom | Preliminary candidate |
| MgBHN2 | not found | +0.1367 eV/atom | Weak candidate |
| MgBH2N | not found | +0.1597 eV/atom | Rejected |
| Li2BOF3 | not found | +0.5404 eV/atom | Rejected |

For LiBOF2, 20 starting lattices (cubic, tetragonal, orthorhombic, hexagonal, monoclinic; Z = 1, 2, 4) were generated. The best result is polymorph P19, started from a hexagonal cell (+0.1151 to +0.0741 eV/atom).

### Ternary cluster screening

- In the 8-element screen, 6 of 84 isomers passed the hull filter (Li-N-C, H-O-Li, H-C-N, H-Mg-F, Li-F-Mg, H-C-Li).
- In the 16-element active-learning screen, about 11.1% of 861 isomers were evaluated and 4 candidates found (Al-P-Si, Si-B-P, H-Mg-Na, H-Be-Al).
- These are 3-atom gas-phase clusters, not crystalline materials, and carry no application claim. Some are already known species in the literature.

## Limitations (stated openly)

- Typical CHGNet error is around 0.03 eV/atom; the difference between +0.074 and +0.115 is close to that error.
- ML energy is used for the candidate and Materials Project DFT energy for competing phases (inconsistent level of theory).
- All relaxed structures are in P1 symmetry; no phonon (dynamic stability) check has been done.
- In some first relaxations the final fmax stayed above the 0.05 eV/A target.
- "Not found" applies to Materials Project only; ICSD, OQMD, AFLOW, GNoME and similar databases were not searched.
- No random-sampling control experiment has been run for the active learning.
- The quantum part (4-6 qubits) is easy to simulate classically; the crystal results come from CHGNet.

## Next steps

1. Boron coordination and bond-length analysis of LiBOF2 P19; symmetrization
2. Prototype substitution to escape P1 disorder (target < 0.05 eV/atom)
3. Relax competing phases with CHGNet as well; cross-check with a second ML model (MACE-MP, SevenNet)
4. Novelty search in other databases
5. DFT (VASP / Quantum ESPRESSO): relaxation, hull, band gap, phonons, ionic conduction barrier
6. Random-search baseline for the active-learning claim

## Files

- `LiBOF2_best_polymorph.cif` - LiBOF2 P19 structure
- `Quantum_and_AI_Materials_Discovery_Report.docx` - detailed technical report
- Code / notebooks - (to be added)

## License and citation

This repository is a research record. If you use or cite this work, please reference the repository link and date.

**Author:** edizan12
