\# FAGI Audit Suite



Reproducible code and notebooks for the paper:

“Structural Incompressibility in an NP-Complete Family: A Compilation-to-Notebook Pipeline”

Jonatan Muñoz Rodríguez (January 2026)

DOI: 10.5281/zenodo.18476303



\## Description



This repository contains the complete code (hybrid Python/C++) and Colab notebooks to empirically verify the paper’s results:



\* Spectral Gap (λ₂ ≈ 0.55)

\* Algebraic Immunity (Bent cores, maximal AI)

\* Information Deficit (Archiver Lemma, table at n=100k)

\* Heuristic Collapse (CDCL 95% wasted work, memory explosion)

\* Robustness under noise (stable deficit >21k bits)



\## How to reproduce



1\. Open the notebooks in Google Colab (no installation required).

2\. Run \*\*“Runtime → Run all”\*\*.

3\. The results will match the paper (e.g., Registration Mass, Deficit, dashboard figures).



\## Main files



\* `FAGI\_Main\_Audit.ipynb`: Full pipeline (generates all metrics and figures).

\* `Spectral\_Gap\_Audit.ipynb`: Computes λ₂ for MIXrob gadgets.

\* `CDCL\_Heuristics\_Collapse.ipynb`: VSIDS solver simulations.

\* `instances/` folder: SAT (.cnf) examples.



\## Requirements



\* Google Colab (free).

\* Standard libraries: numpy, scipy, matplotlib, networkx.



All results are deterministic or use a fixed seed for exact reproducibility!



