# deep-learning-and-nlp

Deep learning and NLP notebooks and small projects from courses and self-study: PyTorch fundamentals, Karpathy's micrograd and makemore, fast.ai, Keras ANN/RNN/LSTM projects with Streamlit apps, and classical NLP with scikit-learn. Consolidated on 3 Dec 2026 from 9 separate repos.

Each folder keeps its original commit history: `git log -- <folder>` shows it.

## Courses / sources

- `pytorch-fundamentals`: DeepLearning.AI "PyTorch for Deep Learning". Folders use module codes (C1M1-C1M4, C2M4), and a notebook path reads `DeepLearning.ai Courses\Pytorch(1)\C2M4`. I hold this certificate.
- `micrograd-and-makemore`: Andrej Karpathy's "Neural Networks: Zero to Hero" (micrograd, makemore parts 1-5; the original repo was named after it).
- `fastai`: two notebooks from fast.ai "Practical Deep Learning for Coders" (the `is-it-a-bird` lesson-1 notebook and Jupyter Notebook 101).
- Everything else is course follow-along or self-study; the notebooks do not name a source.

## Deep learning

| Folder | What's inside | Techniques / libraries | Data | Result |
|---|---|---|---|---|
| [pytorch-fundamentals](pytorch-fundamentals/) | Tensors, a first neural net, activation functions, MNIST classifier, custom Dataset for flower images, CNN for nature images, debugging tricks, learning-rate and metrics tuning | PyTorch, torchvision, torchmetrics | Toy data, MNIST, flower images, nature images, CIFAR-10 | MNIST test accuracy 97.36%; nature CNN val accuracy 79.44% (subset) and 68.27% (15 classes); CIFAR-10 best of 5 learning rates: 0.589 accuracy at 1e-3 |
| [micrograd-and-makemore](micrograd-and-makemore/) | Autograd engine from scratch; character-level name models: bigram, MLP, batch norm, manual backprop, CNN-style model | PyTorch, matplotlib, graphviz | `names.txt` | makemore part 5 prints train loss 1.77 / val loss 1.99 |
| [fastai](fastai/) | Download bird and non-bird images and fine-tune a classifier; Jupyter basics | fastai, DuckDuckGo image search | Downloaded images | - |
| [ann-churn-and-salary](ann-churn-and-salary/) | Keras ANN for churn classification, hyperparameter search, ANN regression for salary, Streamlit churn app | TensorFlow/Keras, scikit-learn, SciKeras, TensorBoard, Streamlit | `Churn_Modelling.csv` (10,000 rows) | Churn: val accuracy 0.8605 at early stop; grid search best CV accuracy 0.857 (1 layer, 64 neurons); salary regression test MAE 50,230 |
| [simple-rnn-imdb](simple-rnn-imdb/) | SimpleRNN sentiment model, embedding demo, prediction notebook, Streamlit app | TensorFlow/Keras, Streamlit | Keras IMDB reviews | - |
| [next-word-lstm](next-word-lstm/) | LSTM next-word predictor trained on Hamlet, tokenizer, Streamlit app | TensorFlow/Keras, NLTK, Streamlit | `hamlet.txt` | - |

## NLP

| Folder | What's inside | Techniques / libraries | Data | Result |
|---|---|---|---|---|
| [nlp-fundamentals](nlp-fundamentals/) | Tokenisation, stemming, lemmatization, stopwords, POS tagging, NER; bag of words, TF-IDF, word2vec; SMS spam with Naive Bayes | NLTK, gensim, scikit-learn | SMS Spam Collection | Spam test accuracy: bag of words 0.99, TF-IDF 0.97 |
| [kindle-review-sentiment](kindle-review-sentiment/) | Clean Kindle reviews, bag of words vs TF-IDF, Gaussian Naive Bayes | NLTK, BeautifulSoup, scikit-learn | `all_kindle_review.csv` | Accuracy: BoW 0.585, TF-IDF 0.582 |
| [sms-spam-classifier](sms-spam-classifier/) | Spam/ham classification using Word2Vec features and a random forest | NLTK, gensim, scikit-learn | SMS Spam Collection | Test accuracy 1.00 (rounded; 1,112 messages) |

Results are numbers printed in the saved notebook outputs: single runs, mostly on one train/test split. The Kindle accuracies are low and one of its cells scores the TF-IDF features with the BoW model, so read them as a rough indication only.

## Run

Each folder is self-contained; open notebooks from inside the folder. `ann-churn-and-salary`, `next-word-lstm` and `simple-rnn-imdb` have a `requirements.txt` (TensorFlow 2.20) and a Streamlit `app.py` or `main.py`. `pytorch-fundamentals/C1M2` and `C1M4` have a `requirements.txt` (PyTorch 2.6). The other notebooks need the libraries named in the table. The saved bytecode shows Python 3.12; no version is pinned.

Large files kept as-is: Keras `.h5` models (14-16 MB each) in `next-word-lstm` and `simple-rnn-imdb`, and the raw MNIST files in `pytorch-fundamentals/C1M2/data` (47 MB).

Original projects are pinned on my profile: https://github.com/HarshalAndhale9657
