# next-word-lstm

Next-word prediction with an LSTM trained on the text of Hamlet, plus a Streamlit app that completes a typed phrase. Originally the `Next-Word-Predictor-LSTM-GRU-RNN` repo.

## Files
- `experiemnts.ipynb` - text cleaning, tokenizer, n-gram sequences, LSTM training with early stopping.
- `hamlet.txt` - training text.
- `next_word_lstm.h5`, `next_word_lstm_model_with_early_stopping.h5` - saved models (14 MB each); `tokenizer.pickle` - fitted tokenizer.
- `app.py` - Streamlit app.
- `requirements.txt` - TensorFlow 2.20 and friends.

## Run
```
pip install -r requirements.txt
streamlit run app.py
```
