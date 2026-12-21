# CHEMBL2528 (Mouse BChE) QSAR Report

## Dataset
The dataset comes from `chembl_homework_chembl2528_ic50_raw.csv` for target `CHEMBL2528` (mouse butyrylcholinesterase, BChE) and starts out with 164 raw IC50 observations across 152 unique molecule IDs and 12 assays.

## Cleaning, Standardization & Aggregation
To clean things up, I only kept exact measurements (`standard_relation == "="`) in `nM` with positive values and non-null IDs and SMILES, which dropped 12 rows and left 152 (no exact duplicates found). For standardization, I ran each molecule through RDKit to keep the largest fragment by heavy atom count, normalize, reionize, and uncharge it before converting IC50 values to pIC50 (`9 - log10(IC50 in nM)`).

After that, I aggregated repeated measurements by `standardized_smiles` using the median pIC50 so the exact same structure wouldn't leak across train and test later on. That left 139 unique standardized molecules (11 of which had repeat measurements), with pIC50 values ranging from 3.362 to 8.745 (median 6.149, mean 6.255, std 0.916).

## Molecular Representations
* **Physicochemical / Lipinski descriptors (`Descriptors`, `Lipinski`):** Calculated a set of standard RDKit/Lipinski descriptors like size, lipophilicity, polarity. These representation can serve as a simple, numeric summary of each compound properties.
* **Molecular fingerprints (`rdFingerprintGenerator`):** generated Morgan fingerprints to encode local chemical substructures as a vector. This lets the models pick specific structural motifs.

## Scaffold-Aware Split
To avoid overly optimistic results from near-identical compounds ending up in both sets, I grouped the molecules by their Murcko scaffold (`MurckoScaffold`) and split them with `GroupShuffleSplit`. So, every scaffold only appears in either train or test and forces the models to generalize to new chemical backbones.

## Model Results

I first compared the models using three-fold cross-validation on the training
portion of a **random split**: 111 molecules for training and 28 held out for
testing. The table shows the mean validation scores across the folds, not
held-out test scores. Lower RMSE and MAE are better; higher R² is better.

| Model / representation | CV RMSE (mean ± std) | CV MAE | CV R² |
|---|---:|---:|---:|
| Random forest / Morgan fingerprints | 0.638 ± 0.123 | 0.482 | 0.470 |
| Random forest / descriptors | 0.704 ± 0.029 | 0.502 | 0.377 |
| Ridge / descriptors | 0.723 ± 0.041 | 0.535 | 0.334 |
| Mean baseline (`DummyRegressor`) | 0.917 ± 0.110 | 0.744 | -0.031 |

All three trained models improved on the mean baseline. The random forest with
Morgan fingerprints had the lowest mean CV RMSE and was selected for testing.
Using descriptors, the random forest performed slightly better than Ridge,
although the dataset is not large.

Only the selected model was evaluated on the held-out random test set; the
notebook did not report test-set scores for the other candidates.

| Selected model: RF / Morgan | Test molecules | RMSE | MAE | R² | Spearman |
|---|---:|---:|---:|---:|---:|
| Random split | 28 | 0.629 | 0.287 | 0.502 | 0.833 |
| Scaffold split | 22 | 0.796 | 0.500 | 0.477 | 0.736 |

The scaffold split gave higher errors, suggesting that unfamiliar scaffolds
could be harder to predict, but, on the other hang, give better understanding of model's ability to generalize.

Overall, the random forest with Morgan fingerprints performed best and clearly beat the mean baseline on the random split. Its errors went up on the scaffold split, showing that unfamiliar scaffolds are harder to predict than similar compounds.