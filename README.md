# Predicting Second-Half Pace Collapse in Marathons (CS 441 Final Project)

Predicts at the 20K mark whether a marathon runner will slow down by 25% or more
from 30K to the finish, compared with their first 20K pace.

- `Final_Project.ipynb`: full pipeline (data loading, features, models, evaluation, figures, demo)
- `data/chicago2026_test_anonymized.csv`: test set, 386 Chicago Marathon 2026 runners collected by hand
  from the official results site (random bib sample). Split times, age group, gender and race status only;
  no names, bibs or cities.
- `data/frozen_config.json`: collapse threshold, fixed on training data before testing
- `data/*_results*.csv`, `data/*_chicago.csv`: result tables used in the report
- `figures/`: report figures

Training data: Boston Marathon 2015-2017 results (Kaggle: rojour/boston-results). Not re-posted here;
download it from Kaggle and place `archive.zip` in the project folder to rerun the notebook.
