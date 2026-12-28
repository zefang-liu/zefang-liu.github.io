---
layout: paper-zh
lang: zh-CN
title: "AdaMoLE：基于自适应 LoRA 专家混合机制的大语言模型微调"
permalink: /zh/publication/liu2024adamole/
alternate: /publication/liu2024adamole
---

许多模型每次都会调用固定数量的专家模块。AdaMoLE 根据输入动态设置门槛，只调用得分达到门槛的 LoRA 专家模块。在专家模块总数相同的情况下，这种做法提高了模型在多项语言和推理任务上的表现。
