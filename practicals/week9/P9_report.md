### Datasets and Approaches
In this experiment,a 2-layer Graph Convolutional Network was pre-trined on the PROTEINS dataset, which consists of 1113 protein graphs with 3 node features and a binary label (protein is an enzyme or not). The pre-trained encoder reached a val macro-F1 of 0.701. Then this encoder was transferred to ENZYMES dataset, which has 600 graphs with the exact same 3 node features, containing 6 enzyme classes (split is 420/90/90). Three approaches were compared: training from scratch (17798 trainable parameters), frozen transfer where only the linear classifier head was updated (774 trainable parameters), and fine-tuned transfer where all 17798 parameters were updated.

### Comparison of Results
| model | best_epoch | total_parameters | trainable_parameters | val_accuracy | val_macro_precision | val_macro_recall | val_macro_f1 | test_accuracy | test_macro_precision | test_macro_recall | test_macro_f1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| from scratch | 30 | 17798 | 17798 | 0.222 | 0.270 | 0.222 | 0.220 | 0.178 | 0.150 | 0.178 | 0.153 |
| frozen transfer | 15 | 17798 | 774 | 0.200 | 0.197 | 0.200 | 0.174 | 0.211 | 0.188 | 0.211 | 0.181 |
| fine-tuned transfer | 25 | 17798 | 17798 | 0.211 | 0.359 | 0.211 | 0.211 | 0.156 | 0.155 | 0.156 | 0.140 |

![alt text](image.png)

On the validation set, training from scratch performed best, followed closely by fine-tuned transfer, while frozen transfer remained behind. However, the situation flipped on held-out test set. Frozen transfer generalized best, achieving 0.211 test accuracy, 0.188 macro-precision, 0.211 macro-recall, and 0.181 macro-F1. Training from scratch dropped to 0.178 accuracy, 0.150 macro-precision, 0.178 macro-recall, and 0.153 macro-F1, while fine-tuned transfer fell to 0.156 accuracy, 0.155 macro-precision, 0.156 macro-recall, and 0.140 macro-F1. Across all three models, the six-class test confusion matrices showed a heavy bias toward predicting Class 5 and zero true positives for Classes 0 and 3.

### Discussion
**1. Did transfer improve over random initialization?**

Only when the encoder was kept frozen, and even then, the gain was moderate. Training from scratch looked slightly better on the validation, but frozen transfer was the only model to beat the baseline on the unseen test set. Both transfer models also converged faster than training from scratch - they reached their best scores at epochs 15 and 25 instead of 30.

**2. Did freezing the encoder work as well as fine-tuning it?**

Freezing the encoder worked better than fine-tuning it on the test set. Because the training set only has 420 graphs, updating all 17,798 parameters during fine-tuning likely caused the model to overfit training and validation data. Keeping the pre-trained encoder frozen limited learning to the 774 parameters in the final layer, providing some regularization that preserved useful representations from PROTEINS and added new knowledge from ENZYMES.

**3. Which ENZYMES classes are confused most often?**

All three models struggled with the same classes: a lot of FPs in class 5, while completely missing TPs in classes 0 and 3. As a result, class 3 vs Class 5 (11 to 14 errors) and class 1 vs class 5 (9 to 11 errors) were consistently among the most confused pairs. Classes 3, 4, and 5 also heavily overlapped with one another in every run.

**4. Are the PROTEINS and ENZYMES tasks sufficiently related for transfer to be useful?**

They share the same structural blocks (both represent proteins using secondary structure with 3-dimensional features). But PROTEINS implies broader task - binary clssification that separates enzymes from non-enzymes, which obviousely encourages model to group all enzymes together regardless reaction they catalize or the substrate they use. ENZYMES requires separating those enzymes into six finer sub-families, so the pre-trained features may not be detailed enough on their own to separate the six classes well. That partially exaplines unsignificant gain compared to baseline.

**5. Could the result be explained by the small dataset size or by class imbalance?**

Small dataset is probably a major factor, because class imbalance is either insignificant or absent at all. ENZYMES is ideally balanced - 100 graphs per class overall and 15 per class in the test set, so the bias toward predicting difficult classes comes not from unbalanced labels. On the other hand, having only 420 training graphs with quite simple nodes and 17798 parameters makes the model prone to overfitting, which deteriorates the ability to generalize and predict classes accurately on held-out sets as well.

**6. What would change if the source and target node-feature dimensions were different?**

If the feature sizes do not match, we can not load the first layer's weights because its weight matrix depends on the input dimension. To handle this, we would either need add a intermediate layer/model before the input to map the target features into the source featurs to bring both model parts 'on the same page', or re-trin model from scratch .