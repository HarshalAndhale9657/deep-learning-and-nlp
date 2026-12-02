# nlp-fundamentals

Self-study NLP notebooks: text preprocessing with NLTK, text-to-vector methods, and a spam classifier built from them. Originally the `NLP` repo.

## Files
- `Text Preprocessing/` - `Tokenisation`, `stemming`, `lemmatization`, `stopwords`, `Parts Of Speech Tagging`, `9-Named Entity Recognition` notebooks.
- `Text to Vector/Bag of Words.ipynb`, `TF-IDF.ipynb`, `word2vec.ipynb` (gensim) - vectorisation methods with n-grams.
- `Text to Vector/Spam Ham Classification Project Using TF-IDF And ML.ipynb` - Naive Bayes on bag of words (test accuracy 0.99) and TF-IDF (0.97).
- `Text to Vector/SMSSpamCollection.txt` - data.

## Run
`pip install nltk gensim scikit-learn pandas numpy`, then `jupyter notebook`. NLTK data (punkt, stopwords, wordnet, POS and NER models) downloads on first use.
