---
title: "AutoBnB-RAG: Enhancing Multi-Agent Incident Response with Retrieval-Augmented Generation"
authors: "<b>Zefang Liu</b>, Arman Anwar"
collection: publications
category: conferences
permalink: /publication/liu2025autobnbrag
excerpt: 'AutoBnB-RAG adds retrieval-augmented generation to multi-agent incident response, improving coordination and decision-making in cyber incident simulations.'
excerpt_zh: "AutoBnB-RAG 将检索增强生成引入多智能体协作，帮助智能体在模拟网络安全事件中协调行动、制定应对方案。"
date: 2025-08-18
venue: 'ICDM 2025 Workshop on the Use of Large Language Models for Cybersecurity (LLM4Sec)'
venue_zh: "ICDM 2025大语言模型在网络安全中的应用研讨会（LLM4Sec）"
paperurl: 'https://doi.org/10.1109/ICDMW69685.2025.00141'
codeurl: 'https://github.com/zefang-liu/AutoBnB'
posterurl: /files/liu2025autobnbrag_poster.pdf
slidesurl: /files/liu2025autobnbrag_slides.pdf
confurl: 'https://llm4sec-workshop.github.io/index'
citation: 'Liu, Zefang and Anwar, Arman. &quot;AutoBnB-RAG: Enhancing Multi-Agent Incident Response with Retrieval-Augmented Generation.&quot; <i>IEEE International Conference on Data Mining Workshops (ICDMW)</i>, 1190-1199 (2025).'

---

**Abstract**

Incident response (IR) requires fast, coordinated, and well-informed decision-making to contain and mitigate cyber threats. While large language models (LLMs) have shown promise as autonomous agents in simulated IR settings, their reasoning is often limited by a lack of access to external knowledge. In this work, we present AutoBnB-RAG, an extension of the AutoBnB framework that incorporates retrieval-augmented generation (RAG) into multi-agent incident response simulations. Built on the Backdoors & Breaches (B&B) tabletop game environment, AutoBnB-RAG enables agents to issue retrieval queries and incorporate external evidence during collaborative investigations. We introduce two retrieval settings: one grounded in curated technical documentation (RAG-Wiki), and another using narrative-style incident reports (RAG-News). We evaluate performance across eight team structures, including newly introduced argumentative configurations designed to promote critical reasoning. To validate practical utility, we also simulate real-world cyber incidents based on public breach reports, demonstrating AutoBnB-RAG's ability to reconstruct complex multi-stage attacks. Our results show that retrieval augmentation improves decision quality and success rates across diverse organizational models. This work demonstrates the value of integrating retrieval mechanisms into LLM-based multi-agent systems for cybersecurity decision-making.
