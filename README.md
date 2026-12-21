![Awesome ML Model Registry & Versioning Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-ML-Model-Registry-Versioning/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-ML-Model-Registry-Versioning?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome ML Model Registry & Versioning

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Model Versioning, Checkpoint Lineage, Git-LFS / Xet Storage, OCI Model Packaging & Stage Governance*  
📅 **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML Model Registry & Versioning**. These systems provide immutable version control, metadata cataloging, and lifecycle governance for machine learning models and foundation weights—linking trained artifacts back to exact dataset snapshots, code commits, hyperparameters, evaluation benchmarks, and deployment stages (Champion/Challenger, Staging, Production).

💡 **Open-source emphasis**: This section is heavily expanded with major active projects for self-hosted model registries (MLflow, Kubeflow Model Registry, ClearML, ModelDB, Aim), Git-native model and dataset versioning (DVC, GTO, Git-LFS), zero-copy object-store versioning (lakeFS), and OCI-compliant model packaging (KitOps, ModelPack, Harbor, ORAS) — ideal for MLOps engineers, AI researchers, and platform teams building reproducible, vendor-independent model lifecycles.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global MLOps and Model Registry market is estimated at **$2.3B–$4.0B+ in 2025–2026** (projected to exceed **$15B+ by 2030** at a >35% CAGR) as enterprises standardize LLM and ML lifecycle governance. The sector is **moderately fragmented**: hyperscalers (AWS, Google Cloud, Azure) and data-platform giants (Databricks) capture broad enterprise workloads, while specialized platforms (Hugging Face, Weights & Biases) and open-source standards (MLflow, DVC, Ollama, Harbor) dominate developer mindshare and multi-cloud portability.

---

## ☁️ SaaS / Hosted Platforms

*(Sorted by Company Size: Revenue / Valuation descending)*

| Platform | Description | Pricing (Starting Paid Tier) | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SageMaker Model Registry](https://aws.amazon.com/sagemaker/)** | Enterprise model catalog organizing model package groups, approval workflows, model cards, and multi-account CI/CD deployment pipelines. | Starts at **$0.05/hr** (`ml.t3.medium` Studio/notebook compute) + S3 storage ($0.023/GB/mo) | **2-month AWS Free Tier**: up to **250 hours/month** of `ml.t3.medium` instances for Studio/notebooks | **~$100B+ AWS ARR** (Amazon ~$2T+ market cap) |
| **[Google Cloud Vertex AI Model Registry](https://cloud.google.com/vertex-ai)** | Managed repository for versioning, evaluating, and deploying custom and open models with BigQuery ML integration and automated pipeline triggers. | Registry metadata is **$0**; paid compute/endpoints start at **~$0.047/hr** (`n1-standard-1`) + GCS ($0.020/GB/mo) | **Free forever** for registry metadata; **$300 free credits for 90 days** for new GCP accounts | **~$40B+ Google Cloud ARR** (Alphabet ~$2T+ market cap) |
| **[Databricks Model Registry (Unity Catalog)](https://www.databricks.com/)** | Enterprise model versioning and governance catalog offering cross-workspace model sharing, end-to-end data/feature lineage, and automated serving endpoints. | Starts at **$0.07/DBU** (Jobs Compute) or **$0.22/DBU** (All-Purpose Compute) | **Databricks Free Edition** (serverless compute with daily fair-usage quota) or **14-day free trial** | **~$62B valuation** (~$3B+ ARR) |
| **[Hugging Face Hub](https://huggingface.co/)** | Collaborative cloud registry backed by Git-LFS and Xet storage hosting versioned open-weight LLMs, diffusion models, safetensors, and model cards. | **Pro: $9/month** (individual); **Team: $20/user/month** | **Free forever ($0)**: unlimited public models/datasets, standard shared queue, community rate limits | **~$12.9B acquisition valuation** (~$150M ARR) |
| **[Weights & Biases (W&B Registry)](https://wandb.ai/)** | Collaborative experiment tracking and model registry centralizing model versions, lineage graphs, benchmark comparisons, and CI/CD webhook triggers. | **Pro: $60/month** (up to 10 seats, 100 GB storage) | **Free forever ($0)** for personal/academic use: up to **5 seats**, **5 GB/month** cloud storage, **1 GB/month** Weave | **~$1.7B acquisition valuation** (acquired by CoreWeave) |
| **[MLflow Managed (Azure ML / AWS / Nebius)](https://mlflow.org/)** | Cloud-hosted implementations of the MLflow Model Registry providing managed artifact storage, RBAC access controls, and enterprise audit logging. | Starts at **~$0.05–$0.10/hr** depending on underlying cloud VM/workspace tier | **12-month / 90-day cloud free tiers** (e.g., Azure $200/30-day credit; AWS 250 hrs/mo for 2 months) | **Hyperscaler-backed** (Linux Foundation / Databricks ecosystem) |
| **[Comet ML](https://www.comet.com/)** | Experiment tracking and model production management platform featuring centralized model versioning, asset lineage, and drift alerting. | **Pro Cloud: $19/month** (Opik/team features, up to 50 members, 100k spans/mo) | **Free forever ($0)** for individuals: basic experiment tracking, model registry, and **~100 GB** storage | **~$10M–$15M est. ARR** (~$70M+ VC funding) |
| **[Neptune.ai](https://neptune.ai/)** | Metadata store and model registry engineered for foundation model and large-scale ML teams to track training checkpoints, metrics, and release readiness. | Historically started at **~$50/user/month** (Team/Enterprise migration paths) | **Public SaaS sign-ups closed**; legacy accounts transitioning to migration/self-hosted paths | **~$8M–$11M est. historical ARR** (~$18M+ funding) |
| **[DVC Studio (Iterative)](https://dvc.org/)** | Web UI and team collaboration layer built on open-source DVC and Git providing visual experiment comparison, model registry views, and GitOps triggers. | **Enterprise** quoted per seat/deployment; core DVC CLI is **Apache-2.0 ($0)** | **Free forever ($0)** for small teams: up to **2 collaborators** with baseline remote tracking | **~$20M Series A** (Iterative / lakeFS ecosystem) |
| **[ClearML Enterprise](https://clear.ml/)** | End-to-end AI orchestration and model versioning platform automating artifact cataloging, autoscaling inference, and hybrid cloud governance. | **Pro: $15/user/month** + usage (up to 10 users, autoscaling, HPO) | **Free forever ($0)** Community tier: up to **3 users**, **100 GB** artifact storage, **1M API calls/mo** | **~$4M–$4.5M est. ARR** (~$7M–$38M funding) |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub_Stars descending)*

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Local LLM packaging (`Modelfile`), tag-based model versioning, and OCI-compatible weight distribution for running open-weight models locally.

- **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Unified compute framework for scaling AI/ML workloads with Ray Serve and distributed checkpointing/model artifact management.

- **[Harbor (`goharbor/harbor`)](https://github.com/goharbor/harbor)** [![GitHub_Stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source registry supporting OCI ML model artifacts (`ModelKits` / `ORAS`), tag immutability, Cosign cryptographic signing, and vulnerability scanning.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Linux Foundation open-source MLOps standard providing centralized model versioning, Champion/Challenger aliases, tags, lineage tracking, and S3/GCS/Azure artifact stores.

- **[DVC (`iterative/dvc`)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Open-source Git-native version control system for large ML models and datasets storing lightweight pointer files in Git and binary weights in S3, GCS, Azure, or SSH.

- **[Git LFS (`git-lfs/git-lfs`)](https://github.com/git-lfs/git-lfs)** [![GitHub_Stars](https://img.shields.io/github/stars/git-lfs/git-lfs?style=social&color=white)](https://github.com/git-lfs/git-lfs/stargazers)  
  Industry-standard open-source Git extension replacing large binary model checkpoints and weights with text pointers inside Git repositories.

- **[Metaflow (`Netflix/metaflow`)](https://github.com/Netflix/metaflow)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white)](https://github.com/Netflix/metaflow/stargazers)  
  Netflix's open-source human-centric ML framework automatically snapshotting, versioning, and cataloging every model artifact and execution run in cloud object stores.

- **[BentoML (`bentoml/BentoML`)](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Open-source model serving and packaging framework featuring a built-in local/remote model store with semantic versioning and OCI/containerized Bento builds.

- **[Flyte (`flyteorg/flyte`)](https://github.com/flyteorg/flyte)** [![GitHub_Stars](https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white)](https://github.com/flyteorg/flyte/stargazers)  
  Linux Foundation Kubernetes-native workflow orchestration platform offering strongly typed data/model artifact lineage and immutable execution versioning.

- **[Sigstore Cosign (`sigstore/cosign`)](https://github.com/sigstore/cosign)** [![GitHub_Stars](https://img.shields.io/github/stars/sigstore/cosign?style=social&color=white)](https://github.com/sigstore/cosign/stargazers)  
  Cryptographically signing and verifying versioned ML model artifacts and OCI containers to guarantee supply-chain integrity.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Standardized serverless ML inference platform on Kubernetes supporting canary rollouts, model version routing, and integration with Kubeflow Model Registry.

- **[Pachyderm Community Edition (`pachyderm/pachyderm`)](https://github.com/pachyderm/pachyderm)** [![GitHub_Stars](https://img.shields.io/github/stars/pachyderm/pachyderm?style=social&color=white)](https://github.com/pachyderm/pachyderm/stargazers)  
  Open-source data-centric ML platform providing immutable, content-addressed versioning with cryptographic provenance linking datasets to trained models.

- **[Aim (`aimhubio/aim`)](https://github.com/aimhubio/aim)** [![GitHub_Stars](https://img.shields.io/github/stars/aimhubio/aim?style=social&color=white)](https://github.com/aimhubio/aim/stargazers)  
  High-performance open-source AI metadata and experiment tracker capable of indexing, querying, and comparing thousands of model checkpoints and metrics.

- **[ZenML (`zenml-io/zenml`)](https://github.com/zenml-io/zenml)** [![GitHub_Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible open-source MLOps and LLMOps framework featuring a built-in Model Control Plane unifying artifact versioning, lineage graphs, and deployment pipelines.

- **[lakeFS (`treeverse/lakeFS`)](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source Git-like version control layer over object storage (S3, GCS, Azure Blob) enabling zero-copy branching, atomic commits, and rollbacks for massive model weights.

- **[Seldon Core (`SeldonIO/seldon-core`)](https://github.com/SeldonIO/seldon-core)** [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/seldon-core?style=social&color=white)](https://github.com/SeldonIO/seldon-core/stargazers)  
  Open-source Kubernetes ML deployment framework supporting multi-armed bandits, A/B testing, and versioned model serving graphs.

- **[SwanLab (`SwanHubX/SwanLab`)](https://github.com/SwanHubX/SwanLab)** [![GitHub_Stars](https://img.shields.io/github/stars/SwanHubX/SwanLab?style=social&color=white)](https://github.com/SwanHubX/SwanLab/stargazers)  
  Open-source, self-hostable AI experiment tracker and model checkpoint visualizer designed for deep learning and LLM training.

- **[Hugging Face Hub Client (`huggingface/huggingface_hub`)](https://github.com/huggingface/huggingface_hub)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social&color=white)](https://github.com/huggingface/huggingface_hub/stargazers)  
  Official Python library for programmatically downloading, uploading, branching, and versioning models and datasets on the Hugging Face Hub.

- **[Safetensors (`huggingface/safetensors`)](https://github.com/huggingface/safetensors)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/safetensors?style=social&color=white)](https://github.com/huggingface/safetensors/stargazers)  
  Fast, zero-copy, memory-safe tensor serialization format replacing insecure Python `pickle` checkpoints.

- **[ORAS (`oras-project/oras`)](https://github.com/oras-project/oras)** [![GitHub_Stars](https://img.shields.io/github/stars/oras-project/oras?style=social&color=white)](https://github.com/oras-project/oras/stargazers)  
  OCI Registry As Storage CLI/library for pushing, pulling, and versioning arbitrary ML model weights (`safetensors`, ONNX, GGUF) in OCI registries.

- **[ModelDB (`VertaAI/modeldb`)](https://github.com/VertaAI/modeldb)** [![GitHub_Stars](https://img.shields.io/github/stars/VertaAI/modeldb?style=social&color=white)](https://github.com/VertaAI/modeldb/stargazers)  
  Open-source machine learning model versioning, metadata cataloging, and experiment management system engineered for reproducibility and auditability.

- **[KitOps (`kitops-ml/kitops`)](https://github.com/kitops-ml/kitops)** [![GitHub_Stars](https://img.shields.io/github/stars/kitops-ml/kitops?style=social&color=white)](https://github.com/kitops-ml/kitops/stargazers)  
  CNCF sandbox open-source standard packaging ML models, datasets, code, and configs into tamper-proof OCI-compliant `ModelKits` versioned in any container registry.

- **[ClearML Server (`clearml/clearml-server`)](https://github.com/clearml/clearml-server)** [![GitHub_Stars](https://img.shields.io/github/stars/clearml/clearml-server?style=social&color=white)](https://github.com/clearml/clearml-server/stargazers)  
  Apache-2.0 self-hosted MLOps platform featuring an automated model version repository, experiment manager, pipeline orchestrator, and serving engine.

- **[Weights & Biases Local Server (`wandb/server`)](https://github.com/wandb/server)** [![GitHub_Stars](https://img.shields.io/github/stars/wandb/server?style=social&color=white)](https://github.com/wandb/server/stargazers)  
  Self-hostable server distribution enabling organizations to run W&B experiment tracking and model artifact versioning inside private VPCs.

- **[CNCF ModelPack (`modelpack/model-spec`)](https://github.com/modelpack/model-spec)** [![GitHub_Stars](https://img.shields.io/github/stars/modelpack/model-spec?style=social&color=white)](https://github.com/modelpack/model-spec/stargazers)  
  Open-source OCI artifact specification standardizing AI/ML model packaging, layer deduplication, and secure distribution across container registries.

- **[Kubeflow Model Registry (`kubeflow/model-registry`)](https://github.com/kubeflow/model-registry)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/model-registry?style=social&color=white)](https://github.com/kubeflow/model-registry/stargazers)  
  CNCF-backed cloud-native repository for indexing, versioning, and governing ML and LLM model metadata and artifacts across Kubernetes and KServe clusters.

- **[GTO - Git Tag Operations (`iterative/gto`)](https://github.com/iterative/gto)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/gto?style=social&color=white)](https://github.com/iterative/gto/stargazers)  
  Open-source CLI and Python library turning any standard Git repository into a semantic-versioned artifact and model registry using Git tags and stage annotations.

> 💡 **Frameworks for building custom systems**: Combine **MLflow** or **Kubeflow Model Registry** with **DVC + GTO** or **lakeFS** (for Git-native weight & dataset versioning), **KitOps + Harbor + Cosign** (for signed OCI model distribution), and **Safetensors** for a complete, reproducible open-source model registry stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 💖 Support

Thank you for exploring **Awesome ML Model Registry & Versioning**! 🙏  
If this curated list helped your MLOps workflow, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your team.

☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ML-Model-Registry-Versioning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ML-Model-Registry-Versioning&type=date&legend=top-left)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- ML model registry and versioning systems governing production models in regulated sectors (finance, healthcare, defense, autonomous systems) must comply with AI governance standards (EU AI Act, NIST AI RMF, ISO/IEC 42001), model card documentation, and audit lineage rules.
