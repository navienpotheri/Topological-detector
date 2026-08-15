A topological monitoring framework for classifying macro-state manipulation phases and gating task transitions using multi-scale Betti curves ($\beta_0$ and $\beta_1$).

---

## Theoretical Framework

Autoregressive robotic rollouts transition across distinct geometric phase spaces during complex tasks. Rather than relying on rigid coordinate bounds, this framework tracks Betti numbers across filtration scales $\epsilon$:

* **$\beta_0(\epsilon)$ (Connected Components):** Measures the number of disconnected clusters or sub-goal attractors.
* **$\beta_1(\epsilon)$ (1D Cycles):** Measures independent topological loops, orbits, or obstacle enclosures.

$$\beta_0(\epsilon) = \sum_{(b, d) \in \mathcal{D}_0} \mathbf{1}_{b \le \epsilon < d}, \quad \beta_1(\epsilon) = \sum_{(b, d) \in \mathcal{D}_1} \mathbf{1}_{b \le \epsilon < d}$$

---

## Experimental Benchmark

Three macro-topological manipulation regimes were evaluated across filtration scales $\epsilon \in [0.01, 3.0]$:

| Manipulation Phase | Expected Topology | Observed Profile at $\epsilon = 1.0$ | Oracle Phase Verdict |
| :--- | :--- | :--- | :--- |
| **Multi-Modal Sub-Goal Attractors** | Disjoint spatial clusters | $\beta_0 = 2, \beta_1 = 0$ | **Multi-Modal Phase** |
| **Enclosed Orbit Trajectory** | Enclosing topological loop | $\beta_0 = 1, \beta_1 = 1$ | **Loop Orbit Phase** |
| **Degenerate Collapsed Cluster** | Static mode collapse | $\beta_0 = 1, \beta_1 = 0$ | **Degenerate Point Phase** |

### Terminal Output

===========================================================================
EXPERIMENT 4: TOPOLOGICAL PHASE IDENTIFICATION VIA BETTI PROFILES
Scenario: Multi-Modal Sub-Goal Attractors
Profile Target: Target: beta_0=2 at intermediate eps
At Scale eps = 1.0 -> beta_0: 2, beta_1: 0

Scenario: Enclosed Orbit Trajectory
Profile Target: Target: beta_1=1 at intermediate eps
At Scale eps = 1.0 -> beta_0: 1, beta_1: 1

Scenario: Degenerate Collapsed Cluster
Profile Target: Target: Rapid collapse to beta_0=1, beta_1=0
At Scale eps = 1.0 -> beta_0: 1, beta_1: 0

---

## Quickstart

```bash
pip install -r requirements.txt
python experiment_4_betti_numbers.py
License
This project is licensed under the MIT License - see the LICENSE file for details.
EOF
