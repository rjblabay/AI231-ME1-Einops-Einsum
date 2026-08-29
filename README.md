# MNIST CNN with `einsum` and `einops`

This repository contains a self-contained Jupyter notebook that trains a three-layer convolutional neural network on MNIST. Convolution is implemented from tensor patches and `torch.einsum`; the model does **not** use `torch.nn.Conv2d` or other high-level neural-network layers.

## Run

```bash
python -m pip install -r requirements.txt
jupyter notebook mnist_einsum_cnn.ipynb
```

Run all cells in order. The notebook downloads MNIST into `data/`, trains for exactly five epochs, evaluates the test split, and displays 16 randomly sampled test images in a 4x4 grid with ground-truth labels and predictions.

The committed notebook includes outputs from a verified end-to-end run.

