# Zero-Knowledge Proofs and Oblivious Transfer in Federated Learning

A prototype of federated ECG beat classification with norm-bound proofs on client updates and 1-out-of-5 oblivious transfer.

## Data and model
- [Kaggle ECG Heartbeat Categorization](https://www.kaggle.com/datasets/shayanfazeli/heartbeat), MIT-BIH part: 87,554 training and 21,892 test beats, 5 classes (N, S, V, F, Q)
- Every 4th point of each beat is used (47 features)
- Linear softmax model, 240 parameters, chosen so that proofs run in reasonable time
- 5 Non-IID hospitals (Dirichlet, alpha = 0.5), 80% of each used for training
- 20 rounds, 1 local epoch, batch size 128, Adam (learning rate 0.01)
- Updates are scaled by 64, rounded and clipped to [-128, 127]

## Protocol design
1. **Commitments:** each update value is put in a Pedersen commitment (2048-bit prime p, 256-bit group order q).
2. **Zero-knowledge proof:** the client proves each value is in [-128, 127] (bit proofs) and that the sum of squares is at most B = 500,000 (square proofs and a range proof). Challenges use Fiat-Shamir with SHA-256.
3. **Masking:** accepted clients send weighted updates hidden by pairwise masks that cancel in the sum. The server checks each masked update against the commitments.
4. **Aggregation:** the server sums the masked updates, giving the weighted FedAvg result.
5. **Oblivious transfer:** each hospital fetches the weights for its rarest class with a Diffie-Hellman based 1-out-of-5 OT.

## Threat tested
A sixth, malicious client claims an average data size and sends 127 for every class F parameter (squared norm 774,192).
An earlier random-noise attack is also in the notebook. It had little effect on the scores, so the targeted attack is reported here.

## Results (round 20, test set)

| Metric | Plain, no attack | Plain, attacked | ZKP, attacked | ZKP+OT, attacked |
|---|---|---|---|---|
| Accuracy | 0.8809 | 0.8073 | 0.8809 | 0.8809 |
| Macro precision | 0.5770 | 0.5143 | 0.5770 | 0.5770 |
| Macro recall | 0.3707 | 0.4280 | 0.3707 | 0.3707 |
| Macro F1 | 0.3894 | 0.3565 | 0.3894 | 0.3894 |
| Weighted precision | 0.8442 | 0.8564 | 0.8442 | 0.8442 |
| Weighted recall | 0.8809 | 0.8073 | 0.8809 | 0.8809 |
| Weighted F1 | 0.8373 | 0.8069 | 0.8373 | 0.8373 |

| Overhead and security | Result |
|---|---|
| Proof generation, per client per round | about 4.3 s |
| Verification, per client per round | about 4.3 s |
| OT time per transfer | about 0.009 s |
| OT data | 3,456 bytes per transfer, 345,600 bytes over 100 transfers |
| Malicious updates rejected | 20 of 20 |
| Honest updates rejected | 0 of 100 |

![Accuracy](results/accuracy.png)
![Macro F1](results/macro_f1.png)
![Confusion matrix](results/confusion_matrix.png)

## Discussion
- The proof check removed the attacker every round, so the protected runs match the clean run.
- The attack lowered accuracy and macro F1. Macro recall rose, because the model was pushed towards a rare class.
- The model is weak on minority classes. It correctly found only 3 of 1,448 V beats and 12 of 556 S beats. These results are not suitable for medical use.
- OT does not change the scores because it delivers the same weights.

## Security assumptions and limitations
- The ZKP only limits the size of an update. A harmful update within the limit would pass.
- B was set after seeing the largest honest norm (275,591) in a clean run.
- Client data sizes are claimed, not verified.
- Proofs are not bound to a client ID or round number, so they could be replayed.
- Masks are generated centrally in this simulation. A real system needs pairwise key agreement and dropout handling.
- OT assumes parties follow the protocol. It is a demonstration: the hospital still receives the other model slices normally.
- All parties run in one notebook, and this code has not been security audited.

## Reproduction
1. Open `Assignment_03.ipynb` in Google Colab.
2. Run `!pip install gmpy2`.
3. Choose Runtime, then Run all. The two proof runs take about 20 minutes each.
4. Plots and `metrics.csv` are saved in `results/`.
