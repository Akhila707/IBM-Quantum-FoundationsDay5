# IBM Quantum Foundations — Day 5

<div align="center">

![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-052FAD?style=flat-square&logo=ibm&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logoColor=white)
![Python 3.10](https://img.shields.io/badge/Python%203.10-1a1a2e?style=flat-square&logo=python&logoColor=4fc3f7)
![SciPy](https://img.shields.io/badge/SciPy-COBYLA-4fc3f7?style=flat-square)
![Day 5](https://img.shields.io/badge/Day%2005-Complete-4fc3f7?style=flat-square)
![Day 6](https://img.shields.io/badge/Day%2006-Loading...-555555?style=flat-square)

</div>

<br/>

```
  ╔══════════════════════════════════════════════════════════════╗
  ║                                                              ║
  ║        0 ── 1                                               ║
  ║        │    │    →   {0,2} vs {1,3}   →   cut = 4          ║
  ║        3 ── 2                                               ║
  ║                                                              ║
  ║   QAOA found the optimal partition in one layer.            ║
  ║                                                              ║
  ╚══════════════════════════════════════════════════════════════╝
```

<div align="center">
<i>Part of the IBM Quantum 20-Day Learning Sprint · VIT Chennai</i>
</div>

---

## Overview

This notebook implements **QAOA — Quantum Approximate Optimization Algorithm** applied to the **MaxCut problem** on a 4-node graph.

QAOA is a hybrid quantum-classical algorithm. The quantum computer explores candidate solutions in superposition. A classical optimizer tunes the circuit parameters to amplify the best ones.

| Component | Role |
|-----------|------|
| Graph (4 nodes, 4 edges) | The problem to solve |
| Cost layer (γ) | Encodes graph structure into the circuit |
| Mixer layer (β) | Explores all possible partitions |
| COBYLA optimizer | Tunes γ and β to maximize the cut |
| AerSimulator | Local simulation — 1000 shots per evaluation |

---

## The Problem — MaxCut

Imagine you have a group of people connected by friendships. You want to split them into two teams such that as many friendships as possible are between teams — not within them.

That is MaxCut.

```
Graph today:

    0 ── 1
    │    │
    3 ── 2

4 nodes. 4 edges.
Goal: split into 2 groups, cut as many edges as possible.
Maximum possible cut = 4 (all edges between groups)
```

The best solution here is straightforward:

```
Group A = {0, 2}   (opposite corners)
Group B = {1, 3}   (opposite corners)

Edge 0-1 → cut ✅
Edge 1-2 → cut ✅
Edge 2-3 → cut ✅
Edge 3-0 → cut ✅

All 4 edges cut. Perfect solution.
```

For small graphs this is easy to see. For graphs with hundreds of nodes and thousands of edges, finding the optimal cut is computationally hard — it belongs to a class of problems that scale exponentially on classical hardware.

---

## Why Quantum?

A classical brute-force search checks every possible partition one at a time.

```
4  nodes  →      16 partitions to check
20 nodes  →   1,048,576 partitions
50 nodes  →  2^50 partitions  (intractable)
```

QAOA puts all partitions in superposition simultaneously, applies layers that amplify the high-cut solutions, and measures the best answer directly.

---

## The QAOA Circuit

Two alternating layers form the core of the algorithm:

```
Step 1 — Initialize
  Apply H gate to all qubits
  All 2^N partitions exist simultaneously

Step 2 — Cost layer (parameter γ)
  For each edge (i, j):
    CX → RZ(2γ) → CX
  This rewards partitions that cut more edges

Step 3 — Mixer layer (parameter β)
  Apply RX(2β) to all qubits
  This prevents the circuit from getting stuck

Step 4 — Measure
  Most frequent bitstring = best partition found

Steps 2–3 repeat p times.
Today: p = 1
```

Higher p gives better approximations at the cost of deeper circuits. For this graph, p = 1 is sufficient to find the exact optimum.

---

## Optimization

The classical COBYLA optimizer adjusts γ and β to maximize the average cut value across all measurements.

```
Starting parameters (random):
  γ₀ = 0.053
  β₀ = 1.963

After optimization:
  γ* = 1.1329
  β* = 1.9135
  Average cut = 2.988 / 4
```

---

## Results

```
Final measurement (1000 shots, optimal parameters):

  Partition   Count   Cut   
  ─────────────────────────
  0101         281     4    ← optimal
  1010         267     4    ← optimal (mirror)
  0011          89     2
  1100          83     2
  0110          80     2

Max cut = 4
Optimal solutions dominate: 548 / 1000 shots
```

`0101` and `1010` are mirror images of the same partition — group {0,2} vs {1,3} — both cut all 4 edges.

---

## QAOA vs VQE

Both algorithms share the same hybrid loop. The difference is in what they optimize.

| | VQE | QAOA |
|--|-----|------|
| Problem type | Quantum chemistry | Combinatorial optimization |
| What we minimize | Molecular energy | Negative cut value |
| Ansatz | Arbitrary parameterized circuit | Fixed cost + mixer structure |
| Application | Drug discovery · materials | Logistics · scheduling · finance |
| Output | Ground state energy | Optimal discrete partition |

---

## Tech Stack

```python
qiskit          >= 1.0.0    # quantum circuit construction
qiskit-aer      >= 0.17.2   # local simulation
scipy           >= 1.10.0   # COBYLA classical optimizer
numpy           >= 1.24.0   # numerical operations
matplotlib      >= 3.7.0    # result visualization
python-dotenv   >= 1.0.0    # credential isolation
```

---

## Setup

```bash
git clone https://github.com/Akhila707/IBM-Quantum-FoundationsDay5.git
cd IBM-Quantum-FoundationsDay5
pip install -r requirements.txt
jupyter notebook
```

---

## Project Structure

```
IBM-Quantum-FoundationsDay5/
│
├── notebooks/
│   └── 01_qaoa_maxcut.ipynb
│
├── results/
│   └── qaoa_results.png
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Sprint Progress

```
Day 01  ──  ✅  Qiskit setup · Hello Quantum · first IBM cloud circuit
Day 02  ──  ✅  Superposition · Entanglement · Multi-gate circuits
Day 03  ──  ✅  Gates deep-dive · Grover's algorithm
Day 04  ──  ✅  VQE · parametric circuits · COBYLA optimizer
Day 05  ──  ✅  QAOA · MaxCut · optimal partition found
Day 06  ──  ⬡   Quantum Error Mitigation · noise models · ZNE
Day 07  ──  ·   Run all experiments on real IBM hardware
·
·
Day 20  ──  ·   Final push · 50+ applications · LinkedIn article
```

---

## Security

- Credentials stored in `.env`, excluded from version control via `.gitignore`
- All results reproducible locally using AerSimulator — no IBM token required

---

<div align="center">

[![GitHub](https://img.shields.io/badge/Akhila707-181717?style=flat-square&logo=github)](https://github.com/Akhila707)
&nbsp;·&nbsp;
[![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-052FAD?style=flat-square&logo=ibm&logoColor=white)](https://quantum.ibm.com)

</div>
