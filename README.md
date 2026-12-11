cat > README.md << 'EOF'
# Final Project 10 · Where Does the Protein Go? E. coli Localization with Extra-Trees

**Student:** YOUR NAME · **Course:** CAP 4620 Artificial Intelligence, FAMU · **Ran on:** National Research Platform (NRP) JupyterHub

## Problem
(2-3 sentences: what is predicted, for whom, and why it matters)

## Dataset
Ecoli, UCI Machine Learning Repository - K. Nakai, Institute of Molecular and Cellular Biology, Osaka University. CSV mirror: Jason Brownlee's `Datasets` repository on GitHub.

## Method
Extra-trees ensemble in a scikit-learn pipeline (median imputation), stratified 5-fold cross-validation,
`min_samples_leaf` tuned with a validation curve, final evaluation on a held-out 25% test set.

## Results
(paste the table printed by the last code cell of the notebook)

## Key figures
![Learning curve](figures/fig06_learning_curve.png)
![Validation curve](figures/fig07_validation_curve.png)
![Confusion matrix](figures/fig08_confusion_matrix.png)
![ROC curve](figures/fig10_roc_curve.png)

## Technical insights
1.
2.
3.

## Limitations and next steps

## How to reproduce
Open `Project_10_ecoli_protein_localization.ipynb` on NRP JupyterHub and run all cells (Kernel → Restart & Run All).
