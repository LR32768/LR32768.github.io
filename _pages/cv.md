---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

**Download PDF**: [[English CV]](/files/Rui_Lu_Resume_EN.pdf) · [[中文简历]](/files/Rui_Lu_Resume_ZH.pdf)

Education
======
* **Ph.D. in Control Science and Engineering**, Department of Automation, Tsinghua University, 2021 -- 2026
  * Advisor: Prof. Gao Huang
  * Ph.D. Research: LLM Post-Training & Reasoning RL (RLVR), Capability & Agent Evaluation, Deep Learning & RL Theory
* **B.E. in Computer Science (Yao Class)**, IIIS, Tsinghua University, 2016 -- 2021
  * GPA: 3.69 / 4.00 (Major GPA: 3.75 / 4.00)

Research Vision & Interests
======
* **Frontier Systems & Evaluation Science**: De-biased containerized agent benchmarks, code- and trajectory-level post-training (SFT/RL) diagnostics, scalable oversight, and recursive self-improvement (RSI).
* **Deep Learning Theory & Fundamental Theory of Intelligence**: Training dynamics, representation & generalization theory, and first-principles mechanistic understanding of reasoning, world modeling, and decision-making.

Industry & Research Experience
======
* **ByteDance Seed**, *Research Scientist (Evaluation, Multimodal Agents & Post-Training)*, Oct. 2026 -- Present
  * **Sandboxed Agent Evaluation & Harness De-biasing**: Audited live full-duplex evaluation harnesses and LLM judges at the code and trajectory level; built a unified container-sandboxed multimodal agent benchmark with stateful tool/MCP execution, user-state simulation, and acoustic stress tests.
  * **Eval-Driven Post-Training & RL Diagnosis**: Conducted multi-checkpoint diagnostics and controlled ablations on post-error confabulation, SFT error-loss masking, verifier reward biases, and token-level advantage dilution in agentic RL.
  * **Long-Context Diagnostics & Leak-Free Data Curation**: Analyzed long-context attention decay and test-time compute overhead in multimodal tool use, and built a multi-level decontamination pipeline for Stage-2 sandboxed RL data.
* **Princeton University**, *Visiting Scholar* (Apr. 2023 -- Aug. 2024, Advisor: Prof. Mengdi Wang)
  * Mechanistic and theoretical analysis of text hallucination in diffusion models (*ICLR 2025*, Co-First Author).
* **ByteDance Research**, *Collaborative Researcher* (Jan. 2023 -- Jun. 2023, Mentor: Bingyi Kang)
  * Theoretical analysis and resolution of Q-value divergence in offline RL (*NeurIPS 2023*, Co-First Author).
* **University of Washington**, *Remote Research Intern* (Jul. 2020 -- May 2021, Advisor: Prof. Simon S. Du)
  * Statistical learning theory of multitask representation learning in bandits and MDPs (*NeurIPS 2022 Spotlight*, First Author).
* **UC Berkeley (BAIR)**, *Visiting Research Intern* (Apr. 2019 -- Sept. 2019, Advisor: Prof. Jitendra Malik)
  * Single-view RGB 3D reconstruction and 3D bounding-box estimation for real-world indoor scenes.

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Honors & Awards
======
* **NeurIPS 2025 Best Paper Runner-Up** & **ICML 2025 AI4Math Best Paper Award**, 2025
* **Comprehensive Excellent Student Scholarship**, Tsinghua University, 2023 & 2020 (1 per dept.)
* **National Scholarship**, Tsinghua University, 2017
* **First Prize** in Provincial Mathematical & Informatics Olympiads; **Silver Medal** in China Southeast Mathematical Olympiad
  
Academic Services & Teaching
======
* **Reviewer**: *NeurIPS*, *ICML*, *ICLR*, *IEEE TPAMI*
* **Invited Talk**: *RL Theory Seminar*, "On the Power of Multitask Representation Learning in Linear MDP"
  <ul>{% for post in site.teaching %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
