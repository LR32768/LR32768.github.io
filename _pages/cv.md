---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **Ph.D. in Control Science and Engineering**, Department of Automation, Tsinghua University, 2021 -- 2026
  * Advisor: Prof. Gao Huang · GPA: **4.00 / 4.00**, Rank: **1 / 87**
  * Focus: LLM Post-Training & Reasoning RL (RLVR), Multimodal Agents, Scalable Evaluation & Self-Improving Loops (RSI), RL Theory
* **B.E. in Computer Science (Yao Class)**, IIIS, Tsinghua University, 2016 -- 2021
  * GPA: 3.69 / 4.00 (Major GPA: 3.75 / 4.00)

Industry & Research Experience
======
* **ByteDance Seed** — *Research Scientist, Multimodal Agents & Post-Training* (Oct. 2026 -- Present)
  * **Post-Training Forensics & Controlled RL Ablations**: Audited GRMs, SFT mixtures, and sandbox RL verifiers across multi-generation checkpoints and 4,000+ live GPU trajectories to trace post-error tool confabulation; quantified SFT error-loss masking, verifier reward inversions, and token-length advantage dilution in 128-GPU Dual-GAE RL ablations, driving asymmetric abstention rewards, $1/K$ honesty anchors, and counterfactual preference pairs.
  * **Container-Sandboxed Agent Benchmark & Self-Improving Data Flywheel**: Built an automated mining and sandbox-synthesis pipeline over 250K+ multimodal sessions, delivering a 400+ task unified container-sandboxed full-duplex agent benchmark (with stateful MCP/tools and vision-grounded judges) and a five-way decontaminated post-training suite driving Stage-2 BoN RL.
  * **Long-Context State Anchoring & Test-Time Compute**: Conducted orthogonal prompt/skill and test-time compute falsification studies on 100K-token multimodal tool contexts; introduced zero-retraining in-situ objective state tags that substantially cut tool/vision errors and distilled counterfactual DPO/RL seeds from frontier-oracle rollouts.
  * **Full-Duplex Evaluation De-biasing & Stress Testing**: Eliminated systematic evaluation harness distortions and built stateful user-frustration simulators and multi-tier acoustic stress tests (including same-speaker off-target utterances exposing voiceprint shortcuts).
* **Princeton University** — *Visiting Scholar* (Apr. 2023 -- Aug. 2024, Advisor: Prof. Mengdi Wang)
  * Mechanistic and theoretical analysis of text hallucination in diffusion models (*ICLR 2025*, Co-First Author).
* **ByteDance Research** — *Collaborative Researcher* (Jan. 2023 -- Jun. 2023, Mentor: Bingyi Kang)
  * Theoretical analysis and resolution of Q-value divergence in offline RL (*NeurIPS 2023*, Co-First Author).
* **University of Washington** — *Remote Research Intern* (Jul. 2020 -- May 2021, Advisor: Prof. Simon S. Du)
  * Statistical learning theory of multitask representation learning in bandits and MDPs (*NeurIPS 2022 Spotlight*, First Author).
* **UC Berkeley (BAIR)** — *Visiting Research Intern* (Apr. 2019 -- Sept. 2019, Advisor: Prof. Jitendra Malik)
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
* **Invited Talk**: *RL Theory Seminar* — "On the Power of Multitask Representation Learning in Linear MDP"
  <ul>{% for post in site.teaching %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
