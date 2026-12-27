# Numerical Appendix

This is a self-contained Jupyter notebook that reproduces the numerical results in the paper. Section numbering in the notebook mirrors the section numbering in the paper:

- §0 — Setup (parameters, primitives, helper functions)
- §3.1.1 — First-best
- §3.1.2 — Principal controls spending, effort unobservable
- §3.1.3 — Agent controls spending, both effort and spending unobservable
- §A.1 — Agent controls spending, spending observable and effort unobservable (appendix only)
- §3.2 — Dynamic first-best
- §3.4 — Agent controls spending
- §3.5 — Principal controls spending, agent exerts unobservable effort
- §3.6 — Discussion checks (what the agent would pick under the principal's contract; effort distortion at the same b₁)
- §4.1 — Social planner benchmark
- §5.1 — Robustness in n: the value of money
- §5.2 — Discounting

## Reproducing the results

Clone the repository, install the dependencies, and run the notebook:

```bash
git clone https://github.com/sahmed95/fixed-budget-mh.git
cd fixed-budget-mh
pip install -r requirements.txt
jupyter notebook Fixed_Budget_Appendix.ipynb
```

Alternatively, run end-to-end from the command line:

```bash
jupyter nbconvert --to notebook --execute Fixed_Budget_Appendix.ipynb
```

## Figures

Running the notebook writes the five computed figures in the paper to `figs/` as PDF files.

## Dependencies

Python 3.9 or later, with NumPy, SciPy, pandas, and Matplotlib. Versions are pinned loosely in `requirements.txt`.
