```markdown
# EGMIM: Edge-Guided Mask Image Modeling with Domain-Adaptive Pretraining for Remote Sensing Image Semantic Segmentation
![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue)
![PyTorch 1.12+](https://img.shields.io/badge/pytorch-1.12%2B-orange)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Official implementation of "Edge-Guided Mask Image Modeling with Domain-Adaptive Pretraining for Remote Sensing Image Semantic Segmentation" (published in Sensors 2025), a state-of-the-art method for remote sensing image (RSI) semantic segmentation under low-label scenarios.

## Quick Start
### 1. Environment Setup
```bash
git clone https://github.com/your-username/EGMIM.git && cd EGMIM
conda create -n egmim python=3.9 -y && conda activate egmim
pip install torch==1.12.1+cu113 torchvision==0.13.1+cu113 --extra-index-url https://download.pytorch.org/whl/cu113
pip install numpy opencv-python tqdm mmsegmentation einops pillow scipy albumentations scikit-image
```

### 2. Dataset Preparation
Organize supported datasets (ISPRS Potsdam/Vaihingen, GID, LandCover.Ai) as follows:
```
EGMIM/
└── data/
    ├── ISPRS/
    │   ├── Potsdam/ (train/val: images/labels, 0.05m resolution)
    │   └── Vaihingen/ (train/val: images/labels, 0.09m resolution)
    ├── GID/ (train/val: images/labels, 4m resolution, RGB bands used)
    └── LandCover.Ai/ (train/val: images/labels, 0.25-0.5m resolution)
```
All images are sliced into non-overlapping 512×512 patches for training/validation.

### 3. Training & Evaluation
```bash
# Create checkpoint folder and download HRGC pretrained weights (replace with your link)
mkdir -p ckpts && wget https://your-model-url/egmim_hrgc_pretrain.pth -O ckpts/egmim_hrgc_pretrain.pth

# Step 1: Domain-Adaptive Pretraining (DAPT) with EGMIM
python pretrain_dapt.py --config configs/egmim_dapt_potsdam.yaml --pretrained ckpts/egmim_hrgc_pretrain.pth --device 0

# Step 2: Fine-tune for semantic segmentation (ISPRS Potsdam example)
python train_seg.py --config configs/egmim_seg_potsdam.yaml --pretrained ckpts/egmim_dapt_best.pth --device 0

# Step 3: Evaluate (metrics: mIoU, mF1)
python eval.py --config configs/egmim_seg_potsdam.yaml --checkpoint outputs/egmim_seg_potsdam/best_mIoU.pth --device 0
```

### 4. Inference
```bash
python infer.py \
--config configs/egmim_seg_potsdam.yaml \
--checkpoint outputs/egmim_seg_potsdam/best_mIoU.pth \
--img_path assets/test.tif \
--output_path vis/result.png
```

## Key Innovations
1. **Two-phase Pretraining Framework**: GPPT (General-Purpose Pretraining) on HRGC dataset (2.3M high-resolution RSIs) + DAPT (Domain-Adaptive Pretraining) on target domain, mitigating domain shift.
2. **Edge-Guided Mask Image Modeling (EGMIM)**: Integrates Canny edge detection to guide masking, enhancing local feature learning for small objects and fine edges in RSIs.
3. **Efficient Adaptation**: DAPT converges rapidly (20-800 epochs per dataset) with minimal computational overhead.

## Experimental Results
| Dataset | Baseline Method | mIoU | EGMIM (Ours) | mIoU | mF1 (Ours) |
|---------|-----------------|------|--------------|------|------------|
| ISPRS Potsdam | SwinV2-B + SimMIM | 81.68 | EGMIM | 82.60 | 90.35 |
| ISPRS Vaihingen | UPerNet | 83.02 | EGMIM | 85.66 | 85.66 |
| GID | DeeplabV3+ | 89.20 | EGMIM | 94.79 | 94.79 |
| LandCover.Ai | SegFormer | 87.50 | EGMIM | 88.67 | 88.67 |

### Low-label Regime Performance (ISPRS Potsdam)
| Label Ratio | 1/100 | 1/32 | 1/16 | Full |
|-------------|-------|------|------|------|
| mF1 Score   | 84.85 | 88.33 | 88.96 | 90.31 |

## Citation
```bibtex
@article{liu2025egmim,
  title={Edge-Guided Mask Image Modeling with Domain-Adaptive Pretraining for Remote Sensing Image Semantic Segmentation},
  author={Liu, Peizhuo and Zhu, Hongbo and Mi, Xiaofei and Yang, Jian and Meng, Yuke and Zhao, Huijie and Gu, Xingfa},
  journal={Sensors},
  volume={25},
  year={2025},
  publisher={MDPI},
  doi={10.3390/s25xxxxxx}
}
```

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgements
This code is built on open-source projects including:
- [MMSegmentation](https://github.com/open-mmlab/mmsegmentation)
- [Swin-Transformer V2](https://github.com/microsoft/Swin-Transformer)
- [Scikit-Image](https://scikit-image.org/) (for Canny edge detection)
```
