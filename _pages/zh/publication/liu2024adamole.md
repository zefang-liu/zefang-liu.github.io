---
layout: paper-zh
lang: zh-CN
title: "AdaMoLE：基于自适应 LoRA 专家混合机制的大语言模型微调"
permalink: /zh/publication/liu2024adamole/
alternate: /publication/liu2024adamole
---

传统路由方法每次激活固定数量的专家。AdaMoLE 为每层配置多个 LoRA 专家，并通过独立的阈值网络根据输入动态决定激活哪些专家。实验表明，在专家总数不变的情况下，自适应选择机制可以提升模型在多项语言任务上的表现。
