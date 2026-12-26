---
permalink: /
title: "About Me"
author_profile: true
banner:
  image: /images/home_banner_6x1.jpg
  tagline: "Embodied / Physical AI · Robot Learning · Robot Navigation"
  alt: "A wheeled robot, a humanoid, a quadruped and a wheel-legged quadruped moving through a cluttered living room (simulation, photo-real rendering)"
redirect_from: 
  - /about/
  - /about.html
---

I am a Computer Science PhD candidate at George Mason University, advised by [Prof. Xuesu Xiao](https://people.cs.gmu.edu/~xiao/) in the [RobotiXX Lab](https://robotixx.cs.gmu.edu/) and affiliated with the [Center for Human-AI Innovation in Society](https://chais.gmu.edu/).

My research bridges robot learning, robot dynamics, and motion planning and control for navigation and locomotion in constrained, rough, and unpredictable environments. I build autonomous navigation systems from scratch for quadruped, humanoid, and wheeled robots, with hands-on sim-to-real deployment experience. I work with reinforcement learning, imitation learning, learned dynamics (world models), and multimodal foundation models (VLMs/VLAs). I have independently proposed research directions, led cross-institution teams, and mentored multiple students, including PhD students.

**Job Market:** Graduating in Spring 2027. Open to full-time Research Scientist and Machine Learning Engineer roles in embodied/physical AI, robot learning, and foundation models.

{% include base_path %}

[📄 **Download Full CV (PDF)**]( {{ base_path }}/files/Yuanjie_Lu.pdf ){: .btn .btn--primary target="_blank"}

## Research Interests
  * Embodied / Physical AI: Deep learning, reinforcement learning, and LLMs/VLMs applied to robot perception, decision-making, and control for physical deployment
  * Hierarchical Robot Navigation: Dual-system architectures pairing high-level reasoning with low-level control, using action-conditioned world models for sim-to-real transfer
  * Learning-Augmented Motion Planning: Combining classical planners with learned dynamics and planning memory for ground, aerial, and underwater robots

## Experiences

<div class="experience-list">
  <div class="experience-item">
    <a class="experience-logo" href="https://www.microsoft.com/en-us/research/lab/microsoft-research-asia/" aria-label="Microsoft Research Asia"><img src="/images/experience_microsoft.png" alt="Microsoft logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>Microsoft Research Asia</strong><br>
      Research Intern · <span class="experience-date">May – Aug 2026</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://www.jhu.edu/" aria-label="Johns Hopkins University"><img src="/images/experience_jhu_cropped.png" alt="Johns Hopkins University logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>Johns Hopkins University</strong><br>
      Research Engineer Intern · <span class="experience-date">May – Aug 2025</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://www.ox.ac.uk/" aria-label="University of Oxford"><img src="/images/experience_oxford_cropped.png" alt="University of Oxford logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>University of Oxford</strong><br>
      Remote Researcher · <span class="experience-date">Nov 2024 – May 2025</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://www.unitree.com/" aria-label="Unitree Robotics"><img src="/images/experience_unitree.svg" alt="Unitree Robotics logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>Unitree Robotics × RobotiXX Lab</strong><br>
      Digital Innovation Summer Experiential Fellow · <span class="experience-date">May – Aug 2024</span>
    </div>
  </div>
  <div class="experience-item">
    <a class="experience-logo" href="https://vtrc.virginia.gov/" aria-label="Virginia Department of Transportation (VDOT)"><img src="/images/experience_vdot.png" alt="Virginia Department of Transportation logo" width="160" loading="lazy"></a>
    <div class="experience-details">
      <strong>Virginia Department of Transportation (VDOT)</strong><br>
      Summer Research Assistant · VTRC-sponsored project · <span class="experience-date">May – Aug 2020</span>
    </div>
  </div>
</div>

## Recent Publications & Projects

### Navigate By Abstraction: Learning Accurate Quadruped Navigation on Rough Terrain (Submitted to RSS 2027)
*Learns a whole-body abstraction of the robot under a given locomotion policy for accurate quadruped navigation over rough terrain in highly constrained environments.*

<div class="home-media-row video-pair">
<figure class="home-fig"><video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/nba_outdoor_steps_poster.jpg" aria-label="Real quadruped robot climbing timber steps covered in leaves on a forest trail, 2x speed"><source src="/images/nba_outdoor_steps.mp4" type="video/mp4"></video></figure>
<figure class="home-fig"><video class="home-visual" width="330" muted loop playsinline preload="none" data-follow poster="/images/nba_outdoor_steps_route_v2_poster.jpg" aria-label="Replay of the same run from the robot's recorded data (rosbag): lidar point cloud, robot and planned path, 2x speed"><source src="/images/nba_outdoor_steps_route_v2.mp4" type="video/mp4"></video></figure>
</div>
<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/nba_ue_maze_poster.jpg" aria-label="Unitree Go2 walking through a brick-wall maze beside a forest"><source src="/images/nba_ue_maze.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/nba_ue_tunnel_poster.jpg" aria-label="Unitree Go2 walking down a ruined street into a narrow collapsed tunnel"><source src="/images/nba_ue_tunnel.mp4" type="video/mp4"></video>
</div>

---

### Humanoid Navigation with a Unitree G1
*Autonomous navigation for a Unitree G1 humanoid, from cluttered homes and offices to off-road forest, creek and quarry scenes.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1_ue_c4_garden_720_poster.jpg" aria-label="Unitree G1 humanoid walking through a birch garden past a grazing doe, a fox and crows, then through the door of a cluttered house, rendered in Unreal Engine"><source src="/images/g1_ue_c4_garden_720.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1_ue_c4_indoor_720_poster.jpg" aria-label="Unitree G1 humanoid walking past boxes, through the kitchen and into the living room, where a cat watches, rendered in Unreal Engine"><source src="/images/g1_ue_c4_indoor_720.mp4" type="video/mp4"></video>
</div>

---

### Learning Scene-Aware Humanoid Locomotion through 3D Clutter from Immersive Human Demonstrations (Submitted to ICRA 2027)
*Learning scene-aware humanoid locomotion from immersive VR demonstrations, enabling a Unitree G1 to crawl through low passages and navigate narrow gaps.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/mtc_four_sim_maneuvers_960_poster.jpg" aria-label="Scene-aware humanoid locomotion in simulation"><source src="/images/mtc_four_sim_maneuvers_960.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/mtc_real_crawl_960_poster.jpg" aria-label="Unitree G1 navigation demonstration"><source src="/images/mtc_real_crawl_960.mp4" type="video/mp4"></video>
</div>

---

### 3D Navigation for a Quadrotor Drone
*A quadrotor plans 3D paths with DDP through a dense birch forest (left) and a Korean garden (right).*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/drone_birch_ue_poster.jpg" aria-label="Quadrotor threading a narrow gap through a dense birch forest rendered in Unreal Engine, with deer nearby"><source src="/images/drone_birch_ue_v2.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/drone_garden_ue_poster.jpg" aria-label="Quadrotor ducking under a stone-arch bridge and flying along a pavilion veranda in a Korean garden rendered in Unreal Engine"><source src="/images/drone_garden_ue_v2.mp4" type="video/mp4"></video>
</div>

---

### FIM-Nav: Failure-Impact Mitigation in Legged Robot Navigation via Anticipatory Planning (In Preparation for RA-L)
*Anticipates how a legged robot could fail along its route and plans to reduce the impact of those failures on people and objects nearby.* [Website](https://navigate-by-abstraction.github.io/nba-G1-demo/){:target="_blank"}

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1demo_messy_v2_poster.jpg" aria-label="Unitree G1 humanoid walking through a messy house, from the interactive demo, 2x speed"><source src="/images/g1demo_messy_v2.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/g1demo_verymessy_v2_poster.jpg" aria-label="Unitree G1 humanoid walking through a very messy house, from the interactive demo, 1.5x speed"><source src="/images/g1demo_verymessy_v2.mp4" type="video/mp4"></video>
</div>

---

### Extreme Exploration & Navigation for Underwater Robots (In Preparation for RA-L)
*An underwater robot explores and navigates narrow stone tunnels and the inside of a shipwreck.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/underwater_tunnel_liner_poster.jpg" aria-label="Underwater robot passing a sunken liner through narrow stone tunnels in simulation"><source src="/images/underwater_tunnel_liner.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/underwater_tunnel_schooner_poster.jpg" aria-label="Underwater robot swimming inside a schooner wreck in simulation"><source src="/images/underwater_tunnel_schooner.mp4" type="video/mp4"></video>
</div>

---

### Online Multi-Planner Switching for Ground Robot Navigation (In Preparation for IROS 2027)
*Several local planners run side by side, and a supervisor hands control from one to another while the robot is moving.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/multiplanner_island_1x_1_poster.jpg" aria-label="Wheeled robot driving from a town street into a forest and over a wooden bridge while control switches between local planners"><source src="/images/multiplanner_island_1x_1.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/multiplanner_island_1x_2_poster.jpg" aria-label="Wheeled robot driving through a rainy forest and onto snow and ice while control switches between local planners"><source src="/images/multiplanner_island_1x_2.mp4" type="video/mp4"></video>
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

### Quadruped Navigation in Dense Obstacle Environments (Summer 2026 @ Microsoft Research Asia)
*Quadruped navigation demonstrations in an indoor corridor with obstacles.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/msra_aa_sr_poster.jpg" aria-label="Quadruped robot navigation demonstration, first clip at three times original speed"><source src="/images/msra_aa_sr.mp4" type="video/mp4"><img src="/images/msra_aa_sr_poster.jpg" alt="Quadruped robot in an indoor corridor"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/msra_bb_sr_poster.jpg" aria-label="Quadruped robot navigation demonstration, second clip at three times original speed"><source src="/images/msra_bb_sr.mp4" type="video/mp4"><img src="/images/msra_bb_sr_poster.jpg" alt="Quadruped robot navigating corridor obstacles"></video>
</div>

---

### APPLV: Adaptive Planner Parameter Learning from Vision-Language-Action Model (IROS 2026)
*Studies how a vision-language-action (VLA) model can adaptively adjust classical motion planner parameters based on a semantic and contextual understanding of the environment.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/applv1_poster.jpg"><source src="/images/applv1.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/applv2_poster.jpg"><source src="/images/applv2.mp4" type="video/mp4"></video>
</div>

---

### Adaptive Dynamics Planning (ADP) for Robot Navigation (ICRA 2026)
*Combines motion planning with TD3-based reinforcement learning for real-time dynamics adaptation in mapless, constrained environments.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/ICRA2026_1_poster.jpg"><source src="/images/ICRA2026_1.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/ICRA2026_0_poster.jpg"><source src="/images/ICRA2026_0.mp4" type="video/mp4"></video>
</div>

---

### Decremental Dynamics Planning (DDP) for Robot Navigation (IROS 2025)
*Integrates dynamic constraints into the entire planning process, with high-fidelity dynamics modeling at the beginning and a gradual fidelity reduction as the planning progresses.*

<div class="home-media-row">
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/DDP1_poster.jpg" aria-label="Decremental Dynamics Planning robot navigation demonstration"><source src="/images/DDP1_v2.mp4" type="video/mp4"></video>
<video class="home-visual" width="330" muted loop playsinline preload="none" data-autoplay poster="/images/ddp_barn_compare_poster.jpg" aria-label="DWA, DWA with DDP, MPPI, MPPI with DDP and the DDP navigation system driving the same box course; only DDP completes it"><source src="/images/ddp_barn_compare.mp4" type="video/mp4"></video>
</div>

---

## News
* **[Dec 2026]** Our paper ["Navigate By Abstraction: Learning Accurate Quadruped Navigation on Rough Terrain"](https://navigate-by-abstraction.github.io/nba-official-website/) was submitted to RSS 2027.
* **[Sep 2026]** Our paper ["Learning Scene-Aware Humanoid Locomotion through 3D Clutter from Immersive Human Demonstrations"](https://arxiv.org/abs/2609.21107) is on arXiv and submitted to ICRA 2027.
* **[Aug 2026]** Our paper ["CAVE-NAV: VLM-Based Autonomous 3D Navigation in Underwater Cave Environments"](https://arxiv.org/pdf/2608.27793) was accepted to OCEANS 2026.
* **[Jun 2026]** Our paper ["APPLV: Adaptive Planner Parameter Learning from Vision-Language-Action Model"](https://arxiv.org/abs/2603.08862) was accepted to IROS 2026.
* **[Jun 2026]** Our paper ["CORAL: COntextual Reasoning And Local Planning in A Hierarchical VLM Framework for Underwater Monitoring"](https://arxiv.org/abs/2603.14786) was accepted to IROS 2026.
* **[May 2026]** Started a three-month research internship at Microsoft Research Asia.
* **[Feb 2026]** Our paper ["Adaptive Dynamics Planning for Robot Navigation"](https://arxiv.org/abs/2510.05330) was accepted to ICRA 2026.
* **[Dec 2025]** Built a modular dynamics-model-based navigation system with full ROS 1 / ROS 2 compatibility for online planner adaptation.
* **[Sep 2025]** The Fourth BARN Challenge at ICRA 2025 report, ["Autonomous Ground Navigation in Highly Constrained Spaces"](https://doi.org/10.1109/MRA.2025.3639795), was published in IEEE RA-M (2026).
* **[Jul 2025]** Our work received support from Google DeepMind, Clearpath Robotics, Raytheon Technologies, Tangenta, Mason Innovation Exchange (MIX), and Walmart.
* **[May 2025]** Our paper ["Decremental Dynamics Planning for Robot Navigation"](https://arxiv.org/abs/2503.20521) was accepted to IROS 2025.
* **[May 2025]** Our paper ["Reward Training Wheels: Adaptive Auxiliary Rewards for Robotics Reinforcement Learning"](https://arxiv.org/abs/2503.15724) was accepted to IROS 2025.
* **[May 2025]** Started a Research Engineer Intern position at Johns Hopkins University.
* **[Mar 2025]** Our work received support from NSF, ARO, and AFRL.


