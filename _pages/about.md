---
layout: archive
title: "About Me"
permalink: /
author_profile: true
redirect_from:
  - /about/
---

{% include base_path %}

Hi! I’m an applied researcher at Capital One, working on large language models, speech recognition, and multi-agent systems. Previously, I was a machine learning scientist at JPMorganChase, where I applied natural language processing to cybersecurity. I received my PhD in Nuclear Engineering from Georgia Tech, specializing in computational plasma physics.

## Work Experience

* Applied Researcher, Capital One, Apr 2025 – Present
* Applied AI/ML Senior Associate, JPMorganChase, Feb 2022 – Apr 2025
* Applied AI/ML Summer Associate, JPMorganChase, Jun 2021 – Aug 2021

## Education

* Ph.D. in Nuclear Engineering, Georgia Institute of Technology, May 2018 – Aug 2022
* M.S. in Computational Science and Engineering, Georgia Institute of Technology, May 2018 – Dec 2021
* M.S. in Aerospace Engineering, Georgia Institute of Technology, Aug 2016 – May 2018
* B.E. in Energy and Power Engineering, Shandong University, Sep 2012 – Jun 2016

## Publications

<ul>
    {% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
    {% endfor %}
</ul>
