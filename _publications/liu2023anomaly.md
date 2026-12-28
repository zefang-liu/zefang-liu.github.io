---
title: "Anomaly Detection of Command Shell Sessions based on DistilBERT: Unsupervised and Supervised Approaches"
authors: "<b>Zefang Liu</b>, John F. Buford"
collection: publications
category: conferences
permalink: /publication/liu2023anomaly
excerpt: 'This paper leverages DistilBERT for anomaly detection in Unix shell sessions using both unsupervised and supervised methods, demonstrating effective detection of anomalous behavior with minimal data labeling.'
excerpt_zh: "我们采用监督和无监督两种方法，用 DistilBERT 识别 Unix 命令行会话中的异常行为，减少对人工标注的依赖。"
date: 2023-10-01
venue: '2023 Conference on Applied Machine Learning in Information Security (CAMLIS)'
venue_zh: "2023年信息安全中的机器学习应用会议（CAMLIS）"
paperurl: 'https://arxiv.org/abs/2310.13247'
slidesurl: /files/liu2023anomaly_slides.pdf
confurl: 'https://www.camlis.org/camlis-2023'
citation: 'Liu, Zefang, and John Buford. &quot;Anomaly detection of command shell sessions based on distilbert: Unsupervised and supervised approaches.&quot; <i>arXiv preprint arXiv:2310.13247</i> (2023).'
---

**Abstract**

Anomaly detection in command shell sessions is a critical aspect of computer security. Recent advances in deep learning and natural language processing, particularly transformer-based models, have shown great promise for addressing complex security challenges. In this paper, we implement a comprehensive approach to detect anomalies in Unix shell sessions using a pretrained DistilBERT model, leveraging both unsupervised and supervised learning techniques to identify anomalous activity while minimizing data labeling. The unsupervised method captures the underlying structure and syntax of Unix shell commands, enabling the detection of session deviations from normal behavior. Experiments on a large-scale enterprise dataset collected from production systems demonstrate the effectiveness of our approach in detecting anomalous behavior in Unix shell sessions. This work highlights the potential of leveraging recent advances in transformers to address important computer security challenges.
