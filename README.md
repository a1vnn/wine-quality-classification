# White Vinho Verde wine quality - good-wine classification (CMP6202)

Binary classification: is a white wine "good" (sensory quality >= 7) based on 11 physicochemical measurements?

## Data
`data/winequality-white.csv` (4,898 rows) from the UCI Machine Learning Repository, Wine Quality dataset.
Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009) 'Modeling wine preferences by data mining
from physicochemical properties', Decision Support Systems, 47(4), pp. 547-553.
Licence: <!-- TODO: state the exact licence from the UCI dataset page -->

## How to run
1. `pip install -r requirements.txt`
2. Run `01_eda.ipynb` top to bottom (cleans duplicates, creates the stratified train/test split, saves figures).
3. Run `02_modelling.ipynb` top to bottom (cross-validation, tuning, final test evaluation, RQ3 experiment).
Run both from this folder so the relative `data/`, `figures/` and `results/` paths work. `random_state=42` is used throughout.

## Structure
- `01_eda.ipynb` - cleaning, target definition, split, EDA (training set only)
- `02_modelling.ipynb` - models, tuning, evaluation
- `data/` - raw files and generated train/test splits
- `figures/`, `results/` - generated outputs

Licence: Creative Commons Attribution 4.0 International (CC BY 4.0), as stated on the UCI Machine Learning Repository page. This permits sharing and adaptation, including for academic use, with appropriate credit to the creators (Cortez et al., 2009).
