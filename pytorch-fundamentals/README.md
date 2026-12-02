# pytorch-fundamentals

Notebooks and lab files from the DeepLearning.AI "PyTorch for Deep Learning" course, organised by module code. Originally the `Pytorch` repo.

## Files
- `C1M1/` - `Tensors.ipynb`, `building a simple nn.ipynb`, `Modeling Non-Linear Patterns with Activation Functions.ipynb`, `data.csv`, `helper_utils.py`.
- `C1M2/` - `first_image_classifier.ipynb` (MNIST, test accuracy 97.36% after 5 epochs), raw MNIST in `data/`, `requirements.txt`.
- `C1M3/` - `flowerClassification.ipynb` (custom Dataset, transforms, loaders).
- `C1M4/` - `CNN_nature_classification.ipynb` (CNN, val accuracy 79.44% on a subset, 68.27% on 15 classes), `requirements.txt`.
- `C1M4(2)/` - model debugging and inspection notebooks.
- `C2M4/HyperparameterTuning/` - `learningrate_and_metrics.ipynb` (CIFAR-10, learning rates 1e-5 to 0.1, precision/recall/F1), `optuna.ipynb` (empty file, 0 bytes).
- `helper_utils.py` in each module is the course's helper code; `C2M4` has a second copy named `helper_utils(1).py`.

## Run
```
pip install -r C1M2/requirements.txt   # torch 2.6.0, torchvision 0.21.0, numpy, matplotlib, pillow
jupyter notebook
```
Open each notebook from inside its module folder so `helper_utils` imports and relative data paths work. C2M4 also needs `torchmetrics`. Some notebooks download data on first run.
