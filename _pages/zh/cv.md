---
layout: archive
title: ""
permalink: /zh/cv/
lang: zh
author_profile: true
banner:
  image: /images/banner_cv_6x1.jpg
  title: true
  heading: "简历"
  alt: "无人机俯拍：Unitree Go2 走过实验室测试场的石墙边（真机）"
  position: "24% 50%"
---

{% include base_path %}

[📄 **下载完整简历（PDF，英文）**]( {{ base_path }}/files/Yuanjie_Lu.pdf ){: .btn .btn--primary target="_blank"}

教育经历
======
* **计算机科学博士（Ph.D.）**，乔治梅森大学（2021 年 8 月 – 至今）
  * 预计毕业时间：2027 年春季
  * 导师：[Erion Plaku](https://erionplaku.github.io/)（2022 – 2024），[Xuesu Xiao](https://people.cs.gmu.edu/~xiao/)（2024 – 至今）

* **计算机科学硕士（M.S.）**，乔治梅森大学（2019 年 8 月 – 2021 年 5 月）
  * 导师：David Lattanzi 与 Amarda Shehu

研究与工作经历
======
* **研究实习生，现为合作研究员**，2026 年 5 月 – 至今
  * 微软亚洲研究院（实习：2026 年 5 月 – 8 月）
  * 导师：[Dongsheng Li](https://www.microsoft.com/en-us/research/people/dongsli/) 与 [Dongqi Han](https://www.microsoft.com/en-us/research/people/dongqihan/)
  * 实习：基于 C++ / ROS 2 从零搭建导航框架，部署于 Unitree Go2，用于高度受限环境；统一运动规划器与强化学习运动控制策略的接口
  * 持续合作：四足机器人崎岖地形导航，为预训练的运动策略学习模型并用于规划（已投稿 RSS 2027）

* **合作研究员**，2026 年 1 月 – 至今
  * 罗格斯大学
  * 合作者：[Chengzhi Mao](https://chengzhi-mao.github.io/)
  * LLM/VLM 驱动的机器人导航，包括 APPLV（IROS 2026）

* **合作研究员**，2025 年 10 月 – 至今
  * 南佛罗里达大学
  * 合作者：[Xiaomin Lin](https://xiaominlin.github.io/)
  * LLM/VLM 驱动的地面与水下机器人导航：提出选题并设计底层导航框架，论文包括 CORAL（IROS 2026）和 CAVE-NAV（OCEANS 2026）

* **研究工程师实习生**，2025 年 5 月 – 2025 年 8 月
  * 约翰斯·霍普金斯大学，马里兰州巴尔的摩
  * 导师：[Tinoosh Mohsenin](https://eehpc.ece.jhu.edu/tinoosh-mohsenin/)
  * 带领 3 人团队，通过 ROS 1/2 桥接将自研 DDP 规划器与 CMU 开源导航框架集成，在 Unitree Go2 上实现自主探索
  * 在 Isaac Lab 中训练强化学习运动控制策略，并迁移到真机

* **访问研究员（远程）**，2024 年 11 月 – 2025 年 5 月
  * 牛津大学
  * 合作者：[Nick Hawes](https://www.robots.ox.ac.uk/~nickh/)
  * 面向地面机器人高速导航的动力学与自适应控制（DDP，IROS 2025）

* **Digital Innovation Summer Experiential Fellow（远程）**，2024 年 5 月 – 2024 年 8 月
  * 宇树科技 × RobotiXX 实验室，由乔治梅森大学数字创新研究院（IDIA）资助
  * 在 Unitree Go1 上融合 YOLO、RealSense 深度与激光雷达实现避障；在 Isaac Gym 中训练面向楼梯与非平坦地形的运动控制策略

代表性论文
======
* **[Navigate By Abstraction: Learning Accurate Quadruped Navigation on Rough Terrain](https://navigate-by-abstraction.github.io/nba-official-website/){:target="_blank"}**<br>
  **Y. Lu**, D. Han, Z. Hou, D. Li, C. Mao, X. Xiao — 已投稿 RSS 2027

* **[APPLV: Adaptive Planner Parameter Learning from Vision-Language-Action Model](https://arxiv.org/abs/2603.08862){:target="_blank"}**<br>
  **Y. Lu**, B. Wang, Z. Wu, Y. Li, X. Lin, C. Mao, X. Xiao — IEEE/RSJ IROS 2026

* **[Adaptive Dynamics Planning for Robot Navigation](https://arxiv.org/pdf/2510.05330){:target="_blank"}**<br>
  **Y. Lu**, M. Mao, T. Xu, L. Wang, X. Lin, X. Xiao — IEEE ICRA 2026

* **[Decremental Dynamics Planning for Robot Navigation](https://arxiv.org/pdf/2503.20521){:target="_blank"}**<br>
  **Y. Lu**, T. Xu, L. Wang, N. Hawes, X. Xiao — IEEE/RSJ IROS 2025

* **[Multi-Goal Motion Memory](https://arxiv.org/abs/2407.11399){:target="_blank"}**<br>
  **Y. Lu**, D. Das, E. Plaku, X. Xiao — IEEE ICRA 2025

* **[Leveraging Single-goal Predictions to Improve the Efficiency of Multi-goal Motion Planning with Dynamics](https://ieeexplore.ieee.org/document/10341945){:target="_blank"}**<br>
  **Y. Lu**, E. Plaku — IEEE/RSJ IROS 2023

[完整论文列表](/zh/publications/)

荣誉
======
* **第一名**，BARN Challenge 仿真排行榜（ADP）
* **第二名**，ICRA 2025 BARN Challenge 仿真赛与真机赛（DDP，队长）
* **硕士全额奖学金**，乔治梅森大学（2019 – 2021）

技能
======
* **编程语言：** C++, Python, Java
* **AI 与机器人学习：** PyTorch、DeepSpeed、RSL-RL、强化学习（PPO、TD3）、LLM/VLM 微调、动作条件世界模型
* **机器人与仿真：** ROS / ROS 2, MuJoCo, mjlab (MuJoCo Warp), Isaac Sim / Isaac Gym / Isaac Lab, Newton, Gazebo
* **系统与工具：** Linux (Ubuntu), Docker, Singularity/Apptainer, HPC (Slurm), Git

学术服务与团队经历
======
* **审稿人**（2024 – 2026）：IEEE ICRA、IEEE/RSJ IROS、IEEE RA-L、IEEE T-ASE、RSS（2026）
* **队长：** GMU BARN Challenge 2025 参赛队（[竞赛报告](https://doi.org/10.1109/MRA.2025.3639795){:target="_blank"}）
* **科研指导：** 指导过五名学生（[名单](/zh/mentor/)）
