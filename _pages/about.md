---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a PhD candidate in Computer Science at the University of Illinois Urbana-Champaign (UIUC), advised by Prof. [Arindam Banerjee](https://arindam.cs.illinois.edu/). I am also fortunate to work with Cho-Jui Hsieh, Inderjit Dhillon, and Minjia Zhang.

My research focuses on **efficient machine learning optimization through parameter-space geometry**, with an emphasis on modern deep learning models. I combine theoretical analysis with empirical studies to understand how the structure of model parameters and updates can guide efficient training and adaptation.

My research spans two directions:

- **Geometry-inspired optimization:** I develop algorithms that use curvature, spectral structure, and the geometry of parameter updates to improve learning under computational and communication constraints. Examples include sketching methods for adaptive and Muon-style distributed optimization.
- **Geometry-guided learning from limited supervision:** I develop algorithms that leverage geometric structure in parameter space to make more effective use of sparse or heterogeneous supervision. For example, shared steering enables controllable generation beyond local supervision while preserving client-specific behavior.


## Publications
1. [SONU: Communication-Efficient Orthonormalized Updates via Sketching](https://github.com/lucmonl/lucmonl/blob/master/files/sonu_paper.pdf). \
  **Zhijie Chen**, Minjia Zhang, Arindam Banerjee. Preprint.

    <details class="publication-tldr">
      <summary>TL;DR</summary>
      <p>Uses gradient sketching to reduce communication in distributed Muon-style optimization while matching Dion’s perplexity trajectory in LLM post-training experiments.</p>
    </details>

1. [CoSteer: Federated Steering under Heterogeneous Attribute Coverage](https://github.com/lucmonl/lucmonl/blob/master/files/costeer_paper.pdf). \
  **Zhijie Chen**, Wei-Cheng Chang, Si Si, Ngot Bui, Cho-Jui Hsieh, Arindam Banerjee, Inderjit Dhillon. Preprint.

    <details class="publication-tldr">
      <summary>TL;DR</summary>
      <p>Combines complementary attribute supervision across clients to learn a shared steering direction and calibration curve, enabling fine-grained generation control while preserving client-specific adaptation.</p>
    </details>

1. [Sketched Adaptive Distributed Learning: A Sharp Convergence Analysis.](https://proceedings.neurips.cc/paper_files/paper/2025/file/308224aa2da89a3b4257d95b8b2be634-Paper-Conference.pdf) \
  **Zhijie Chen**, Qiaobo Li, Arindam Banerjee. NeurIPS 2025.

    <details class="publication-tldr">
      <summary>TL;DR</summary>
      <p>Develops adaptive distributed learning algorithms with a high-probability communication bound that grows only logarithmically with model dimension.</p>
    </details>

1.  [Sketched Gaussian Mechanism for Private Federated Learning.](https://papers.nips.cc/paper_files/paper/2025/file/bef4c645dd0754c36c55b75af8c57216-Paper-Conference.pdf) \
  Qiaobo Li, **Zhijie Chen**, Arindam Banerjee, NeurIPS Spotlight 2025.

    <details class="publication-tldr">
      <summary>TL;DR</summary>
      <p>Jointly analyzes sketching and Gaussian noise using Rényi differential privacy to obtain sharper, more flexible privacy guarantees for federated learning.</p>
    </details>

1. [Truncate without Fear: Module Aggregation and Redistribution in Federated Low-Rank Adaptation.](https://openreview.net/forum?id=U8V2n9kquU) \
  **Zhijie Chen**, Yuxing Liu, Arindam Banerjee. Modular, Collaborative, and Decentralized Deep Learning Workshop at ICLR 2025.

    <details class="publication-tldr">
      <summary>TL;DR</summary>
      <p>Uses SVD truncation to aggregate and redistribute federated LoRA updates, with theory showing that truncation error has a negligible effect on convergence guarantees.</p>
    </details>

1. [Optimization and Generalization Guarantees for Weight Normalization.](https://arxiv.org/pdf/2409.08935) \
   Pedro Cisneros-Velarde, **Zhijie Chen**, Sanmi Koyejo, Arindam Banerjee, TMLR, 2025.

    <details class="publication-tldr">
      <summary>TL;DR</summary>
      <p>Derives a Hessian spectral-norm bound that depends on network width and weight-normalization parameters, helping explain the observed convergence behavior of weight-normalized networks.</p>
    </details>


## Experience

- **Microsoft — Applied Science Intern**, June–August 2026. \
  Built an evaluation harness for a Microsoft Teams agent that coordinates multi-party collaboration. Designed a simulated multi-turn environment and evaluators to make long-horizon, time-sensitive failures reproducible and auditable; the harness became the team's regression gate for model and prompt changes.

- **Google — Student Researcher**, May–December 2025. \
  Developed steerable language models for fine-grained control of text generation and fine-tuning methods that preserve control when training data contains polarized attribute intensities.

