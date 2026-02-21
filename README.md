# A Systematic Study on Pretraining Strategies for Low-Label Remote Sensing Image Semantic Segmentation

![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue)
![PyTorch 1.12+](https://img.shields.io/badge/pytorch-1.12%2B-orange)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Official implementation of "A Systematic Study on Pretraining Strategies for Low-Label Remote Sensing Image Semantic Segmentation" (published in Sensors 2026), a state-of-the-art method for remote sensing image (RSI) semantic segmentation under low-label scenarios.

---

## Conceptual Diagram

<img width="1544" height="616" alt="image" src="https://github.com/user-attachments/assets/d00ef667-b326-4165-ac8f-e85a9b445ef4" />


Figure 2. Conceptual diagram of this study. We systematically benchmark various pretraining strategies (left) and demonstrate that the proposed GPPT+DAPT framework with EGMIM (middle) yields superior segmentation performance under limited labeled data, as validated by experimental benchmarks and analysis (right).

- **Left**: Overview of pretraining strategies, including ImageNet pretraining, GPPT (General-Purpose Pretraining) on large-scale RSIs, DAPT (Domain-Adaptive Pretraining) on target domain RSIs, and ImageNet pretraining followed by DAPT.
- **Middle**: The proposed GPPT + DAPT framework, consisting of:
  - **General-Purpose Pretraining (GPPT)**: Performed on the High-Resolution Geo-Collection (HRGC) dataset using large window masking.
  - **Domain-Adaptive Pretraining (DAPT)**: Applied on the target domain (e.g., ISPRS Potsdam) with Edge-Guided Mask Image Modeling (EGMIM) for enhanced local feature learning.
- **Right**: Systematic benchmark results showing that GPPT + DAPT (especially with EGMIM) achieves superior performance for low-label remote sensing image semantic segmentation.

---

## Key Innovations
1. **Two-phase Pretraining Framework**: GPPT (General-Purpose Pretraining) on HRGC dataset (2.3M high-resolution RSIs) + DAPT (Domain-Adaptive Pretraining) on target domain, mitigating domain shift.
2. **Edge-Guided Mask Image Modeling (EGMIM)**: Integrates Canny edge detection to guide masking, enhancing local feature learning for small objects and fine edges in RSIs.
3. **Efficient Adaptation**: DAPT converges rapidly (20-800 epochs per dataset) with minimal computational overhead.

---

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

---

## ToDo List (Code Release)
### Core Implementation
- [ ] Release complete codebase for **Two-phase Pretraining Framework** (GPPT + DAPT)
- [ ] Publish EGMIM (Edge-Guided Mask Image Modeling) core module code
- [ ] Provide dataset preparation scripts for HRGC, ISPRS Potsdam/Vaihingen, GID, LandCover.Ai
- [ ] Upload pretrained model weights (GPPT on HRGC, DAPT on each target dataset)

### Training & Evaluation
- [ ] Release training scripts for low-label semantic segmentation (support 1/100, 1/32, 1/16, full label ratios)
- [ ] Provide evaluation code for mIoU/mF1 calculation (consistent with paper results)
- [ ] Add inference demo code for single remote sensing image segmentation

### Environment & Documentation
- [ ] Upload detailed environment configuration file (requirements.txt / environment.yml)
- [ ] Write step-by-step run instructions (pretraining → finetuning → evaluation)
- [ ] Add code comments and docstrings for key modules (EGMIM, domain adaptation)

### Supplementary
- [ ] Release Canny edge detection integration code for mask generation
- [ ] Provide visualization scripts for segmentation results and edge-guided masking
- [ ] Add ablation study code (comparison with baseline methods like SimMIM, UPerNet)

---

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

---

## License
This project is licensed under the MIT License - see the LICENSE file for details.

---

## Acknowledgements
This code is built on open-source projects including:
- [MMSegmentation](https://github.com/open-mmlab/mmsegmentation)
- [Swin-Transformer V2](https://github.com/microsoft/Swin-Transformer)
- [Scikit-Image](https://scikit-image.org/) (for Canny edge detection)
```

---

如果你需要，我可以帮你把图的占位链接替换成你本地的实际文件路径，让它在GitHub上可以直接显示，要帮你改吗？
