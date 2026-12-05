## Rakshitha Ireddi

<div align="justify">

Software Development Engineer I at Amazon (IN Payments, KYC), previously at Barclays
(Risk Decisioning Services). I work on agentic AI systems in production and collaborate
on research in vision-language models, medical imaging, and low-resource language AI
with teams at Stanford, Harvard Medical School / MGH, and Carnegie Mellon University.

B.Tech in Computer Science & Engineering from VIT-AP (Gold Medalist, CGPA 9.36/10).

### Work experience

**Amazon, IN Payments, KYC** · Software Development Engineer I · Sep 2026 – Present
- While working on UK Share Code and US Government ID support (enabling UK right-to-work
  and US identity verification), I kept running into the same friction: finding the
  right KYC API and manually pulling information across services. I raised this with my
  team, and when I learned no existing tool solved it, I took ownership of developing
  **KYCbot**, an MCP-based agentic assistant, building the integration layer connecting
  LLM orchestration with KYC service tools for context-aware tool discovery, dynamic
  invocation, and information retrieval across KYC workflows. Originally built for KYC,
  it has since expanded across payment domains.

**Barclays, Risk Decisioning Services** · Software Engineer · Jul 2025 – Sep 2026
- Worked on large-scale financial decisioning systems, including credit strategies
  supporting platforms serving approximately eight million UK credit-card customers.
  Many of the underlying SAS workflows had evolved over nearly three decades, making
  them increasingly difficult to modernize. I took ownership of modernizing these legacy
  credit decisioning systems, contributing to the transition of more than 15
  customer-facing services from Triad to PCSM and improving their maintainability and
  continuity. This work was recognized with the Barclays Group CEO Award. I also
  contributed to stabilizing a portfolio exposure event involving £40 million, an
  experience that showed me directly how the reliability of underlying systems affects
  financial outcomes.

**Barclays, Software Developer Intern** · Jun 2024 – Jul 2024
- Worked with the Risk, Finance and Treasury team to migrate legacy JavaScript-based
  data-processing jobs into modular Python pipelines using Kedro. I converted and
  documented 7+ CONTAX scheduled jobs covering data loading, FX, adjustments, mappings,
  and journal extraction, mapping each piece of JavaScript logic to its Python
  equivalent and validating the output against the original system. One of my scripts
  for the Fiscus application was taking over 2 hours to populate a table, so I rewrote
  it to use bulk database inserts, bringing that down to under 2 minutes. I also
  converted the BCE Encumbrance and Onecert jobs into the Kedro framework, tested the
  integrated pipelines end to end, and presented my work to my team, my People Leader,
  and the Functions Head at the end of the internship.

### Research collaborations

| | |
|---|---|
| **Stanford University, MS&E** | Investigating reliability of LLMs in normative decision analysis with Prof. Ross Shachter; improved strict solver accuracy from 39% to 82% across 7 models and 4 providers. |
| **Harvard Medical School / MGH** | Unpaired 3D brain MRI synthesis and segmentation under Dr. Xiangrui (Taylor) Zeng; improved labeled tissue coverage from 13% to 23% and synthesis SSIM from 0.611 to 0.770. |
| **Carnegie Mellon University, Prof. Min Xu's Lab** | Co-developed MIRA, a mirror-image reasoning benchmark for VLMs (CVPR 2026 MMRAgI Workshop poster); developed SR-LoRA for multi-concept image generation (submitted ICLR 2027). |
| **CMU-Africa, Low-Resource Language AI** | Built KinyaEmbed and TabuLM for Kinyarwanda with Pierre Ntakirutimana; KinyaEmbed outperforms OpenAI text-embedding-3-large by 41% on SemRel2024-rw. |
| **VIT-AP University** | Undergraduate research on solar power forecasting (R² = 0.947, IEEE CSITSS 2023) under Prof. Siddique Ibrahim S P. |

### Publications

**[Massive Video Embedding Benchmark (MVEB)](https://arxiv.org/pdf/2606.14958)** ·
Findings of EMNLP 2026
A large-scale benchmark for video embedding models, with collaborators including teams
at Stanford, CMU, and Harvard.

**[Through the Looking Glass: Benchmarking Mirror Image Reasoning in Vision-Language
Models (MIRA)](https://openreview.net/challenge?redirect=%2Fforum%3Fid%3DUyzF4NDSEO)** ·
CVPR 2026 Workshop on Multimodal Reasoning and Agentic Intelligence (MMRAgI)
Benchmark evaluating mirror-image reasoning in 11 vision-language models, co-developed
with Carnegie Mellon University.

**[TabuLM: Morphology-Aware Tabular Pre-training for Low-Resource
Languages](https://arxiv.org/abs/2608.26923)** · arXiv:2608.26923
Morphology-aware tabular language model for Kinyarwanda.

**[KinyaEmbed: Contrastive Sentence Embeddings for Kinyarwanda via Multi-Stage
Curriculum Training](https://arxiv.org/abs/2608.26941)** · arXiv:2608.26941
Outperforms OpenAI text-embedding-3-large by 41% on SemRel2024-rw.

**[Comparative Analysis of Machine Learning Algorithms for Cervical Cancer
Prediction](https://books.google.co.in/books?hl=en&lr=&id=_JrqEAAAQBAJ&oi=fnd&pg=PA161)**
· ICACECS 2023

**[Anime Visage: Revealing Ingenuity with GAN-Assisted Character
Development](https://ieeexplore.ieee.org/abstract/document/10612511)** · ICOECA 2024

**EdgeMedBench: Benchmarking Small Language Models for Medical Question Answering** ·
IC4AI 2026

**ML-Based SDN DDoS Detection: Machine Learning-Enabled Intrusion Detection System** ·
CIMA 2026

**Physics-Informed Neural Network Analysis of Rotational Effects on Oscillatory MHD
Flow** · EPJP Journal

**[Revolutionizing Solar Generation Data Mining through Advanced Machine Learning
Algorithms: Novel Insights and
Results](https://ieeexplore.ieee.org/abstract/document/10334112)** · CSITSS 2023
With Dr. S.P. Siddique Ibrahim and team (VIT-AP).

**[Utilizing AI and Machine Learning for Natural Disaster
Management](https://books.google.co.in/books?hl=en&lr=&id=xd0FEQAAQBAJ&oi=fnd&pg=PA208)**
· IGI Global Scientific Publishing
With Dr. S.P. Siddique Ibrahim and team (VIT-AP).

**AICO: Feature Significance Tests for Supervised Learning (Research Acknowledgment)** ·
PNAS 2026
Acknowledged by Prof. Kay Giesecke (Stanford) and Chartsiri Jirachotkulthorn for comments
on feature significance testing for supervised learning.

**Resolving Spatial and Semantic Conflicts in Multi-LoRA Composition via Softmax Routing
and Cross-Adapter Attention Conditioning (SR-LoRA)** · Submitted, ICLR 2027
Multi-concept image generation method improving subject identity consistency by 9.1%
over FreeFuse.

**How Large Language Models Can Autonomously Perform Decision Analysis: Where the
Boundary Lies, on a Classical Influence Diagram** · Submitted, arXiv (with Stanford
MS&E)
Shows delegating computational reasoning to code improves strict solver accuracy from
39% to 82%.

### Selected projects

| | |
|---|---|
| **[UniInfer](https://github.com/Rakshitha-Ireddi/UniInfer)** | Request-adaptive inference budgets for vision-language models; 6–9 percentage-point gains over static KV-cache allocation across 450 requests. |
| **[LapisLLM](https://github.com/Rakshitha-Ireddi/lapis-llm)** | Self-hosted distributed LLM inference platform pooling heterogeneous GPU/Apple Silicon hardware behind an OpenAI-compatible API; 90 tok/s on an 8× RTX 3090 server. |
| **[DataPulse](https://github.com/Rakshitha-Ireddi/DataPulse)** | Real-time customer analytics and recommendation engine on Kafka + Spark Structured Streaming; 0.215 Precision@10, 2.8× over the popularity baseline. |
| **[InsightAI](https://github.com/Rakshitha-Ireddi/InsightAI)** | Agentic enterprise knowledge assistant with hybrid RAG retrieval and retrieval-time RBAC; 100% context recall in local evaluation. |

### Patent

**A System to Have Adaptive Cruise Control for Vehicles** · Application No. 202441056650
Predictive adaptive cruise-control system using camera, radar, GPS, and weather sensor
fusion with ML-based hazard assessment.

### Links

- LinkedIn: https://www.linkedin.com/in/ireddi-rakshitha
- Google Scholar: https://scholar.google.com/citations?user=IzkudxkAAAAJ&hl=en

📫 rakshithaireddi26@gmail.com

</div>
