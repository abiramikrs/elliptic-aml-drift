# Catch Me If You Can – AML Term Project

Do anti-money laundering models still work when criminals change their behavior? Testing ML models over time on the Elliptic Bitcoin dataset.

**Team:** Abirami Sivakumar & Bhakti Patel

## Summary of findings
Both supervised models work well on the test steps until time step 43, when a dark market was shut down, and then almost completely stop catching illicit transactions: random forest, the best model (test F1 0.761, PR-AUC 0.795), drops from F1 0.880 on steps 35–42 to 0.021 on steps 43–49, and logistic regression from 0.563 to 0.043. Of the experiments, only retraining before every test step helps after step 43, and only for random forest (F1 0.021 → 0.293), while using local features only or training on recent steps only makes no difference after the shutdown. The isolation forest, our method from outside the syllabus, didn't work: illicit transactions got lower anomaly scores than licit ones, so it ranked them worse than random (PR-AUC 0.036 vs 0.065 for the always-licit baseline). So AML models trained on past criminal behaviour do break when that behaviour changes, and retraining on the new patterns only brings part of the performance back.

| Model | Test F1 | Test PR-AUC | F1 steps 35–42 | F1 steps 43–49 |
| --- | --- | --- | --- | --- |
| Baseline (always licit) | 0.000 | 0.065 | – | – |
| Logistic regression | 0.459 | 0.273 | 0.563 | 0.043 |
| **Random forest** | **0.761** | **0.795** | **0.880** | **0.021** |
| Isolation forest | 0.118 | 0.036 | 0.161 | 0.049 |

All scores are for the illicit class on the test steps (35–49).

## Data
Elliptic Bitcoin Data Set: https://www.kaggle.com/datasets/ellipticco/elliptic-data-set

203,769 Bitcoin transactions over 49 time steps (about two weeks apart), with 165 anonymised features (93 local, 72 aggregated). 46,564 transactions are labelled: 4,545 illicit and 42,019 licit. The rest (77%) have an unknown label.

The raw data isn't included in this repo. Each notebook looks for it in the `data/` folder at the top of the repo, and if it's not there, downloads it from Kaggle with `kagglehub` (`pip install kagglehub`; Kaggle may ask you to sign in the first time). To use a local copy, put these three files in `data/`:
- elliptic_txs_features.csv
- elliptic_txs_classes.csv
- elliptic_txs_edgelist.csv

## Setup
| Part | Steps | Used for |
| --- | --- | --- |
| Train | 1–29 | fitting each setting |
| Validation | 30–34 | picking the setting (best illicit PR-AUC) and the cutoff (best illicit F1) |
| Test | 35–49 | final scores after refitting on steps 1–34: overall, per step, and steps 35–42 vs 43–49 |

Every model goes through the same steps. The test steps are never used to pick a setting or a cutoff.

## Experiments
| Experiment | What changes | Result |
| --- | --- | --- |
| Local features only | 93 local features instead of all 165, re-tuned | helps logistic regression before step 43, no difference for random forest, nothing helps after step 43 |
| Retraining | retrained before every test step on all earlier steps | the only change that helps after step 43: random forest F1 0.021 → 0.293 |
| Recent vs all | trained on steps 20–34 only | worse for logistic regression, no difference for random forest |
| Unknown rows (isolation forest) | fit on all transactions, including the unknown labels | no difference |

## Repo structure
```
README.md
requirements.txt                          Python packages used
notebooks/
  AML_Checkpoint_Elliptic.ipynb           checkpoint: cleaning, plots, time split, baseline, first logistic regression, leakage check
  AML_Isolation_Forest_Elliptic.ipynb     isolation forest (method not covered in class), plus experiments
  AML_Logistic_Regression_Elliptic.ipynb  logistic regression, tuned, plus experiments
  AML_Random_Forest_Elliptic.ipynb        random forest, plus experiments
results/                                  result tables (CSV) saved by the notebooks
  figures/                                plots saved by the notebooks
reports/
  AML_Final_Presentation.pptx             slides
  AML_Project_Checkpoint_Feedback_Response.docx
  AML_Project_Proposal.docx
```

## How to run
Run the notebooks in `notebooks/` from top to bottom, starting with the checkpoint. Each model notebook has a `RUN_TEST` switch in its first cell. With `RUN_TEST = False` only tuning and validation run. With `RUN_TEST = True` the test steps and the experiments run too, and all results and figures are saved.

Install the packages with `pip install -r requirements.txt`.

## Reference
Weber, M., Domeniconi, G., Chen, J., Weidele, D. K. I., Bellei, C., Robinson, T., & Leiserson, C. E. (2019). *Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics.* KDD Workshop on Anomaly Detection in Finance. arXiv:1908.02591.
