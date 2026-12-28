---
title: "A Multi-Region Multi-Timescale Burning Plasma Dynamics Model for Tokamaks"
authors: "<b>Zefang Liu</b>, Weston M. Stacey"
collection: publications
category: conferences
permalink: /publication/liu2021multi
excerpt: 'This paper develops a multi-region, multi-timescale transport model to simulate burning plasma dynamics in tokamaks, addressing energy transport and radiation effects to prevent thermal runaway instability in ITER scenarios.'
excerpt_zh: "我们用多区域、多时间尺度输运模型模拟托卡马克中的燃烧等离子体，研究能量输运和辐射如何影响 ITER 的热稳定性。"
date: 2021-11-11
venue: '63rd Annual Meeting of the APS Division of Plasma Physics'
venue_zh: "美国物理学会（APS）等离子体物理分会第63届年会"
slidesurl: /files/liu2021multi_slides.pdf
confurl: 'https://meetings.aps.org/Meeting/DPP21/Session/UP11.87'
codeurl: 'https://github.com/zefang-liu/NeuralPlasmaODE'
citation: 'Liu, Zefang, and Weston Stacey. &quot;A Multi-Region Multi-Timescale Burning Plasma Dynamics Model for Tokamaks.&quot; <i>APS Division of Plasma Physics Meeting Abstracts</i>. Vol. 2021. 2021.'
---

**Abstract**

Controlled thermonuclear fusion in tokamaks brings forth demands for burning plasma space-time dynamics computations. The deuterium-tritium fusion generates energetic alpha particles in the plasma core, which will collisionally transfer their energies first to core electrons and slightly later to core ions. The heated core electrons will produce electron cyclotron radiation, thereby transferring energy to the edge plasma and wall. The heated core electrons will also collisionally heat core ions on a slightly longer timescale, which can increase the core fusion reaction rate and possibly lead to a thermal runaway instability. Once energy is radiated or transported from the core to the edge, it will be radiated by seeded impurities in the edge plasma. The various timescales of radiation and transport in and among the different regions will determine the dynamics of the plasma. We are developing a multi-region multi-timescale transport model to simulate burning plasma dynamics in tokamaks. The core, edge, scrape-off layer (SOL), and divertor will be modeled as nodes, within and among which internodal transport and radiation will be calculated. The internodal transport times will be computed both theoretically and by comparison with DIII-D experiments. This model subsequently will be extrapolated to simulate ITER fusion plasmas and used to study the possibility of a fusion thermal runaway instability.
