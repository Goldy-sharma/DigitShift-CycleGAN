# DigitShift – CycleGAN Mini Project

## Project Overview
DigitShift is an image-to-image translation project using CycleGAN. It explores converting handwritten digit images into street-number photo styles and vice versa.

## Technologies Used
- Python
- PyTorch
- Google Colab
- CycleGAN
- MNIST Dataset
- SVHN Dataset
- Gradio

## Project Objectives
- Implement unpaired image-to-image translation.
- Train generators and discriminators using CycleGAN.
- Evaluate image translation and digit-label preservation.
- Explore domain adaptation.
- Build an interactive demo for image translation.

## Model Architecture
The project uses:
- Two Generators (A → B and B → A)
- Two PatchGAN Discriminators
- Adversarial Loss
- Cycle Consistency Loss
- Identity Loss

## Datasets
- **MNIST:** Handwritten digit images.
- **SVHN:** Street View House Numbers images.

## Interactive Demo
The Gradio application allows users to draw or upload digit images and explore image translation.

## How to Run
1. Open the notebook in Google Colab.
2. Select a GPU runtime.
3. Run the notebook cells in order.
4. Train the CycleGAN model.
5. Launch the Gradio demo.


