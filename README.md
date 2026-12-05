# Superdense Coding with a Weakly Entangled Pair

**EEE 6516 — Quantum Computing | Midterm Simulation Assignment | Family S**

[![Python](https://img.shields.io/badge/Python-3.12.3-blue)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-2.5.2-6929C4)](https://qiskit.org/)
[![Qiskit Aer](https://img.shields.io/badge/Qiskit%20Aer-0.17.2-6929C4)](https://qiskit.org/)
[![NumPy](https://img.shields.io/badge/NumPy-2.5.3-013243)](https://numpy.org/)

This repository contains an analytical and simulation study of **superdense coding when the shared two-qubit resource is only partially entangled**. The work compares theoretical predictions with exact quantum-state calculations and finite-shot simulations, then investigates how depolarising gate noise affects decoding performance.

The implementation uses Qiskit and Qiskit Aer. The repository includes a consolidated notebook, a standalone simulation workflow and helper module, numerical result files, figures, and the final assignment report.

---

## Table of contents

- [1. Project overview](#1-project-overview)
- [2. Assignment configuration](#2-assignment-configuration)
- [3. Theoretical background](#3-theoretical-background)
  - [3.1 Resource state](#31-resource-state)
  - [3.2 Bell-basis representation](#32-bell-basis-representation)
  - [3.3 Encoding operations](#33-encoding-operations)
  - [3.4 Decoding and success probability](#34-decoding-and-success-probability)
- [4. Simulation methodology](#4-simulation-methodology)
  - [4.1 Resource preparation](#41-resource-preparation)
  - [4.2 Alice's encoding](#42-alices-encoding)
  - [4.3 Bob's decoding](#43-bobs-decoding)
  - [4.4 Exact and sampled simulation](#44-exact-and-sampled-simulation)
  - [4.5 Depolarising noise](#45-depolarising-noise)
- [5. Assignment tasks and implementation](#5-assignment-tasks-and-implementation)
- [6. Results](#6-results)
  - [6.1 Exact decoding distributions](#61-exact-decoding-distributions)
  - [6.2 Four-message sampled experiment](#62-four-message-sampled-experiment)
  - [6.3 Resource-angle scan](#63-resource-angle-scan)
  - [6.4 Sampling error and shot count](#64-sampling-error-and-shot-count)
  - [6.5 Depolarising-noise experiment](#65-depolarising-noise-experiment)
- [7. Figures](#7-figures)
- [8. Repository structure](#8-repository-structure)
- [9. Software environment](#9-software-environment)
- [10. Installation and execution](#10-installation-and-execution)
- [11. Reproducibility](#11-reproducibility)
- [12. Interpretation and limitations](#12-interpretation-and-limitations)
- [13. Final conclusion](#13-final-conclusion)
- [14. References](#14-references)

---

## 1. Project overview

Superdense coding is a quantum communication protocol in which a sender communicates two classical bits by transmitting one qubit, provided that the sender and receiver initially share an entangled pair. In the ideal protocol, a maximally entangled Bell pair enables deterministic decoding of all four two-bit messages.

This project studies what happens when the shared resource is not maximally entangled. The resource is parameterised by an angle \(\alpha\):

\[
|R_\alpha\rangle =
\cos\alpha\,|00\rangle+\sin\alpha\,|11\rangle.
\]

The angle controls the amount of entanglement in the state. The central objective is to evaluate how this parameter changes the probability of correctly recovering the encoded message. A second objective is to measure how depolarising gate noise further reduces the decoding success probability.

### Main objectives

1. Derive the ideal decoding probabilities analytically.
2. Construct the resource preparation, encoding, and decoding circuits.
3. Verify the analytical distributions using exact Qiskit statevector calculations.
4. Compare theoretical probabilities with finite-shot measurement results.
5. Investigate the effect of changing the resource-state angle.
6. Study sampling uncertainty at different shot counts.
7. Evaluate the effect of depolarising noise using exact density-matrix and sampled Aer simulations.
8. Preserve the experiment configuration and random-seed allocation for reproducibility.

---

## 2. Assignment configuration

The following values are the assigned parameters used for the reported experiments.

| Parameter | Value |
|---|---:|
| Student ID | `0426062422` |
| Family | `S` |
| Resource-state angle | \(\alpha=\pi/12\) |
| Encoded message for the assigned case | `11` |
| Standard number of shots | \(N=2,000\) |
| Initial random seed | `23024` |
| Depolarising gate-error rate | \(p=0.04\) |

The corresponding resource state is

\[
|R_{\pi/12}\rangle =
\cos\left(\frac{\pi}{12}\right)|00\rangle+
\sin\left(\frac{\pi}{12}\right)|11\rangle.
\]

The ideal success probability is

\[
P_{\mathrm{success}}(\alpha)
=\frac{1+\sin(2\alpha)}{2}.
\]

At \(\alpha=\pi/12\),

\[
P_{\mathrm{success}}
=\frac{1+\sin(\pi/6)}{2}
=\frac{1+1/2}{2}
=0.75.
\]

Therefore, in the ideal noiseless experiment, the assigned message `11` is decoded correctly with probability **75%**.

---

## 3. Theoretical background

### 3.1 Resource state

The shared two-qubit state is

\[
|R_\alpha\rangle =
\cos\alpha\,|00\rangle+\sin\alpha\,|11\rangle.
\]

The computational-basis amplitudes are \(\cos\alpha\) and \(\sin\alpha\). The state is normalised because

\[
\cos^2\alpha+\sin^2\alpha=1.
\]

The parameter \(\alpha\) controls the entanglement:

- At \(\alpha=0\), the state is \(|00\rangle\), a product state.
- At \(\alpha=\pi/2\), the state is \(|11\rangle\), also a product state.
- At \(\alpha=\pi/4\), the state is \((|00\rangle+|11\rangle)/\sqrt{2}\), a maximally entangled Bell state.

The maximum entanglement occurs at \(\alpha=\pi/4\).

### 3.2 Bell-basis representation

The relevant Bell states are

\[
|\Phi^+\rangle =
\frac{|00\rangle+|11\rangle}{\sqrt{2}},
\qquad
|\Phi^-\rangle =
\frac{|00\rangle-|11\rangle}{\sqrt{2}}.
\]

Using

\[
|00\rangle=\frac{|\Phi^+\rangle+|\Phi^-\rangle}{\sqrt{2}},
\qquad
|11\rangle=\frac{|\Phi^+\rangle-|\Phi^-\rangle}{\sqrt{2}},
\]

the resource state can be written as

\[
|R_\alpha\rangle =
a|\Phi^+\rangle+b|\Phi^-\rangle,
\]

where

\[
a=\frac{\cos\alpha+\sin\alpha}{\sqrt{2}},
\qquad
b=\frac{\cos\alpha-\sin\alpha}{\sqrt{2}}.
\]

The corresponding Bell-component probabilities are

\[
|a|^2=\frac{1+\sin(2\alpha)}{2},
\qquad
|b|^2=\frac{1-\sin(2\alpha)}{2}.
\]

For the assigned angle \(\alpha=\pi/12\),

\[
a=\frac{\sqrt{3}}{2},
\qquad
b=\frac{1}{2},
\]

and hence

\[
|a|^2=0.75,\qquad |b|^2=0.25.
\]

### 3.3 Encoding operations

Alice encodes two classical bits \(b_0b_1\) by applying one of four operations to her qubit:

| Message | Operation |
|---|---|
| `00` | \(I\) |
| `01` | \(X\) |
| `10` | \(Z\) |
| `11` | \(ZX\) |

In the implementation, the `11` operation is applied as \(X\) followed by \(Z\). Since the global phase does not affect measurement probabilities, this convention gives the required encoded state.

The operations transform the shared resource into four distinguishable encoded states. With a maximally entangled resource, these states are the four Bell states and can be decoded deterministically. With a partially entangled resource, the decoded states are not all mutually orthogonal, so the protocol is not deterministic.

### 3.4 Decoding and success probability

Bob applies the inverse decoding circuit:

1. A CNOT gate with Alice's qubit as control and Bob's qubit as target.
2. A Hadamard gate on Alice's qubit.
3. Computational-basis measurements on both qubits.

For the assigned message `11`, the decoded state is

\[
|\psi_{\mathrm{decoded}}\rangle
=-b|01\rangle+a|11\rangle.
\]

Thus,

\[
P(01)=|b|^2=0.25,
\qquad
P(11)=|a|^2=0.75.
\]

The probability of recovering the correct message `11` is therefore

\[
\boxed{
P_{\mathrm{success}}(\alpha)
=\frac{1+\sin(2\alpha)}{2}
}
\]

for this protocol and resource-state family.

This expression predicts a symmetric success curve around \(\alpha=\pi/4\), with a minimum value of \(0.5\) at the product-state endpoints and a maximum value of \(1\) at the maximally entangled point.

---

## 4. Simulation methodology

The simulation follows the standard superdense-coding sequence: prepare the shared resource, encode a message, decode it, and measure both qubits.

### 4.1 Resource preparation

The resource state is prepared from \(|00\rangle\) using

\[
R_y(2\alpha)
\]

on qubit 0, followed by a CNOT gate from qubit 0 to qubit 1:

\[
|00\rangle
\xrightarrow{R_y(2\alpha)\otimes I}
\cos\alpha|00\rangle+\sin\alpha|10\rangle
\xrightarrow{\mathrm{CNOT}}
\cos\alpha|00\rangle+\sin\alpha|11\rangle.
\]

### 4.2 Alice's encoding

Alice applies the message-dependent operation to qubit 0. The four messages are tested in the exact verification and four-message sampled experiment.

### 4.3 Bob's decoding

Bob applies CNOT followed by Hadamard on qubit 0. Both qubits are then measured in the computational basis.

The measurement outcomes are interpreted in textbook bit order, with qubit 0 represented as the leftmost bit. The helper code handles the conversion between Qiskit's count-string convention and the textbook ordering used in the analytical tables.

### 4.4 Exact and sampled simulation

Two types of numerical evaluation are used:

**Exact ideal simulation**

- Uses Qiskit's `Statevector`.
- Calculates probabilities directly from the final state.
- Does not introduce finite-shot sampling variation.
- Is compared with the analytical probability distributions.

**Finite-shot simulation**

- Uses Qiskit Aer.
- Samples measurement outcomes using the specified number of shots.
- Produces empirical probabilities and success estimates.
- Uses controlled random seeds so that the reported experiments can be reproduced in the same software environment.

**Exact noisy simulation**

- Uses density-matrix calculations.
- Represents the effect of quantum noise on the state.
- Provides probabilities against which the finite-shot noisy simulation can be compared.

### 4.5 Depolarising noise

The noisy experiment applies depolarising gate noise after one-qubit and two-qubit gates. Measurement readout is treated as ideal in this study.

The tested noise rates are

\[
p\in\{0,\ 0.02,\ 0.04,\ 0.08\}.
\]

The purpose is to observe how increasing gate noise changes the probability of correctly decoding the assigned message. The exact density-matrix results are compared with finite-shot Aer estimates.

---

## 5. Assignment tasks and implementation

The consolidated notebook contains the complete task workflow.

| Task | Work performed | Verification/output |
|---|---|---|
| Task 1 — Analytical prediction | Express the resource in the Bell basis and derive the decoding probabilities | Analytical success probability and assigned-message distribution |
| Task 2 — Circuit and exact verification | Prepare the resource, encode all four messages, decode, and calculate exact probabilities | Statevector distributions compared with analytical results |
| Task 3 — Ideal sampled experiments | Run the four-message experiment, scan resource angles, and vary shot count | Sampled distributions, angle scan, and sampling-error data |
| Task 4 — Depolarising noise | Compare exact density-matrix and sampled noisy results | Success probability versus noise rate |
| Task 5 — Reproducibility | Check the software environment, seed sequence, and generated outputs | Reproducible notebook execution and saved result files |

### Task 1: Analytical prediction

The resource state is decomposed in the Bell basis. The ideal decoded distribution and success probability are derived as functions of \(\alpha\). The assigned case predicts a success probability of \(0.75\).

### Task 2: Circuit construction and exact verification

The complete circuit is evaluated for all four two-bit messages. Exact statevector probabilities are compared with the analytical distributions. The exact results agree with the analytical predictions.

### Task 3: Ideal sampled experiments

Three experiments are performed:

1. A four-message experiment with 2,000 shots per message.
2. A resource-angle scan at five values of \(\alpha\).
3. A shot-count study at 100, 1,000, and 10,000 shots.

The sampled results are compared with the exact theoretical values. Differences are interpreted in terms of finite-shot sampling uncertainty.

### Task 4: Depolarising-noise study

The noise rate is varied across four values. For each rate, the exact density-matrix success probability is compared with a 2,000-shot Aer estimate. The study demonstrates the degradation in decoding performance as gate noise increases.

### Task 5: Reproducibility

The notebook checks the software versions and uses a documented sequence of random seeds. Numerical tables and plots are saved to files in the working directory.

---

## 6. Results

### 6.1 Exact decoding distributions

The exact statevector distributions match the analytical predictions for all four messages.

| Message | \(P(00)\) | \(P(01)\) | \(P(10)\) | \(P(11)\) |
|---|---:|---:|---:|---:|
| `00` | 0.75 | 0 | 0.25 | 0 |
| `01` | 0 | 0.75 | 0 | 0.25 |
| `10` | 0.25 | 0 | 0.75 | 0 |
| `11` | 0 | 0.25 | 0 | 0.75 |

The correct-message probability is \(0.75\) for each message at the assigned resource angle. The nonzero probability assigned to an alternative outcome illustrates the limitation introduced by using a partially entangled resource.

### 6.2 Four-message sampled experiment

Each message was simulated with 2,000 shots.

| Message | \(P(00)\) | \(P(01)\) | \(P(10)\) | \(P(11)\) | Success |
|---|---:|---:|---:|---:|---:|
| `00` | 0.7395 | 0 | 0.2605 | 0 | 0.7395 |
| `01` | 0 | 0.7500 | 0 | 0.2500 | 0.7500 |
| `10` | 0.2615 | 0 | 0.7385 | 0 | 0.7385 |
| `11` | 0 | 0.2550 | 0 | 0.7450 | 0.7450 |

The sampled success estimates are close to the theoretical value of \(0.75\). The small differences are consistent with finite-shot sampling.

### 6.3 Resource-angle scan

The success probability was evaluated at five resource-state angles.

| \(\alpha\) | \(0\) | \(\pi/12\) | \(\pi/4\) | \(5\pi/12\) | \(\pi/2\) |
|---|---:|---:|---:|---:|---:|
| Exact success | 0.5000 | 0.7500 | 1.0000 | 0.7500 | 0.5000 |
| Sampled success | 0.4965 | 0.7545 | 1.0000 | 0.7555 | 0.4915 |

The results show that decoding success increases as the resource becomes more entangled, reaches unity at \(\alpha=\pi/4\), and decreases symmetrically after that point. The product-state endpoints yield a success probability of \(0.5\).

### 6.4 Sampling error and shot count

The sampling study uses the assigned angle and message `11`.

| Shots \(N\) | Sampled success | Predicted SE | Absolute error | \(z\)-score |
|---:|---:|---:|---:|---:|
| 100 | 0.7900 | 0.043301 | 0.0400 | 0.9238 |
| 1,000 | 0.7490 | 0.013693 | 0.0010 | -0.0730 |
| 10,000 | 0.7534 | 0.004330 | 0.0034 | 0.7852 |

The standard error for a binomial success estimate is

\[
\mathrm{SE}=
\sqrt{\frac{P(1-P)}{N}}.
\]

As the number of shots increases, the predicted standard error decreases proportional to \(1/\sqrt{N}\). The observed absolute error does not have to decrease monotonically because each shot-count experiment uses an independent sample.

### 6.5 Depolarising-noise experiment

The exact and sampled success probabilities are:

| Noise rate \(p\) | Exact success | Sampled success | SE |
|---:|---:|---:|---:|
| 0.00 | 0.750000 | 0.7605 | 0.009682 |
| 0.02 | 0.702053 | 0.7110 | 0.010227 |
| 0.04 | 0.658026 | 0.6670 | 0.010607 |
| 0.08 | 0.580687 | 0.5920 | 0.011034 |

At the assigned noise rate \(p=0.04\), the exact success probability decreases from \(0.750000\) in the noiseless case to \(0.658026\). This is an absolute reduction of \(0.091974\).

The sampled estimates remain close to their corresponding exact noisy probabilities. The overall trend confirms that stronger depolarising gate noise reduces the probability of correctly decoding the message.

---

## 7. Figures

### 7.1 Success probability versus resource-state angle

The plot compares the theoretical success probability with the sampled angle-scan results.

![Success probability versus resource-state angle](task3_success_vs_alpha.png)

### 7.2 Sampling error versus number of shots

The plot shows the sampling error study and the expected reduction in standard error as the number of shots increases.

![Sampling error versus number of shots](task3_error_vs_N.png)

### 7.3 Success probability versus depolarising noise

The plot compares exact density-matrix success probabilities with sampled Aer estimates for the tested noise rates. Error bars represent one standard error.

![Success probability versus depolarising noise](task4_success_vs_noise.png)

---

## 8. Repository structure

The principal files are organised as follows:

| File | Purpose |
|---|---|
| `0426062422_EEE6516_Midterm_All_Tasks.ipynb` | Consolidated notebook covering the analytical work and simulation Tasks 1–5 |
| `0426062422_midterm_report.pdf` | Final assignment report, including the report body and analytical appendix |
| `midterm.py` | Standalone simulation runner |
| `eee6516_helpers.py` | Course helper module used for simulation and noisy probability calculations |
| `README.md` | Project overview, theory, implementation notes, results, and execution instructions |
| `task2_exact_distributions.csv` | Exact probability distributions for Task 2 |
| `task3_angle_scan.csv` | Exact and sampled angle-scan results |
| `task3_error_vs_N.csv` | Shot-count and sampling-error results |
| `task3_four_messages.csv` | Four-message sampled experiment |
| `task4_noise_results.csv` | Exact and sampled depolarising-noise results |
| `task3_success_vs_alpha.png` | Resource-angle success plot |
| `task3_error_vs_N.png` | Sampling-error plot |
| `task4_success_vs_noise.png` | Depolarising-noise success plot |

The notebook is the recommended entry point for reviewing the complete workflow. The standalone script is provided for command-line execution where the helper module is available.

---

## 9. Software environment

The reported results were produced using:

| Component | Version |
|---|---:|
| Python | 3.12.3 |
| Qiskit | 2.5.2 |
| Qiskit Aer | 0.17.2 |
| NumPy | 2.5.3 |
| Matplotlib | Installed in the simulation environment |
| Jupyter | Notebook/JupyterLab environment |

The helper module `eee6516_helpers.py` is part of the course simulation setup. Keep it in the same directory as the notebook or standalone script.

---

## 10. Installation and execution

### 10.1 Clone the repository

```bash
git clone https://github.com/tariftasfiq/superdense-coding-weak-entanglement.git
cd superdense-coding-weak-entanglement
```

### 10.2 Create and activate a virtual environment

On Linux or WSL:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

### 10.3 Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install "qiskit==2.5.2" "qiskit-aer==0.17.2" "numpy==2.5.3" matplotlib jupyter
```

If the course provides a requirements file or a prescribed environment, prefer that environment so the helper module and package versions remain compatible.

### 10.4 Run the Jupyter notebook

```bash
jupyter notebook 0426062422_EEE6516_Midterm_All_Tasks.ipynb
```

Open the notebook and select **Kernel → Restart Kernel and Run All Cells**. Run the cells in order so that the analytical checks, circuit construction, simulation experiments, and output generation are performed consistently.

### 10.5 Run the standalone script

If using the standalone workflow:

```bash
python midterm.py
```

Run this command from the project root. Ensure that `eee6516_helpers.py` is available in the same directory and that the required dependencies are installed.

---

## 11. Reproducibility

The experiments use a consecutive seed allocation beginning at `23024`.

| Experiment | Seed range |
|---|---|
| Four-message experiment | `23024–23027` |
| Resource-angle scan | `23028–23032` |
| Shot-count experiment | `23033–23035` |
| Depolarising-noise study | `23036–23039` |

For the closest reproduction of the reported values:

1. Use the stated Python and package versions.
2. Keep the course helper module alongside the notebook or script.
3. Run the notebook from the repository root.
4. Execute cells in order without changing the experiment parameters or seed allocation.
5. Preserve the measurement bit-order convention used in the helper code.

Finite-shot results depend on the simulator and random-number implementation. Reproducing the exact numerical samples is therefore tied to the specified software environment and seed usage.

---

## 12. Interpretation and limitations

### Main observations

- The exact statevector calculations agree with the analytical decoding distributions.
- At the assigned angle, the ideal success probability is \(0.75\), rather than the deterministic value obtained with a maximally entangled Bell pair.
- The angle scan reaches unit success at \(\alpha=\pi/4\), where the resource is maximally entangled.
- The shot-count experiment follows the expected binomial uncertainty trend: larger shot counts produce smaller predicted standard errors.
- Depolarising gate noise reduces the exact success probability as the noise rate increases.
- At \(p=0.04\), the exact noisy success probability is \(0.658026\).

### Scope and limitations

- The noise study models depolarising errors after one-qubit and two-qubit gates.
- Measurement readout errors are excluded.
- The reported sampled probabilities are estimates from finite numbers of shots and therefore fluctuate around the exact probabilities.
- The results describe the specified resource-state family, circuit, gate-noise model, and tested parameter values. They should not be interpreted as a universal noise model for all quantum hardware.

---

## 13. Final conclusion

This project demonstrates, through analytical derivation and Qiskit simulation, how the quality of the shared entangled resource affects superdense-coding performance. For the assigned weakly entangled state with \(\alpha=\pi/12\), the ideal probability of decoding the message correctly is \(0.75\). Exact statevector results verify the analytical predictions, while finite-shot simulations show deviations consistent with sampling uncertainty.

The angle scan confirms that the success probability is maximised at the maximally entangled point \(\alpha=\pi/4\). The sampling study illustrates the expected reduction in statistical uncertainty with increasing shot count. Finally, the depolarising-noise experiment shows a further reduction in decoding performance as gate noise increases, with the exact success probability falling to \(0.658026\) at the assigned noise rate \(p=0.04\).

Together, the analytical and numerical results show the importance of both entanglement quality and gate reliability in quantum communication.

---

## 14. References

1. M. A. Nielsen and I. L. Chuang, *Quantum Computation and Quantum Information*, Cambridge University Press, 2010.
2. Qiskit Documentation: https://docs.quantum.ibm.com/
3. Qiskit Aer Documentation: https://qiskit.github.io/qiskit-aer/

---

**EEE 6516 — Quantum Computing | Midterm Simulation Assignment | Family S**
