<div align='center'>

# 18CSC305J - AI
### Domain: Machine Learning / AI

</div>

## Problem Statement
Build a mathematical model using ML and signal processing concepts to process skin issues into dryness and oiliness.

## Description
This project classifies a skin image into one of nine classes. It is designed to help identify skin condition and skin type from a photo.

## Classes

- acanthosis-nigricans
- acne
- acne-scars
- alopecia-areata
- dry
- melasma
- oily
- vitiligo
- warts

## Tech Stack

- PyTorch
- torchvision
- Pillow
- Flask
- HTML
- CSS
- Bootstrap
- JavaScript

## Model Used

The project uses **EfficientNet-B0** with transfer learning.

Training setup:

- Pretrained ImageNet weights were loaded
- The final classifier was replaced with a 9-class output layer
- The first seven feature blocks were frozen
- The remaining layers were fine-tuned on the dataset
- Optimizer: SGD
- Learning rate: 0.01
- Momentum: 0.9
- Loss: Cross entropy
- Input size: 512 x 512
- Epochs: 25

The model achieved about **95.5%** accuracy on the test set.

## Running Instructions on Windows

Open PowerShell in the project folder and run:

```powershell
python -m venv skin-class-env
Set-ExecutionPolicy -Scope Process Bypass
.\skin-class-env\Scripts\Activate.ps1
pip install -r requirements.txt
python run.py
```

Open the app in your browser:

```text
http://127.0.0.1:5000
```

To run prediction from the command line:

```powershell
python predict.py -m .\skin-model-pokemon.pt -i .\path\to\image.jpg
```
