# Toy Models of Superposition

Exploratory implementations of experiments from Anthropic's [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html).

Built in a few hours to deepen understanding of superposition in neural networks, with plans to extend the open-ended findings when time permits.

## Overview

This project investigates how neural networks represent more features than they have dimensions—the *superposition hypothesis*. Using a simple autoencoder with a bottleneck layer, it demonstrates how sparsity enables networks to encode exponentially more features than their hidden dimension would naively allow.

## Setup

```bash
pip install torch matplotlib seaborn numpy
```

## Usage

Run `superposition.ipynb` to train models at varying sparsity levels and visualize the learned weight matrices.

