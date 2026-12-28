---
title: "Optimizing External Sources for Controlled Burning Plasma in Tokamaks with Neural Ordinary Differential Equations"
authors: "<b>Zefang Liu</b>, Weston M. Stacey"
collection: publications
category: preprints
permalink: /publication/liu2025optimizing
excerpt: "We used a plasma model to work out how much fuel and heating a tokamak needs to reach a target state."
excerpt_zh: "我们用等离子体模型反推托卡马克达到目标状态所需的燃料和加热功率。"
date: 2025-07-13
venue: 'arXiv:2507.09431'
paperurl: 'https://arxiv.org/abs/2507.09431'
codeurl: 'https://github.com/zefang-liu/NeuralPlasmaODE'
citation: 'Liu, Zefang, and Weston M. Stacey. &quot;Optimizing External Sources for Controlled Burning Plasma in Tokamaks with Neural Ordinary Differential Equations.&quot; <i>arXiv preprint arXiv:2507.09431</i> (2025).'
---

**Summary**

Starting from a target for how plasma density or temperature should change over time, we worked backward to find the required inputs. NeuralPlasmaODE simulates the plasma response, and we adjust inputs such as heating power until the simulated values approach the target.
