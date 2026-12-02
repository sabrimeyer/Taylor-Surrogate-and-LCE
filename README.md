# Taylor Surrogate and Linear Clifford Encoder (LCE)

Research code and archived numerical results accompanying:

**Gradient scalability and Taylor surrogation of quantum cost landscapes**  
Sabri Meyer, Francesco Scala, Francesco Tacchino, and Aurélien Lucchi.  
*Physical Review Research* **8**, 023325 (2026).  
[Published article](https://doi.org/10.1103/l9bp-dccf) · [arXiv:2507.06344](https://arxiv.org/abs/2507.06344)

## Research overview

Can a variational quantum model retain useful gradients as its size increases, without becoming efficiently simulable by a classical surrogate? We study this question through the Taylor expansion of its cost landscape.

Let $U(\theta)$ be a parameterized quantum circuit on $N$ qubits with $D$ parameters, composed of Clifford gates and single-qubit Pauli rotations, and let $H=\sum_{i\in\mathcal I}c_iP_i$ be a Pauli-decomposed observable. Its cost is

$$
C(\theta)=\langle 0|U(\theta)^\dagger H U(\theta)|0\rangle.
$$

We assume that $U(0)$ is a Clifford circuit. All figures below are original archived notebook outputs, not newly generated results.

### 1. Taylor surrogate: classical simulation near Clifford circuits

We approximate the cost around the Clifford point by a multivariate Taylor polynomial,

$$
C_m(\theta)=\sum_{\|\alpha\|_1<m}
(D_\theta^\alpha C)(0)\frac{\theta^\alpha}{\alpha!},
$$

where $m$ is the truncation threshold and $\alpha$ is a multi-index. Higher-order parameter shifts express the coefficients in terms of Clifford-circuit expectations, which can be evaluated using the Gottesman–Knill theorem. This allows classical approximation even for deep circuits in sufficiently small near-Clifford patches.

For fixed $m$, the surrogate has polynomial resource scaling in $D$ (for a polynomial-size Pauli decomposition). The required truncation threshold depends on the target accuracy and the distance from the Clifford point. Characterizing this dependence reveals where the Taylor framework transitions to superpolynomial complexity.

| Minimalistic hardware-efficient ansatz (mHEA) | Full hardware-efficient ansatz (fHEA) |
| :---: | :---: |
| ![Taylor surrogate simulation time, mHEA](figures/taylor-runtime-mhea.png) | ![Taylor surrogate simulation time, fHEA](figures/taylor-runtime-fhea.png) |

**Figure 1 — Simulation time.** Wall-clock time versus number of qubits for truncation thresholds $m=1,2,3,4$, compared with naive simulation (black). Dashed curves indicate rescaled theoretical runtime scaling. Both axes are logarithmic; timings are hardware-dependent. These are the archived plots corresponding to Fig. 9 of the paper. [Benchmarking notebook](code_benchmarking.ipynb).

### 2. Linear Clifford Encoder (LCE): engineering gradients

The same efficiently computable Taylor coefficients also encode the local geometry of the quantum cost landscape. LCE modifies the ansatz by inserting two classically constructed Clifford operators:

$$
\widetilde U(\theta)=\widetilde QU(\theta)Q.
$$

Here $Q$ changes the initial stabilizer state, while $\widetilde Q$ changes the observable's basis. The operators are selected to control a linear Taylor coefficient of the transformed cost $\widetilde C$. For a single Pauli observable $H=P$, a chosen direction $k$ can be made to satisfy

$$
\big|\partial_{\theta_k}\widetilde C(0)\big|=1.
$$

The Taylor analysis then extends this local statement to sufficiently small initialization patches.

![LCE landscape geometry](figures/lce-landscape.png)

**Figure 2 — Reshaping the cost landscape.** The original (left) and LCE-transformed (right) loss are shown along the encoded parameter direction and averaged over the other coordinate directions. The transformation engineers a nonvanishing slope at the Clifford initialization. [Geometry notebook](code_LCE-geometry.ipynb).

### 3. Connecting computational complexity and gradient scalability

For independent Gaussian or uniform parameter initialization with scale $\sigma$, the patch size controls both the simulation cost and the gradient statistics. The Taylor analysis gives, for a selected gradient direction, a correction of order $\|H\|^2 D\sigma^2$ to its squared derivative at the origin.

For example, under the assumptions of Theorem 2 (including a suitable random Pauli observable with a constant-scaling coefficient), choosing

$$
\sigma=\mathcal O\left(\|H\|^{-1}D^{-(1+\delta)/2}\right),
\qquad \delta>0,
$$

yields, with the stated high probability over observables,

$$
\mathbb E_\theta\left[\|\nabla_\theta\widetilde C(\theta)\|_2^2\right]
\geq \mathbb E_\theta\!\left[(\partial_{\theta_k}\widetilde C(\theta))^2\right]
=\Omega(1).
$$

For bounded $\|H\|$, the Taylor surrogate also admits polynomial-time simulation on patches of scale $\sigma=\mathcal O(D^{-1/2})$ under the mean-squared error assumptions in Theorem 4. As the patch grows beyond this scale, the worst-case Taylor analysis identifies regimes requiring superpolynomial resources.

![Taylor truncation threshold across patch sizes](figures/taylor-truncation-scaling.png)

**Figure 3 — Complexity transition.** Worst-case truncation-threshold analysis versus qubit number for different initialization scales. The red band spans the classically tractable patch $\sigma=D^{-1}$ to $D^{-1/2}$; the blue band extends from $D^{-1/2}$ to $D^{-1/3}$. Increasing patch size increases the required truncation threshold and can drive the surrogate beyond polynomial resource scaling. [Benchmarking notebook](code_benchmarking.ipynb).

![Gradient scaling across landscape patches](figures/gradient-scaling.png)

**Figure 4 — Gradient scalability across the same patch scales.** Sample mean gradient norms versus qubit number, without LCE (top) and with LCE (bottom), for several choices of $\sigma$. The red band again denotes small, classically tractable landscape patches; the blue band highlights larger patches near the computational transition. The numerical results suggest that useful gradients may persist beyond the efficiently simulable regime.

**Scope of the result:** constant-scaling gradients in sufficiently small patches are proved under the stated assumptions. Polynomially decaying gradients in superpolynomially complex transition patches remain an empirical observation and conjecture, not a proven guarantee of quantum advantage or a lower bound against every classical simulation algorithm. See Eqs. (10), (12), Theorems 1–4 and Fig. 1 in the [paper](https://arxiv.org/abs/2507.06344).

## Explore the experiments

| Research question | Notebook | Archived data |
|---|---|---|
| How does LCE modify landscape geometry? | [LCE geometry](code_LCE-geometry.ipynb) | [data_VQE](data_VQE/) |
| How do Taylor surrogate resources scale? | [Complexity benchmarking](code_benchmarking.ipynb) | [data_benchmarking](data_benchmarking/) |
| When can Taylor surrogates offer a simulation speedup? | [Patch sizes](code_patchsizes.ipynb) | No input data required |
| How do gradients scale across initialization regions? | [Trainability](code_trainability.ipynb) | [data_trainability](data_trainability/) |
| How does LCE affect optimization with exact gradients? | [VQE](code_VQE.ipynb) | [data_VQE](data_VQE/) |
| How does finite measurement sampling affect optimization? | [Finite-shot VQE](code_VQE_shots.ipynb) | [data_VQE](data_VQE/) |
| Is the LCE optimization behavior comparable to a random walk? | [Random-walk comparison](code_randomwalk.ipynb) | [data_VQE](data_VQE/) |

The original notebook paths and dataset names are retained to preserve existing links and provenance. All seven notebooks include their historical outputs.

## Getting started

The notebook metadata records Python **3.11.9**. The code uses legacy Qiskit Estimator APIs, so the latest Qiskit major version is not a drop-in replacement.

From the repository root, create an environment and launch Jupyter:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

On Windows, activate the environment with `.venv\Scripts\activate`.

The dependency file specifies a candidate legacy-compatible environment, **not a recovered original lockfile or a fully tested environment**. See [reproduction notes](docs/reproducing.md) and the [verification report](docs/verification.md) for status and limitations.

For a lightweight starting point, open the patch-size notebook (NumPy and Matplotlib only). For the remaining notebooks, inspect the saved outputs or use the archived data to reproduce plotting cells without repeating all expensive simulation runs.

## Reproducibility and data

- The `data_VQE/`, `data_benchmarking/`, and `data_trainability/` directories contain original archived pickle datasets. Only deserialize pickle files from a source you trust.
- Run notebook setup cells from the repository root. By default, plotting cells read archived data. Newly computed data and exported figures go to the ignored `outputs/` directory, protecting the archived files.
- Set `USE_GENERATED_DATA = True` in the notebook setup to read newly generated data when available; the helper falls back to the corresponding archived file if an output is missing. For an independent complete rerun, check that all inputs are newly generated.
- Full experiments may be computationally expensive. Hardware-dependent timings and random samples may differ from the archived results.
- See [reproduction notes](docs/reproducing.md) for cell ordering, data provenance, and known limitations.

## Citation

Please cite the published article if referring to this work. Machine-readable citation metadata is in [CITATION.cff](CITATION.cff).

```bibtex
@article{Meyer2026Gradient,
  author = {Meyer, Sabri and Scala, Francesco and Tacchino, Francesco and Lucchi, Aur{\'e}lien},
  title = {Gradient scalability and Taylor surrogation of quantum cost landscapes},
  journal = {Physical Review Research},
  volume = {8},
  pages = {023325},
  year = {2026},
  doi = {10.1103/l9bp-dccf}
}
```
