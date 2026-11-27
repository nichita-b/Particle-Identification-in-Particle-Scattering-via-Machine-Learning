# Identifying neutrons and photons from detector measurements

How well can two detector measurements distinguish a neutron from a photon? This physics project compares supervised k-nearest neighbors (kNN) with unsupervised k-means clustering. In the recorded run, kNN correctly classified **95.1%** of test events using the energy feature `E1` and the number of detector hits (`NrHits`).

[Open the analysis notebook](./Machine-Learning-Phyiscs.ipynb) to explore the feature distributions, decision boundaries, and cluster assignments.

## Results

| Detector features | kNN test accuracy (29 neighbors) | k-means cluster agreement |
| --- | ---: | ---: |
| `E1` and `NrHits` | 95.1% | 78.6% |
| `E1` and `Ph` | 92.0% | 81.8% |

Pairing `E1` with hit count improved kNN test accuracy by **3.1 percentage points** compared with pairing it with `Ph`. The analysis used every second event and a fixed, roughly 50/50 train–test split. The same split guided the choice of neighbor count, so these figures describe performance on that split. The k-means column measures agreement between cluster IDs and particle labels across all events used to fit the clusters.

## Running the notebook

Open the notebook on GitHub to read the saved plots and outputs. To rerun it in Jupyter, install the dependencies in a Python environment and start JupyterLab from the repository folder.

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn
jupyter lab
```

The data-loading cell reads two CSV files from Google Drive and requires access to both. For current Python environments, make these small updates in a working copy before running the cells in order.

- Import `Image` from `IPython.display` and `StringIO` from Python’s `io` module. Remove the legacy `SettingWithCopyWarning` import and its warning filter.
- In `Classify`, replace `train.append(test)` with `pd.concat([train, test])`.

## Disclaimer

Project was done during my time at the University of Groningen in 2021 without the use of generative AI.
