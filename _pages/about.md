---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am **Rui Lu (卢睿)**, a Research Scientist at **ByteDance Seed**. My work sits at the intersection of **frontier LLM & agent systems** (evaluation science and post-training diagnosis) and a long-term pursuit of **deep learning theory and a fundamental theory of intelligence**.

**CV / Resume**: [[English PDF]](/files/Rui_Lu_Resume_EN.pdf) · [[中文简历 PDF]](/files/Rui_Lu_Resume_ZH.pdf) · [[Google Scholar]](https://scholar.google.com/citations?user=upMvIv4AAAAJ&hl=zh-CN)

Biography
======
I received my Ph.D. from the Department of Automation at **Tsinghua University** in 2026, advised by [Prof. Gao Huang](http://www.gaohuang.net/), and my Bachelor's degree from **Yao Class (IIIS), Tsinghua University** in 2021 (undergraduate thesis advised by [Prof. Yang Yuan](http://people.iiis.tsinghua.edu.cn/~yuanyang/en.html)).

During my studies, I was fortunate to visit **Princeton University** as a Visiting Scholar supervised by [Prof. Mengdi Wang](https://ece.princeton.edu/people/mengdi-wang), **UC Berkeley (BAIR)** as a Visiting Intern supervised by [Prof. Jitendra Malik](https://people.eecs.berkeley.edu/~malik/), and collaborate closely with [Prof. Simon S. Du](https://simonshaoleidu.com/) at the **University of Washington**.

Current Research & Interests
======
### Current Work

My day-to-day research centers on building rigorous **evaluations** for frontier models and multimodal/tool-using agents, and using evaluation as a scientific lens to diagnose **post-training (SFT/RL)**:

* **Evaluation Science for Agents & Foundation Models**: Designing contamination-free, container-sandboxed, and interactive benchmarks; auditing evaluation harnesses and LLM judges at the code and trajectory level to separate genuine model capability from measurement artifacts, shortcut overfitting, and surface-level sycophancy.
* **LLM Post-Training & RL Diagnosis**: Investigating what post-training actually alters in foundation models, including reasoning capability boundaries ($\text{pass}@k$ scaling), token-level entropy and credit assignment in RLVR, reward-hacking forensics, and diagnostic data curation for agentic RL.

### Research Interests

My broader intellectual taste connects **large-scale frontier systems** with **first-principles theory**:

* **Deep Learning Theory & Fundamental Theory of Intelligence**: Beyond LLMs and immediate engineering cycles, I hold an enduring conviction that empirical scaling is not a substitute for understanding, and that we ultimately need a transparent, mathematically grounded theory of intelligence: understanding from first principles how representation, optimization dynamics, generalization, world modeling, and reasoning emerge and where they break.
* **Scalable Oversight, Evaluation-Driven Post-Training & Self-Improvement (RSI)**: Investigating how high-integrity verifiers, counterfactual environments, and principled exploration mechanisms can move foundation models beyond distribution sharpening toward genuine capability expansion.

News
======
* **[Oct. 2026]** Completed my Ph.D. at Tsinghua University and joined **ByteDance Seed** as a Research Scientist working on evaluation, multimodal agents, and post-training!
* **[Sept. 2025]** Two papers accepted to **NeurIPS 2025**: *[Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://limit-of-rlvr.github.io/)* (**<span style="color:#b91c1c;">Best Paper Runner-Up, Oral</span>**; also **<span style="color:#b91c1c;">Best Paper Award</span>** at ICML 2025 AI4Math Workshop) and *[Beyond the 80/20 Rule: High-Entropy Minority Tokens Drive Effective Reinforcement Learning for LLM Reasoning](https://arxiv.org/abs/2506.01939)*!
* **[May 2025]** *[How Far Is Video Generation from World Model: A Physical Law Perspective](https://phyworld.github.io/)* accepted to **ICML 2025** (500K+ views on X)!
* **[Jan. 2025]** *[Towards Understanding Text Hallucination of Diffusion Models via Local Generation Bias](https://arxiv.org/abs/2503.03595)* accepted to **ICLR 2025**, and *[Model Surgery: Modulating LLM's Behavior via Simple Parameter Editing](https://aclanthology.org/2025.naacl-long.321/)* accepted to **NAACL 2025**!
* **[Sept. 2023]** *Understanding, Predicting and Better Resolving Q-Value Divergence in Offline-RL* accepted to **NeurIPS 2023**, and *EfficientTrain* accepted to **ICCV 2023**!
* **[Sept. 2022]** *Provable General Function Class Representation Learning in Multitask Bandits and MDPs* accepted to **NeurIPS 2022 (<span style="color:#b91c1c;">Spotlight</span>)**!

Selected Publications
======
* **Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?**  
  Yang Yue, Zhiqi Chen, **Rui Lu**, Andrew Zhao, Zhaokai Wang, Shiji Song, Gao Huang.  
  *NeurIPS 2025* (**<span style="color:#b91c1c;">Best Paper Runner-Up, Oral</span>**; **<span style="color:#b91c1c;">Best Paper Award</span>**, ICML 2025 AI4Math Workshop) · [[Paper]](https://arxiv.org/pdf/2504.13837) [[Project]](https://limit-of-rlvr.github.io/) [[Code]](https://github.com/LeapLabTHU/limit-of-RLVR)
* **Beyond the 80/20 Rule: High-Entropy Minority Tokens Drive Effective Reinforcement Learning for LLM Reasoning**  
  Shenzhi Wang, Le Yu, Chang Gao, Chujie Zheng, Shixuan Liu, **Rui Lu**, et al.  
  *NeurIPS 2025* · [[Paper]](https://arxiv.org/pdf/2506.01939)
* **Towards Understanding Text Hallucination of Diffusion Models via Local Generation Bias**  
  **Rui Lu\***, Runzhe Wang\*, Kaifeng Lyu, Xitai Jiang, Gao Huang, Mengdi Wang.  
  *ICLR 2025* · [[Paper]](https://arxiv.org/pdf/2503.03595)
* **How Far Is Video Generation from World Model: A Physical Law Perspective**  
  Bingyi Kang, Yang Yue, **Rui Lu**, Zhijie Lin, Yang Zhao, Kaixin Wang, Gao Huang, Jiashi Feng.  
  *ICML 2025* · [[Paper]](https://arxiv.org/pdf/2411.02385) [[Project]](https://phyworld.github.io/)
* **Model Surgery: Modulating LLM's Behavior via Simple Parameter Editing**  
  Huanqian Wang, Yang Yue, **Rui Lu**, Jingxin Shi, Andrew Zhao, Shenzhi Wang, Shiji Song, Gao Huang.  
  *NAACL 2025* · [[Paper]](https://aclanthology.org/2025.naacl-long.321.pdf)
* **Understanding, Predicting and Better Resolving Q-Value Divergence in Offline-RL**  
  Yang Yue\*, **Rui Lu\***, Bingyi Kang, Shiji Song, Gao Huang.  
  *NeurIPS 2023* · [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2023/file/bd6bb13e78da078d8adcabbe6d9ca737-Paper-Conference.pdf)
* **Provable General Function Class Representation Learning in Multitask Bandits and MDPs**  
  **Rui Lu**, Andrew Zhao, Simon S. Du, Gao Huang.  
  *NeurIPS 2022* (**<span style="color:#b91c1c;">Spotlight</span>**) · [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2022/file/4b121e627d3c5683f312ad168988f3f0-Paper-Conference.pdf) [[Talk]](https://www.youtube.com/watch?v=DezkahA5tdg)

See the full list on the [Publications](/publications/) page.

Contact Me
======
lu233rui [AT] gmail [dot] com
