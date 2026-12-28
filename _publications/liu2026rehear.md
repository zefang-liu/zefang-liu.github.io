---
title: "ReHear: Iterative Pseudo-Label Refinement for Semi-Supervised Speech Recognition via Audio Large Language Models"
authors: "<b>Zefang Liu</b>, Chenyang Zhu, Sangwoo Cho, Shi-Xiong Zhang"
collection: publications
selected: true
category: conferences
permalink: /publication/liu2026rehear
excerpt: "ReHear checks machine-generated transcripts against the recording so a speech recognizer can learn from corrected examples."
excerpt_zh: "ReHear 对照录音修正机器转写的文字，再用修正后的文本训练语音识别模型。"
date: 2026-09-30
venue: "NeurIPS 2026 Workshop on Real-Time Conversational Agents (RTCA)"
venue_zh: "NeurIPS 2026实时对话智能体研讨会（RTCA）"
paperurl: "https://arxiv.org/abs/2602.18721"
posterurl: /files/liu2026rehear_poster.pdf
confurl: "https://rtcaneurips26.github.io/"
citation: "Zefang Liu, Chenyang Zhu, Sangwoo Cho, Shi-Xiong Zhang. &quot;ReHear: Iterative Pseudo-Label Refinement for Semi-Supervised Speech Recognition via Audio Large Language Models.&quot; <i>NeurIPS Workshop on Real-Time Conversational Agents (RTCA)</i> (2026)."
---

**Summary**

A speech recognizer trained on its own transcripts can repeat its mistakes. ReHear gives an audio language model both the recording and the transcript so it can correct errors before the next round of training. Repeating this process improved recognition across multiple benchmarks.
