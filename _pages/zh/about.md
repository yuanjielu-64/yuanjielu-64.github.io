---
permalink: /zh/
title: "关于我"
lang: zh
author_profile: true
banner:
  image: /images/home_banner_6x1.jpg
  tagline: "具身智能 / 物理 AI · 机器人学习 · 机器人导航"
  alt: "轮式机器人、人形机器人、四足机器人和轮足机器狗在杂乱的客厅中穿行（仿真，照片级渲染）"
---

我是乔治梅森大学（George Mason University）计算机科学专业的博士候选人，导师为 [Xuesu Xiao 教授](https://people.cs.gmu.edu/~xiao/)，隶属于 [RobotiXX 实验室](https://robotixx.cs.gmu.edu/)，同时也是 [Center for Human-AI Innovation in Society](https://chais.gmu.edu/) 的成员。

我的研究结合机器人学习、机器人动力学与运动规划控制，解决狭窄、崎岖、难以预测的环境中的导航与运动控制（locomotion）问题。我为四足、人形和轮式机器人从零搭建自主导航系统，具有 Sim-to-Real 真机部署经验。我的研究涉及强化学习、模仿学习、动力学建模（世界模型）和多模态基础模型（VLM/VLA）。我独立提出过研究方向，带领过跨机构团队，并指导过多名学生，其中包括博士生。

**求职意向：** 2027 年春季毕业，寻找具身智能 / 物理 AI、机器人学习与基础模型方向的全职 Research Scientist 和 Machine Learning Engineer 职位。

{% include base_path %}

[📄 **下载完整简历（PDF，英文）**]( {{ base_path }}/files/Yuanjie_Lu.pdf ){: .btn .btn--primary target="_blank"}

## 研究兴趣
  * 具身智能 / 物理 AI：把深度学习、强化学习和大语言 / 视觉语言模型用于机器人的感知、决策与控制，面向实体部署
  * 分层机器人导航：结合高层推理与底层控制的双系统架构，利用动作条件世界模型（action-conditioned world models）实现 Sim-to-Real 迁移
  * 学习增强运动规划：将传统运动规划器与学得的动力学模型及规划记忆相结合，面向地面、空中与水下机器人提升运动规划效率

## 经历

<div class="experience-list">
  <div class="experience-item">
    <a class="experience-logo" href="https://www.microsoft.com/en-us/research/lab/microsoft-research-asia/" aria-label="Microsoft Research Asia"><img src="/images/experience_microsoft.png" alt="Microsoft logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>微软亚洲研究院</strong><br>
      研究实习生 · <span class="experience-date">2026 年 5 月 – 8 月</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://www.jhu.edu/" aria-label="Johns Hopkins University"><img src="/images/experience_jhu_cropped.png" alt="Johns Hopkins University logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>约翰斯·霍普金斯大学</strong><br>
      研究工程师实习生 · <span class="experience-date">2025 年 5 月 – 8 月</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://www.ox.ac.uk/" aria-label="University of Oxford"><img src="/images/experience_oxford_cropped.png" alt="University of Oxford logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>牛津大学</strong><br>
      远程研究员 · <span class="experience-date">2024 年 11 月 – 2025 年 5 月</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://www.unitree.com/" aria-label="Unitree Robotics"><img src="/images/experience_unitree.svg" alt="Unitree Robotics logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>宇树科技（Unitree Robotics）× RobotiXX 实验室</strong><br>
      Digital Innovation Summer Experiential Fellow · <span class="experience-date">2024 年 5 月 – 8 月</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://vtrc.virginia.gov/" aria-label="Virginia Department of Transportation (VDOT)"><img src="/images/experience_vdot.png" alt="Virginia Department of Transportation logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>弗吉尼亚州交通部（VDOT）</strong><br>
      暑期研究助理 · VTRC 资助项目 · <span class="experience-date">2020 年 5 月 – 8 月</span>
    </div>
  </div>
</div>

## 近期论文与项目

### 以抽象驭行：让四足机器人在崎岖地形上走得准（已投稿 RSS 2027）
Navigate By Abstraction: Learning Accurate Quadruped Navigation on Rough Terrain
{: .paper-title-original lang="en"}

为给定运动策略下的机器人学习一个全身抽象，让四足机器人在高度受限环境的崎岖地形上精确导航。

<div class="home-media-row video-pair">
<figure class="home-fig"><video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/nba_outdoor_steps_poster.jpg" aria-label="真实四足机器人在林间小道上爬铺满落叶的木台阶，2 倍速"><source src="/images/nba_outdoor_steps.mp4" type="video/mp4"></video></figure>
<figure class="home-fig"><video class="home-visual" width="330" muted loop playsinline preload="none" data-follow poster="/images/nba_outdoor_steps_route_v2_poster.jpg" aria-label="同一次运行的机器人记录数据（rosbag）回放：激光点云、机器人与规划路径，2 倍速"><source src="/images/nba_outdoor_steps_route_v2.mp4" type="video/mp4"></video></figure>
</div>
<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/nba_ue_maze_poster.jpg" aria-label="Unitree Go2 穿过林边的砖墙迷宫"><source src="/images/nba_ue_maze.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/nba_ue_tunnel_poster.jpg" aria-label="Unitree Go2 走过废墟街道，钻进狭窄的坍塌隧道"><source src="/images/nba_ue_tunnel.mp4" type="video/mp4"></video>
</div>

---

### 人形机器人导航（Unitree G1）
让 Unitree G1 人形机器人自主导航：从杂乱的住宅、办公室，到森林、溪流和采石场等越野场景。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1_ue_c4_garden_720_poster.jpg" aria-label="Unitree G1 人形机器人穿过白桦花园，经过低头吃草的小鹿、狐狸和乌鸦，走进堆满杂物的屋子，虚幻引擎渲染"><source src="/images/g1_ue_c4_garden_720.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1_ue_c4_indoor_720_poster.jpg" aria-label="Unitree G1 人形机器人绕过纸箱、穿过厨房走进客厅，一只猫在一旁看着，虚幻引擎渲染"><source src="/images/g1_ue_c4_indoor_720.mp4" type="video/mp4"></video>
</div>

---

### 以人为师：教人形机器人看懂场景、穿行三维杂乱空间（已投稿 ICRA 2027）
Learning Scene-Aware Humanoid Locomotion through 3D Clutter from Immersive Human Demonstrations
{: .paper-title-original lang="en"}

从沉浸式 VR 示范中学习场景感知的人形机器人运动，使 Unitree G1 能够爬行通过低矮通道并穿过狭窄缝隙。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/mtc_four_sim_maneuvers_960_poster.jpg" aria-label="Scene-aware humanoid locomotion in simulation"><source src="/images/mtc_four_sim_maneuvers_960.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/mtc_real_crawl_960_poster.jpg" aria-label="Unitree G1 navigation demonstration"><source src="/images/mtc_real_crawl_960.mp4" type="video/mp4"></video>
</div>

---

### 四旋翼无人机三维导航
四旋翼无人机用 DDP 规划三维路径，穿过白桦密林（左）和韩式庭院（右）。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/drone_birch_ue_poster.jpg" aria-label="四旋翼无人机在虚幻引擎渲染的白桦密林里穿过一条窄缝，旁边有鹿"><source src="/images/drone_birch_ue_v2.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/drone_garden_ue_poster.jpg" aria-label="四旋翼无人机在虚幻引擎渲染的韩式庭院里钻过石拱桥洞、穿过亭子外廊"><source src="/images/drone_garden_ue_v2.mp4" type="video/mp4"></video>
</div>

---

### FIM-Nav：预判失效、减轻后果的足式机器人导航（准备投稿 RA-L）
FIM-Nav: Failure-Impact Mitigation in Legged Robot Navigation via Anticipatory Planning
{: .paper-title-original lang="en"}

预判足式机器人在路线上可能发生的失效，提前规划，减轻失效对周围人和物体的影响。[网站](https://navigate-by-abstraction.github.io/nba-G1-demo/){:target="_blank"}

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1demo_messy_v2_poster.jpg" aria-label="交互演示中 Unitree G1 人形机器人穿过有点乱的房子，2 倍速"><source src="/images/g1demo_messy_v2.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1demo_verymessy_v2_poster.jpg" aria-label="交互演示中 Unitree G1 人形机器人穿过很乱的房子，1.5 倍速"><source src="/images/g1demo_verymessy_v2.mp4" type="video/mp4"></video>
</div>

---

### 水下机器人极限探索与导航（准备投稿 RA-L）
水下机器人在狭窄的石洞和沉船内部探索并导航。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/underwater_tunnel_liner_poster.jpg" aria-label="仿真中水下机器人在沉船客轮旁钻窄石洞"><source src="/images/underwater_tunnel_liner.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/underwater_tunnel_schooner_poster.jpg" aria-label="仿真中水下机器人在帆船残骸船舱里穿行"><source src="/images/underwater_tunnel_schooner.mp4" type="video/mp4"></video>
</div>

---

### 多规划器在线切换的地面机器人导航（准备投稿 IROS 2027）
多个局部规划器同时运行，由监管器在机器人行进中把控制权从一个规划器交给另一个。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/multiplanner_island_1x_1_poster.jpg" aria-label="轮式机器人从街道开进树林、驶过木栈桥，控制权在多个局部规划器之间切换"><source src="/images/multiplanner_island_1x_1.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/multiplanner_island_1x_2_poster.jpg" aria-label="轮式机器人穿过雨中的树林、开上冰雪路面，控制权在多个局部规划器之间切换"><source src="/images/multiplanner_island_1x_2.mp4" type="video/mp4"></video>
</div>

<style>
/* Each project is one tight block (title, summary, videos); a wide gap with a line separates it from the next. */
.home-main .page__content > h3 { margin-bottom: 4px; }
.home-main .page__content > h3 ~ p { margin: 0 0 8px; }
.home-main .page__content > h3 ~ p.paper-title-original { margin: 0 0 4px; }
.home-main .page__content > h3 ~ hr { margin: 32px 0; }
/* One layout for every video row: two equal columns, the same 10px gap in both directions. */
.home-media-row { display: grid; grid-template-columns: repeat(2, minmax(0, 330px)); gap: 10px; margin: 0; }
.home-media-row + .home-media-row { margin-top: 10px; }
.home-media-row .home-visual { display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; object-fit: cover; border-radius: 6px; }
.home-media-row .home-fig { display: block; margin: 0; width: 100%; }
@media (max-width: 600px) { .home-media-row { grid-template-columns: minmax(0, 1fr); } }
</style>

---

### 密集障碍环境中的四足机器人导航（2026 年夏 @ 微软亚洲研究院）
四足机器人在有障碍物的室内走廊中的导航演示。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/msra_aa_sr_poster.jpg" aria-label="Quadruped robot navigation demonstration, first clip at three times original speed"><source src="/images/msra_aa_sr.mp4" type="video/mp4"><img src="/images/msra_aa_sr_poster.jpg" alt="Quadruped robot in an indoor corridor"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/msra_bb_sr_poster.jpg" aria-label="Quadruped robot navigation demonstration, second clip at three times original speed"><source src="/images/msra_bb_sr.mp4" type="video/mp4"><img src="/images/msra_bb_sr_poster.jpg" alt="Quadruped robot navigating corridor obstacles"></video>
</div>

---

### APPLV：让视觉-语言-动作模型为规划器自适应调参（IROS 2026）
APPLV: Adaptive Planner Parameter Learning from Vision-Language-Action Model
{: .paper-title-original lang="en"}

研究如何利用视觉-语言-动作模型（VLA），根据对环境的语义与上下文理解，自适应地调整经典运动规划器的参数。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/applv1_poster.jpg"><source src="/images/applv1.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/applv2_poster.jpg"><source src="/images/applv2.mp4" type="video/mp4"></video>
</div>

---

### 自适应动力学规划（ADP）：让机器人导航因地制宜（ICRA 2026）
Adaptive Dynamics Planning for Robot Navigation
{: .paper-title-original lang="en"}

将运动规划与基于 TD3 的强化学习相结合，在无地图的受限环境中实现实时的动力学自适应。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/ICRA2026_1_poster.jpg"><source src="/images/ICRA2026_1.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/ICRA2026_0_poster.jpg"><source src="/images/ICRA2026_0.mp4" type="video/mp4"></video>
</div>

---

### 递减式动力学规划（DDP）：由精到简的机器人导航（IROS 2025）
Decremental Dynamics Planning for Robot Navigation
{: .paper-title-original lang="en"}

把动力学约束融入整个规划过程：规划开始时采用高保真的动力学建模，随着规划推进逐步降低保真度。

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/DDP1_poster.jpg" aria-label="Decremental Dynamics Planning robot navigation demonstration"><source src="/images/DDP1_v2.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/ddp_barn_compare_poster.jpg" aria-label="DWA, DWA with DDP, MPPI, MPPI with DDP and the DDP navigation system driving the same box course; only DDP completes it"><source src="/images/ddp_barn_compare.mp4" type="video/mp4"></video>
</div>

---

## 动态
* **[2026 年 12 月]** 论文 [《以抽象驭行：让四足机器人在崎岖地形上走得准》](https://navigate-by-abstraction.github.io/nba-official-website/) 已投稿 RSS 2027。
* **[2026 年 9 月]** 论文 [《以人为师：教人形机器人看懂场景、穿行三维杂乱空间》](https://arxiv.org/abs/2609.21107) 发布于 arXiv，已投稿 ICRA 2027。
* **[2026 年 8 月]** 论文 [《CAVE-NAV：VLM 领航的水下洞穴三维自主导航》](https://arxiv.org/pdf/2608.27793) 被 OCEANS 2026 接收。
* **[2026 年 6 月]** 论文 [《APPLV：让视觉-语言-动作模型为规划器自适应调参》](https://arxiv.org/abs/2603.08862) 被 IROS 2026 接收。
* **[2026 年 6 月]** 论文 [《CORAL：懂情境、善规划的分层 VLM 水下监测框架》](https://arxiv.org/abs/2603.14786) 被 IROS 2026 接收。
* **[2026 年 5 月]** 开始在微软亚洲研究院进行为期三个月的研究实习。
* **[2026 年 2 月]** 论文 [《自适应动力学规划（ADP）：让机器人导航因地制宜》](https://arxiv.org/abs/2510.05330) 被 ICRA 2026 接收。
* **[2025 年 12 月]** 搭建了一套基于动力学模型的模块化导航系统，完全兼容 ROS 1 / ROS 2，支持规划器在线自适应。
* **[2025 年 9 月]** ICRA 2025 第四届 BARN Challenge 报告 [《极窄空间中的地面自主导航》](https://doi.org/10.1109/MRA.2025.3639795) 发表于 IEEE RA-M（2026）。
* **[2025 年 7 月]** 我们的工作获得 Google DeepMind、Clearpath Robotics、Raytheon Technologies、Tangenta、Mason Innovation Exchange (MIX) 和 Walmart 的支持。
* **[2025 年 5 月]** 论文 [《递减式动力学规划（DDP）：由精到简的机器人导航》](https://arxiv.org/abs/2503.20521) 被 IROS 2025 接收。
* **[2025 年 5 月]** 论文 [《奖励辅助轮：因材施教的机器人强化学习辅助奖励》](https://arxiv.org/abs/2503.15724) 被 IROS 2025 接收。
* **[2025 年 5 月]** 开始在约翰斯·霍普金斯大学担任研究工程师实习生（Research Engineer Intern）。
* **[2025 年 3 月]** 我们的工作获得 NSF、ARO 和 AFRL 的支持。
