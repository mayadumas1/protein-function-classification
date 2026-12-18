# protein-function-classification
# Protein Classification

This repository contains my work on classifying proteins by family using features
derived from their amino acid sequences.The current notebook presents one of
the models I evaluated for a protein classification contest.

Repository Contents
1. Final Protein Classification — Jupyter Notebook
This notebook contains the final machine learning pipeline developed for the protein classification competition in Computational Drug Discovery (EN.605.656) at Johns Hopkins University. It documents sequence-based and physicochemical feature extraction, conserved motif identification, feature selection, feature-specific scaling, model optimization, and performance evaluation.

The final model utilizes a hard voting ensemble consisting of logistic regression, XGBoost, and SVM, achieving 89.47% accuracy, 90.82% F1 score, 93.68% precision, and 88.88% recall on the competition test dataset.

2. Computational Drug Discovery — Final Presentation
This presentation extends the protein classification project into a proposed computational drug discovery workflow. It details the rationale for selecting anaplastic lymphoma kinase (ALK) through evidence-based druggability assessment using ChEMBL, structural analysis using UCSF ChimeraX, and the selection of GNINA for AI-enhanced molecular docking.

The presentation outlines a comprehensive resistance-aware drug discovery strategy encompassing target preparation, virtual screening, QSAR modeling, molecular dynamics simulations, binding free energy estimation, ADMET prediction, and experimental validation. It also addresses computational limitations, regulatory considerations, responsible AI use, drug repurposing, and equitable access to therapeutics.

The presentation distinguishes completed classification and structural analyses from proposed downstream drug discovery activities.
