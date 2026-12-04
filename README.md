# Amazon Product Recommendation System

> Case study from the MIT IDSS Data Science & Machine Learning program.

A comparison of four recommendation approaches on Amazon electronics ratings, filtered to users with 50+ ratings and products with 5+ ratings (65,290 ratings, 1,540 users, 5,689 products).

## Results

| Model | RMSE (tuned) |
|---|---|
| Rank-based (popularity) | — |
| User-user collaborative filtering (KNN) | 0.953 |
| Item-item collaborative filtering (KNN) | 0.957 |
| **Matrix factorization (SVD)** | **0.881** |

SVD had the lowest rating-prediction error. The models were also compared on precision@10, recall@10, and F1@10, with a relevance threshold of 3.5.

## Run it

Download the [Amazon electronics ratings](https://www.kaggle.com/datasets/saurav9786/amazon-product-reviews) to `data/ratings_Electronics.csv`, then:

```bash
pip install -r requirements.txt
jupyter notebook amazon_recommendation_system.ipynb
```

Python · scikit-surprise · pandas · NumPy · matplotlib · seaborn
