# Awesome-ML-Model-Registry-Versioning

# Top ML Model Registry & Versioning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Model Versioning, Checkpoint Lineage, Git-LFS / Xet Storage, OCI Model Packaging & Stage Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML Model Registry & Versioning**. These systems provide immutable version control, metadata cataloging, and lifecycle governance for machine learning models and foundation weights—linking trained artifacts back to exact dataset snapshots, code commits, hyperparameters, evaluation benchmarks, and deployment stages (Champion/Challenger, Staging, Production).

**Examples** include Databricks Model Registry, Weights & Biases, MLflow Managed, Comet ML, Neptune.ai, Vertex AI Model Registry, Amazon SageMaker Model Registry, ClearML, DVC Studio, and Hugging Face Hub (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted model registries (MLflow, Kubeflow Model Registry, ClearML, ModelDB, Aim), Git-native model and dataset versioning (DVC, GTO, Git-LFS, Xet), zero-copy object-store versioning (lakeFS), and OCI-compliant model packaging (KitOps, ModelPack, Harbor, ORAS) — ideal for MLOps engineers, AI researchers, and platform teams building reproducible, vendor-independent model lifecycles.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Model Registry (Unity Catalog)](https://databricks.com)**  
  Enterprise model versioning and governance catalog offering cross-workspace model sharing, end-to-end data/feature lineage, and automated serving endpoints.

- **[Weights & Biases (W&B Registry)](https://wandb.ai)**  
  Collaborative experiment tracking and model registry centralizing model versions, lineage graphs, benchmark comparisons, and CI/CD webhook triggers.

- **[MLflow Managed (Azure ML / AWS / Nebius)](https://mlflow.org)**  
  Cloud-hosted implementations of the MLflow Model Registry providing managed artifact storage, RBAC access controls, and enterprise audit logging.

- **[Comet ML](https://comet.com)**  
  Experiment tracking and model production management platform featuring centralized model versioning, asset lineage, and drift alerting.

- **[Neptune.ai](https://neptune.ai)**  
  Metadata store and model registry engineered for foundation model and large-scale ML teams to track training checkpoints, metrics, and release readiness.

- **[Google Cloud Vertex AI Model Registry](https://google.com)**  
  Managed repository for versioning, evaluating, and deploying custom and open models with BigQuery ML integration and automated pipeline triggers.

- **[Amazon SageMaker Model Registry](https://amazon.com)**  
  Enterprise model catalog organizing model package groups, approval workflows, model cards, and multi-account CI/CD deployment pipelines.

- **[ClearML Enterprise](https://clear.ml)**  
  End-to-end AI orchestration and model versioning platform automating artifact cataloging, autoscaling inference, and hybrid cloud governance.

- **[DVC Studio (Iterative)](https://dvc.org)**  
  Web UI and team collaboration layer built on open-source DVC and Git providing visual experiment comparison, model registry views, and GitOps triggers.

- **[Hugging Face Hub](https://huggingface.co)**  
  Collaborative cloud registry backed by Git-LFS and Xet storage hosting versioned open-weight LLMs, diffusion models, safetensors, and model cards.

## Open-Source GitHub Projects

- **[MLflow (`mlflow/mlflow`)](https://github.com)**  
  Linux Foundation open-source MLOps standard providing centralized model versioning, Champion/Challenger aliases, tags, lineage tracking, and S3/GCS/Azure artifact stores.

- **[DVC (`iterative/dvc`)](https://github.com)**  
  Open-source Git-native version control system for large ML models and datasets storing lightweight pointer files in Git and binary weights in S3, GCS, Azure, or SSH.

- **[GTO - Git Tag Operations (`iterative/gto`)](https://github.com)**  
  Open-source CLI and Python library turning any standard Git repository into a semantic-versioned artifact and model registry using Git tags and stage annotations.

- **[Kubeflow Model Registry (`kubeflow/model-registry`)](https://github.com)**  
  CNCF-backed cloud-native repository for indexing, versioning, and governing ML and LLM model metadata and artifacts across Kubernetes and KServe clusters.

- **[ClearML Server (`clearml/clearml-server`)](https://github.com)**  
  Apache-2.0 self-hosted MLOps platform featuring an automated model version repository, experiment manager, pipeline orchestrator, and serving engine.

- **[lakeFS (`treeverse/lakeFS`)](https://github.com)**  
  Open-source Git-like version control layer over object storage (S3, GCS, Azure Blob) enabling zero-copy branching, atomic commits, and rollbacks for massive model weights.

- **[KitOps (`kitops-ml/kitops`)](https://github.com)**  
  CNCF sandbox open-source standard packaging ML models, datasets, code, and configs into tamper-proof OCI-compliant `ModelKits` versioned in any container registry.

- **[CNCF ModelPack (`modelpack/model-spec`)](https://github.com)**  
  Open-source OCI artifact specification standardizing AI/ML model packaging, layer deduplication, and secure distribution across container registries.

- **[Harbor (`goharbor/harbor`)](https://github.com)**  
  CNCF graduated open-source registry supporting OCI ML model artifacts (`ModelKits` / `ORAS`), tag immutability, Cosign cryptographic signing, and vulnerability scanning.

- **[ZenML (`zenml-io/zenml`)](https://github.com)**  
  Extensible open-source MLOps and LLMOps framework featuring a built-in Model Control Plane unifying artifact versioning, lineage graphs, and deployment pipelines.

- **[Aim (`aimhubio/aim`)](https://github.com)**  
  High-performance open-source AI metadata and experiment tracker capable of indexing, querying, and comparing thousands of model checkpoints and metrics.

- **[ModelDB (`VertaAI/modeldb`)](https://github.com)**  
  Open-source machine learning model versioning, metadata cataloging, and experiment management system engineered for reproducibility and auditability.

- **[Weights & Biases Local Server (`wandb/server`)](https://github.com)**  
  Self-hostable server distribution enabling organizations to run W&B experiment tracking and model artifact versioning inside private VPCs.

- **[Pachyderm Community Edition (`pachyderm/pachyderm`)](https://github.com)**  
  Open-source data-centric ML platform providing immutable, content-addressed versioning with cryptographic provenance linking datasets to trained models.

- **[Git LFS (`git-lfs/git-lfs`)](https://github.com)**  
  Industry-standard open-source Git extension replacing large binary model checkpoints and weights with text pointers inside Git repositories.

- **[Metaflow (`Netflix/metaflow`)](https://github.com)**  
  Netflix's open-source human-centric ML framework automatically snapshotting, versioning, and cataloging every model artifact and execution run in cloud object stores.

- **[Flyte (`flyteorg/flyte`)](https://github.com)**  
  Linux Foundation Kubernetes-native workflow orchestration platform offering strongly typed data/model artifact lineage and immutable execution versioning.

### Additional Strong Open-Source Options

- **[ORAS (`oras-project/oras`)](https://github.com)** for pushing, pulling, and versioning arbitrary ML model weights (`safetensors`, ONNX, GGUF) in OCI registries.
- **[Safetensors (`huggingface/safetensors`)](https://github.com)** for a fast, zero-copy, memory-safe tensor serialization format replacing insecure Python `pickle` checkpoints.
- **[Sigstore Cosign (`sigstore/cosign`)](https://github.com)** for cryptographically signing and verifying versioned ML model artifacts to guarantee supply-chain integrity.
- **[SwanLab (`SwanHubX/SwanLab`)](https://github.com)** for an open-source, self-hostable AI experiment tracker and model checkpoint visualizer.
- **[Ollama (`ollama/ollama`)](https://github.com)** for local LLM packaging (`Modelfile`), tag-based model versioning, and OCI-compatible weight distribution.

**Frameworks for building custom systems**: Combine **MLflow** or **Kubeflow Model Registry** with **DVC + GTO** or **lakeFS** (for Git-native weight & dataset versioning), **KitOps + Harbor + Cosign** (for signed OCI model distribution), and **Safetensors** for a complete, reproducible open-source model registry stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- ML model registry and versioning systems governing production models in regulated sectors (finance, healthcare, defense, autonomous systems) must comply with AI governance standards (EU AI Act, NIST AI RMF, ISO/IEC 42001), model card documentation, and audit lineage rules.
