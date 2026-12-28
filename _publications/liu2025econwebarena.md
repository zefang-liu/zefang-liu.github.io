---
title: "EconWebArena: Benchmarking Autonomous Agents on Economic Tasks in Realistic Web Environments"
authors: "<b>Zefang Liu</b>, Yinzhu Quan"
collection: publications
category: conferences
permalink: /publication/liu2025econwebarena
excerpt: "EconWebArena is a benchmark of 360 human-curated tasks from real websites that evaluates autonomous agents' ability to perform complex, multimodal economic reasoning and web navigation using authoritative sources."
excerpt_zh: "EconWebArena 包含360项从真实网站中人工筛选的任务，用于评估智能体浏览网页、解读多模态信息并利用权威数据进行经济推理的能力。"
date: 2026-07-04
venue: 'ACL 2026 Workshop on Generation, Evaluation and Metrics (GEM) <strong>(Oral)</strong>'
venue_zh: "ACL 2026生成、评估与度量研讨会（GEM）<strong>（口头报告）</strong>"
confurl: 'https://gem-workshop.com/'
weburl: 'https://econwebarena.github.io'
paperurl: 'https://aclanthology.org/2026.gem-main.67/'
dataurl: 'https://huggingface.co/datasets/EconWebArena/EconWebArena'
posterurl: /files/liu2025econwebarena_acl2026_poster.pdf
slidesurl: /files/liu2025econwebarena_slides.pdf
codeurl: 'https://github.com/econwebarena/BrowserGym/tree/econ-web-arena/browsergym/econwebarena'
citation: 'Liu, Zefang, and Quan, Yinzhu. &quot;EconWebArena: Benchmarking Autonomous Agents on Economic Tasks in Realistic Web Environments.&quot; <i>Proceedings of the Fifth Workshop on Generation, Evaluation and Metrics (GEM)</i>, 779-796 (2026).'
---

**Abstract**

We introduce EconWebArena, a benchmark for evaluating autonomous agents on complex, multimodal economic tasks in realistic web environments. The benchmark comprises 360 curated tasks from 82 authoritative websites spanning domains such as macroeconomics, labor, finance, trade, and public policy. Each task challenges agents to navigate live websites, interpret structured and visual content, interact with real interfaces, and extract precise, time-sensitive data through multi-step workflows. We construct the benchmark by prompting multiple large language models (LLMs) to generate candidate tasks, followed by rigorous human curation to ensure clarity, feasibility, and source reliability. Unlike prior work, EconWebArena emphasizes fidelity to authoritative data sources and the need for grounded web-based economic reasoning. We evaluate a diverse set of state-of-the-art multimodal LLMs as web agents, analyze failure cases, and conduct ablation studies to assess the impact of visual grounding, plan-based reasoning, and interaction design. Our results reveal substantial performance gaps and highlight persistent challenges in grounding, navigation, and multimodal understanding, positioning EconWebArena as a rigorous testbed for economic web intelligence.

[arXiv version](https://arxiv.org/abs/2506.08136)
