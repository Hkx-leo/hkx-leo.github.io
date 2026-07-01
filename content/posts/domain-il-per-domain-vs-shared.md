+++
date = '2026-07-01T17:58:28+08:00'
draft = false
title = 'Domain-IL 中为何 Per-Domain 优于 Shared Backbone'
tags = ['MLGP-IL', 'Domain-IL', 'Incremental Learning', 'Medical Imaging']
+++

## 问题

在 Domain Incremental Learning（Domain-IL）中，模型需要顺序学习多个医学影像域（如不同设备、不同医院的影像），每个阶段只能看到当前域的数据。核心挑战是：**学到新域的同时，不能忘记旧域的知识**。

我最近在 MLGP-IL 项目中做了一个对照实验，比较两种策略：

1. **Shared Backbone**：所有域共用同一个特征提取器，每个域用独立分类器
2. **Per-Domain Backbone**：每个域有独立的特征提取器，增量学习时冻结旧域 backbone

## 实验设置

- 两个域：BMRD（乳腺 MRI）→ EDBD（内镜图像）
- 评估指标：每个域的 AUC + 遗忘率
- 方法：MLGP（Multi-Layer Granularity Projection）

## 结果

| Method | BMRD AUC | EDBD AUC | Forgetting |
|--------|:---:|:---:|:---:|
| Linear per-domain | 0.8622 | 0.9034 | 0.0000 |
| MLGP shared | 0.9437→0.9085 | 0.9614 | +0.0352 |
| **MLGP per-domain** | **0.9437** | **0.9604** | **0.0000** |

## 分析

Shared backbone 的问题很明显：学完 BMRD 再学 EDBD 后，BMRD 的 AUC 从 0.9437 掉到了 0.9085，忘了 0.0352。这说明**梯度更新在改写旧知识而非补充**。

Per-domain 方案通过冻结旧 backbone 彻底消灭了遗忘（forgetting = 0.0000），同时 EDBD AUC 仅比 shared 低 0.001（0.9604 vs 0.9614），几乎无损。

值得注意的是：Linear per-domain 虽然也不遗忘，但特征质量远低于 MLGP（BMRD 0.8622 vs 0.9437）。也就是说 **MLGP 的投影机制是关键**，它不是简单地隔离参数，而是真的学到了更好的特征。

## 下一步

这个结果推动我继续做 4-domain 扩展（BMRD → EDBD → BloodMNIST → ISIC2019），看看 per-domain 策略在更多域时是否依然成立。
