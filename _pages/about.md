---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a CS PhD candidate at the University of Illinois at Urbana-Champaign (UIUC) advised by Prof. [Arindam Banerjee](https://arindam.cs.illinois.edu/). I also obtained Master of Science Computer Science degree at UIUC. My reseach interests lie in machine learning optimization, with focus on algorithmic efficiency and geometric structure in large language models (LLMs). My research works aim to explain:

- How modern optimization algorithms drive deep learning advancements while maintaining superior efficiency.
- How the underlying geometry of LLMs empowers unique weight space manipulation techniques such as task arithmetic and model merging.

I am also broadly interested in novel machine learning optimization (Muon, Shampoo variants) and their applications in LLMs.

Publication
======
1. [SONU: Communication-Efficient Orthonormalized Updates via Sketching]({{ '/files/sonu_paper.pdf' | relative_url }}). \
  **Zhijie Chen**, Minjia Zhang, Arindam Banerjee. Preprint. \
  **TLDR:** Uses gradient sketching to reduce communication in distributed Muon-style optimization while matching Dion’s perplexity trajectory in LLM post-training experiments.

1. [CoSteer: Federated Steering under Heterogeneous Attribute Coverage]({{ '/files/costeer_paper.pdf' | relative_url }}). \
  **Zhijie Chen**, Wei-Cheng Chang, Si Si, Ngot Bui, Cho-Jui Hsieh, Arindam Banerjee, Inderjit Dhillon. Preprint. \
  **TLDR:** Combines complementary attribute supervision across clients to learn a shared steering direction and calibration curve, enabling fine-grained generation control while preserving client-specific adaptation.

1. Sketched Adaptive Distributed Learning: A Sharp Convergence Analysis. \
  **Zhijie Chen**, Qiaobo Li, Arindam Banerjee. NeurIPS 2025. \
  **TLDR:** Develops adaptive distributed learning algorithms with a high-probability communication bound that grows only logarithmically with model dimension.

1.  Sketched Gaussian Mechanism for Private Federated Learning. \
  Qiaobo Li, **Zhijie Chen**, Arindam Banerjee, NeurIPS Spotlight 2025. \
  **TLDR:** Jointly analyzes sketching and Gaussian noise using Rényi differential privacy to obtain sharper, more flexible privacy guarantees for federated learning.

1. Truncate without Fear: Module Aggregation and Redistribution in Federated Low-Rank Adaptation. \
  **Zhijie Chen**, Yuxing Liu, Tong Zhang, Arindam Banerjee. Modular, Collaborative, and Decentralized Deep Learning Workshop at ICLR 2025. \
  **TLDR:** Uses SVD truncation to aggregate and redistribute federated LoRA updates, with theory showing that truncation error has a negligible effect on convergence guarantees.

1. Optimization and Generalization Guarantees for Weight Normalization. \
   Pedro Cisneros-Velarde, **Zhijie Chen**, Sanmi Koyejo, Arindam Banerjee, TMLR, 2025. \
  **TLDR:** Derives a Hessian spectral-norm bound that depends on network width and weight-normalization parameters, helping explain the observed convergence behavior of weight-normalized networks.


Experience
=======

- **Microsoft — Applied Science Intern**, June–August 2026. \
  Built an evaluation harness for a Microsoft Teams agent that coordinates multi-party collaboration. Designed a simulated multi-turn environment and evaluators to make long-horizon, time-sensitive failures reproducible and auditable; the harness became the team's regression gate for model and prompt changes.

- **Google — Student Researcher**, May–December 2025. \
  Developed steerable language models for fine-grained control of text generation and fine-tuning methods that preserve control when training data contains polarized attribute intensities.

