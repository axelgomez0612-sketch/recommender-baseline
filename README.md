# Movie Recommender Baseline

Item-based collaborative filtering movie recommendation system built with Python and cosine similarity.

## Tech Stack
-Python 3.14.11
-Pandas, NumPy, Scikit-learn
-Jupyter Notebook

## Methodology & Results
-**Dataset:** MovieLens (9,742 movies and 100,836 ratings)
-**Validation:** 80/20 train-test split (`train_test_split`, `random_state-42`)
-**Baseline RMSE (unfiltered):** `0.09202`
-**Filtered RMSE (movies with >= 20 ratings, 1,297 movies):** `0,8931`

Filtering out low-frequency item reduced noise from sparse ratings and improved prediction accuracy

## Local Setup 

1. Create and activate the virtual enviroment:
`python -m venv venv`
`.\venv\Scripts\activate`

2. Inatall dependencies:
`pip install -r requirements.txt`

3. Run `baseline.ipynb`