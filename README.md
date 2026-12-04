# Amazon Recommendation System

> Case study from the MIT IDSS Data Science & Machine Learning program.

A product recommendation system built on the **Amazon product-reviews dataset** (electronics
ratings). The project builds and compares four recommendation approaches and evaluates them
on ranking quality and rating-prediction accuracy.

## Models

- **Rank-based** — popularity recommendations using average rating with a minimum-interaction threshold.
- **User-user collaborative filtering** — similarity-based `KNNBasic`, with a tuned variant.
- **Item-item collaborative filtering** — similarity-based model, with hyperparameter tuning.
- **Matrix factorization** — model-based collaborative filtering with SVD, tuned via grid search.

## Evaluation

Models are compared on **RMSE** and **Precision@k / Recall@k / F1@k**, along with example
top-N recommendations and per-user/item predictions.

## Tech stack

Python · scikit-surprise · pandas · NumPy · matplotlib · seaborn · scikit-learn

## Dataset

The [Amazon product-reviews ratings](https://www.kaggle.com/datasets/saurav9786/amazon-product-reviews)
dataset (electronics), with columns `user_id`, `prod_id`, `rating`, `timestamp`. The full file
has ~7.8M ratings; the notebook filters to users with at least 50 ratings and products with at
least 5 ratings. Place the CSV at `data/ratings_Electronics.csv` (it is not tracked in git).

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook amazon_recommendation_system.ipynb
```
