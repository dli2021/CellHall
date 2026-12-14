# CellHall: code and results

This archive reproduces every number, figure and table in the paper
*CellHall: Combinatorial Certificates for Single-Cell Measurement Design*
(main text and technical appendix, final version). It contains the experiment
code, the figure and table generators, and the raw result files
(`code/results/*.json`) the paper is built from. CPU only; no GPU required.

## Layout
```
code/
  cellhall_core.py        Witness graph, exact Hall margin (bitmask + min-cut),
                          most-deficient subset, restriction, greedy repair
  data_loaders.py         Dataset loaders (see "External data" below)
  download_data.py        Fetches the CITE-seq and Perturb-seq files
  hlca_prep.py            Subsamples the lung atlas to a compact .npz
  exp_*.py                One experiment group each (Q1-Q4, lung, generality,
                          final-version analyses)
  make_outputs3.py        Builds the main figure, theory figure and panel table
  make_h7_table.py        Builds the donor-resolved lung table
  make_cr_tables.py       Builds the audit-and-repair table and the appendix
                          tables of the final-version analyses
  results/*.json          Raw outputs of each experiment
  results/CR_ckpt/*.json  Per-split outputs of exp_CR_camera.py
  results/tables/*.tex    Generated LaTeX tables used by the paper
figures/
  fig_main.pdf            Six-panel main figure
  fig_theory.pdf          Theory-validation figure (appendix)
```

## Requirements
Python 3.12 with `numpy`, `scipy`, `scikit-learn`, `statsmodels`, `matplotlib`,
`networkx`, `scanpy`, `anndata` and `scGeneFit`. For example:
```
pip install numpy scipy scikit-learn statsmodels matplotlib networkx scanpy anndata scGeneFit
```
The versions used for the paper are listed in the technical appendix
(Computing environment).

## External data
Set an environment variable pointing at a writable data directory (the code
falls back to `code/data` if unset):
```
export CELLHALL_DATA=/path/to/data      # Windows: set CELLHALL_DATA=C:\path\to\data
```
Then obtain the datasets:

* **PBMC 3k** and **PBMC 68k (reduced)**: bundled with scanpy
  (`scanpy.datasets.pbmc3k_processed()`, `scanpy.datasets.pbmc68k_reduced()`);
  they are downloaded automatically on first use, no manual step needed.
* **CITE-seq** (`pbmc_10k_protein_v3.h5ad`) and **Norman Perturb-seq**
  (`NormanWeissman2019_filtered.h5ad`): run `python code/download_data.py`,
  which fetches them into `$CELLHALL_DATA` (public scvi-tools and scPerturb
  releases).
* **Human Lung Cell Atlas (HLCA) core** (`HLCA_core.h5ad`, CC BY 4.0): download
  the HLCA core `.h5ad` from the CELLxGENE Discover collection (dataset id
  `b351804c-293e-4aeb-9c4c-043db67f4540`) into `$CELLHALL_DATA`, then run
  `python code/hlca_prep.py` to produce the compact `hlca_subset.npz` used by the
  lung experiments.

## Reproducing the paper
The raw results are already in `code/results/`, so every figure and table can be
rebuilt directly:
```
cd code
python make_outputs3.py     # -> ../figures/fig_main.pdf, fig_theory.pdf, results/tables/panel_full.tex
python make_h7_table.py     # -> results/tables/hlca9.tex          (Table 3)
python make_cr_tables.py    # -> results/tables/repair9.tex        (Table 2)
                            #    results/tables/cr_tau.tex, cr_repair.tex, cr_select.tex (appendix)
```
To re-run an experiment from scratch (after fetching its data), execute the
corresponding `exp_*.py`; it writes its `results/*.json`, which the generators
above consume. Each script fixes its random seeds internally. The lung
experiments (`exp_H_lung.py`, `exp_H7.py`) checkpoint per fold or split and
accept split indices on the command line so they can be resumed. The
final-version analyses run in about ten minutes in total:
```
python exp_E1_incremental.py            # -> results/E1_incremental.json (re-analysis, no data needed)
python exp_E2_signsym.py                # -> results/E2_signsym.json
python exp_CR_camera.py check           # fast graph == reference builder (200/200)
for d in PBMC3k PBMC68k; do for s in 0 1 2 3 4; do
  python exp_CR_camera.py R $d $s       # repair: greedy vs exact matching vs same budget
  python exp_CR_camera.py S $d $s       # audit-and-repair of scGeneFit / geneBasis-style panels
done; done
python exp_CR_camera.py T               # threshold / reference sweep
python exp_CR_camera.py summary         # -> results/CR_camera.json
python make_cr_tables.py
```

## Map from paper items to code
* Q1 scope / classifier bound: `exp_G_scope.py`, `exp_cls_bound.py`
* Q2 random designs and confound controls: `exp_N_natural.py`,
  `exp_N2_controls.py`, `exp_M_mechanism.py`; added value beyond the strength
  scalar and on the stratum where a multi-state subset binds:
  `exp_E1_incremental.py`
* Cross-cohort transfer: `exp_X_crosscohort.py`
* Robustness / dropout: `exp_A2_matched.py`, `exp_bound_check.py`
* Perturb-seq: `exp_E2_perturb.py`
* Panel selection: `exp_B2_panel.py`
* Audit and certified repair (Table 2, Figure 2e): `exp_V_value.py`,
  `exp_CR_camera.py` (exact matching baseline, all metrics, scGeneFit and
  geneBasis-style panels, threshold and reference sweep), `exp_E2_signsym.py`
  (sign-symmetric witnesses), `exp_C_repair.py` and `exp_C2_cite.py` (CITE-seq
  case study)
* Scale / oracle timing: `exp_S_scale.py`
* Donor-resolved lung validation (H1-H4, validated margin): `exp_H_lung.py`,
  `exp_H6.py`, `exp_H7.py`
* Recovery / sample-complexity / synthetic theorem checks: `exp_F_synthetic.py`
* Non-biological instantiation (diagnostic test design): `exp_general.py`
