## Ruizhe Yang

I’m pursuing a **B.Eng. in Robotics Engineering** at **Harbin Institute of Technology (HIT)** (`2025 – 2028`, expected) in the Honors Program in Robotics and Intelligent Equipment (Top 3% in the first-year comprehensive assessment). I work with **Prof. Bo Huang’s group** at HIT’s **State Key Laboratory of Robotics and Systems** and collaborate remotely with the **Laboratory of Pattern Recognition, Institute of Automation, Chinese Academy of Sciences (CASIA)**.

[![Email](https://img.shields.io/badge/Email-ruizheyang%40stu.hit.edu.cn-2D333B?style=flat-square&logo=gmail&logoColor=white)](mailto:ruizheyang@stu.hit.edu.cn)
[![Homepage](https://img.shields.io/badge/Academic-Homepage-176198?style=flat-square)](https://yrz750.github.io/)
[![Location](https://img.shields.io/badge/Location-China-2D333B?style=flat-square)](#)
[![Affiliation](https://img.shields.io/badge/HIT-Robotics%20Engineering-2D333B?style=flat-square)](#)

---

### Research Interests

- **Robot Learning from Egocentric Video** — extracting transferable scene dynamics and manipulation priors from human and robot videos.
- **Bimanual Manipulation & World Action Models** — learning contact-aware representations and generalizable visuomotor policies.
- **Robotic Mechanisms & Design** — parametric mechanical design, structural simulation, and bio-inspired actuation.

---

### Research & Selected Projects

#### **EgoMIP: Learning Multi-Level Interaction Priors for Robot Manipulation**
*Co-First Author (Equal Contribution) · CASIA (Laboratory of Pattern Recognition) & HIT* (`2026`)  
Bowen Yang\*, **Ruizhe Yang\***, Xinke Lyu, Zhongzhong Liu, Xin Qiu, Xu-Yao Zhang, Zhicheng Wang†, Jian Xu†  
[[Paper (PDF)](https://github.com/yrz750/wca-manipulation/blob/main/paper/2611.40708v1.pdf)] · [[arXiv:2611.40708](https://arxiv.org/abs/2611.40708)] · [[alphaXiv](https://www.alphaxiv.org/abs/2611.40708)] · [[Code](https://github.com/yrz750/wca-manipulation)] · [[Weights](https://github.com/yrz750/wca-manipulation/releases/tag/v0.1.0)]
- Designed and implemented a unified World–Contact–Action (WCA) transformer that learns scene dynamics from human and robot videos, using robot demonstrations for 2.5D contact trajectory and action supervision alongside frozen **DINOv3** visual targets.
- Trained a single visuomotor policy on 27,071 robot demonstrations across 50 **RoboTwin 2.0** tasks, achieving **93.36%** (clean) and **93.34%** (randomized) average success over three seeds.
- In a 10-task low-data study (~150 demos/task), incorporating task-matched human videos improved randomized-scene success from **60.2% to 68.4%** (**+8.2%**).

#### **Dexterous Manipulation of Deformable Objects**
*Prof. Bo Huang’s group, State Key Laboratory of Robotics and Systems, HIT* (`Sep 2026 – Present`)

- I design the model architecture and develop methods to transfer manipulation priors from human videos to a dexterous robotic hand for dough kneading.
- Our team uses tactile feedback and contact history to model how dough responds to repeated kneading.

#### **[Fast-RUA on A100 GPUs and Corrective Actions in Robot Manipulation](https://github.com/yrz750/fast-rua-a100)**
*Independent evaluation and engineering study* (`Dec 2026`) · [Results](https://github.com/yrz750/fast-rua-a100/blob/main/data/libero.csv) · [Paired evaluator](https://github.com/yrz750/fast-rua-a100/blob/main/compare.py) · [Original paper](https://arxiv.org/abs/2612.06021)

- Served the released Fast-RUA-27B-RL checkpoint on NVIDIA A100 GPUs using vLLM and two-way tensor parallelism. It completed **71 of 80 LIBERO episodes** successfully across 40 tasks and two seeds.
- Built a LIBERO-PRO testbed to compare corrective actions with continuing the original plan from the same state. The evaluator tracks both failures prevented and new failures introduced by intervention.

#### **Mechanism-Guided LoRA for Video Diffusion Transformers & Ego4D Data Pipeline**
*Independent Empirical Study & Data Engineering* (`2026`) · [[LoRA Mechanism](https://github.com/yrz750/video-lora-mechanism)] · [[Ego4D→LTX Pipeline](https://github.com/yrz750/ego4d-ltx-pipeline)]
- Investigated where target-domain adaptation utility and pretrained-generation drift reside across the 28 transformer blocks of **LTX-Video 2B**, using normalized activation drift, Base↔FT causal endpoint patching, $\sigma$-timestep decomposition, and evaluation-only LoRA gate attribution (224 attention projection modules, 5,600+ evaluations).
- Established repeat-stable projection-level attribution rankings (utility $\rho = 0.902$, direct risk $\rho = 0.989$) pinpointing late self-attention `to_q` projections, built a zero-leakage projection-filtered sparse LoRA wrapper (29.36M → 0.524M trainable parameters), and built a leakage-free FFmpeg data preparation pipeline for Ego4D FHO clips.

#### **Variable-Stiffness Biomimetic Fin**
*First-Listed Inventor* (`2026`)
- Developed a flexible biomimetic fin with adjustable stiffness via coordinated multi-motor actuation. *(Chinese invention patent application submitted)*

#### **Automated Drone Docking Station**
*Mechanical Design Lead* (`2026`)
- Modeled the docking station in **SOLIDWORKS** and simulated landings at 1 m/s; finite element analysis of the scissor-lift mechanism verified a peak von Mises stress of **72.9 MPa** (vs. ~400 MPa allowable stress).

#### **Microgrid Electricity Procurement Optimization under Forecast Uncertainty**
*CUMCM 2026 · First Prize (Shandong Division)* (`2026`) · [[Code & Data](https://github.com/yrz750/microgrid-procurement-optimization)] · [[Paper (PDF)](https://github.com/yrz750/microgrid-procurement-optimization/blob/main/paper/CUMCM_2026_Microgrid_Optimization.pdf)]
- Formulated 144-slot deterministic and adjustable robust 4-objective **MILP (`HiGHS`)** models for grid procurement and battery storage scheduling (-26.90% cost vs. no-storage; -24.24% peak power under ±10% PV uncertainty).
- Built causal weekly-refitted **LightGBM** quantile residual forecasters, paired 48-hour scenario banks, and 24-hour rolling intraday MILP with **Shapley (SHAP)** update-hour attribution (-7.77% annual cost, -70.12% emergency procurement; 1.40M–1.45M CNY/yr intraday savings).

#### **Balancing Judges and Fans: An Entropy Approach**
*Team Lead & Modeler · COMAP MCM 2026 (Honorable Mention)* (`2026`) · [[Paper & Summary](https://github.com/yrz750/dwts-entropy-vote-inference)] · [[PDF](https://github.com/yrz750/dwts-entropy-vote-inference/blob/main/paper/MCM_2026_Problem_C_Team_2632592.pdf)]
- Built an Entropy-Regularized Bayesian Constraint Manifold (**ER-BCM**) with Hit-and-Run MCMC sampling, reproducing **93.8%** of historical eliminations across 34 seasons.
- Audited scoring rules via **GRA** & **EWM-TOPSIS** (0.887 closeness), decomposed stakeholder drivers via **SEM/CFA** + **Random Forest / SHAP** (stable over 1,500 resamples), and validated an adaptive fusion rule (**AESF**) via 5,000-contestant Monte Carlo stress tests.

---

### Technical Stack

I’ve debugged a Franka robotic arm and a second-generation Sharpa dexterous hand. I’ve also run distributed training jobs on 16 and 32 GPUs.

**Languages & ML**

![Python](https://img.shields.io/badge/Python-2D333B?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-2D333B?style=flat-square&logo=c&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-2D333B?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-2D333B?style=flat-square&logo=pytorch&logoColor=white)

**Engineering & Tools**

![SOLIDWORKS](https://img.shields.io/badge/SOLIDWORKS-2D333B?style=flat-square)
![FEA](https://img.shields.io/badge/FEA-2D333B?style=flat-square)
![Git](https://img.shields.io/badge/Git-2D333B?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-2D333B?style=flat-square&logo=linux&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-2D333B?style=flat-square&logo=latex&logoColor=white)

---

### Selected Honors & Awards

| Year | Honor / Award | Organization |
| :--- | :--- | :--- |
| 2026 | **National Scholarship** | Ministry of Education, China |
| 2026 | **First-Class People's Scholarship** | Harbin Institute of Technology |
| 2026 | **First Prize (Shandong Division)**, CUMCM | China Society for Industrial and Applied Mathematics |
| 2026 | **Silver Award**, Provincial College Student Innovation Competition | Shandong Province |
| 2026 | **Honorable Mention**, Mathematical Contest in Modeling (MCM) | COMAP |
