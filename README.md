# FIFA 23 Bias & Fairness Analysis (Male Players)

This repository contains the materials for a semester project analyzing the FIFA 23 male players dataset to understand how player attributes predict the in-game **Overall** rating, and whether models replicate bias related to **nationality** and **league**.

## Project Description (verbatim)
We analyse the FIFA 23 male players dataset to understand how player attributes are used to predict the in-game Overall rating and whether these models replicate existing bias related to nationality and league.

## Contents
- `paper/` — LaTeX (SAGE format), figures, and the final `report.pdf`
- `notebook/` — Jupyter notebook (`.ipynb`) and exported `notebook.pdf`
- `dataset/README.md` — dataset source and how to obtain it (dataset itself not committed)

## Dataset
The dataset file used in this project is **`male_players.csv`**.  
See `dataset/README.md` for the source link and download instructions.

## Methods Overview
- Predictive modelling of FIFA “Overall” rating using multiple ML models
- Fairness evaluation across **nationality** and **league** groups using:
  - Demographic Parity (DP)
  - Equal Opportunity (TPR-based)
  - Disparate Impact Ratio (DIR)
- Explainable AI analysis using SHAP to understand feature influence and proxy effects

## Reproducibility
1. Download the dataset as described in `dataset/README.md`
2. Place `male_players.csv` in a local data folder (do not commit to Git)
3. Run the notebook in `notebook/` to reproduce preprocessing, modelling, evaluation, and plots

## Notes
- The dataset is not included in this repository to avoid licensing and size issues. Only the link and file name are provided.
- If you publish figures, keep the same group definitions (league/nationality bins) used in the notebook to ensure comparability.

## License
- Code: choose a license if required (e.g., MIT)
- Dataset: governed by the original dataset license/terms (see `dataset/README.md`)
