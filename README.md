# Mood Map: Song Mood & Vibe Classifier
Machine Learning Course Project. Predicts the mood quadrant (Happy, Calm, Tense, Sad) of a song from Spotify audio features.

**Authors:** [Student name(Amna Tajamal & Amna Tajamal) ]

## Folder contents
- `Code/ML_Project.ipynb` - full workflow (EDA, preprocessing, models, tuning, evaluation, interpretation)
- `Code/requirements.txt` - Python libraries
- `Report/ML_Project_Report.pdf` - IEEE-style report
- `Presentation/ML_Project_Presentation.pptx` - slides
- `Dataset/Dataset_Information.txt` - dataset description and source
- `Links.txt` - dataset and presentation links

## Dataset
Spotify Tracks Dataset (Kaggle, maharshipandya): https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset
The dataset is not included. Download it from Kaggle and save it as `dataset.xlsx` (the notebook reads Excel; if you keep the CSV, change `pd.read_excel` to `pd.read_csv`). Place it in the notebook folder, `Dataset/` or `data/`, or set the `ML_DATA_PATH` environment variable.

## How to run
1. `pip install -r requirements.txt`
2. Place the dataset as described above.
3. Open `ML_Project.ipynb` and run all cells from top to bottom (tuning and Random Forest take a few minutes).
Figures and CSV results are saved to `results/`.

## Method summary
- Cleaning: 114,000 -> 81,142 unique songs
- Target: mood from valence and energy; both excluded from inputs to avoid leakage
- Split: 70/30 stratified, `random_state=42`; preprocessing (capping, scaling, one-hot) inside a Pipeline, fitted on training data only
- Models: majority baseline, Logistic Regression, Decision Tree, Random Forest, k-NN, Naive Bayes, Histogram Gradient Boosting
- Tuning: grid / randomised search, 3-fold CV, macro-F1
- Metrics: accuracy, balanced accuracy, macro precision/recall/specificity/F1, ROC-AUC, PR-AUC

## Main results (test set)
| Model | Accuracy | Macro-F1 | ROC-AUC |
|---|---|---|---|
| Baseline | 0.364 | 0.133 | 0.500 |
| Logistic Regression | 0.624 | 0.601 | 0.864 |
| Decision Tree | 0.605 | 0.582 | 0.851 |
| **Random Forest** | **0.683** | **0.651** | 0.890 |
| k-NN | 0.646 | 0.591 | 0.852 |
| Naive Bayes | 0.557 | 0.499 | 0.805 |
| Gradient Boosting | 0.673 | 0.648 | 0.892 |

Most important features: loudness, danceability, acousticness.

## Environment used
Python 3.13, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1. Random seed 42.
