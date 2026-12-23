# Micrograd From Scratch

A small autograd engine and neural network built from scratch in Python, inspired by Andrej Karpathy's micrograd tutorial.

This is a learning project where I am exploring how automatic differentiation, backpropagation, and neural networks work internally instead of relying entirely on a deep learning framework.

## Project Structure

```text
micrograd/
├── micrograd_1.ipynb              # Main implementation
└── micrograd_1_explanation.ipynb  # Explanations, experiments, and learning notes
```

## What I'm Building

- A `Value` class to store scalar values and track computation history.
- Basic arithmetic operations with gradient tracking.
- Backpropagation to calculate gradients using the chain rule.
- `Neuron`, `Layer`, and `MLP` classes to build a small neural network.
- A simple training loop using forward pass, loss calculation, backpropagation, and parameter updates.
- Experiments to understand how the network learns from data.

## Concepts Explored

- Computational graphs
- Automatic differentiation
- Derivatives and the chain rule
- Backpropagation
- Weights, biases, and activation functions
- Loss functions and gradient descent
- Building a multilayer perceptron (MLP)

## Learning Resource

This project is inspired by the following tutorial:

- **The spelled-out intro to neural networks and backpropagation: building micrograd** by Andrej Karpathy

The notebooks contain my implementation, experiments, and explanations as I work through the concepts and build my understanding.

## Status

 **Work in progress:** I'm building and documenting the project step by step. More experiments and improvements will be added as I continue learning.

---

*Built as a hands-on learning project.*
