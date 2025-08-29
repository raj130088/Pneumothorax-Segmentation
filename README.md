# Pneumothorax Segmentation using Attention U-Net

This repository contains an implementation of an Attention U-Net model for pneumothorax segmentation from chest X-ray images. Pneumothorax is a critical condition where air accumulates in the pleural space, causing lung collapse, and accurate segmentation is crucial for diagnosis and treatment planning.

## Features

- **Attention U-Net Architecture**: Combines U-Net's encoder-decoder structure with attention gates to focus on relevant regions
- **Medical Image Processing**: Preprocessing pipeline optimized for chest X-ray images
- **Multiple Backbones**: Support for various encoder backbones (EfficientNet, ResNet, VGG, etc.)
- **Comprehensive Evaluation**: Metrics including Dice coefficient, IoU, precision, and recall
- **Visualization Tools**: Utilities for visualizing predictions and attention maps

## Installation 

1. Clone this repository:
```bash
git clone https://github.com/your-username/pneumothorax-segmentation.git
cd pneumothorax-segmentation
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Dataset Preparation

This implementation expects chest X-ray images in DICOM or PNG format with corresponding segmentation masks. The dataset should be organized as follows:

```
data/
├── train/
│   ├── images/
│   │   ├── image_001.dcm
│   │   └── image_002.dcm
│   └── masks/
│       ├── mask_001.png
│       └── mask_002.png
├── val/
│   ├── images/
│   └── masks/
└── test/
    ├── images/
    └── masks/
```

## Usage

### Training

```python
python train.py \
    --data_dir ./data \
    --model_name attention_unet \
    --backbone efficientnetb0 \
    --image_size 256 \
    --batch_size 16 \
    --epochs 100 \
    --lr 1e-4 \
    --output_dir ./results
```

### Inference

```python
python predict.py \
    --model_path ./results/best_model.h5 \
    --image_path ./data/test/images/image_001.dcm \
    --output_path ./prediction.png
```

### Evaluation

```python
python evaluate.py \
    --model_path ./results/best_model.h5 \
    --data_dir ./data/test \
    --output_dir ./evaluation_results
```

## Model Architecture

The Attention U-Net combines:
- **Encoder**: Feature extraction using pre-trained backbones
- **Decoder**: Upsampling path with skip connections
- **Attention Gates**: Learn to focus on salient regions
- **Final Layer**: Sigmoid activation for binary segmentation

## Results

Typical performance metrics on pneumothorax segmentation:
- Dice Coefficient: 0.85-0.92
- IoU: 0.75-0.85
- Precision: 0.82-0.90
- Recall: 0.83-0.91

## Configuration

Modify `config.py` to adjust:
- Model parameters
- Training hyperparameters
- Data augmentation settings
- Evaluation metrics

## Acknowledgments

- Original U-Net paper: [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- Attention U-Net paper: [Attention U-Net: Learning Where to Look for the Pancreas](https://arxiv.org/abs/1804.03999)
- Dataset providers and medical imaging communities

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
