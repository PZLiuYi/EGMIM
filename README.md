# EGMIM: Edge-Guided Mask Image Modeling with Domain-Adaptive Pretraining for Remote Sensing Image Semantic Segmentation

![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue)
![PyTorch 1.12+](https://img.shields.io/badge/pytorch-1.12%2B-orange)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Official implementation of the paper "Edge-Guided Mask Image Modeling with Domain-Adaptive Pretraining for Remote Sensing Image Semantic Segmentation". This repository provides the complete code for pretraining, fine-tuning, evaluation, and inference of the EGMIM model.

## Quick Start

### 1. Environment Setup
git clone https://github.com/your-username/EGMIM.git && cd EGMIM
conda create -n egmim python=3.9 -y
conda activate egmim
pip install torch==1.12.1+cu113 torchvision==0.13.1+cu113 --extra-index-url https://download.pytorch.org/whl/cu113
pip install numpy opencv-python tqdm mmsegmentation einops pillow scipy albumentations

### 2. Dataset Preparation
Organize the datasets (ISPRS, GID, LandCover.Ai) as follows:
EGMIM/
└── data/
    ├── ISPRS/ (Potsdam/Vaihingen with train/val folders)
    ├── GID/ (train/val: images/labels)
    └── LandCover.Ai/ (train/val: images/labels)

### 3. Training & Evaluation
mkdir -p ckpts
wget https://your-model-url/egmim_pretrain.pth -O ckpts/egmim_pretrain.pth
python pretrain_dapt.py --config configs/egmim_dapt_potsdam.yaml --pretrained ckpts/egmim_pretrain.pth --device 0
python train_seg.py --config configs/egmim_seg_potsdam.yaml --pretrained ckpts/egmim_dapt_best.pth --device 0
python eval.py --config configs/egmim_seg_potsdam.yaml --checkpoint outputs/egmim_seg_potsdam/best_mIoU.pth --device 0

### 4. Inference
python infer.py --config configs/egmim_seg_potsdam.yaml --checkpoint outputs/egmim_seg_potsdam/best_mIoU.pth --img_path assets/test.tif --output_path vis/result.png

## Experimental Results
| Dataset | Baseline | mIoU | EGMIM (Ours) | mIoU |
| :--- | :--- | :---: | :--- | :---: |
| ISPRS Potsdam | SwinV2-B + SimMIM | 81.68 | EGMIM | 82.60 |
| GID | DeeplabV3+ | 89.20 | EGMIM | 94.77 |
| LandCover.Ai | SegFormer | 87.50 | EGMIM | 88.65 |

## Citation
If you use this work, please cite:
@article{liu2025egmim,
  title={Edge-Guided Mask Image Modeling with Domain-Adaptive Pretraining for Remote Sensing Image Semantic Segmentation},
  author={Liu, Peizhuo and Zhu, Hongbo and Mi, Xiaofei and Yang, Jian and Meng, Yuke and Zhao, Huijie and Gu, Xingfa},
  journal={Remote Sensing},
  volume={17},
  year={2025},
  publisher={MDPI}
}

## License
This project is licensed under the MIT License.

## Acknowledgements
This work is based on MMSegmentation and Swin-Transformer.
