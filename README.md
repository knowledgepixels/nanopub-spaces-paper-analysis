# Spaces paper: analysis and supplement

Supplemental material for the paper on Spaces, a model for community structures that are published as nanopublications. It contains the scripts and queries of the evaluation, the snapshots of the public network that the numbers come from, the input and the results of the replay experiment, the figure data, and a document with further details.

## Contents

- **`supplement.md`**: details of the evaluation that the paper gives only in summary (Sections S1 to S4), and the rules as definitions with the longer versions of the proofs (Section S5).
- **`analysis/`**: the scripts and the data.
  - `fetch_snapshot.py`: queries the `spaces` repository of one Nanopub Query instance and writes the results to `analysis/data/<date>/`, together with the instance's version, load counter and checksum (`instance.json`).
  - `export_experiment_input.sh`: exports everything the authority resolver reads (extracted records, their load data, the trust state, the introductions) and the state it derived, to `data/<date>/experiment/`. This is the input of the replay experiment and of `analyze_snapshot.py`.
  - `fetch_layers.py`: fetches the views, view displays, templates, queries, and retractions from the `full` repository, to `data/<date>/layers/`.
  - `analyze_snapshot.py <folder> [agent IRI ...]`: the numbers of Sections 6.1, 6.3 and 6.4 (`analysis-results.json`, `analysis-report.md`, `spaces.csv`, `funnel-unrecognized.csv`, `growth.csv`). Agent IRIs given after the folder are treated as one group, for which the admin shares are reported.
  - `analyze_layers.py <folder>`: the numbers of Section 6.2 (`layers-results.json`, `layers-report.md`). Run it after `analyze_snapshot.py`, as it reads `spaces.csv`.
  - `make_growth_figure.py <folder>`: draws `figures/growth.svg`.
  - `compare_instances.py`: fetches the state graph of several instances and compares them triple by triple, to `data/<date>/instances-<time>/`.
  - `figures/`: the growth figure of Section 6.4.
  - `data/`: the fetched snapshots, one folder per date.

## Data

- **`analysis/data/2026-12-17/`**: the snapshot behind the numbers of Section 6, taken from an instance that runs Nanopub Query 1.33.1. `analysis-report.md` and `layers-report.md` list every number, `instances-1551/` holds the comparison of the instances, and `experiment/` holds the input of the replay experiment and its results. `experiment/results/README.md` describes all runs.
- **`analysis/data/2026-12-15/`** and **`analysis/data/2026-12-14/experiment/`**: an earlier snapshot and earlier runs of the replay experiment under versions 1.31.1 and 1.31.2, which the supplement refers to for two defects that were found and fixed. The reports in these folders were written by the scripts as they were at that time.

The replay harness itself, `ResolverReplayExperimentTest`, is part of the Nanopub Query source code.

## Reproducing the numbers

The scripts need Python 3 and read public endpoints only. The state of the live network keeps changing, so the numbers of the paper are reproduced from the stored snapshot:

```
python3 analysis/analyze_snapshot.py analysis/data/2026-12-17
python3 analysis/analyze_layers.py analysis/data/2026-12-17
python3 analysis/make_growth_figure.py analysis/data/2026-12-17
```

For current values, take a new snapshot first:

```
python3 analysis/fetch_snapshot.py
analysis/export_experiment_input.sh
python3 analysis/fetch_layers.py
```
