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

<ul class="experience">
  <li><span>Applied Researcher <span class="organization">Capital One</span></span> <span class="dates">Apr 2025 – Present</span></li>
  <li><span>Applied AI/ML Senior Associate <span class="organization">JPMorganChase</span></span> <span class="dates">Feb 2022 – Apr 2025</span></li>
  <li><span>Applied AI/ML Summer Associate <span class="organization">JPMorganChase</span></span> <span class="dates">Jun 2021 – Aug 2021</span></li>
</ul>

## Education

<ul class="experience">
  <li><span>Ph.D. in Nuclear Engineering <span class="organization">Georgia Institute of Technology</span></span> <span class="dates">May 2018 – Aug 2022</span></li>
  <li><span>M.S. in Computational Science and Engineering <span class="organization">Georgia Institute of Technology</span></span> <span class="dates">May 2018 – Dec 2021</span></li>
  <li><span>M.S. in Aerospace Engineering <span class="organization">Georgia Institute of Technology</span></span> <span class="dates">Aug 2016 – May 2018</span></li>
  <li><span>B.E. in Energy and Power Engineering <span class="organization">Shandong University</span></span> <span class="dates">Sep 2012 – Jun 2016</span></li>
</ul>

## Publications

<ul class="paper-list">
    {% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
    {% endfor %}
</ul>
