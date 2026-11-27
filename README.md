# Identifying neutrons and photons from detector measurements

A photon is a particle of light. A neutron is one of the particles found in an atomic nucleus. Both are electrically neutral, so neither leaves a direct track in a conventional tracking detector. Their interactions with detector material can still leave different patterns of energy deposits. Distinguishing those patterns helps physicists reconstruct which particles a scattering event produced. [How particle detectors work](https://home.cern/science/experiments/how-detector-works/)

This project asks how much of that distinction can be recovered from just two measurements per event. Using an energy measurement (`E1`) and the number of detector hits (`NrHits`), a k-nearest neighbors (kNN) classifier correctly identified **95.1% of test events**.

Scatter plots and correlations helped narrow down which measurements to test together. The notebook then compares two ways of identifying particles. **kNN** predicts an event’s label from the labels of similar events. **K-means** groups events by similarity alone, which lets us ask whether the groups it finds correspond to neutrons and photons. [Open the analysis notebook](./Machine-Learning-Phyiscs.ipynb)

## Results

| Detector features | kNN test accuracy (29 neighbors) | k-means cluster agreement |
| --- | ---: | ---: |
| `E1` and `NrHits` | 95.1% | 78.6% |
| `E1` and `Ph` | 92.0% | 81.8% |

**Feature choice mattered.** At 29 neighbors, pairing energy with hit count gave kNN a **3.1 percentage point** advantage over pairing energy with `Ph`. The notebook also varied the neighbor count. Test accuracy with hit count stayed near 95% over much of that range, while accuracy with `Ph` peaked near 93% and then declined. For k-means, the clusters formed with `E1` and `Ph` matched the known particle types more often.

**How to read the scores.** The analysis used every second event and a fixed, roughly 50/50 train–test split. That split also guided the choice of neighbor count, so the kNN scores describe this particular evaluation. The k-means percentages measure agreement between cluster assignments and known particle labels across all events used to fit the clusters.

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
