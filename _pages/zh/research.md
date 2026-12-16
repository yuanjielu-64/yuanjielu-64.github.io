---
layout: archive
title: "研究方向"
permalink: /zh/research/
lang: zh
author_profile: true
banner:
  image: /images/banner_research_6x1.jpg
  title: true
  alt: "从后方看 Unitree Go2 爬楼梯场地（MuJoCo 仿真）"
  position: "50% 50%"
---

## 我的研究

我的核心目标是构建能在非结构化真实环境中稳定运行的自主机器人系统，覆盖杂乱室内、野外复杂地形及极端 3D 场景，可用于最后一公里配送、仓储物流、家庭服务、野外搜救和巡检。我的工作打通了高层推理与底层物理控制：将基础模型、动作条件世界模型与传统运动规划相结合，使机器人能够理解环境、预判动作后果，并生成满足动力学约束的可行运动。

---

## 研究主题

* **面向具身智能 / 物理 AI 的基础模型**  
开发基于 LLM/VLM 的系统，把感知、推理与动作连接起来，使机器人能够理解复杂环境，并随环境变化调整决策。

* **面向底层规划与控制的机器人学习**  
为足式、轮式和人形机器人开发自适应控制策略，重点关注高样本效率的学习、分层控制以及从仿真到真实世界的迁移。学习物理环境与机器人行为的动作条件模型，用于预测未来状态、预判交互结果，并支持不确定条件下的决策。

* **学习增强的运动规划**  
将学习到的表征、以往经验与经典规划方法相结合，在杂乱而有挑战的环境中生成高效且满足动力学可行性的运动。

---

## 硬件平台

我使用多种机器人平台，在仿真和真实环境中验证算法。

| 机器人 | 图片 | 类型 | 用途 |
|:------|:------:|:------|:----------|
| **Unitree Go1** | <img src="/images/go1.png" width="180"/> | 四足机器人 | 视觉–激光雷达融合、强化学习运动控制 |
| **Unitree Go2** | <img src="/images/go2.png" width="180"/> | 四足机器人 | VLM 导航、跨模态感知 |
| **Unitree G1** | <img src="/images/G1.png" width="180"/> | 人形机器人 | 自主导航、VR 引导的场景感知运动控制 |
| **Clearpath Jackal** | <img src="/images/jackal1.png" width="180"/> | 轮式无人地面车（UGV） | 真实环境导航测试 |
| **Clearpath Husky** | <img src="/images/husky.png" width="180"/> | 轮式无人地面车（UGV） | 室外建图、多传感器融合 |
| **Verti-4-Wheeler (V4W)** | <img src="/images/hw_v4w.jpg" width="180" alt="Verti-4-Wheeler 在大石块上攀爬"/> | 越野轮式机器人 | 越野通行、攀爬岩石 |
| **Stanford Pupper** | <img src="/images/hw_pupper.jpg" width="180" alt="白色 3D 打印小型四足机器人 Stanford Pupper 站在草地上"/> | 小型四足机器人 | 低成本足式运动控制 |
| **Boston Dynamics Spot** | <img src="/images/hw_spot_crop.jpg" width="180" alt="带机械臂的 Boston Dynamics Spot 走过门口"/> | 带机械臂的四足机器人 | 移动操作、开门通行 |


---

## 仿真环境

我设计并使用多种仿真平台，用于经典规划和基于学习的导航研究。

| 环境 | 图片 | 说明 |
|:-------------|:------:|:------------|
| **Gazebo** | <img src="/images/gazebo.png" width="300"/> | 基于 ROS 的仿真，用于轮式机器人导航、代价地图调参和规划器在线自适应（DDP / ADP）。 |
| **Isaac Gym** | <img src="/images/isaacgym.png" width="300" style="max-width:100%;height:auto;aspect-ratio:16 / 9;object-fit:cover;object-position:center bottom;"/> | 大规模 GPU 加速强化学习训练，用于足式运动与控制策略。 |
| **Isaac Sim** | <img src="/images/isaacsim.png" width="300"/> | 高保真仿真，用于视觉感知、动力学评估与机器人导航。 |
| **Newton** | <video width="300" style="max-width:100%;height:auto;" muted loop playsinline preload="none" data-autoplay poster="/images/newton_navigation_cover.png" aria-label="Quadruped navigation in Newton simulation"><source src="/images/newton_navigation_loop.mp4" type="video/mp4"><img src="/images/newton_navigation_cover.png" width="300" alt="Quadruped navigation in Newton simulation"></video> | 多种地形上的足式机器人运动仿真与策略评估。 |
| **MuJoCo** | <video width="300" style="max-width:100%;height:auto;" muted loop playsinline preload="none" data-autoplay poster="/images/mujoco_navigation_cover.png" aria-label="Quadruped navigation in MuJoCo simulation"><source src="/images/mujoco_navigation_loop.mp4" type="video/mp4"><img src="/images/mujoco_navigation_cover.png" width="300" alt="Quadruped navigation in MuJoCo simulation"></video> | 机器人动力学、运动控制与自主导航的闭环仿真。 |
| **mjlab** | <video width="300" style="max-width:100%;height:auto;" muted loop playsinline preload="none" data-autoplay poster="/images/mjlab_go2_simulation_cover.png" aria-label="Unitree Go2 locomotion in mjlab simulation"><source src="/images/mjlab_go2_simulation.mp4" type="video/mp4"><img src="/images/mjlab_go2_simulation_cover.png" width="300" alt="Unitree Go2 in mjlab simulation"></video> | 使用 mjlab 与 MuJoCo Warp 的 Unitree Go2 运动仿真。 |
| **自定义地形** | <img src="/images/terrian.png" width="300"/> | 程序化生成的地形，用于测试运动能力、稳定性与自适应控制。 |
| **自研 C++ 仿真器** | <video width="300" style="max-width:100%;height:auto;" muted loop playsinline preload="none" data-autoplay poster="/images/dromos_simulation_cover.png" aria-label="Multi-goal motion planning simulation"><source src="/images/dromos_simulation_loop.mp4" type="video/mp4"><img src="/images/dromos_simulation_cover.png" width="300" alt="Multi-goal motion planning simulation"></video> | 用 C++ 自行开发的仿真器，用于单目标与多目标运动规划的快速原型验证。 |

<style>
/* Both tables share the same image column, so every picture has the same width; heights may differ. */
#main table { table-layout: fixed; }
#main table th:nth-child(1) { width: 18%; }
#main table th:nth-child(2) { width: 30%; }
#main table th:nth-child(3):not(:last-child) { width: 18%; }
#main table td { overflow-wrap: break-word; }
#main table td:nth-child(2) img, #main table td:nth-child(2) video { display: block; width: 100%; height: auto; }
@media (max-width: 600px) {
  #main table th:nth-child(1) { width: 24%; }
  #main table th:nth-child(2) { width: 34%; }
}
</style>
