---
permalink: /
title: "Homepage"
seo_title: "GitHub Pages - Huailiang Ma"
last_modified_at: 2026-12-25
description: "Huailiang Ma is a Ph.D. student at Southeast University, jointly trained at Shanghai Innovation Institute. His research focuses on embodied intelligence, world models, and vision-language-action models."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="homepage-intro" markdown="1">

## Biography

I'm **Huailiang Ma**, a graduate student in the combined M.S./Ph.D. program at **Southeast University**, where I'm advised by Prof. Aiguo Song and Prof. Lifeng Zhu. I also conduct research at the **Shanghai Innovation Institute** through a joint training program.

I work on embodied intelligence and robot learning, with a focus on robotic manipulation. My research explores how **world models** can help **vision-language-action (VLA) models** choose actions by predicting their outcomes. I also develop methods for generating robot training data from a few human demonstrations.

I earned my B.Eng. in Automation from the School of Control Science and Engineering at **Shandong University** under the supervision of Prof. Guoteng Zhang.

<strong><em><u>I’m actively seeking internships in embodied AI or large language models (LLMs). If you know of a suitable opening, I’d love to hear from you at <a href="mailto:huailiangma@163.com">huailiangma@163.com</a>.</u></em></strong>

## Education

- **2024 - Present**, Ph.D. Student, Southeast University & Shanghai Innovation Institute
- **2020 - 2024**, Bachelor of Engineering in Automation, Shandong University

## Research Interests

- Embodied intelligence and robot learning
- World models and Vision-Language-Action (VLA) models
- Imitation learning and robot data generation
- Robotic teleoperation and dexterous manipulation
- Humanoid robot odometry and control

</div>

## Selected Publications

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="objdream" src="/objdream/assets/framework.png" width="2159" height="1054" alt="ObjDream architecture with its object encoder and object-level dynamics model" %}
  </div>
  <p>
    <strong>Ma, H.</strong>, Li, Y., Zhao, Z., Wang, X., Li, M., Guo, X., Zhu, L., Song, A., Lu, C., Sun, J.<br>
    <em>ObjDream: Guiding Vision-Language-Action Models with Object-Level Understanding and Future State Prediction.</em><br>
    <strong>Under review.</strong>
    {% include publication-links.html name="ObjDream" paper="https://arxiv.org/abs/2610.20223" project="https://huailiangma.github.io/objdream/" %}
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="lawa" src="/images/LAWA.png" width="1374" height="705" alt="LAWA architecture for latent action and robot action prediction" %}
  </div>
  <p>
    Li, X.<sup>*</sup>, Zheng, Y.<sup>*</sup>, Gu, S.<sup>*</sup>, <strong>Ma, H.<sup>*</sup></strong>, Yu, F., Zheng, Y., et al.<br>
    <em>Latent Action as Intention Enables Efficient Future Imagination for World Action Models.</em><br>
    <strong>AAAI Conference on Artificial Intelligence (AAAI 2027)</strong>, 2027. <strong>Accepted.</strong> <span class="publication-note"><sup>*</sup>Equal contribution.</span>
    {% include publication-links.html name="LAWA" paper="https://arxiv.org/abs/2608.24882" project="https://getterupper.github.io/LAWA/" %}
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="policies" src="/images/compact-robot-policies.png?v=20260926-concept" width="1536" height="1024" alt="AI-generated conceptual illustration of robust robot control" %}
  </div>
  <p>
    Anonymous authors.<br>
    <em>Compact and Robust Robot Policies.</em><br>
    <strong>Under review.</strong>
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="handssr" src="/images/publications/handssr-training.png" width="1130" height="680" alt="HandSSR training pipeline from motion capture to hand retargeting" %}
  </div>
  <p>
    He, M., Song, A., Wu, H., <strong>Ma, H.</strong>, Li, M., Deng, S.<br>
    <em>HandSSR: Synergy- and Structure-Preserving Neural Retargeting for Dexterous Hand Teleoperation.</em><br>
    <strong>IEEE Robotics and Automation Letters (RA-L)</strong>, 2026. <strong>Accepted.</strong>
    {% include publication-links.html name="HandSSR" paper="https://ieeexplore.ieee.org/document/11746011/" %}
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="autotrialgen" src="/images/publications/autotrialgen-pipeline.png" width="1132" height="652" alt="AutoTrialGen trajectory generation and trial-and-error execution" %}
  </div>
  <p>
    <strong>Ma, H.</strong>, Song, A., He, M., Yan, Y., Li, M., Wei, L., et al.<br>
    <em>AutoTrialGen: Automated Data Generation from Few Human Demonstrations via Trajectory Annotation and Simulation Trials.</em><br>
    <strong>IEEE Robotics and Automation Letters (RA-L)</strong>, 2026. <strong>Accepted.</strong>
    {% include publication-links.html name="AutoTrialGen" paper="https://ieeexplore.ieee.org/document/11457587/" project="https://huailiangma.github.io/autotrialgen/" %}
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="skillcomposer" src="/images/SkillComposer.png" width="2110" height="1068" alt="SkillComposer combining grasp, pour and place skills to generate demonstrations" %}
  </div>
  <p>
    <strong>Ma, H.</strong>, Song, A., Xu, B., et al.<br>
    <em>SkillComposer: Automated Segmentation and Robot Skill Composition for Scalable Data Generation.</em><br>
    <strong>International Conference on Bio-inspired System and Robotics (ICBSR 2026)</strong>, 2026. <strong>Accepted.</strong>
    {% include publication-links.html name="SkillComposer" paper="https://link.springer.com/chapter/10.1007/978-981-92-3082-2_29" %}
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="kinematics" src="/images/publications/odometry-fig1-kinematics.png" width="752" height="924" alt="Humanoid robot kinematics and coordinate frames" %}
    {% include publication-figure.html id="simulation" src="/images/publications/odometry-fig2-simulation.png" width="575" height="697" alt="Walker2 in the Webots simulation" %}
  </div>
  <p>
    <strong>Ma, H.</strong>, Song, A., Li, J., Zhang, G., et al.<br>
    <em>Legged Odometry Based on Fusion of Leg Kinematics and IMU Information in a Humanoid Robot.</em><br>
    <strong>Biomimetic Intelligence and Robotics</strong>, 2025. <strong>Accepted.</strong>
    {% include publication-links.html name="Legged Odometry" paper="https://www.sciencedirect.com/science/article/pii/S2667379724000548" %}
  </p>
</div>

<div class="publication">
  <div class="publication-figure">
    {% include publication-figure.html id="platform" src="/images/publications/arms-fig5-platform.png" width="856" height="467" alt="Three-arm space robot experimental platform with labeled cameras, sensor and gripper" %}
  </div>
  <p>
    He, M., Song, A., Yan, Y., <strong>Ma, H.</strong>, et al.<br>
    <em>A Multimodal Shared Telerobotic System of Three-arm Space Robot for Extravehicular Activities.</em><br>
    <strong>Proceedings of the 23rd IFAC Symposium on Automatic Control in Aerospace (ACA 2025)</strong>, Harbin, China, 2025. <strong>Accepted.</strong>
    {% include publication-links.html name="Three-arm Space Robot" paper="https://www.sciencedirect.com/science/article/abs/pii/S2405896325022426" %}
  </p>
</div>

## Academic Links

- [Google Scholar](https://scholar.google.com.hk/citations?hl=zh-CN&user=HsrhHWIAAAAJ)

## Visitor Map

<figure class="visitor-map">
  <a href="https://info.flagcounter.com/lVkR" target="_blank" rel="noopener noreferrer">
    <img src="https://s01.flagcounter.com/map/lVkR/size_l/txt_000000/border_FFFFFF/pageviews_1/viewers_0/flags_0/" alt="World map of visitor countries. Open visitor statistics for country details." decoding="async">
  </a>
  <figcaption><a href="https://info.flagcounter.com/lVkR" target="_blank" rel="noopener noreferrer">Visitor countries and statistics</a></figcaption>
</figure>

## Contact

I welcome opportunities to discuss and collaborate on embodied intelligence, world models, VLA models, robot data generation, teleoperation, and dexterous manipulation.

Email: [huailiangma@163.com](mailto:huailiangma@163.com)
