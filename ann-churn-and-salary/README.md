# ann-churn-and-salary

Keras artificial neural networks on the bank customer churn dataset: a binary churn classifier, a hyperparameter search, a regression model for estimated salary, and a Streamlit app for churn prediction. Originally the `ANN-classification` repo.

## Files
- `experiments.ipynb` - preprocessing (label/one-hot encoding, scaling), ANN, TensorBoard, early stopping (val accuracy 0.8605).
- `hyperparametertuningann.ipynb` - layers/neurons/epochs search with SciKeras (best CV accuracy 0.857).
- `salaryregression.ipynb` - ANN regression (test MAE 50,230).
- `prediction.ipynb` - loading the saved model and encoders for one customer.
- `app.py` - Streamlit churn app.
- `model.h5`, `regression_model.h5`, `scaler.pkl`, `label_encoder_gender.pkl`, `onehot_encoder_geo.pkl` - saved model and preprocessors.
- `Churn_Modelling.csv` - data; `logs/`, `regressionlogs/` - TensorBoard event files.
- `requirements.txt` - TensorFlow 2.20 and friends.

## Run
```
pip install -r requirements.txt
streamlit run app.py
```
