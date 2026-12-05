# Superdense Coding with a Weakly Entangled Resource State

**Course:** EEE 6516 — Quantum Computing

**Assignment:** Midterm Simulation Assignment

**Protocol:** Superdense Coding (Family S)

**Implementation:** Python, Qiskit, Qiskit Aer, NumPy

**Notebook:** Jupyter Notebook

---

## Overview

This project investigates superdense coding using a partially entangled two-qubit resource state.

Unlike standard superdense coding, which uses a maximally entangled Bell pair, this implementation uses the partially entangled resource state:

$$
|R_\alpha\rangle =
\cos\alpha |00\rangle + \sin\alpha |11\rangle
$$

The objective is to investigate how reduced entanglement affects decoding performance, verify analytical predictions through exact quantum-state simulation, study finite-shot statistical variation, and evaluate the effect of depolarising gate noise.

The implementation covers resource-state preparation, message encoding, quantum-state decoding, exact Statevector verification, finite-shot simulation, statistical analysis, and noisy quantum circuit simulation.

## Experimental Parameters

The assigned experimental parameters are:

| Parameter | Value |
|---|---|
| Protocol | Superdense Coding (Family S) |
| Resource angle | $\alpha = \pi/12$ |
| Encoded message | `11` |
| Number of shots | $N = 2000$ |
| Initial random seed | `23024` |
| Depolarising error rate | $p = 0.04$ |
| Noise rates | $0,\ 0.02,\ 0.04,\ 0.08$ |

## Protocol Implementation

### 1. Resource-State Preparation

The resource state is prepared from the initial state $|00\rangle$ using two quantum gates.

**Gate 1:** Apply a rotation $R_y(2\alpha)$ to qubit 0.

**Gate 2:** Apply a CNOT gate with qubit 0 as control and qubit 1 as target.

The resulting state is:

$$
|R_\alpha\rangle =
\cos\alpha |00\rangle + \sin\alpha |11\rangle
$$

### 2. Alice's Encoding

Alice encodes a two-bit classical message $b_0b_1$ by applying operations to qubit 0.

- Apply $X$ if $b_1=1$.
- Apply $Z$ if $b_0=1$.
- Apply the $X$ operation before the $Z$ operation.

The encoding operation is therefore:

$$
U_{b_0b_1}=Z^{b_0}X^{b_1}
$$

### 3. Bob's Decoding

Bob decodes the transmitted message using:

1. CNOT from qubit 0 to qubit 1.
2. Hadamard gate on qubit 0.
3. Measurement of both qubits in the computational basis.

### 4. Exact Statevector Verification

Qiskit's `Statevector` functionality is used to calculate the exact decoded probability distributions for all four possible messages:

- `00`
- `01`
- `10`
- `11`

The results are converted into textbook qubit order, where qubit 0 is the leftmost bit.

## Theoretical Prediction

The ideal probability of correctly decoding a message is:

$$ P_{\mathrm{success}}(\alpha)  = \frac{1+\sin(2\alpha)}{2} $$

For the assigned resource angle $\alpha=\pi/12$:

$$ P_{\mathrm{success}} = \frac{1+\sin(\pi/6)}{2} = 0.75 $$

Therefore, the expected ideal decoding success probability is 75%, while the probability of obtaining the alternative decoded outcome is 25%.

## Simulation Experiments

### Task 2 — Circuit Construction and Exact Verification

The exact verification includes:

- Two-gate resource-state preparation.
- Alice's four possible encoding operations.
- Bob's decoding circuit.
- Exact Statevector probability distributions.
- Verification of textbook bit ordering.

The theoretical and exact simulation distributions agree.

### Task 3 — Finite-Shot Simulation

Three experiments were conducted using ideal, noise-free quantum circuit simulations.

**Experiment 1: Four-message decoding**

All four possible messages were simulated using 2,000 shots each.

| Message | Sampled success probability | Exact probability |
|---|---:|---:|
| `00` | 0.7395 | 0.7500 |
| `01` | 0.7500 | 0.7500 |
| `10` | 0.7385 | 0.7500 |
| `11` | 0.7450 | 0.7500 |

All four sampled estimates agreed with the theoretical prediction within three standard errors.

**Experiment 2: Effect of the resource-state angle**

The assigned message `11` was simulated at five different resource angles:

$$
\alpha \in \{0,\frac{\pi}{12},\frac{\pi}{4},\frac{5\pi}{12},\frac{\pi}{2}\}
$$

The sampled success probabilities were:

| Resource angle | Sampled success | Exact success |
|---|---:|---:|
| $0$ | 0.4965 | 0.5000 |
| $\pi/12$ | 0.7545 | 0.7500 |
| $\pi/4$ | 1.0000 | 1.0000 |
| $5\pi/12$ | 0.7555 | 0.7500 |
| $\pi/2$ | 0.4915 | 0.5000 |

The maximum decoding success probability occurs at $\alpha=\pi/4$, corresponding to a maximally entangled resource state.

**Experiment 3: Effect of the number of measurement shots**

The assigned resource angle and message were kept fixed while varying the number of measurement shots.

| Shots | Seed | Sampled success | Standard error |
|---:|---:|---:|---:|
| 100 | 23033 | 0.7900 | 0.043301 |
| 1,000 | 23034 | 0.7490 | 0.013693 |
| 10,000 | 23035 | 0.7534 | 0.004330 |

The statistical uncertainty follows the expected relationship:

$$
SE(N)\propto\frac{1}{\sqrt{N}}
$$

### Task 4 — Depolarising Gate-Noise Study

The effect of depolarising gate noise was investigated at four error rates:

$$
p\in\{0,\ 0.02,\ 0.04,\ 0.08\}
$$

The assigned message `11`, resource angle $\alpha=\pi/12$, and 2,000 measurement shots were used for every noisy experiment.

Both sampled and exact noisy probability distributions were calculated.

| Noise rate | Seed | Exact success | Sampled success |
|---:|---:|---:|---:|
| 0.00 | 23036 | 0.750000 | 0.7605 |
| 0.02 | 23037 | 0.702053 | 0.7110 |
| 0.04 | 23038 | 0.658026 | 0.6670 |
| 0.08 | 23039 | 0.580687 | 0.5920 |

The results demonstrate a reduction in decoding success probability as the depolarising error rate increases.

At the assigned noise rate $p=0.04$, the exact success probability decreases from 0.750000 to 0.658026.

## Generated Figures

The simulation produces three main figures.

### 1. Success Probability vs Resource-State Angle

Shows how the decoding success probability changes with the resource-state angle, comparing simulation results with the theoretical prediction.

![Success Probability vs Resource-State Angle](task3_success_vs_alpha.png)

### 2. Sampling Error vs Number of Shots

Compares observed absolute probability error with the theoretically predicted standard error on logarithmic axes.

![Sampling Error vs Number of Shots](task3_error_vs_N.png)

### 3. Success Probability vs Depolarising Noise

Compares sampled decoding probabilities with exact noisy probabilities across the four depolarising error rates.

![Success Probability vs Depolarising Noise](task4_success_vs_noise.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Programming environment |
| Qiskit 2.5.2 | Quantum circuit construction |
| Qiskit Aer 0.17.2 | Quantum circuit simulation |
| NumPy 2.5.3 | Numerical calculations |
| Matplotlib | Plot generation |
| Jupyter Notebook | Interactive experiments |

## Project Structure

```text
midterm/
│
├── README.md
├── .gitignore
│
├── Task2_Superdense_Coding.ipynb
├── 0426062422_midterm.py
├── eee6516_helpers.py
│
├── task2_exact_distributions.csv
├── task3_four_messages.csv
├── task3_angle_scan.csv
├── task3_error_vs_N.csv
├── task4_noise_results.csv
│
├── task3_success_vs_alpha.png
├── task3_error_vs_N.png
├── task4_success_vs_noise.png
│
├── results.txt
│
├── assignment-report.tex
└── assignment-report.pdf
```

The generated output files are produced by the notebook cells or the standalone simulation script. The handwritten analytical derivation is maintained separately as the report appendix.

## Installation and Execution

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
```

### 2. Create a Python virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install \
    "qiskit==2.5.2" \
    "qiskit-aer==0.17.2" \
    "numpy==2.5.3" \
    matplotlib \
    jupyter \
    ipykernel
```

### 4. Run the standalone simulation

```bash
python 0426062422_midterm.py
```

The standalone script executes the analytical prediction, exact Statevector verification, sampled experiments, and depolarising noise study.

Alternatively, open `Task2_Superdense_Coding.ipynb` in Visual Studio Code, select the configured Python kernel, and execute the notebook cells sequentially.

The supplied `eee6516_helpers.py` file must remain in the same directory as the Python simulation script.

## Reproducibility

The experiments use reproducible random seeds.

The initial seed is `23024`, and the seed is incremented by one for each subsequent sampled run.

| Experiment | Seed range |
|---|---|
| Four-message simulation | 23024–23027 |
| Resource-angle scan | 23028–23032 |
| Shot-count experiment | 23033–23035 |
| Depolarising noise study | 23036–23039 |

The numerical outputs are saved as CSV files, while Matplotlib generates the corresponding figures.

The simulation environment prints the Python and package versions used during execution.

## Academic Integrity and Acknowledgment

This project was developed as an individual EEE 6516 midterm simulation assignment.

The supplied course helper module is retained without modification.

AI assistance used for coding, debugging, interpreting simulation outputs, and report formatting should be declared in the submitted report according to the course's academic-integrity requirements.

---

**EEE 6516 — Quantum Computing**
**Midterm Simulation Assignment — Superdense Coding (Family S)**
