# Fashion-MNIST GAN in PyTorch

This project implements a vanilla Generative Adversarial Network (GAN) in PyTorch to generate Fashion-MNIST images from random noise.

The goal of this project was to understand the end-to-end GAN workflow: preparing data, building the generator and discriminator, training both networks together, reviewing generated samples, and saving model weights for reuse.

## Project Overview

The notebook trains a basic fully connected GAN on the Fashion-MNIST dataset. The generator learns to create `28x28` grayscale fashion images from latent vectors, while the discriminator learns to distinguish real Fashion-MNIST images from generated ones.

This project focuses on:

- GAN training fundamentals
- generator and discriminator behavior during training
- visual inspection of generated samples
- saving and reloading trained model weights
- retraining to improve sample quality

## Dataset

- Dataset: `Fashion-MNIST`
- Image size: `28x28`
- Channels: grayscale
- Framework: `PyTorch`

## Model Architecture

### Generator

The generator takes a random latent vector and maps it to a flattened image representation.

- input latent size: `64`
- hidden layers: fully connected layers with `ReLU`
- output size: `784`
- output activation: `Tanh`

### Discriminator

The discriminator takes a flattened image and predicts whether it is real or fake.

- input size: `784`
- hidden layers: fully connected layers with `LeakyReLU`
- output size: `1`
- output activation: `Sigmoid`

## Training Setup

- loss function: `Binary Cross Entropy Loss`
- optimizer: `Adam`
- initial learning rate: `0.0002`
- retraining learning rate: `0.0001`
- batch size: `100`
- training includes checkpoint saving and sample generation

## Results

During training, the model begins by generating noisy and low-quality images. As training progresses, the generator gradually produces more structured outputs that better resemble Fashion-MNIST categories.

This project also tracks:

- discriminator loss
- generator loss
- real image scores
- fake image scores

These metrics help show how both networks evolve during adversarial training.

## Challenges

Some of the main challenges observed in this project were:

- unstable GAN training
- noisy outputs in early epochs
- limited sample diversity
- mode collapse risk
- balancing generator and discriminator learning

## Files

- notebook: [fashion_mnist_gan.ipynb](/Users/venkatakiranreddykotha/Documents/New project/gan-project/notebooks/fashion_mnist_gan.ipynb)
- project notes: [project-audit.md](/Users/venkatakiranreddykotha/Documents/New project/gan-project/docs/project-audit.md)
- role-fit notes: [genies-role-fit.md](/Users/venkatakiranreddykotha/Documents/New project/gan-project/docs/genies-role-fit.md)

## Why This Project Matters

This project demonstrates hands-on experience with generative AI, model training, experiment iteration, and output evaluation. Although it is a simple GAN project, it shows the core workflow behind building and improving image generation systems.

## Next Steps

Possible future improvements include:

- replacing the fully connected GAN with a DCGAN-style architecture
- improving image quality with convolutional layers
- adding better experiment tracking
- comparing multiple GAN variants
- extending the project toward controlled generation or style transfer

## How to Describe This Project

Safe short description:

`Built a PyTorch GAN for Fashion-MNIST image generation, evaluated training behavior across runs, saved model weights and samples, and documented key failure modes such as noisy outputs and mode collapse.`
