# kindle-review-sentiment

Sentiment classification of Amazon Kindle book reviews: clean the text (HTML, special characters, stopwords, lemmatization), vectorise with bag of words and TF-IDF, and fit Gaussian Naive Bayes. Printed accuracy is 0.585 (BoW) and 0.582 (TF-IDF); one cell scores the TF-IDF features with the BoW model, so the second figure is unreliable.

## Files
- `Kindle Review Sentiment Analyis.ipynb` - the full notebook.
- `all_kindle_review.csv` - the reviews.

## Run
`pip install nltk beautifulsoup4 scikit-learn pandas`, then `jupyter notebook` from this folder.
