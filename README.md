# Steam Review Sentiment

Can a computer read thousands of player reviews and tell whether a game deserves a sequel? This university project tries it on Terraria.

## What it does

1. Trains models on product reviews with star ratings. Four or five stars count as positive, the rest as negative.
2. Uses the trained naive Bayes model to label Steam reviews of Terraria as positive or negative.
3. Pulls out the phrases players use most, such as "many bosses" and "better friends".

## Results

Each model was trained and tested on the same sample of 80,000 product reviews, with 30% kept for testing.

| Model | Accuracy | Negative reviews it caught |
|---|---|---|
| SVM | 88.1% | 66% |
| Random forest | 85.3% | 54% |
| Naive Bayes | 85.3% | 53% |

## My part

This was made by a team of two. I put together the notebooks in this repo: preparing the text, training and comparing the models, and extracting the phrases.

## Made with

Python, scikit-learn, NLTK, spaCy, TextBlob, pandas and Matplotlib.

## Run it

The datasets are too big for this repo. Put `reviewmodel.csv` (with `reviewText` and `overall` columns) and `Terraria.csv` (Steam reviews with a `review_text` column) in a `dataset` folder, then open a notebook in Jupyter. Start with `SVM.ipynb` for the best model, or `Model(naive bayes).ipynb` for the Terraria part.

## Known limits

- The models miss many negative reviews, because most of the training reviews are positive.
- They learned from product reviews, not Steam reviews. The scores above don't show how well they read Steam reviews.
