
# Hallucination Detection via Persistent Entropy

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TDA: Ripser](https://img.shields.io/badge/TDA-Ripser%20%2F%20Persim-orange.svg)](https://ripser.scikit-tda.org/)

A topological monitoring framework for detecting autoregressive rollout failure modes (chaotic high-frequency jitter and static mode collapse) using **$H_1$ Persistent Entropy**.

---

## Theoretical Overview

When autoregressive policies hallucinate during long-horizon rollouts, they produce either ungrounded micro-jitter or static degenerate paths. **Persistent Entropy** $E(\mathcal{D})$ quantifies the structural order of the persistence diagram:

$$p_i = \frac{d_i - b_i}{\sum_{k=1}^n (d_k - b_k)}, \quad E(\mathcal{D}) = -\sum_{i=1}^n p_i \log(p_i)$$

* **Grounded Motions ($E \le 1.5$):** Concentration of probability mass in dominant topological generators ($p_{\text{signal}} \gg p_{\text{noise}}$), yielding low entropy.
* **Hallucinations ($E > 1.5$):** Uniformly distributed micro-loops and scattered lifetimes cause entropy explosion.

---

## Experimental Benchmark

| Scenario | $H_0$ Entropy | $H_1$ Entropy | Oracle Verdict |
| :--- | :--- | :--- | :--- |
| **Grounded Policy Execution** | **5.58** | **0.71** | **PASSED** (Grounded) |
| **Chaotic Hallucination (Jitter)** | **5.51** | **3.56** | **REJECTED** (Hallucination) |
| **Mode Collapse (Static)** | **5.48** | **3.78** | **REJECTED** (Hallucination) |

---

## Quickstart

```bash
pip install -r requirements.txt
python experiment_2_persistent_entropy.py
