---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

<div class="research-projects">
<nav class="project-jump-links" aria-label="Research sections">
  <a href="#ongoing-research">Ongoing Projects</a>
  <a href="#finished-projects">Finished Projects</a>
</nav>

<section class="current-research" aria-labelledby="ongoing-research">
  <h2 class="project-section-title" id="ongoing-research">Ongoing Projects</h2>
  <div class="current-research-grid">
    <article class="current-research-card" id="energy-research" aria-labelledby="energy-research-title">
      <h3 id="energy-research-title">Energy management</h3>
      <figure class="current-research-figure">
        <img src="../images/research-themes/energy-management.jpg" alt="Solar generation, home and electric-vehicle batteries coordinated by reinforcement learning" width="246" height="160" decoding="async">
      </figure>
      <p>Reinforcement learning and predictive control for battery charging, energy storage, electric vehicles and building energy management.</p>
    </article>
    <article class="current-research-card" id="human-robot-research" aria-labelledby="human-robot-research-title">
      <h3 id="human-robot-research-title">Human-robot collaborations</h3>
      <figure class="current-research-figure">
        <img src="../images/research-themes/human-robot-collaboration.jpg" alt="Boston Dynamics Spot using its mounted robotic arm to pick up a cup" width="240" height="160" decoding="async">
      </figure>
      <p>Safe learning, motion planning and control for quadruped manipulators and physical human-robot collaboration.</p>
      <p class="current-research-credit">Image: <a href="https://bostondynamics.com/">Boston Dynamics</a></p>
    </article>
  </div>
  <p class="current-research-opportunities">Interested in these topics? See <a href="../#phd-opportunities">PhD opportunities</a> or <a href="mailto:meng.yuan@vuw.ac.nz">get in touch</a>.</p>
</section>

<h2 class="project-section-title" id="finished-projects">Finished Projects</h2>
<article class="research-project-card" id="energy-management" aria-labelledby="energy-title">
  <header class="project-card-header">
    <div class="project-card-heading">
      <h3 class="project-title" id="energy-title">Smart home energy management</h3>
      <p class="project-subtitle">Integrating reinforcement learning and predictive control</p>
      <p class="project-meta">Chalmers University of Technology, Sweden<br>European Commission · Marie Skłodowska-Curie Postdoctoral Fellowship<br>Project ID: EC/HE/101110832</p>
    </div>
    <div class="project-logos" aria-label="Host institution and fellowship">
      <img src="../images/project-logos/chalmers.png" alt="Chalmers University of Technology" width="320" height="298" loading="lazy">
      <img class="logo-msca" src="../images/project-logos/marie-curie.png" alt="Marie Skłodowska-Curie Actions" width="940" height="300" loading="lazy">
    </div>
  </header>
  <p>To achieve carbon neutrality and reduce dependence on fossil energy, solar panels, heat pumps and electric vehicles (EVs) are becoming commonplace in European homes. They cut fossil-based energy use, but they also challenge home energy management: renewable generation is intermittent, and careless charging degrades the batteries in EVs and home storage. The fellowship developed learning-based control at two levels: home energy management decides how much each battery charges and by when, and health-aware fast charging decides how each charge is delivered inside the cell.</p>

  <div class="project-layer-stack" aria-label="Two levels of the fellowship">
    <a class="project-layer" href="#home-energy-management">
      <span class="project-layer-tag">Upper level · system</span>
      <span class="project-layer-name">Home energy management</span>
      <span class="project-layer-desc">Schedules PV, heat pump, home battery and EV to minimise household cost under comfort, driver and battery-health constraints</span>
    </a>
    <p class="project-layer-link">how much to charge, and by when</p>
    <a class="project-layer project-layer--cell" href="#health-aware-fast-charging">
      <span class="project-layer-tag">Lower level · battery cell</span>
      <span class="project-layer-name">Health-aware fast charging</span>
      <span class="project-layer-desc">Shapes the charging current over the battery's whole life to charge fast without accelerating ageing</span>
    </a>
  </div>

  <h4 class="project-experiment-title" id="home-energy-management">Upper level: home energy management</h4>
  <figure class="project-overview">
    <img src="../images/smarthem-system-figure1.png" alt="Smart home energy management system with photovoltaic generation, HVAC, stationary storage and an electric vehicle" width="2000" height="1184" loading="lazy">
  </figure>
  <p>The home energy management system coordinates photovoltaic generation, the heat pump, a stationary battery and the EV. Reinforcement learning handles the uncertainty in solar generation, household demand and EV arrival and departure, while predictive control and explicit constraints protect comfort, the driver's departure needs and battery health. In a Swedish household with solar panels, a home battery and an EV, the learning-based controller had the lowest annual cost among the controllers tested, and the EV was ready for departure on all 364 test days.</p>
  <p class="project-related-publications">Related publication: <a href="https://ieeexplore.ieee.org/document/11641052">Reinforcement Learning-based Home Energy Management with Heterogeneous Batteries and Stochastic EV Behaviour</a>, IEEE Transactions on Sustainable Energy, 2026.</p>

  <h4 class="project-experiment-title" id="health-aware-fast-charging">Lower level: health-aware battery fast charging</h4>
  <p>Fast charging is essential for EV adoption, but it accelerates degradation through lithium plating and solid-electrolyte interphase growth. Standard protocols apply the same current and voltage limits whether a cell is new or years old. Our lifelong reinforcement learning policy adapts the charging current as the battery ages, with a terminal-voltage constraint that tightens as the state of health falls. In life-cycle simulation, it extends battery life by 23% with the same average charging time. A follow-up design filters noisy onboard state-of-health estimates and adds a plating-aware reward; it achieves up to 21.4% more equivalent full cycles than constant current–constant voltage charging and stays robust when health measurements are imperfect.</p>
  <figure class="project-video-figure project-battery-figure">
    <video class="project-comparison-video project-battery-video" controls muted loop playsinline preload="metadata" data-preview-autoplay poster="../images/battery-fast-charging-poster.jpg" aria-label="Battery health over charging cycles: standard fast charging wears out after 572 cycles, health-aware reinforcement learning after 703 cycles" aria-describedby="battery-caption">
      <source src="../assets/videos/battery-fast-charging.mp4" type="video/mp4" media="(min-width: 601px)">
      <source src="../assets/videos/battery-fast-charging-mobile.mp4" type="video/mp4">
      <a href="../assets/videos/battery-fast-charging.mp4">Download the animation.</a>
    </video>
    <figcaption id="battery-caption">Life-cycle simulation at the same charging speed. With standard fast charging, the cell reaches 80% health (end of life) after 572 cycles; with the health-aware reinforcement learning policy, after 703 cycles, 23% more. Reported in <a href="https://ieeexplore.ieee.org/document/11217267">IEEE TTE</a>.</figcaption>
  </figure>
  <p class="project-related-publications">Related publications:</p>
  <ul class="project-publication-list">
    <li><a href="https://ieeexplore.ieee.org/document/11217267">Lifelong Reinforcement Learning for Health-Aware Fast Charging of Lithium-ion Batteries</a>, IEEE Transactions on Transportation Electrification, vol. 12, no. 1, pp. 1129–1140, 2026.</li>
    <li><a href="https://ieeexplore.ieee.org/document/11816465">Filter-Augmented Reinforcement Learning for Battery Fast Charging with State of Health and Plating-Aware Reward Design</a>, IEEE Transactions on Transportation Electrification, 2026 (<a href="https://arxiv.org/abs/2610.22787">arXiv</a>).</li>
  </ul>
  <p class="project-related-publications">Media coverage:</p>
  <div class="project-media-links">
    <a href="https://www.chalmers.se/en/current/news/e2-ai-extends-ev-battery-lifetime-by-nearly-23-percent-without-increasing-charging-time/">Chalmers University of Technology</a>
    <a href="https://spectrum.ieee.org/ev-charging-strategy">IEEE Spectrum</a>
    <a href="https://www.news.cn/liangzi/20260514/0b1373e8db3d4dbfa5fec4f6d7451b3b/c.html">Xinhua (新华网)</a>
    <a href="http://kpzg.people.com.cn/n1/2026/0514/c404214-40719473.html">People's Daily Online (人民网)</a>
  </div>
</article>

<article class="research-project-card" id="motion-control" aria-labelledby="motion-title">
  <header class="project-card-header">
    <div class="project-card-heading">
      <h3 class="project-title" id="motion-title">Error-bounded motion control for precision manufacturing</h3>
      <p class="project-meta">University of Melbourne and ANCA Motion, Australia</p>
    </div>
    <div class="project-logos" aria-label="Research partners">
      <img src="../images/project-logos/melbourne.png" alt="University of Melbourne" width="320" height="320" loading="lazy">
      <img class="logo-anca" src="../images/project-logos/anca.png" alt="ANCA Motion" width="424" height="119" loading="lazy">
    </div>
  </header>
  <p>This project develops error-bounded tracking and contouring control for industrial machines with structural flexibility. The point-to-point and sinusoidal experiments compare the proposed model predictive controller with cascaded PI control on an ANCA Motion LinX® linear-motor test bench.</p>

  <h4 class="project-experiment-title" id="point-to-point-movement">Point-to-point movement</h4>
  <figure class="project-video-figure">
    <video class="project-comparison-video" controls muted loop playsinline preload="metadata" data-preview-autoplay poster="../images/motion-control-point-to-point-poster.jpg" aria-label="Point-to-point tracking: error-bounded MPC and cascaded PI control" aria-describedby="ptp-caption">
      <source src="../assets/videos/motion-control-point-to-point.mp4" type="video/mp4" media="(min-width: 601px)">
      <source src="../assets/videos/motion-control-point-to-point-mobile.mp4" type="video/mp4">
      <a href="../assets/videos/motion-control-point-to-point.mp4">Download the comparison video.</a>
    </video>
    <figcaption id="ptp-caption">Point-to-point movement on the LinX® test bench, reported in <a href="https://doi.org/10.1109/TIE.2019.2949521">IEEE TIE, 2020</a>. The clips are aligned to the first visible carriage motion and played at their original speed.</figcaption>
  </figure>
  <h4 class="project-experiment-title" id="sinusoidal-tracking">Sinusoidal tracking</h4>
  <figure class="project-video-figure">
    <video class="project-comparison-video" controls muted loop playsinline preload="metadata" data-preview-autoplay poster="../images/motion-control-sinusoidal-poster.jpg" aria-label="Sinusoidal tracking: error-bounded MPC and cascaded PI with a notch filter" aria-describedby="sinusoidal-caption">
      <source src="../assets/videos/motion-control-sinusoidal.mp4" type="video/mp4" media="(min-width: 601px)">
      <source src="../assets/videos/motion-control-sinusoidal-mobile.mp4" type="video/mp4">
      <a href="../assets/videos/motion-control-sinusoidal.mp4">Download the comparison video.</a>
    </video>
    <figcaption id="sinusoidal-caption">Sinusoidal tracking on the LinX® test bench, reported in <a href="https://doi.org/10.1109/TIE.2019.2949521">IEEE TIE, 2020</a>. The clips are aligned to the first visible carriage motion and played at their original speed.</figcaption>
  </figure>
  <p class="project-related-publications">Related publications: <a href="https://doi.org/10.1109/TIE.2019.2949521">IEEE Transactions on Industrial Electronics, 2020</a> and <a href="https://doi.org/10.1109/ICIT.2019.8755064">IEEE ICIT 2019</a>.</p>

  <h4 class="project-experiment-title" id="biaxial-contouring">Biaxial contouring with input delay</h4>
  <p>The related biaxial contouring study accounts for structural flexibility and input delay, with experimental validation on an ANCA Motion AM-LAB 2000 back-to-back motor hardware-in-the-loop platform. The motor implements the X axis; the Y axis and structural flexibility are emulated, and the end-effector contour is reconstructed from the experimental HIL states.</p>
  <figure class="project-video-figure">
    <video class="project-comparison-video project-contouring-video" controls muted loop playsinline preload="metadata" data-preview-autoplay poster="../images/motion-control-contouring-poster.jpg" aria-label="X-axis motor HIL experiment, with a zoomed motor view, synchronised with the reconstructed XY contour" aria-describedby="contouring-caption">
      <source src="../assets/videos/motion-control-contouring.mp4" type="video/mp4" media="(min-width: 601px)">
      <source src="../assets/videos/motion-control-contouring-mobile.mp4" type="video/mp4">
      <a href="../assets/videos/motion-control-contouring.mp4">Download the HIL contouring video.</a>
    </video>
    <figcaption id="contouring-caption">AM-LAB 2000 back-to-back motor HIL experiment (left) and the XY contour reconstructed from the experimental states (right), synchronised over the 0–8 s run. The motor view zooms in from about 0.5 s to 7 s to show the X-axis rotation. The peak contouring error is 1.6 mm, within the 4 mm bound, with a one-sample input delay. Reported in <a href="https://doi.org/10.1109/TIE.2026.3711431">IEEE TIE, 2026</a>.</figcaption>
  </figure>
  <p class="project-related-publications">Related publication: <a href="https://doi.org/10.1109/TIE.2026.3711431">Contouring Error Bounded Control for Biaxial Systems With Structural Flexibility and Input Delay</a>, IEEE Transactions on Industrial Electronics, 2026.</p>
</article>

<article class="research-project-card" id="assistive-robotics" aria-labelledby="robotics-title">
  <header class="project-card-header">
    <div class="project-card-heading">
      <h3 class="project-title" id="robotics-title">Intelligent human–robot interfaces for assistive robots</h3>
      <p class="project-meta">Rehabilitation Research Institute of Singapore<br>Nanyang Technological University, Singapore<br>A*STAR and National Robotics Programme, Singapore</p>
    </div>
    <div class="project-logos" aria-label="Host institution and research collaboration">
      <img class="logo-ntu" src="../images/project-logos/ntu.png" alt="Nanyang Technological University" width="320" height="320" loading="lazy">
      <a class="project-collaboration" href="https://fht.ethz.ch/">
        <img class="logo-eth" src="../images/project-logos/eth-zurich.svg" alt="ETH Zurich" width="120" height="20" loading="lazy">
      </a>
    </div>
  </header>
  <p>This work investigates responsive human–robot interaction for mobile balance assistance and upper-limb assistive robots. Disturbance observers and nonlinear control improve the mobile robot's response to the user's movement. The upper-limb assistive robotics work includes collaboration with ETH Zurich.</p>
  <figure class="project-overview">
    <img src="../images/RRIS.png" alt="Assistive robotics research at the Rehabilitation Research Institute of Singapore" width="500" loading="lazy">
  </figure>

  <h4 class="project-experiment-title" id="ntu-walking">Mobile balance assistance: walking and direction changes</h4>
  <figure class="project-video-figure">
    <video class="project-comparison-video" controls muted loop playsinline preload="metadata" data-preview-autoplay poster="../images/ntu-walking-comparison-poster.jpg" aria-label="Walking trials: PID control and nonlinear control, with participant faces blurred" aria-describedby="walking-caption">
      <source src="../assets/videos/ntu-walking-comparison.mp4" type="video/mp4" media="(min-width: 601px)">
      <source src="../assets/videos/ntu-walking-comparison-mobile.mp4" type="video/mp4">
      <a href="../assets/videos/ntu-walking-comparison.mp4">Download the comparison video.</a>
    </video>
    <figcaption id="walking-caption">Separate PID and nonlinear-control trials during walking and direction changes, shown at original speed. Both clips start together and loop over 26.9 s. Participant faces are blurred.</figcaption>
  </figure>
  <h4 class="project-experiment-title" id="ntu-turning">Mobile balance assistance: direction changes</h4>
  <figure class="project-video-figure">
    <video class="project-comparison-video" controls muted loop playsinline preload="metadata" data-preview-autoplay poster="../images/ntu-turning-comparison-poster.jpg" aria-label="Direction-change trials: PID control and nonlinear control, with participant faces blurred" aria-describedby="turning-caption">
      <source src="../assets/videos/ntu-turning-comparison.mp4" type="video/mp4" media="(min-width: 601px)">
      <source src="../assets/videos/ntu-turning-comparison-mobile.mp4" type="video/mp4">
      <a href="../assets/videos/ntu-turning-comparison.mp4">Download the comparison video.</a>
    </video>
    <figcaption id="turning-caption">Illustrative direction-change trials comparing PID and nonlinear control, played at their original speed. Participant faces are blurred. Each pair uses a single player so both clips finish together.</figcaption>
  </figure>
  <p class="project-related-publications">Related publication: <a href="https://www.sciencedirect.com/science/article/pii/S2405896323021262">Graceful User Following for Mobile Balance Assistive Robot in Daily Activities Assistance</a>, IFAC World Congress, 2023.</p>

  <h4 class="project-experiment-title" id="robotics-media">Media coverage</h4>
  <p>Coverage of the Mobile Robotic Balance Assistant (MRBA) developed at RRIS:</p>
  <div class="project-media-links">
    <a href="https://www.mobihealthnews.com/news/asia/wearable-assistive-robot-developed-prevent-falls-singapores-elderly">MobiHealthNews</a>
    <a href="https://www.straitstimes.com/singapore/wearable-robot-detects-and-prevents-falls-especially-in-the-elderly-reducing-reliance-on-caregivers">The Straits Times</a>
  </div>
  <div class="project-media-grid">
    <figure class="project-media-item">
      <iframe src="https://www.youtube-nocookie.com/embed/RYbT55M-enQ" title="MRBA on Mediacorp Channel 5 News, 18 April 2022" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      <figcaption>Channel 5 News · 18 April 2022</figcaption>
    </figure>
    <figure class="project-media-item">
      <iframe src="https://www.youtube-nocookie.com/embed/94lCCmNR0hU" title="MRBA on Mediacorp Channel 8 News, 7 September 2022" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      <figcaption>Channel 8 News · 7 September 2022</figcaption>
    </figure>
  </div>
</article>
</div>

<script src="../assets/js/projects.js" defer></script>
