# CSPMNet

English | [简体中文](README.zh-CN.md)

**CSPMNet: Pareto-Efficient Automatic Modulation Classification With Learnable Complex Subband Phase Motion**

CSPMNet is a lightweight automatic modulation classification (AMC) model for raw I/Q signals. It combines learnable complex subband filtering, amplitude-preserving phase-motion features, and a compact temporal classifier to improve the accuracy-complexity tradeoff for spectrum monitoring receivers.

![CSPMNet Pareto frontier on RadioML2022.01A](assets/radioml2022-pareto-frontier.png)

## Overview

The model takes a two-channel I/Q sequence as input and performs three main steps:

1. Learnable complex subband filtering extracts frequency-selective complex responses while preserving the algebraic coupling between in-phase and quadrature components.
2. Subband phase-motion modeling constructs amplitude-aware multi-lag temporal rotation features from each complex subband.
3. A lightweight temporal classifier uses channel mixing, bidirectional GRU modeling, scaled additive attention, and a compact MLP head for modulation prediction.

In the current manuscript experiments, CSPMNet is evaluated on public RadioML benchmark datasets with raw I/Q inputs of shape `2 x 128`. Under the reported RadioML2022.01A protocol, the model reaches `71.09%` overall accuracy with `0.241M` trainable parameters.

## Quick Start

```python
import torch
from CSPMNet import CSPMNet

model = CSPMNet(input_dim=[2, 128], output_dim=11)
x = torch.randn(4, 2, 128)
feature, logits = model(x, return_feature=True)

print(feature.shape)  # torch.Size([4, 64])
print(logits.shape)   # torch.Size([4, 11])
print(model.count_parameters())
```

## Requirements

The model implementation depends on PyTorch.

```bash
pip install torch
```

## Citation

The arXiv preprint is available at [arXiv:2605.25099](https://arxiv.org/abs/2605.25099).

If this repository helps your research, please cite:

```bibtex
@ARTICLE{11675842,
  author={Zhang, Ruixiang and Zhou, Zinan and Zhang, Yezhuo and Li, Guangyu and Li, Xuanpeng},
  journal={IEEE Wireless Communications Letters}, 
  title={CSPMNet: Pareto-Efficient Automatic Modulation Classification With Learnable Complex Subband Phase Motion}, 
  year={2026},
  volume={15},
  number={},
  pages={5125-5129},
  keywords={Modeling;Modulation;Signal to noise ratio;Accuracy;Sequences;Sequential analysis;Filtering;Filters;Learning (artificial intelligence);Labeling;Automatic modulation classification;complex convolution;cognitive radio;lightweight neural networks},
  doi={10.1109/LWC.2026.3729758}}
```

## Contact

For questions or suggestions, please contact:

- Ruixiang Zhang: zhang_ruixiang@seu.edu.cn
