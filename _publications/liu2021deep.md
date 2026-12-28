---
title: "Deep Reinforcement Learning based Group Recommender System"
authors: "<b>Zefang Liu</b>, Shuran Wen, Yinzhu Quan"
collection: publications
category: preprints
permalink: /publication/liu2021deep
excerpt: 'This paper introduces a Deep Reinforcement learning-based Group Recommender System (DRGR) using actor-critic networks and the deep deterministic policy gradient algorithm.'
excerpt_zh: "DRGR 将深度强化学习用于群体推荐，结合 Actor-Critic 网络和深度确定性策略梯度算法，为一组用户共同挑选推荐内容。"
date: 2021-06-01
venue: 'arXiv:2106.06900'
paperurl: 'https://arxiv.org/abs/2106.06900'
slidesurl: /files/liu2021deep_slides.pdf
codeurl: 'https://github.com/zefang-liu/group-recommender'
citation: 'Liu, Zefang, Shuran Wen, and Yinzhu Quan. &quot;Deep Reinforcement Learning based Group Recommender System.&quot; <i>arXiv preprint arXiv:2106.06900</i> (2021).'
---

**Abstract**

Group recommender systems are widely used in current web applications. In this paper, we propose a novel group recommender system based on the deep reinforcement learning. We introduce the MovieLens data at first and generate one random group dataset, MovieLens-Rand, from it. This randomly generated dataset is described and analyzed. We also present experimental settings and two state-of-art baselines, AGREE and GroupIM. The framework of our novel model, the Deep Reinforcement learning based Group Recommender system (DRGR), is proposed. Actor-critic networks are implemented with the deep deterministic policy gradient algorithm. The DRGR model is applied on the MovieLens-Rand dataset with two baselines. Compared with baselines, we conclude that DRGR performs better than GroupIM due to long interaction histories but worse than AGREE because of the self-attention mechanism. We express advantages and shortcomings of DRGR and also give future improvement directions at the end.
