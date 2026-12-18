# Protein classification project | Methods and rationale
Maya Dumas · Started December 2, 2026

## Current evidence
An earlier run reached approximately 85% held-out accuracy on the ten-class protein classification task. The exact model, split, and feature set for that score still need to be matched to the notebook before citing it. No individual refinement below has a verified performance gain recorded yet.

| Method and status | Reason for the choice | Evidence to keep for the report |
|---|---|---|
| Physicochemical descriptors and sequence n-grams — explored | Descriptors summarize properties of the whole protein. Frequencies of adjacent amino acids capture local order that overall composition loses. | Compare descriptors alone, n-grams alone, and both together on the same folds. |
| Reduced-alphabet pairs and triplets — explored | Grouping residues into five categories gives 25 possible pairs and 125 triplets. This reduces the number of features for a relatively small dataset, but different sequences can receive the same encoding. | Record the residue mapping, count or frequency convention, and performance relative to the full alphabet. |
| Exact DFG motif — proposed after observing it in the data | Your stated aim was to improve recognition of the Ser/Thr kinase class. Reading DFG from the original sequence preserves the exact triplet lost during alphabet reduction. Its presence in the dataset alone does not establish that it separates Ser/Thr kinases from receptor tyrosine kinases. | Compare motif prevalence by class in training data. Compare the same classifier with and without the feature and record changes in Ser/Thr recall, precision, and confusion with receptor tyrosine kinases. |
| Feature selection — SelectKBest with chi-square and k = 100 discussed in earlier work | Rank nonnegative features by association with class to reduce the number of inputs. | Record which columns were eligible and fit the selector within each training fold. Chi-square needs nonnegative inputs, so record its position relative to scaling. |
| Z-score standardization — considered for evaluation data | Distance-based methods such as KNN can give larger-scale features disproportionate influence. Using the training mean and standard deviation keeps evaluation measurements on the scale the model learned. | Record the estimator, columns scaled, and whether the fitted scaler was reused for validation and test sequences. |
| Stratified cross-validation and class-level metrics — discussed | Class sizes vary, from 15 aquaporins to 144 GPCRs in the reported dataset. Stratification helps retain class representation across folds. Macro F1 gives each class equal weight, while per-class recall shows how many members of that class were recovered. | Record split seed, fold count, class support, macro F1, and confusion matrix alongside accuracy. |
| RandomizedSearchCV — considered | Sample multiple hyperparameter combinations to compare candidate settings within a defined search budget. | Record which estimator was tuned, search space, number of draws, and scoring metric if run. |
| Matching features between training and evaluation — design principle | A trained model requires the same feature meanings, column order, and transformations for new sequences. For example, raw DFG count and length-normalized DFG frequency represent different quantities. | Preserve the feature-building function and fitted preprocessing pipeline. Record the exact definition chosen for each motif feature. |

## Sources for the final write-up
- Iqbal et al. (2014). Efficient Feature Selection and Classification of Protein Sequence Data in Bioinformatics. Supports the use of n-gram descriptors and statistical feature selection. https://pmc.ncbi.nlm.nih.gov/articles/PMC4089199/
- Scikit-learn developers. Common pitfalls and recommended practices. Supports consistent preprocessing and fitting transformations and feature selection on training data. https://scikit-learn.org/stable/common_pitfalls.html

## Next experiment entry
Date • question • baseline • single change or group of changes • reason chosen • split and metric • baseline and new scores • keep or discard and why.

## Logistic regression baseline before additional motifs and hydropathy
Source: user-supplied confusion matrix, December 2, 2026. Rows are true labels. The model classified 112 of 137 proteins correctly (81.8%). Channel had the most misses (7/32), while aquaporin had the lowest recall (1/4).
- Channel versus protease had four errors across the two directions: three channels predicted as proteases and one protease predicted as a channel.
- Ser/Thr recall was 6/11 (54.5%). Two were called proteases and one each was called ATPase, channel, and RTK. No RTK was called Ser/Thr. Protease was the most frequent wrong prediction overall (8 false positives).
- Two aquaporins were called GPCR and one was called protease. Only four aquaporins were evaluated.
- Rationale for feature comparisons: test whether exact motifs help recover Ser/Thr and aquaporin examples and whether hydropathy improves discrimination among the observed class pairs. Compare baseline, motifs alone, hydropathy alone, and both with logistic regression on the same training folds. The tuned SVM is a separate model comparison.

## Implemented exact motif counts
The notebook counts NPA, DRY, HRD, DFG, and VAIK directly in CleanSequence using str.count. The first four are trigrams and VAIK is a four-residue feature. The rationale is to preserve exact sequence patterns alongside reduced n-grams. Predictive effects of individual motifs remain unmeasured. A pre-existing DFG column was observed; its encoding needs verification before comparing it with DFG_Count.

## Added 20 exact dipeptide and tripeptide presence features | December 2, 2026
Question: Do exact sequence patterns add predictive value to the existing logistic regression feature set? The comparison used pooled out-of-fold predictions on 544 training proteins, with the same five stratified folds for both models. The expanded pipeline ranked binary pattern presence by chi-square within each training fold and kept 20 patterns among those present in at least three training proteins.

| Class | Proteins | Baseline F1 (%) | Expanded F1 (%) | F1 change (pp, as reported) |
|---|---:|---:|---:|---:|
| Ser/Thr | 38 | 77.6 | 79.4 | +1.8 |
| ATPase | 50 | 93.2 | 94.1 | +0.9 |
| RTK | 49 | 88.7 | 89.5 | +0.8 |
| GPCR | 116 | 90.4 | 90.8 | +0.4 |
| Aquaporin | 11 | 95.2 | 95.2 | 0.0 |
| Integrin | 19 | 97.3 | 97.3 | 0.0 |
| MHC | 38 | 94.4 | 94.4 | 0.0 |
| Phosphatase | 46 | 74.7 | 74.7 | 0.0 |
| Protease | 67 | 65.2 | 64.6 | −0.5 |
| Channel | 110 | 76.8 | 75.5 | −1.3 |

Macro F1 increased by 0.2 percentage points. The Ser/Thr recall increase (+2.6 pp) corresponds to one more correct prediction; protease recall (−1.5 pp) corresponds to one fewer. Other classes had equal recall across models, yielding equal pooled accuracy. Channel precision fell by 2.2 pp. Fold-level consistency has not been measured here. Suggested decision for overall classification: retain the existing feature set pending additional evidence. Final model choice remains open.

## Five motif counts across four classifiers, before tuning
Maya reported that Extra Trees showed the largest gain in mean five-fold macro F1 after adding the NPA, DRY, HRD, DFG, and VAIK counts. The comparison included logistic regression, SVM, random forest, and Extra Trees on the same folds. Maya reported that logistic regression achieved the highest mean macro F1 with motifs, improving by about one percentage point over its own score without motifs. The exact absolute scores and Extra Trees gain are pending. This result supports carrying Extra Trees with motifs forward for tuning. It is separate from the experiment with 20 automatically selected n-grams.

## Logistic regression feature selection grid search
A five-fold grid search jointly varied the ANOVA F-test feature count (50, 100, 178, 250, or all 589 predictors) and logistic regression C (0.01, 0.1, 1, 10, 100). Feature selection and standardization were fitted within each training fold. The search tracked accuracy and macro F1 and selected by mean validation accuracy. The displayed refitted pipeline retained 100 of 589 predictors. The winning C, scores, and accuracy difference relative to all features were not visible in the screenshot.

## KNN with exact trigrams
Rationale: test whether adding exact trigrams changes nearest-neighbor classification on the existing protein features. Numeric features were standardized; the expanded pipeline added 20 binary trigram features selected by chi-square within each training fold. Grid search compared 3, 5, 7, and 11 neighbors and uniform versus distance weighting. Both feature sets achieved their highest mean five-fold validation accuracy with 3 distance-weighted neighbors. Existing features: 52.76% accuracy and 59.16% macro F1. With exact trigrams: 53.87% accuracy and 59.83% macro F1. Gains from the displayed values were 1.11 and 0.67 percentage points, respectively. This comparison did not measure the effect of adding KNN to a voting ensemble.

## Sequence-only linear SVM with TF-IDF trigrams
The model used exact amino acid trigrams with sublinear term frequency. A five-fold grid search selected C = 10 and min_df = 2 by mean validation accuracy. At these settings, the unweighted model achieved 85.48% mean CV accuracy and 87.61% mean CV macro F1. With the same settings and five folds, balanced class weights yielded 85.66% mean CV accuracy (+0.18 percentage points) and 88.37% mean CV macro F1 (+0.76 percentage points). Weighting was tested because class sizes vary. These aggregate scores do not identify which classes benefited. The balanced configuration is a candidate for subsequent comparisons.

Pooled out-of-fold per-class results for sequence SVM weighting: channel F1 was 77.59% unweighted and 77.39% balanced (110 proteins). Protease F1 was 72.00% unweighted and 71.43% balanced (67 proteins). Aquaporin F1 rose from 90.00% to 95.24% (11 proteins). These class-level metrics do not identify the destination of errors. Proposed diagnostic: inspect the predicted labels of true channels and proteases, then look for family-specific pore or peptidase domains among the errors before choosing additional sequence features.

## Sequence length alongside TF-IDF trigrams
Tested whether standardized SequenceLength added information about protein size to the balanced trigram SVM. Maya reported no difference in the displayed comparison on the same folds. Exact unrounded differences and channel/protease-specific effects were not reported. Suggested choice: retain the sequence-only model.

## December 7, 2026 | Validation of the three-model hard-voting ensemble

Source: Protein_Classification_Organized.ipynb, sections 3 and 5–8. The notebook contains executed cross-validation results, a manually transcribed holdout table, and code for a competition submission.

**Data split.** The notebook split 681 labeled proteins into 544 training and 137 holdout examples using an 80/20 random split (seed 42). The holdout split did not specify stratification. Within the training set, the notebook defines five shuffled, class-stratified folds (seed 42) for model comparisons. It does not group proteins by sequence similarity or family, so these scores do not establish performance on unseen homology groups.

**Ensemble selection.** The hard vote combined logistic regression, an RBF SVM, and XGBoost. It reused the selected logistic regression and SVM settings and cloned the best estimator from the XGBoost randomized search. Five preprocessing strategies were compared on the training folds. The best mean validation accuracy came from robust scaling of molecular weight and sequence length and min–max scaling of the remaining predictors for logistic regression and SVM. The XGBoost member was cloned separately. The scaling and feature-selection steps were fitted within the respective model pipelines.

| Configuration and evaluation | Accuracy | Macro F1 | Evidence |
|---|---:|---:|---|
| Size-robust hard vote, five-fold training-set CV | 88.04% | 89.18% | Executed output in section 6. Mean training accuracy was 100%, the training–validation gap was 11.96 percentage points, and the fold accuracy SD was 3.75 percentage points. |
| Mixed-scaling hard vote, same training-set CV | 86.39% | 87.55% | Executed output in the same comparison. |
| Mixed-scaling hard vote, labeled holdout | 81.75% | 82.35% | Section 7 transcribes a later screenshot. Channel precision was 73.33% and recall was 68.75%. The underlying holdout comparison and predictions are not saved as executed output in this notebook. |

**Interpretation.** The 88.04% accuracy is an internal model-selection score: the training data were used for hyperparameter tuning and for choosing among scaling strategies, without a separate outer CV loop. The notebook does not document a labeled holdout score for the selected size-robust ensemble. Its confusion-matrix code requests out-of-fold predictions on the training set. The final cell specifies refitting on all labeled proteins and predicting the unlabeled competition set; it has no saved output or ground-truth score. The earlier approximately 85% held-out accuracy in this log still cannot be attributed to a specific run from this notebook.
