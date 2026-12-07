# Quantum Error Correction and Fault-Tolerant Quantum Computing Theory: Error-Correcting Codes, Stabilizer Formalism, Accuracy Threshold Theorem, and Topological/GKP Codes

- Date: 2026-12-08 06:09 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Research Background

Quantum states are highly sensitive to noise, decoherence and operational errors, yet quantum information cannot be simply copied or compared bit by bit as in classical computing, so classical redundancy-based correction cannot be transferred directly. The core idea of quantum error correction is to encode a small number of logical qubits into entangled states of many physical qubits, then measure an error syndrome to locate and correct errors without reading the logical information.

- Peter W. Shor (MIT, Morss Professor of Applied Mathematics) proposed the first quantum error-correcting scheme in 1995: a nine-qubit code that corrects arbitrary X, Z and Y errors on a single qubit (Phys. Rev. A 52, R2493(R), DOI 10.1103/PhysRevA.52.R2493, published 1 Oct 1995).
- Andrew M. Steane (University of Oxford) independently proposed a multiple-particle-interference correction scheme in 1996 and gave bounds for correcting a quantum channel (Phys. Rev. Lett. 77:793–797; Proc. R. Soc. Lond. A 452:2551, DOI 10.1098/rspa.1996.0136).
- Daniel Gottesman (Perimeter Institute) developed the stabilizer codes formalism in 1996 (Phys. Rev. A 54:1862–1868), systematized in his 1997 Caltech PhD thesis Stabilizer codes and quantum error correction (arXiv:quant-ph/9705052).
- The fault-tolerance threshold theorem was proved independently along several routes between 1996 and 1998: Knill–Laflamme–Zurek (Science 1998, Resilient Quantum Computation), Aharonov–Ben-Or, Kitaev, and the Caltech group around Gottesman and Preskill. The theorem states that under local, bounded noise, once the error rate per operation falls below a critical threshold, an arbitrarily long quantum computation can be run with arbitrarily small error.
- Alexei Kitaev (Caltech) proposed the toric code in 1997 and a topological quantum-computing scheme based on anyons and unpaired Majorana modes, protecting quantum information intrinsically through topological properties; he received the 2012 Breakthrough Prize in Fundamental Physics.
- Gottesman, Kitaev and Preskill introduced the GKP code in 2001, robustly encoding a finite-dimensional qubit into the continuous-variable Hilbert space of a collection of harmonic oscillators, a representative scheme for continuous-variable quantum correction.
- John Preskill (Caltech, Richard P. Feynman Professor of Theoretical Physics) systematized quantum-computation theory in public lecture notes from 1997, founded the Caltech Institute for Quantum Information in 2000, was elected to the US National Academy of Sciences in 2014, and received the 2025 Academic Pioneer in Quantum Award from the Quantum World Congress; he contributed to fault-tolerant computing theory, the accuracy threshold theorem and the GKP code.

Awards and recognition: the 2023 Breakthrough Prize in Fundamental Physics was awarded to Bennett, Brassard, Deutsch and Shor for foundational work in quantum information; Kitaev also received the 2015 ICTP Dirac Medal, the 2017 APS Buckley Prize, NAS membership in 2021, and the 2024 Poincare Prize; Shor received the MacArthur Fellowship, the Goedel Prize, the King Faisal Prize in Science and the ICTP Dirac Medal. None of these researchers has yet received the Nobel Prize in Physics. The 2025 Physics Prize recognized the experimental realization of superconducting quantum circuits (Clarke/Devoret/Martinis); the theoretical framework of correction and fault tolerance itself has not yet received Nobel recognition.

Scope note: this topic focuses on quantum error correction, fault tolerance and topological/continuous-variable codes; quantum algorithms (such as Deutsch's algorithm and Shor's factoring algorithm) and quantum cryptography (such as BB84) are mentioned only as background and are not the subject of this round.

## Open Problem

Core open problem (plain language): under a local, stationary, bounded independent-noise model, prove that an accuracy threshold p_th exists: when the error rate p of every physical gate, measurement or storage operation is below p_th, a quantum computation of arbitrary length T can be driven to arbitrarily small logical error rate using concatenated or topological codes, with resource overhead approximately T times polylog(T).

The formal target corresponds to candidateStatement in Topic.lean. This repository currently holds only an open-problem stub; the candidate theorem is marked with sorry and is not a completed proof.

## Expected Contribution

- Fault tolerance is the theoretical prerequisite for scaling quantum computing from the noisy intermediate-scale quantum (NISQ) era toward logical quantum computing: the threshold theorem turns the debate over whether noise makes quantum computation infeasible into a measurable engineering error-rate target.
- Stabilizer codes, topological codes such as the toric code, and GKP codes are central encoding schemes in current correction experiments across superconducting, trapped-ion and photonic platforms; threshold and decoding performance directly determine the physical overhead of logical qubits.
- This theoretical framework also feeds into foundational physics problems such as quantum metrology, quantum gravity and holographic quantum codes.

## Limitations and Risks

- The threshold theorem relies on local, independent, stationary (Markovian) noise assumptions; correlated noise, non-Markovian noise, leakage and measurement errors in practice lower the effective threshold.
- Thresholds vary widely across codes and decoders, and there remains a gap between theoretical thresholds and the error rates achievable experimentally.
- This repository provides only an open problem and a Lean placeholder file; it does not represent original research results or a prediction of any prize outcome. The cloud runtime has no Lean toolchain or Mathlib cache, so a successful lake build is not guaranteed, and sorry does not mean the proposition has been proved.

## References

1. Shor, P. W. (1995), Scheme for reducing decoherence in quantum computer memory, Phys. Rev. A 52, R2493(R): https://journals.aps.org/pra/abstract/10.1103/PhysRevA.52.R2493
2. DOI: https://doi.org/10.1103/PhysRevA.52.R2493
3. Steane, A. M. (1996), Multiple-particle interference and quantum error correction, Proc. R. Soc. Lond. A 452:2551: https://royalsocietypublishing.org/doi/10.1098/rspa.1996.0136
4. Gottesman, D., Papers and stabilizer codes: https://perimeterinstitute.ca/personal/dgottesman/papers.html
5. Gottesman, D. (1997), Stabilizer codes and quantum error correction, Caltech PhD thesis, arXiv:quant-ph/9705052: https://arxiv.org/abs/quant-ph/9705052
6. Preskill, J., Biographical Sketch: https://www.preskill.caltech.edu/bio.html
7. Kitaev, A., 2012 Breakthrough Prize in Fundamental Physics: https://breakthroughprize.org/Laureates/L3
8. 2023 Breakthrough Prize in Fundamental Physics (Bennett, Brassard, Deutsch, Shor): https://breakthroughprize.org/News/73
9. Preskill, J. (1998), Reliable quantum computers: https://www.preskill.caltech.edu/pubs/preskill-1998-reliable.pdf
10. Preskill, J. (1998), Robust solutions to hard problems, Nature 391:631–632: https://www.nature.com/articles/35484

## Repository Structure

- README.md: Chinese abstract (this file's Chinese counterpart)
- README.en.md: English abstract, section-by-section aligned with the Chinese version
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily)
- lakefile.toml: Lake project configuration; default target and lean_lib named NobelDaily
- lean-toolchain: Lean toolchain version leanprover/lean4:v4.37.0-rc1
- .gitignore: ignores .lake, *.olean, *.ilean, lake-manifest.json, .lakebuild
- CHANGELOG.md: change log (bilingual Chinese/English)

## License

The content of this repository is licensed under Apache-2.0. Please retain author and source attribution when citing this repository.

## Honesty Boundary

The "likely to win" framing is a topic-selection judgement based on public research visibility, influence and established milestones; it is not a prediction of any Nobel Prize outcome and does not represent original research. The cloud runtime has no Lean toolchain or Mathlib cache, so a successful lake build is not guaranteed; the sorry in Topic.lean marks an open goal only and does not mean the proposition has been proved. This repository stores or commits no credentials, tokens or passwords.
