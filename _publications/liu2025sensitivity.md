---
title: "Sensitivity Analysis of Transport and Radiation in NeuralPlasmaODE for ITER Burning Plasmas"
authors: "<b>Zefang Liu</b>, Weston M. Stacey"
collection: publications
category: conferences
permalink: /publication/liu2025sensitivity
excerpt: 'NeuralPlasmaODE enables sensitivity analysis of ITER plasmas, revealing the dominant factors influencing energy confinement and the self-regulating nature of temperature-dependent transport.'
excerpt_zh: "我们用 NeuralPlasmaODE 分析 ITER 等离子体对各项参数的敏感性，找出影响能量约束的主要因素，并研究随温度变化的输运过程如何实现自我调节。"
date: 2025-07-13
venue: '67th Annual Meeting of the APS Division of Plasma Physics'
venue_zh: "美国物理学会（APS）等离子体物理分会第67届年会"
paperurl: 'https://arxiv.org/abs/2507.09432'
codeurl: 'https://github.com/zefang-liu/NeuralPlasmaODE'
posterurl: /files/liu2025sensitivity_poster.pdf
citation: 'Liu, Zefang, and Weston M. Stacey. &quot;Sensitivity Analysis of Transport and Radiation in NeuralPlasmaODE for ITER Burning Plasmas.&quot; <i>APS Division of Plasma Physics Meeting Abstracts</i>. Vol. 2025. 2025.'
---

**Abstract**

Understanding how key physical parameters influence burning plasma behavior is critical for the reliable operation of ITER. In this work, we extend NeuralPlasmaODE, a multi-region, multi-timescale model based on neural ordinary differential equations, to perform a sensitivity analysis of transport and radiation mechanisms in ITER plasmas. Normalized sensitivities of core and edge temperatures and densities are computed with respect to transport diffusivities, electron cyclotron radiation (ECR) parameters, impurity fractions, and ion orbit loss (IOL) timescales. The analysis focuses on perturbations around a trained nominal model for the ITER inductive scenario. Results highlight the dominant influence of magnetic field strength, safety factor, and impurity content on energy confinement, while also revealing how temperature-dependent transport contributes to self-regulating behavior. These findings demonstrate the utility of NeuralPlasmaODE for predictive modeling and scenario optimization in burning plasma environments.
