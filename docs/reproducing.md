# Reproducing the research

## Two modes

1. **Inspect archived results.** GitHub displays historical notebook outputs; no computations are needed.
2. **Regenerate figures or experiments.** Launch Jupyter from the repository root, run the path setup and import cells, then the function definitions and relevant parameter/setup cells. To plot archived results, run plotting cells that load the required data; some depend on earlier variables or cells. To recompute results, run experiment cells with their original parameters and set USE_GENERATED_DATA=True if plotting generated files. Do not use Run All expecting a quick plot-only run.

Notebook paths are unchanged. The setup cell separates archived data (read-only by convention) from newly generated data and figures under outputs/. Generated-mode reads prefer a matching generated file, then fall back to archived data; do not mistake a mixed-data comparison for an independent replication. For a complete replication, explicitly check the provenance of every input. The original data files and numerical code are preserved except for I/O path routing.

## Data and notebook notes

- LCE geometry and random-walk experiments use data_VQE/.
- Exact and finite-shot VQE experiments use data_VQE/. The learning-rate sweep intentionally uses suffixes `_0.1`, the empty string, `_0.001`, and `_0.0001`; the corresponding archived files already match. The finite-shot comparison reads 8, 64 and 512 shot data at learning rate 0.01, plus exact-gradient data. Running the original single-shot-count experiment does not regenerate all those files.
- Benchmarking uses data_benchmarking/. Some numerical timing experiments may be slow and results are hardware-dependent.
- Trainability uses data_trainability/.
- Patch sizes uses no archived inputs.
- Some notebooks retain exploratory cells and notebook-specific magics. A complete clean-kernel run of all experiments has not been established.
- Pickle deserialization can execute code: load only trusted datasets.

## Environment

Python 3.11.9 is recorded in the notebooks. Qiskit 1.x and compatible Algorithms/Aer versions are suggested because the source imports V1 Estimator and ReverseEstimatorGradient. Exact historical package versions are unknown. The requirements file is a candidate environment; the full dependency installation and quantum notebook execution remain unverified. The repository does not claim full reproduction from a clean environment.

## Scientific safeguards

No experimental parameter sweeps, random seeds, mathematical algorithms or archived data are intentionally changed in this portfolio cleanup. The five selected PNG figures in figures/ are existing notebook outputs (two runtime panels, one truncation-threshold plot, one LCE height map and one gradient-scaling plot); they are not newly computed evidence. See the published article for assumptions and interpretation.

See [verification report](verification.md) for the checks performed during this cleanup and what remains untested.
