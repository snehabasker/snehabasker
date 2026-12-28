## Hi, I'm Sneha :)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sneha_B-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sneha-b-3583601a7)

**AI & data engineer · Forward Deployed Engineer · Tech Consultant.** I work directly with customers to turn messy, real-world problems into production AI systems: LLM agents, RAG, knowledge graphs, ML models and the data platforms under them. I write Python and C++ at a professional level, plus some Rust.

Every project below has an evaluation, a baseline it has to beat, results reported on a held-out split, and a note on what has *not* been verified yet. Where a result is only a tie, the README says so.

### Featured projects

| Project | What it does | Headline result |
|---|---|---|
| [**PortalPilot**](https://github.com/snehabasker/portalpilot) | Durable, human-supervised AI agent for enterprise web portals that have no API. Temporal, Playwright, a fine-tuned 2B Qwen2-VL click policy, deployed on AWS with Terraform | **91.3% verified clicks** on a portal it never saw; exactly-once filing through pop-ups, 503 storms, MFA and a worker killed mid-batch |
| [**SupplyGraph**](https://github.com/snehabasker/supplygraph) | Supplier-risk intelligence on an ontology-backed knowledge graph. GLEIF, OpenSanctions, SEC EDGAR and GDELT → DuckDB → Neo4j, explainable risk propagation, a Claude agent whose changes are human-approved and audited. Dagster, Celery, React explorer, Helm, AWS (Bedrock / SageMaker) | Sanctions matching **precision 0.969, recall 0.760, 0.63% false alarms** on the test split; graph link prediction **MRR 0.836** |
| [**sentinel-harness**](https://github.com/snehabasker/sentinel-harness) | Agentic triage of security-scanner (SAST) alerts with a local Mistral model, scored against the OWASP Benchmark's ground truth | **76% of false alarms removed** while dropping 6 of 224 real bugs; the no-tools ablation drops 3× more real bugs |
| [**SiliconGym**](https://github.com/snehabasker/SiliconGym) | RL environment for LLM-written Verilog: GRPO/PPO on simulator rewards, multi-turn tool use, and a study of reward hacking | GRPO on a free T4: **pass@8 0.25 → 0.58** on unseen design families |
| [**bytepair**](https://github.com/snehabasker/bytepair) | Byte-level BPE tokenizer library with a Rust core (PyO3). Output matches tiktoken and Hugging Face `tokenizers` byte for byte | **2–3× tiktoken's single-thread throughput**; wheels for Linux, macOS and Windows in the v0.1.0 release |
| [**paylake**](https://github.com/snehabasker/paylake) | Payments lakehouse for a synthetic Dutch bank: PySpark + Delta Lake, Data Vault 2.0, Kimball SCD2, Airflow, Databricks Asset Bundle, Azure DevOps CI/CD | A quality gate between every layer stops the run on bad data; rejected rows are quarantined with a reason |

### More work, by area

**LLM agents, RAG and evaluation**
- [citewise](https://github.com/snehabasker/citewise): policy Q&A on Azure AI Search + Azure OpenAI that refuses instead of guessing. Bicep IaC, EU AI Act assessment. Test accuracy **0.95** vs a 0.60 baseline, citation accuracy 1.00.
- [aftercare](https://github.com/snehabasker/aftercare): post-purchase assistant on EU consumer law in 5 languages, with RAG, a resolution agent and LLM-judge evaluation. Deployed on AWS (SageMaker, Lambda, Bedrock) with Terraform.
- [biomed-rag](https://github.com/snehabasker/biomed-rag): hybrid BM25 + dense retrieval with MedCPT re-ranking. Raises nDCG@10 on BEIR SciFact from **0.648 to 0.774**. An MLflow registry promotes a model only if it passes a quality and latency gate.
- [bioresearch-agent](https://github.com/snehabasker/bioresearch-agent): agent that combines literature search and a drug-interaction graph, then checks and revises its own answers. **0.86** accuracy and 1.00 tool selection on 50 held-out questions.
- [analytics-agent](https://github.com/snehabasker/analytics-agent): text-to-SQL agent with LangGraph, a semantic layer, Qdrant and DSPy. **100%** recall on questions it must refuse, 0% false refusals, eval gate in CI.
- [workmesh](https://github.com/snehabasker/workmesh): HR/Finance agents that talk over the A2A protocol. OAuth token exchange (RFC 8693) at every hop, PII/GDPR handling, SOAP/RaaS/REST connectors. Tested for conformance with the official `a2a-sdk`.
- [supplyforce](https://github.com/snehabasker/supplyforce): SupplyGraph risk scores inside Salesforce through Agentforce, Apex, Flow and Data Cloud. 51 Apex tests (98% coverage), agent tests 27/27.

**Industry AI products: semiconductors, energy, audio**
- [adc-spec-agent](https://github.com/snehabasker/adc-spec-agent): Claude tool-use agent that turns a client's product spec into a power- and area-optimised chip design. It calls an optimisation engine (NSGA-II / BoTorch), checks candidates against a simulator, and sends the proposal through an engineer-approval workflow with an append-only audit log. It reuses past project decisions: **11/11** cases pass with history, 0/2 without.
- [chiplet-si-surrogate](https://github.com/snehabasker/chiplet-si-surrogate): Claude agent with six tools in front of a physics solver, so engineers ask in plain language instead of scripting simulations. An ML model screens 22,500 candidate designs and the solver verifies the shortlist. ML error is **0.29 dB** vs 1.98 dB for a nearest-neighbour baseline.
- [wind-fault-detection](https://github.com/snehabasker/wind-fault-detection): predictive-maintenance pipeline on turbine SCADA data (scikit-learn, one model per turbine, CI). Flags **5 of 6** real faults 12–36 days ahead, enough time to schedule a repair before an unplanned outage. The overall benchmark score ties the baseline.
- [voicepickup](https://github.com/snehabasker/voicepickup): real-time noise suppression for headset calls (PyTorch, 20 ms latency, 1.24M parameters), with W&B experiment tracking and Slurm training jobs. Call quality (PESQ) is **2.99** vs 2.35 for the best classical method.

**Systems and performance (C++20 / Rust)**
- [fedgraph](https://github.com/snehabasker/fedgraph): federated graph query engine over an in-memory graph store and DuckDB, with cost-based planning. Up to **135×** faster than the naive plan on 3.5M GLEIF entities.
- [frameforge](https://github.com/snehabasker/frameforge): neural frame upscaler, distilled to 119K parameters and run by a multithreaded C++ ONNX Runtime engine. INT8 is **~4× faster** on CPU. Sanitizers in CI found and fixed a real data-loss bug in the lock-free queue.

**Data engineering**
- [lakehouse-pipeline](https://github.com/snehabasker/lakehouse-pipeline): messy CSVs → tested star-schema marts with dbt. DuckDB by default, plus a Snowflake target, data-quality quarantine and CI.

### Toolbox

**LLMs & agents:** Claude, Mistral, Azure OpenAI, Bedrock, LangGraph, DSPy, MCP, A2A, RAG / GraphRAG, Qdrant, pgvector, LoRA fine-tuning, LLM-judge evaluation<br>
**ML & RL:** PyTorch, TRL (GRPO/PPO), JAX, Hugging Face, ONNX Runtime, MLflow, W&B, Bayesian optimisation (BoTorch)<br>
**Data:** Neo4j, DuckDB, Postgres, Spark / Delta Lake, Databricks, dbt, Snowflake, Airflow, Dagster, Data Vault, data-quality gates<br>
**Platform:** FastAPI, Temporal, Celery / Redis, Docker, Kubernetes / Helm, Terraform, Bicep, AWS, Azure, GitHub Actions<br>
**Languages:** Python, C++20, Rust, SQL, TypeScript (React), Apex

### How I work

- **Evaluate first.** Gold sets, held-out splits and baselines; thresholds are tuned on dev and reported on test.
- **Report what didn't work.** Ties, failure cases and anything not yet verified go in the README too.
- **Humans approve consequential actions.** Agents propose; every change is audited.
- **Fail loudly in production.** Retries, idempotency, refusing instead of guessing, and tests for every bug I fix.
