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

My research interests include LLM serving systems, KV cache management, and distributed LLM inference.


# 📝 Publications 

- **[ICLR'27]** **Yi Zhong**, Jinlong Pang, Cheng-Wei Ching, Chaeeun Kim, Rui Zhang, Chen Qian, Liting Hu. "Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse".
- **[APSys'26]** Rui Zhang, Chaeeun Kim, Cheng-Wei Ching, **Yi Zhong**, Liting Hu. "A Policy-Driven Runtime Layer for Agentic LLM Serving".
- **[TMC'24]** Ruiting Zhou, Yifan Zeng, Lei Jiao, **Yi Zhong**, Liujing Song. "Online and Predictive Coordinated Cloud-Edge Scrubbing for DDoS Mitigation".
- **[SECON'22]** **Yi Zhong**, Lei Jiao, Ruiting Zhou, Liujing Song. "On-Demand or On-Premises: Online Mitigation of DDoS Attacks via Cloud-Edge Coordination".
- **[TCC'22]** Ruiting Zhou, Jinlong Pang, Qin Zhang, Chuan Wu, Lei Jiao, **Yi Zhong**, Zongpeng Li. "Online Scheduling Algorithm for Heterogeneous Distributed Machine Learning Jobs".

# 📖 Educations
- *2025.09 - now*, Ph.D. in Computer Science and Engineering, University of California, Santa Cruz. Advisors: Prof. Liting Hu and Prof. Chen Qian.
- *2020.09 - 2022.06*, M.Eng. in Electronic Information Engineering, Wuhan University. Advisor: Prof. Ruiting Zhou.
- *2016.09 - 2020.06*, B.Eng. in Information Management and Information System (Minor in Computer Science and Technology), Wuhan University.

# 💼 Work Experience
- *2022.06 - 2025.06*, Software Developer, ByteDance, Shanghai, China.
  - *Multi-agent Billing Assistant*: Developed a billing agent in a hierarchical multi-agent system using the A2A protocol, supporting intent-based task routing from a host agent. Designed structured inter-agent contracts and integrated internal APIs and an LLM service to automate end-to-end billing workflows.
  - *Real-time Billing System*: Developed billing data pipelines using a producer–consumer architecture to batch real-time updates into MySQL. Built a real-time analytics pipeline using Flink and ClickHouse to enable low-latency queries over billions of billing records, supporting customized reporting and analytics.