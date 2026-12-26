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
Hi, I’m Luo Run (🥕🏃‍♂️). I am an Ph.D. student in National University of Singapore. I received my Master's degree in Computer Technology from the University of Chinese Academy of Sciences (UCAS) in 2026. Prior this, I received my Bachelor's degree in Software Engineering from Huazhong University of Science and Technology (HUST) in 2023.  My research interests focus on Diffusion Model, Multi-modal Learning, and Large Language Models. I am currently exploring a unified omnimodal foundational model involving vision, audio, and text modalities, and I hope to see the model generate synergy and benefit from both generation and understanding via code policy method, thereby extending the intelligence boundaries of existing models. I firmly believe that it can unify the paradigms of world models and vision-language-action models, and through this, benefit interaction intelligence across different physical devices and the real world.

My reseach style is practical and useful (经世致用). For more information, please see my [[CV]](https://rainbowluocs.github.io/assets/cv_luorun.pdf)


# 🔥 News
- *2026.11*: &nbsp;🎉🎉 After one year hard working, we release Gamer: A Generalist Foundation Model for Game Agent! (A Skydive-style Model for Digital AAA Game and Physical Robot)
- *2026.04*: &nbsp;🎉🎉 Two papers are accepted by ACL 2026.
- *2026.01*: &nbsp;🎉🎉 Two papers are accepted by ICLR 2026.
- *2025.09*: &nbsp;🎉🎉 Two papers are accepted by NeurIPS 2025.
- *2025.05*: &nbsp;🎉🎉 Two papers are accepted by ACL 2025.
- *2025.01*: &nbsp;🎉🎉 One paper is accepted by ICLR 2025.
- *2024.11*: &nbsp;🎉🎉 Two paper is accepted by AAAI 2024.
- *2024.07*: &nbsp;🎉🎉 One paper is accepted by EMNLP 2024.
- *2024.04*: &nbsp;🎉🎉 Join **Tongyi Lab@Beijing** for a internship.
- *2024.04*: 🎉🎉 Two papers are accepted by ACL 2024.
- *2023.11*: 🎉🎉 One paper is accepted by AAAI 2023.
- *2022.11*: 🎉🎉 One paper is accepted by AAAI 2022.
- *2022.03*: 🎉🎉 I trained the first large language model of my life, based on a 4.7B GPT-2 with 1B tokens, at [[ASC2022]](https://github.com/RainBowLuoCS/Yuan-ASC2022-).

# 📝 Selected Publications 
\* indicates equal contribution
- Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agents. **Arxiv**.<br>
**Run Luo**, Kuan Zhang, Qi Deng, Yukun Chen, Zhihao Yang, Yufei Zhang, Renrong Hu, Yi Zhang, <br> Yinhe Zheng, Xiaobo Xia, Dawei Jiang, Shaoqing Ren <br>
[[Project Page]](https://mihoyo-gamer.github.io/) [[Code]](https://github.com/RainBowLuoCS/Gamer)
- NExT-OMNI: Towards Any-to-Any Omnimodal Foundation Models with Discrete Flow Matching. **ICLR 2026**.<br>
**Run Luo**, Xiaobo Xia, Lu Wang, Longze Chen, Renke Shan, Jing Luo, Min Yang, Tat-Seng Chua <br>
[[Paper]](https://arxiv.org/abs/2510.13721) [[Code]](https://github.com/ritzz-ai/NExT-OMNI)
- GUI-R1 : A Generalist R1-Style Vision-Language Action Model For GUI Agents. **Arxiv**<br>
**Run Luo**, Lu Wang, Wanwei He, Longze Chen, Jiaming Li, Min Yang, Xiaobo Xia <br>
[[Paper]](https://arxiv.org/abs/2504.10458) [[Code]](https://github.com/ritzz-ai/GUI-R1)
- OpenOmni: Advancing Open-Source Omnimodal Large Language Models with Progressive Multimodal Alignment and Real-Time Self-Aware Emotional Speech Synthesis. **NeurIPS 2025**. <br>
**Run Luo**, Ting-En Lin, Haonan Zhang, Yuchuan Wu, Xiong Liu, Min Yang, Yongbin Li, Longze Chen, Jiaming Li, Lei Zhang, Xiaobo Xia, Hamid Alinejad-Rokny, Fei Huang <br>
[[Paper]](https://arxiv.org/pdf/2501.04561) [[Code]](https://github.com/RainBowLuoCS/OpenOmni)
- VCM: Vision Concept Modeling with Adaptive Vision Token Compression. **NeurIPS 2025**. <br>**Run Luo**, Renke Shan, Longze Chen, Ziqiang Liu, Lu Wang, Min Yang, Xiaobo Xia <br>
[[Paper]](https://arxiv.org/abs/2504.19627) [[Code]](https://github.com/RainBowLuoCS/VCM)
- OmniCharacter: Towards Immersive Role-Playing Agents with Seamless Speech-Language Personality Interaction. **ACL 2025**. <br>
Haonan Zhang*, **Run Luo\***, Xiong Liu, Yuchuan Wu, Ting-En Lin, Pengpeng Zeng, QIANG QU, Feiteng Fang, Min Yang, Lianli Gao, Jingkuan Song, Fei Huang, Yongbin Li<br>
[[Paper]](https://www.arxiv.org/pdf/2505.20277) [[Code]](https://github.com/zchoi/OmniCharacter)
- MMEvol: Empowering Multimodal Large Language Models with Evol-Instruct. **ACL 2025（Findings）**.  <br>
**Run Luo**, Haonan Zhang, Longze Chen, Ting-En Lin, Xiong Liu, Yuchuan Wu, Min Yang, Minzheng Wang, Pengpeng Zeng, Lianli Gao, Heng Tao Shen, Yunshui Li, Xiaobo Xia, Fei Huang, Jingkuan Song, Yongbin Li <br>
[[Project Page]](https://mmevol.github.io/home_page.html) [[Paper]](https://arxiv.org/pdf/2409.05840) [[Code]](https://github.com/RainBowLuoCS/MMEvol)
- DEEM: Diffusion models serve as the eyes of large language models for image perception. **ICLR 2025** **Spotlight**. <br>
**Run Luo**, Yunshui Li, Longze Chen, Wanwei He, Ting-En Lin, Ziqiang Liu, Lei Zhang, Zikai Song, Xiaobo Xia, Tongliang Liu, Min Yang, Binyuan Hui <br>
[[Paper]](https://arxiv.org/abs/2405.15232) [[Code]](https://github.com/RainBowLuoCS/DEEM)
- DiffusionTrack: Diffusion Model For Multi-Object Tracking. **AAAI 2023**. <br>
**Run Luo**, Zikai Song, Lintao Ma, Jinlin Wei, Wei Yang, Min Yang<br>
[[Paper]](https://arxiv.org/abs/2308.09905) [[Code]](https://github.com/RainBowLuoCS/DiffusionTrack)
- Compact Transformer Tracker with Correlative Masked Modeling. **AAAI 2022**. <br>Zikai Song\*, **Run Luo\***, Junqing Yu, Chen Yi-Ping Phoebe, Wei Yang<br>
[[Paper]](https://arxiv.org/abs/2301.10938) [[Code]](https://github.com/HUSTDML/CTTrack)

# 🎖 Honors and Scholarships
- 2026.05 President's Award of University of Chinese Academy of Sciences (中国科学院院长奖(**Master Only**) Top ~0.15%)
- 2025.10 National Scholarship (国家奖学金 Top ~1%).

# 📖 Educations
- 2026.08 - present, **National University of Singapore**, Ph.D. of Computer Science.
- 2023.09 - 2026.06, **University of Chinese Academy of Sciences**, Master of Computer Technology.
- 2019.09 - 2023.06, **Huazhong University of Science and Technology**, Bachelor of Software Engineering.

# 💻 Internships
- *2024.11 - 2026.08*, [miHoYo](https://www.mihoyo.com/), miHoYo Pretrain Group, China.
- *2024.04 - 2024.11*, [Tongyi Lab](https://careers-tongyi.alibaba.com/home?lang=zh), Alibaba Group, China.

# 💬 Services
 Reviewer for CVPR23-25, ICCV25, ICLR25-26, ICML25, NIPS24-25, AAAI22-26, ACL24-25, EMNLP24-25, ACM MM 23-25 etc.

<a href="https://www.easycounter.com/">
<img src="https://www.easycounter.com/counter.php?runluo"
border="0" alt="Free Web Counters"></a> 

visitors since Oct. 2025

<a href="https://mapmyvisitors.com/web/1c9q8"  title="Visit tracker"><img src="https://mapmyvisitors.com/map.png?d=LqLRR3x5l8fpxTap1POG8QKwiedM9HEPCU8vFXbozTk&cl=ffffff" /></a>

