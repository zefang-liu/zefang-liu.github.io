---
title: "Temporal Tokenization Strategies for Event Sequence Modeling with Large Language Models"
authors: "<b>Zefang Liu</b>, Nam H Nguyen, Yinzhu Quan, Shi-Xiong Zhang"
collection: publications
category: conferences
permalink: /publication/liu2026temporal
excerpt: "We tested how different ways of representing time affect a language model’s ability to predict the next event."
excerpt_zh: "我们比较了不同的时间表示方式，研究它们如何影响大语言模型预测下一个事件的能力。"
date: 2026-07-04
venue: "ACL 2026 Workshop on Generation, Evaluation and Metrics (GEM)"
venue_zh: "ACL 2026生成、评估与度量研讨会（GEM）"
paperurl: "https://aclanthology.org/2026.gem-main.5/"
posterurl: /files/liu2026temporal_poster.pdf
codeurl: "https://github.com/CapitalOne-Research/temporal-tokenization"
dataurl: "https://huggingface.co/tppllm"
confurl: "https://aclanthology.org/volumes/2026.gem-main/"
citation: "Zefang Liu, Nam H Nguyen, Yinzhu Quan, Shi-Xiong Zhang. &quot;Temporal Tokenization Strategies for Event Sequence Modeling with Large Language Models.&quot; <i>Proceedings of the Fifth Workshop on Generation, Evaluation and Metrics (GEM)</i>, 41-51 (2026)."
---

**Summary**

We compared five ways of turning timestamps into tokens a language model can read. The best choice depended on how events were spaced. A method that worked well when intervals varied smoothly could lose accuracy when a few intervals occurred much more often than others.

[arXiv version](https://arxiv.org/abs/2512.13618)
