# simple-rnn-imdb

A SimpleRNN sentiment classifier trained on the Keras IMDB review dataset, with a Streamlit app that classifies a typed review. Originally the `Simple-RNN-IMDB` repo.

## Files
- `embedding.ipynb` - embedding layer demo.
- `simplernn.ipynb` - builds and trains the model, saves `simple_rnn_imdb.h5` (15.8 MB).
- `prediction.ipynb` - decodes and scores a sample review.
- `main.py` - Streamlit app.
- `requirements.txt` - TensorFlow 2.20 and friends.

## Run
```
pip install -r requirements.txt
streamlit run main.py
```
