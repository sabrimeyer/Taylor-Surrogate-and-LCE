# Portfolio cleanup verification

## Scope and results

| Check | Result |
|---|---|
| Source-preservation check across seven notebooks | Pass — original code matched after reversing only I/O path edits; existing cell outputs and metadata preserved |
| Archived pickle datasets | Pass — all 36 Git blob SHAs unchanged at original paths |
| Archived read references | Pass — 37 concrete read references checked, including the learning-rate and finite-shot sweep filenames |
| Notebook JSON parsing | Pass — all seven notebooks parsed after changes |
| Path helpers | Pass — exact source from branch tested in temporary directories for each of the three data directories; archive mode, generated mode, fallback, and original-file isolation |
| Patch-size experiment | Pass — exact setup and experiment cell source tested locally (source fingerprints matched the branch); generated PDF with four axes and three curves per axis |
| Full dependency installation | Not run — network unavailable in test environment |
| Qiskit notebook execution | Not run — Qiskit, Qiskit Aer and Qiskit Algorithms unavailable in test environment |
| Full scientific reproduction | Not established |

The path tests used synthetic files, not deserialization of archived data. The patch-size smoke test ran using Python 3.13.5, NumPy 2.3.5 and Matplotlib 3.10.8 with a noninteractive Agg backend; the expected warning from `plt.show()` was emitted. This is a smoke test, not validation of the candidate Python 3.11 environment. No archived figures were regenerated or replaced. The extracted README figures come directly from the notebook outputs.

The previous audit suspected a missing underscore in the exact VQE learning-rate filenames. Direct inspection of the sweep list established that the suffixes already include their underscores, so no filename change was necessary. The actual issue was directory resolution.

## Remaining review and validation

- Confirm the published-research description and selected figures with the author.
- Install the candidate requirements in a clean Python 3.11 environment and check the legacy quantum imports.
- Run representative archived plotting cells and reduced-size simulation smoke tests; record environment versions and runtime. Do not change the original experimental parameters merely to make a full run faster.
- Decide separately whether to adopt a software license. No license is added by this change.
- Preserve original notebook and data paths to avoid breaking links to the published artifact. No default-branch merge without author approval.

## README mathematical overview update

The original runtime panels and truncation-threshold plot were copied directly from the benchmarking notebook outputs. The captions and equations were checked against the plotting cells and the paper (arXiv:2507.06344v3, Eqs. 10 and 12, Theorems 1–4, Figs. 1, 3 and 9). No experiments were rerun or numerical source/data changed for this update.
