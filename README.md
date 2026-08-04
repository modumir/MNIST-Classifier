# MNIST Classifier

## Description
This repo contains experiments of ML models -- specifically different NNs -- that are benchmarked against the MNIST dataset. 
The MNIST dataset consists of handwritten digits that are formatted as 28x28 grayscale images.
The objective of this repo is to see how far I can push simple models to solve this task whilst also comparing performance against established models for the task, such as CNNs.

## How to run
Here are the dependencies for the project:

```toml
requires-python = ">=3.14"
dependencies = [
    "ipykernel>=7.3.0",
    "matplotlib>=3.11.0",
    "numpy>=2.5.1",
    "python-mnist>=0.7",
    "scikit-learn>=1.9.0",
    "seaborn>=0.13.2",
    "torch>=2.13.0",
    "torchmetrics>=1.9.0",
    "torchvision>=0.28.0",
]
```

To simplify installation, install UV (a python package manager) and run:

```bash
uv sync
```

This should install the dependencies and the proper version of python.
From here you can activate the virtual machine with:

```bash
source .venv/bin/activate
```

## Running experiments

To run experiments, use the `Model.ipynb` and follow the in-notebook instructions.

Here are some example outputs:

![Training curve](MNIST/Figures/example_plots/tc_3.png) ![Precision recall](MNIST/Figures/example_plots/pr_5.png) ![Swarm plot](MNIST/Figures/example_plots/swarm_0.png)