# Autoencoders 

<p align="center">
  <img src="assets/autoencoder-architecture.png" alt="Autoencoder Architecture" width="700"/>
</p>

A compact  repository exploring autoencoders, starting with a vanilla autoencoder implementation and extending toward variational autoencoders.

## Current scope
- Vanilla autoencoder on MNIST &FashionMNIST
- Encoder-decoder architecture built from scratch in PyTorch
- Training and reconstruction workflow
- Latent space extraction and visualisation

## Planned extension
- Variational autoencoder (VAE)
- Comparison of reconstruction behaviour and latent structure

## Repository structure
```bash
.
├── coding_autoencoder_from_scratch.ipynb
├── assets/
│   └── autoencoder-architecture.png
└── README.md
```

## Notes
This notebook keeps the implementation clean and readable, so the core ideas are easy to follow without too much abstraction. It can also serve as a practical reference for anyone who wants to understand how a basic autoencoder is built, trained, and analysed through reconstructions and latent-space visualisation.

## Preview image

![Autoencoder architecture](assets/autoencoder-architecture.png)

*Image source: [CMS-ML Documentation](https://cms-ml.github.io/documentation/training/autoencoders.html)*