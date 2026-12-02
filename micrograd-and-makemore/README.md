# micrograd-and-makemore

Follow-along notebooks for Andrej Karpathy's "Neural Networks: Zero to Hero": a scalar autograd engine (micrograd) and the makemore character-level language model series. Originally the `Neural-Networks-Andrej-Karpathy-` repo.

## Files
- `micrograd_from_scratch_yay.ipynb` - Value class, backprop, a small MLP.
- `makemore/build_makemore_yay.ipynb` - bigram model (average negative log likelihood loss 3.38 printed).
- `makemore/makemore_part2_mlp.ipynb` - MLP language model.
- `makemore/makemore_part3_bn.ipynb` - initialisation, batch normalisation.
- `makemore/makemore_part4_backprop.ipynb` - manual backpropagation.
- `makemore/makemore_part5_cnn1.ipynb` - hierarchical, CNN-style model (train loss 1.77 / val loss 1.99 printed).
- `makemore/names.txt` - training names.

## Run
`pip install torch matplotlib numpy graphviz` (plus the Graphviz binary for the micrograd drawings), then `jupyter notebook` from this folder.
