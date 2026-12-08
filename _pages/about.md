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

Hi! I'm Zhongcheng Zhang (张忠诚), a Postdoctoral Fellow at the [University of New South Wales (UNSW)](https://www.unsw.edu.au/), where I work with Prof. [Jingling Xue](https://www.cse.unsw.edu.au/~jingling/). I received my Ph.D. from the    [Institute of Computing Technology, Chinese Academy of Sciences](http://www.ict.ac.cn/), under the supervision of Prof. [Xiaobing Feng](http://www.ict.ac.cn/sourcedb/cn/jssrck/200909/t20090917_2496613.html) and [Ying Liu](http://www.ict.ac.cn/sourcedb/cn/jssrck/202201/t20220111_6338879.html).

My research aims to optimize computation and resource utilization across the software–hardware stack through compiler and system design. My current research focuses on **compilers and runtime systems for fully homomorphic encryption (FHE).**

# 💡 Research Philosophy

<div style="border-left: 4px solid #969da3;
            border-radius: 2px;
            padding: 0.5em 1.2em;
            margin: 1em 0;
            text-align: left;">

  <div style="font-family: Georgia, serif;
              font-size: 1.15em;
              font-style: italic;">
    The limits of my language mean the limits of my world.
  </div>

  <div style="font-size: 0.85em;
              color: #777;
              margin-top: 0.6em;">
    — Ludwig Wittgenstein, <em>Tractatus Logico-Philosophicus</em>, 5.6
  </div>

</div>

Computer science is often viewed as the art of managing complexity through abstraction. Yet the role of abstraction extends beyond hiding unnecessary details: abstractions are also languages through which we express, structure, and reason about computation. I believe that **the semantic expressiveness of an abstraction shapes the boundaries of its optimization space.**

My research is driven by concrete optimization problems rather than confined to existing abstraction boundaries, particular layers of the computing stack, or specific optimization techniques. I seek to rethink and design abstractions within and across layers of the computing stack to expose previously hidden semantics and unlock new optimization opportunities.

Ultimately, my goal is not merely to find better solutions within an existing optimization space, but to **expand the optimization space itself through principled abstraction design.**


# 📝 Publications 
- **SlotFit: Throughput-Oriented Packing for FHE Transformer Inference under Dynamic Inputs**<br> by Yuechen Mu, Guangli Li, Qihan Cai, **Zhongcheng Zhang**, Qiuchu Yu, Xiaobing Feng, Huimin Cui and Jingling Xue. 23rd Annual IEEE/ACM International Symposium on Code Generation and Optimization (**CGO**), 2027.
- **HaloED: Halo-Preserving Encrypted CNN Encoder-Decoder Inference under CKKS.**<br> by Qihan Cai, Guangli Li, Yibing Xu, Yuechen Mu, Qiuchu Yu, **Zhongcheng Zhang** and Jingling Xue. 23rd Annual IEEE/ACM International Symposium on Code Generation and Optimization (**CGO**), 2027.
- **Qiwu: Exploiting Ciphertext-Level SIMD Parallelism in Homomorphic Encryption Programs**<br>
by **Zhongcheng Zhang**, Ying Liu, Yuyang Zhang, Zhenchuan Chen, Jiacheng Zhao, XiaoBing Feng, Huimin Cui and Jingling Xue. 21st Annual IEEE/ACM International Symposium on Code Generation and Optimization (**CGO**), 2025.
- **OCCAMY: Elastically Sharing an On-chip SIMD Co-processor Across Multiple Cores**<br>
by **Zhongcheng Zhang**, Yan Ou, Ying Liu, Chenxi Wang, Yongbin Zhou, Xiaoyu Wang, Yuyang Zhang, Yucheng Ouyang, Jiahao Shan, Ying Wang, Jingling Xue, Huimin Cui, Xiaobing Feng. The ACM International Conference on Architectural Support for Programming Languages and Operating Systems (**ASPLOS**), 2023.
- **Portable and Scalable All-Electron Quantum Perturbation Simulations on Exascale Supercomputers**<br>
by Zhikun Wu, Yangjun Wu, Ying Liu, Honghui Shang, Yingxiang Gao, **Zhongcheng Zhang**, Yuyang Zhang, Yingchi Long, Xiaobing Feng, Huimin Cui. International Conference for High Performance Computing, Networking, Storage and Analysis (**SC**), 2023.
- **OpenCL-Accelerated First-Principles All-Electron Quantum Perturbation Calculations on HPC Resources** <br>
by Zhikun Wu, Honghui Shang, Yangjun Wu, **Zhongcheng Zhang**, Ying Liu, Yuyang Zhang, Yucheng Ouyang, Huimin Cui, Xiaobing Feng. Theoretical and Computational Chemistry, 2023.

# 📋 Academic Service
**Program Committee Member**
- **2027:** [CC](https://conf.researchr.org/home/CC-2027), [ISSTA](https://conf.researchr.org/home/issta-2027).

# 🎖 Honors and Awards
- *2024*, Excellent Teaching Assistant.
- *2023*, National Scholarship for Doctoral Students.
- *2023*, Top 100 Chips achievements: Chip100 (2022-2023).
- *2020*, Outstanding Graduate of Shandong Province.
- *2019*, School Council Scholarship.
- *2018*, National First Prize of China Software Cup.

<span class='anchor' id='-teaching-experience'></span>
# 📚Teaching Experience
- Teaching Assistant, Compilation Principle, University of Chinese Academy of Sciences (Spring 2024)
- Teaching Assistant, Compilation Principle, University of Chinese Academy of Sciences (Spring 2023)

<span class='anchor' id='-experience'></span>
# 🎓 Education and Experience
- **2026.05 – Present**, Postdoctoral Fellow, UNSW Sydney.
- **2024.11 – 2026.05**, Research Intern, Ant Group.
- **2020.09 – 2025.12**, Ph.D., ICT, CAS.
- **2021.09 – 2022.06**, Research Intern, Huawei.
- **2016.09 – 2020.06**, Bachelor's Degree, SDUST.

# 🎶 Beyond Research

<div style="border-left: 4px solid #969da3;
            border-radius: 2px;
            padding: 0.5em 1.2em;
            margin: 1em 0;
            text-align: left;">

  <div style="font-family: Georgia, serif;
              font-size: 1.15em;
              font-style: italic;">
    In these things there lies a deep meaning; Yet when we would express it, words suddenly fail us.
  </div>

  <div style="margin-top: 0.5em;">
    此中有真意，欲辨已忘言。
  </div>

  <div style="font-size: 0.85em;
              color: #777;
              margin-top: 0.6em;">
    — Yuanming Tao (陶渊明), <em>Drinking Wine V</em>,
    translated by Arthur Waley
  </div>

</div>

If you have made it this far, let me share something beyond computer science, and perhaps even beyond words: the guqin (古琴), an ancient Chinese seven-stringed instrument. Outside of research, I enjoy playing and listening to guqin music as a way to unwind. With a history spanning more than 3,000 years, the guqin holds a special place in Chinese culture. Deeply rooted in philosophy, literature, and intellectual traditions, it has long served as a means of self-cultivation and connecting with nature, expressing what words alone cannot convey.

For those curious about its history and cultural significance, I highly recommend [Qin (古琴的故事)](https://www.silkqin.com/11misc/lindquist.htm) by the Swedish sinologist Cecilia Lindqvist (林西莉), as well as this [interview](https://www.youtube.com/watch?v=fi4K3byuMiI) with her. One of my favorite moments in the interview is her observation that traditional Chinese scholars could be Confucians by day and Taoists by night, fulfilling their responsibilities to society while seeking freedom and tranquility in their inner world.

Here are some traditional Guqin pieces I would recommend:

- [Flowing Water (流水)](https://www.youtube.com/watch?v=Ninn-CfAMy8) — From gentle mountain streams to powerful rivers, the music captures the many forms of flowing water. Pinghu Guan's recording was included on the Voyager Golden Records in 1977.

- [Drunken Ecstasy (酒狂)](https://www.youtube.com/watch?v=6lk918gBiXA) — Wild yet composed, expressing the desire to escape worldly troubles while remaining true to oneself.

- [Wild Geese Descending on the Sandbank (平沙落雁)](https://www.youtube.com/watch?v=WkGHBT0F-O4) — Embodies the traditional Guqin aesthetic of purity, subtlety, simplicity, and depth.

- [The Drunken Fisherman's Evening Song (醉渔唱晚)](https://www.youtube.com/watch?v=B16g4yRKahA) — Lively and free-spirited, capturing the carefree life of a fisherman singing at dusk.

- [Prelude to a Beautiful Night (良宵引)](https://www.youtube.com/watch?v=cgcmLAyLg_4) — Short and elegant, with the quiet beauty of a peaceful evening.

- [Autumn Thoughts at Dongting Lake (洞庭秋思)](https://www.youtube.com/watch?v=ElmR3VDY-44) — Evokes the vast autumn scenery of Dongting Lake and a sense of deep contemplation.

If traditional Guqin music feels a little unfamiliar to your ears, you might enjoy a modern arrangement instead: [Unsullied (不染)](https://www.youtube.com/watch?v=h0AAFhx3RmA), which has attracted over 18 million views on YouTube.

Happy listening!

<div style="text-align: center; margin: 2em 0;">

  <div style="font-family: Georgia, serif;
              font-size: 3em;
              line-height: 1;
              color: #aaa;">
    &ldquo;
  </div>

  <div style="font-family: Georgia, serif;
              font-size: 1.15em;
              font-style: italic;
              line-height: 1.6;">
    In these things there lies a deep meaning;<br>
    Yet when we would express it, words suddenly fail us.
  </div>

  <div style="font-family: 'Noto Serif SC', 'Songti SC', SimSun, serif;
              font-size: 1.1em;
              margin-top: 0.8em;">
    此中有真意，欲辨已忘言。
  </div>

  <div style="font-size: 0.85em;
              color: #777;
              margin-top: 0.8em;">
    — Tao Yuanming (陶渊明), <em>Drinking Wine V</em>
    (c. 417 CE), translated by Arthur Waley (1918)
  </div>

</div>