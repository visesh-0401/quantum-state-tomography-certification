# Quantum State Tomography & Entanglement Certification

Implementation and statistical analysis of 1-qubit and 2-qubit Pauli quantum state tomography, eigenvalue-clipping physicality repair, and finite-sample Hoeffding entanglement certification using **Qiskit 2.x** (`StatevectorSampler`, `qiskit-aer`).

*IIT Jodhpur — M.Tech Quantum Technology (Quantum Information Lab, Group 10)*  
*Author Contributions (Chauhan Visesh Pankaj): Two-qubit Pauli tomography circuits (9 settings + consistent 6 single-qubit marginal averaging), Werner-state simulation, Qiskit bit-ordering debugging, and numerical verification across Parts (b), (c), and (e).*

---

## Repository Structure

```text
quantum-state-tomography-certification/
├── notebooks/
│   └── Project10_Quantum_Tomography.ipynb   # Full Qiskit simulation & statistical pipeline
├── report/
│   ├── Project10_Report.tex                 # LaTeX report source
│   ├── Project10_Report.pdf                 # Compiled report
│   ├── refs.bib                             # BibLaTeX references
│   └── part_*.pdf                           # Vector plots linked by LaTeX report
├── figures/
│   └── part_*.png                           # PNG figures for quick inspection
├── requirements.txt
└── README.md
```

---

## Key Results & Methods

1. **Single-Qubit Tomography Scaling (Part a)**
   - Reconstructed pure and mixed single-qubit states across $N \in \{10^2, 10^3, 10^4, 10^5\}$ shots/setting (50 datasets per point), confirming $O(N^{-1/2})$ Frobenius error convergence.

2. **Two-Qubit Pauli Tomography (Part b)**
   - Implemented the 9-setting joint Pauli circuit suite (`XX..ZZ`) and averaged single-body marginals consistently.
   - Reconstructed $|\Phi^+\rangle$, $|\Psi^-\rangle$, $|0\rangle\otimes|+\rangle$, and Werner mixtures $\rho_w$ ($w = 0.5, 0.9$) at $10^4$ shots/setting, achieving Frobenius error $\mathcal{F} < 0.016$.

3. **Eigenvalue-Clipping Physicality Repair (Part c)**
   - Measured negative-eigenvalue rates in finite-shot linear inversion ($100$ shots/setting, 100 datasets) and applied eigenvalue clipping + renormalization, reducing mean Frobenius error by $\approx 7\text{--}8\%$.

4. **Fidelity Witness & Hoeffding Certification (Parts d–e)**
   - Verified the linear entanglement witness $F(\rho) = \langle\Phi^+|\rho|\Phi^+\rangle > 1/2$ and applied simultaneous Hoeffding intervals ($\alpha = 0.05/3$, $\ge 95\%$ union-bound coverage, $1000$ shots per `XX`/`YY`/`ZZ` correlator) across $w \in [0, 1]$ ($200$ datasets/point).
   - Certified Werner entanglement at $w_{\min} = 0.45$ ($92.5\%$ detection rate; $100\%$ for $w \ge 0.47$).

---

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/Project10_Quantum_Tomography.ipynb
```

See [report/Project10_Report.pdf](report/Project10_Report.pdf) for full derivations, circuit specifications, and statistical tables.
