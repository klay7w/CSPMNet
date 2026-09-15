# CSPMNet

[English](README.md) | 简体中文

**CSPMNet：基于可学习复数子带相位运动的帕累托高效自动调制分类模型**

CSPMNet 是一个面向原始 I/Q 信号的轻量级自动调制分类模型。模型结合了可学习复数子带滤波、保留幅度可靠性的相位运动特征，以及紧凑的时序分类器，用于在识别精度和模型复杂度之间取得更好的折中。

![CSPMNet 在 RadioML2022.01A 上的帕累托前沿](assets/radioml2022-pareto-frontier.png)

## 方法概览

模型以双通道 I/Q 序列作为输入，主要包含三个步骤：

1. 可学习复数子带滤波，在保持同相分量与正交分量代数耦合关系的同时，提取频率选择性的复数响应。
2. 子带相位运动建模，在每个复数子带内构造包含幅度可靠性的多滞后时间旋转特征。
3. 轻量时序分类器，通过通道混合、双向 GRU、缩放加性注意力和紧凑 MLP 进行调制类别预测。

当前稿件实验中，CSPMNet 使用形状为 `2 x 128` 的原始 I/Q 输入，并在公开 RadioML 基准数据集上进行评估。在文中报告的 RadioML2022.01A 协议下，模型以 `0.241M` 可训练参数达到 `71.09%` 的总体准确率。

## 快速开始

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

## 环境依赖

模型实现依赖 PyTorch。

```bash
pip install torch
```

## 引用

arXiv 预印本已上线：[arXiv:2605.25099](https://arxiv.org/abs/2605.25099)。

如果本仓库对你的研究有帮助，欢迎引用：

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

## 联系方式

如有问题或建议，欢迎联系：

- Ruixiang Zhang: zhang_ruixiang@seu.edu.cn
