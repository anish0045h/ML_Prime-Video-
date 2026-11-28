# Prime Video Content Analysis and IMDb Score Prediction

A machine learning capstone project on an OTT (Amazon Prime Video) dataset. It combines two related datasets, explores how content attributes relate to audience ratings, and trains a model to predict IMDb scores.

## What the notebook covers

1. **Data loading and merging**: `titles.csv` (content metadata) and `credits.csv` (cast and crew) are loaded and joined.
2. **Cleaning and wrangling**: missing values (for example `age_certification` filled with "Unknown"), duplicates, and outlier capping with the IQR method.
3. **Exploratory analysis**: charts on release trends over time, IMDb score distribution, genre mix, and cast size versus rating.
4. **Hypotheses**: TV shows vs movies on IMDb score, single-genre vs multi-genre content, and IMDb score vs TMDB popularity.
5. **Feature engineering**: one-hot encoding for categorical fields, multi-label binarisation for list-type fields, text preprocessing, scaling, and a train/test split.
6. **Modelling**: Random Forest regression to predict IMDb score, tuned with `GridSearchCV` and evaluated with R², MAE and RMSE.

## Files

| File | Description |
|------|-------------|
| `Copy_of_Sample_ML_Submission_Template.ipynb` | The full analysis and model (opens in Google Colab). |

## Run it

1. Open the notebook in Colab using the badge at the top of the notebook, or run it locally with Jupyter.
2. Upload `titles.csv.zip` and `credits.csv.zip` (the Amazon Prime titles and credits datasets) to your Google Drive, or change the two `read_csv` paths in the data-loading cell. The datasets are not stored in this repository.
3. Run all cells from top to bottom.

## Tech stack

Python, pandas, NumPy, matplotlib, seaborn, NLTK, scikit-learn.

## Author

Anish Hegde
