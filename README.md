# Taylor Surrogate and Linear Clifford Encoder (LCE)

Research code and archived numerical results accompanying:

**Gradient scalability and Taylor surrogation of quantum cost landscapes**  
Sabri Meyer, Francesco Scala, Francesco Tacchino, and Aurélien Lucchi.  
*Physical Review Research* **8**, 023325 (2026).  
[Published article](https://doi.org/10.1103/l9bp-dccf) · [arXiv:2507.06344](https://arxiv.org/abs/2507.06344)

## Research overview

Variational quantum algorithms face two connected challenges: vanishing gradients as the system grows and the question of whether trainable quantum models can offer computational benefits over classical simulation. This work studies the relationship between gradient scalability and the resource requirements of classical approximations.

- **Taylor surrogate:** local Taylor expansions around efficiently simulable Clifford circuits construct tractable patches of quantum cost landscapes. The analysis characterizes a transition from polynomial to superpolynomial resource scaling of the surrogate as the size of the initialization region increases.
- **Linear Clifford Encoder (LCE):** a circuit transformation with rigorous constant-scaling gradient statistics in specified near-Clifford landscape regions. The experiments investigate gradient scaling and optimization with and without LCE.

The complexity results concern the analyzed surrogate framework and regimes; they do not prove hardness against every classical algorithm or establish quantum advantage.

## Selected numerical illustrations

The following figures are copied from the archived notebook outputs, not regenerated or modified for this repository update.

![LCE landscape geometry](figures/lce-landscape.png)

*Landscape geometry experiment: see [code_LCE-geometry.ipynb](code_LCE-geometry.ipynb).*

![Gradient scaling across landscape patches](figures/gradient-scaling.png)

*Gradient-norm benchmarking on near-Clifford patches: see [code_trainability.ipynb](code_trainability.ipynb).*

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
