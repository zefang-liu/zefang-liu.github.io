---
title: "AdaMoLE: Fine-Tuning Large Language Models with Adaptive Mixture of Low-Rank Adaptation Experts"
authors: "<b>Zefang Liu</b>, Jiahua Luo"
collection: publications
selected: true
category: conferences
permalink: /publication/liu2024adamole
excerpt: "AdaMoLE lets a language model choose how many specialist modules to use for each input."
excerpt_zh: "AdaMoLE 让大语言模型根据输入内容，灵活选择需要调用的专家模块数量。"
date: 2024-05-01
venue: "Conference on Language Modeling (COLM 2024)"
venue_zh: "语言建模会议（COLM 2024）"
paperurl: 'https://openreview.net/pdf?id=ndY9qFf9Sa'
codeurl: 'https://github.com/zefang-liu/AdaMoLE'
posterurl: 'https://github.com/zefang-liu/AdaMoLE/blob/main/poster.pdf'
confurl: "https://colmweb.org/2024/AcceptedPapers.html"
citation: 'Liu, Zefang and Luo, Jiahua. &quot;AdaMoLE: Fine-Tuning Large Language Models with Adaptive Mixture of Low-Rank Adaptation Experts.&quot; <i>COLM 2024</i> (2024).'
---

**Summary**

Many models activate a fixed number of specialist modules for every input. AdaMoLE learns a threshold for each input and activates the LoRA modules that meet it. With the same number of available modules, this approach improved results on several language and reasoning tasks.
