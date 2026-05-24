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

The preprint and journal citation will be updated after public availability.

If this repository helps your research, please consider citing the corresponding paper once the citation information is released.

## Contact

For questions or suggestions, please contact:

- Ruixiang Zhang: zhang_ruixiang@seu.edu.cn
