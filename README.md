# Superdense Coding with a Weakly Entangled Pair

**EEE 6516 — Quantum Computing | Midterm Simulation Assignment | Family S**

This repository studies superdense coding with a partially entangled two-qubit resource. It contains the analytical derivation, Qiskit circuit implementation, exact statevector verification, finite-shot experiments, depolarising-noise study, reproducibility checks, and the final assignment report.

## Assignment configuration

| Parameter | Assigned value |
|---|---:|
| Student ID | `0426062422` |
| Family | `S` |
| Resource-state angle | \(\alpha = \pi/12\) |
| Encoded message | `11` |
| Shots per standard sampled run | `2,000` |
| Initial random seed | `23024` |
| Depolarising gate-error rate | \(p = 0.04\) |

The resource state is

\[
|R_\alpha\rangle = \cos\alpha\,|00\rangle + \sin\alpha\,|11\rangle.
\]

Its ideal decoding success probability is

\[
P_{\mathrm{success}}(\alpha)
= \frac{1+\sin(2\alpha)}{2}.
\]

For the assigned angle, \(P_{\mathrm{success}}=0.75\). The ideal decoded distribution for message `11` is \(P(11)=0.75\), \(P(01)=0.25\), and zero for the other two outcomes.

## Assignment tasks

1. **Analytical prediction** — Express the resource state in the Bell basis and derive the ideal decoded probability distribution and success probability.
2. **Circuit construction and exact verification** — Prepare the resource state, encode each of the four messages, decode, and compare exact Qiskit `Statevector` probabilities with the analytical results.
3. **Ideal sampled experiments** — Run the four-message experiment, scan five resource-state angles, and study sampling error at 100, 1,000, and 10,000 shots.
4. **Depolarising-noise study** — Compare exact density-matrix probabilities and finite-shot Aer results at noise rates 0, 0.02, 0.04, and 0.08.
5. **Reproducibility** — Verify the seed allocation, software environment, and generated numerical and graphical outputs.

## Key results

### Exact and sampled decoding

The exact statevector distributions agree with the analytical predictions. The sampled success estimates for messages `00`, `01`, `10`, and `11` were 0.7395, 0.7500, 0.7385, and 0.7450, respectively (2,000 shots each).

### Resource-state angle scan

| \(\alpha\) | 0 | \(\pi/12\) | \(\pi/4\) | \(5\pi/12\) | \(\pi/2\) |
|---|---:|---:|---:|---:|---:|
| Exact success | 0.5000 | 0.7500 | 1.0000 | 0.7500 | 0.5000 |
| Sampled success | 0.4965 | 0.7545 | 1.0000 | 0.7555 | 0.4915 |

### Sampling error versus shots

| Shots \(N\) | Sampled success | Predicted SE | Absolute error |
|---:|---:|---:|---:|
| 100 | 0.7900 | 0.043301 | 0.0400 |
| 1,000 | 0.7490 | 0.013693 | 0.0010 |
| 10,000 | 0.7534 | 0.004330 | 0.0034 |

### Depolarising-noise results

| Noise rate | Exact success | Sampled success | SE |
|---:|---:|---:|---:|
| 0.00 | 0.750000 | 0.7605 | 0.009682 |
| 0.02 | 0.702053 | 0.7110 | 0.010227 |
| 0.04 | 0.658026 | 0.6670 | 0.010607 |
| 0.08 | 0.580687 | 0.5920 | 0.011034 |

At the assigned noise rate \(p=0.04\), the exact success probability is 0.658026, compared with 0.750000 without gate noise.

## Result figures

### Success probability versus resource-state angle

The sampled results follow the theoretical curve and show the maximum at the maximally entangled point \(\alpha=\pi/4\).

![Success probability versus resource-state angle](task3_success_vs_alpha.png)

### Sampling error versus number of shots

The predicted standard error scales as \(1/\sqrt{N}\). The observed error is not required to decrease monotonically because the shot-count runs use independent samples.

![Sampling error versus number of shots](task3_error_vs_N.png)

### Success probability versus depolarising noise

The exact and sampled decoding probabilities decrease as the depolarising gate-error rate increases.

![Success probability versus depolarising noise](task4_success_vs_noise.png)

## Repository contents

| File | Description |
|---|---|
| `0426062422_EEE6516_Midterm_All_Tasks.ipynb` | Consolidated Jupyter notebook covering Tasks 1–5 |
| `0426062422_midterm_report.pdf` | Final report PDF: four-page report body followed by the handwritten analytical appendix |
| `midterm.py` | Standalone simulation runner, if present in the repository checkout |
| `eee6516_helpers.py` | Supplied course helper module used for Aer runs and noisy exact probabilities |
| `assignment-report.tex` | LaTeX source for the report |
| `references.bib` | Bibliography database |
| `task3_success_vs_alpha.png` | Angle-scan plot |
| `task3_error_vs_N.png` | Shot-count error plot |
| `task4_success_vs_noise.png` | Depolarising-noise plot |
| `task3_*.csv`, `task4_*.csv` | Numerical experiment outputs |

The notebook generates its CSV files and figures in the current working directory when its cells are executed.

## Environment and requirements

The reported simulation environment was:

- Python 3.12.3
- Qiskit 2.5.2
- Qiskit Aer 0.17.2
- NumPy 2.5.3
- Matplotlib
- Jupyter Notebook or JupyterLab

Use the compatible course environment and install the required packages if needed:

```bash
python -m pip install "qiskit==2.5.2" "qiskit-aer==0.17.2" "numpy==2.5.3" matplotlib jupyter
```

Keep `eee6516_helpers.py` beside the notebook or standalone script. The helper is part of the course-provided simulation setup and should not be modified.

## Run the notebook

From the repository root, activate the course Python environment and launch Jupyter:

```bash
jupyter notebook 0426062422_EEE6516_Midterm_All_Tasks.ipynb
```

In Jupyter, select **Kernel → Restart Kernel and Run All Cells**. The notebook reports the installed software versions, performs analytical and numerical checks, runs the seeded experiments, and writes the result tables and figures.

## Reproducibility

Sampled experiments use consecutive seeds allocated in this order:

| Experiment | Seeds |
|---|---|
| Four-message experiment | 23024–23027 |
| Angle scan | 23028–23032 |
| Shot-count experiment | 23033–23035 |
| Depolarising-noise study | 23036–23039 |

The notebook includes assertions for the analytical distributions and seed allocation. Qiskit's statevector output is converted to textbook bit order so that qubit 0 is represented as the leftmost bit.

## Report

The submitted report is available here: **[0426062422_midterm_report.pdf](0426062422_midterm_report.pdf)**. The report body is four pages; the handwritten analytical appendix is included after it.

---

*EEE 6516 — Quantum Computing | Midterm simulation assignment*
