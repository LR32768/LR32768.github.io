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
  * Advisor: Prof. Gao Huang · GPA: **4.00 / 4.00**, Rank: **1 / 87**
  * Ph.D. Research: LLM Post-Training & Reasoning RL (RLVR), Model Capability Evaluation, RL & Deep Learning Theory
* **B.E. in Computer Science (Yao Class)**, IIIS, Tsinghua University, 2016 -- 2021
  * GPA: 3.69 / 4.00 (Major GPA: 3.75 / 4.00)

Industry & Research Experience
======
* **ByteDance Seed**, *Research Scientist (Evaluation, Multimodal Agents & Post-Training)*, Oct. 2026 -- Present
  * **Container-Sandboxed Agent Evaluation & Leak-Free Data Curation**: Built an automated trajectory-mining and sandbox-reconstruction pipeline over 250K+ multimodal sessions, delivering a 400+ task unified container-sandboxed agent benchmark (with stateful MCP/tools and vision-grounded judges fixing text-only judge inversions) and a five-way decontaminated post-training dataset for Stage-2 sandboxed RL.
  * **Evaluation Harness De-biasing & Robustness Stress Testing**: Audited live full-duplex evaluation harnesses from source and binaries to eliminate systematic measurement distortions; designed dynamic benchmarks with stateful user-frustration simulators, probabilistic backchannels, and multi-tier acoustic interference (including same-speaker off-target utterances exposing voiceprint shortcuts).
  * **Post-Training Lineage Forensics & Controlled RL Ablations**: Evaluated 7+ SFT/RL lineage checkpoints across 4,000+ live GPU trajectories and audited GRMs/verifiers to trace post-error tool confabulation; quantified SFT error-loss masking, verifier reward inversions, and token-length advantage dilution in 128-GPU Dual-GAE RL ablations.
  * **Long-Context Agent Diagnostics & Test-Time Compute Falsification**: Conducted controlled ablations over 100K-token multimodal tool contexts, falsifying untrained test-time micro-thinking while validating zero-retraining in-situ objective state tags and distilling counterfactual DPO/RL seeds from frontier-oracle rollouts.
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
  
