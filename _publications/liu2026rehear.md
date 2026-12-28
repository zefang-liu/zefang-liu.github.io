---
title: "ReHear: Iterative Pseudo-Label Refinement for Semi-Supervised Speech Recognition via Audio Large Language Models"
authors: "<b>Zefang Liu</b>, Chenyang Zhu, Sangwoo Cho, Shi-Xiong Zhang"
collection: publications
category: conferences
permalink: /publication/liu2026rehear
excerpt: "ReHear checks machine-generated transcripts against the original audio before using them to train a speech recognizer."
excerpt_zh: "ReHear 先对照原始音频核查并修正机器生成的转写文本，再用这些文本训练语音识别模型。"
date: 2026-09-30
venue: "NeurIPS 2026 Workshop on Real-Time Conversational Agents (RTCA)"
venue_zh: "NeurIPS 2026实时对话智能体研讨会（RTCA）"
paperurl: "https://arxiv.org/abs/2602.18721"
posterurl: /files/liu2026rehear_poster.pdf
confurl: "https://rtcaneurips26.github.io/"
citation: "Zefang Liu, Chenyang Zhu, Sangwoo Cho, Shi-Xiong Zhang. &quot;ReHear: Iterative Pseudo-Label Refinement for Semi-Supervised Speech Recognition via Audio Large Language Models.&quot; <i>NeurIPS Workshop on Real-Time Conversational Agents (RTCA)</i> (2026)."
---

**Summary**

ReHear checks machine-generated transcripts against the original audio before using them to train a speech recognizer. An audio language model listens to each recording and corrects the proposed transcript. Repeating this process reduces the risk that the recognizer learns from its own mistakes.
