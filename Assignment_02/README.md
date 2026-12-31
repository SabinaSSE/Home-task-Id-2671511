# Privacy-Preserving Federated Learning for ECG Arrhythmia Classification

Each simulated hospital trains on its own ECG beats and shares only model weights, which are combined with FedAvg.

## Dataset
[Kaggle ECG Heartbeat Categorization](https://www.kaggle.com/datasets/shayanfazeli/heartbeat), MIT-BIH part: 87,554 training and 21,892 test beats, 187 samples each, 5 classes (N, S, V, F, Q). The beats come segmented, scaled to 0–1 and padded. No missing values were found.

## Setup
- **Clients:** 5, all taking part in every round (C = 1)
- **Splits:** IID (random, equal parts) and Non-IID (Dirichlet, alpha = 0.5)
- **Validation:** 80/20 train/validation split inside each client
- **Model:** 1D-CNN with 3 convolution layers and 2 dense layers (103,493 parameters)
- **Training:** 20 rounds, 1 local epoch, Adam (learning rate 0.001, reset each round), batch size 128
- **Baseline:** centralized training on the pooled training data for 20 epochs

## Results (round 20, test set)

| Metric | Centralized | IID | Non-IID |
|---|---|---|---|
| Accuracy | 0.982 | 0.973 | 0.962 |
| Macro precision | 0.940 | 0.923 | 0.872 |
| Macro recall | 0.864 | 0.808 | 0.804 |
| Macro F1 | 0.898 | 0.855 | 0.829 |
| Weighted precision | 0.981 | 0.972 | 0.962 |
| Weighted recall | 0.982 | 0.973 | 0.962 |
| Weighted F1 | 0.981 | 0.971 | 0.959 |
| ROC-AUC (macro, one-vs-rest) | 0.987 | 0.981 | 0.984 |
| PR-AUC (macro, one-vs-rest) | 0.930 | 0.889 | 0.881 |

### Per-class recall / F1

| Class | Centralized | IID | Non-IID |
|---|---|---|---|
| N | 0.996 / 0.991 | 0.995 / 0.986 | 0.997 / 0.982 |
| S | 0.723 / 0.798 | 0.595 / 0.720 | 0.689 / 0.753 |
| V | 0.941 / 0.952 | 0.910 / 0.921 | 0.653 / 0.786 |
| F | 0.679 / 0.764 | 0.586 / 0.679 | 0.716 / 0.665 |
| Q | 0.982 / 0.985 | 0.953 / 0.971 | 0.966 / 0.960 |

## Plots
![Accuracy](results/Accuracy.png)
![Macro F1](results/Macro%20F1.png)
![Confusion matrix IID](results/cm_IID.png)
![Confusion matrix Non-IID](results/cm_Non-IID.png)

## Discussion
- Centralized training performed best overall. IID came second and Non-IID third on accuracy and macro F1.
- Non-IID converged more slowly and less smoothly. Averaged over rounds 16–20, macro F1 was 0.898 (centralized), 0.854 (IID) and 0.809 (Non-IID).
- The largest Non-IID weakness was class V: recall fell from 0.910 to 0.653, with 338 V beats predicted as normal. A likely reason is that the largest client held very few V beats but had the most weight in FedAvg.
- Non-IID had higher recall than IID on S and F, so it was not worse on every class. For F, its precision was much lower.
- Accuracy alone hides weak minority-class detection, because about 83% of beats are normal.

## Limitations
- The data has no patient IDs, so clients are not real patients or hospitals, and beats from one patient may appear in both training and test data.
- Results come from a single run with one random seed.
- Raw data stays with each client, but no differential privacy or secure aggregation was used, so shared weights could still leak information.
