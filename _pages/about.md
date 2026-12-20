---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am now a second-year PhD student at [University of California, Santa Cruz](https://www.ucsc.edu/), CSE. I am co-advised by [Prof. Chen Qian](https://qianlabucsc.github.io/) and [Prof. Liting Hu](https://people.ucsc.edu/~lhu82/).

From 2022 to 2025, I worked at [ByteDance - Volcengine](https://www.volcengine.com/) in Shanghai, working on backend development tasks supervised by Yuxing He.

I received my MEng degree from Wuhan University, supervised by [Prof. Ruiting Zhou](https://ruitingzhou.wordpress.com/), and my BEng degree in Information Management and Information Systems, also from Wuhan University.

My research interests include LLM inference acceleration and KV cache management. Feel free to contact me at <a href="mailto:yzhong76@ucsc.edu" style="white-space: nowrap;">yzhong76 [at] ucsc.edu</a>.


# 📝 Publications 

<sup>*</sup> denotes equal contribution.

- **[ICLR'27]** **Yi Zhong**<sup>*</sup>, Jinlong Pang<sup>*</sup>, Cheng-Wei Ching, Chaeeun Kim, Rui Zhang, Chen Qian, Liting Hu. "Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse".
- **[APSys'26]** Rui Zhang, Chaeeun Kim, Cheng-Wei Ching, **Yi Zhong**, Liting Hu. "[A Policy-Driven Runtime Layer for Agentic LLM Serving](https://doi.org/10.1145/3838177.3841725)".
- **[TMC'24]** Ruiting Zhou, Yifan Zeng, Lei Jiao, **Yi Zhong**, Liujing Song. "[Online and Predictive Coordinated Cloud-Edge Scrubbing for DDoS Mitigation](files/TMC24.pdf)".
- **[SECON'22]** **Yi Zhong**, Lei Jiao, Ruiting Zhou, Liujing Song. "[On-Demand or On-Premises: Online Mitigation of DDoS Attacks via Cloud-Edge Coordination](files/SECON22.pdf)".
- **[TCC'22]** Ruiting Zhou, Jinlong Pang, Qin Zhang, Chuan Wu, Lei Jiao, **Yi Zhong**, Zongpeng Li. "[Online Scheduling Algorithm for Heterogeneous Distributed Machine Learning Jobs](https://doi.org/10.1109/TCC.2022.3143153)".

# 📖 Educations
- *2025.09 - now*, Ph.D. in Computer Science and Engineering, University of California, Santa Cruz. Advisors: Prof. Liting Hu and Prof. Chen Qian.
- *2020.09 - 2022.06*, M.Eng. in Electronic Information Engineering, Wuhan University. Advisor: Prof. Ruiting Zhou.
- *2016.09 - 2020.06*, B.Eng. in Information Management and Information System, Wuhan University.

# 💼 Work Experience
- *2022.06 - 2025.06*, Software Developer, ByteDance, Shanghai, China. Worked on large-scale real-time data processing systems and LLM agent applications.

# 📚 Teaching
- Teaching Assistant, CSE 80N: Introduction to Networking and the Internet (Spring 2027)
- Teaching Assistant, CSE 134: Embedded Operating Systems (Spring 2026, Fall 2026)
