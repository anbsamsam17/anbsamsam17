# Samir Anbri

**Senior Data Engineer · MLOps · AI**  ·  Bordeaux, France

I build data and machine-learning systems that run in production. My domain is road traffic: I turn partial Floating Car Data into real all-vehicle flow with neural networks, calibrated against permanent and temporary road sensors, deployed across 23 territories. I own that chain end to end, from raw ingestion through model serving to the internal tools that use it.

I back every headline number in the repositories below with a reproducible harness, a confidence interval, and an adversarial review before it merges. Measured, never declared.

---

### Featured work

| Repository | What it is | The measured result |
|---|---|---|
| **[eval-dataset-generator](https://github.com/anbsamsam17/Eval-dataset-generator)** | Turns raw production logs into a labeled, deduplicated, statistically validated evaluation set: boundary PII redaction, exact + near-duplicate dedup, HDBSCAN coverage, LLM-as-judge, full sha256 provenance. | Human-vs-judge agreement measured double-blind on my own domain: **Cohen's κ 0.804** (almost perfect), gate opens. A first run blocked at κ 0.263 and drove a guideline fix. |
| **[multi-agent-orchestrator](https://github.com/anbsamsam17/multi-agent-orchestrator)** | An LLM agent orchestrator treated as production infrastructure: LangGraph planner-executor, a single fail-closed tool registry, hierarchical Redis/Qdrant memory, deterministic replay. | **Provable termination** (worst-case node count pinned by test), race-safe HITL gate, **255 offline tests**, 7 ADRs, every phase red-teamed before merge. |
| **[hybrid-rag-pipeline](https://github.com/anbsamsam17/hybrid-rag-pipeline)** | Hybrid RAG with the parts most demos skip: dense (Qdrant) + sparse (BM25), a hand-written RRF fusion, cross-encoder reranking, citation-enforced generation. | 4 retrieval configs scored with recall@k, nDCG, MRR and **paired bootstrap CI95**; citation attribution measured 1.000 (55/55). **370 offline tests**, 9 ADRs. |
| **[machine-learning-traffic-redressement-platform](https://github.com/anbsamsam17/machine-learning-traffic-redressement-platform)** | The full-stack ML platform behind the traffic-flow redressement: neural-network models, statistical evaluation (bootstrap CI95, McNemar), reproducible builds, serving. | Measured on real deployments (Saint-Étienne: 82.5% within ±15%, R² 0.88, GEH<5 at 98.4%); comparable across 23 territories. **509 tests**. |
| **[Strofe_ProspectionAgent](https://github.com/anbsamsam17/Strofe_ProspectionAgent)** | An autonomous B2B prospecting agent for carbon-assessment (BEGES) consulting: LLM email drafting, a multi-API data pipeline, GitHub Actions scheduling. | A working venture tool: qualified prospects on demand, mirrored public registries, deduplicated and scored. |

The first three feed one loop: the orchestrator emits typed traces, the eval generator mines them into a validated dataset, and that dataset scores the next version. I build them to be used together.

---

### What I work with

**Data & ML** — Python 3.11 (typed, Pydantic v2), scikit-learn (HDBSCAN), NumPy / SciPy, TensorFlow / Keras, pandas
**LLM & agents** — Anthropic SDK, LangChain, LangGraph, MCP, RAG (Qdrant + BM25 + RRF), LLM-as-judge
**Infra & serving** — FastAPI (async, SSE), Redis, Qdrant, SQLite, Docker, GitHub Actions
**Rigor** — Cohen's κ, bootstrap CI95, McNemar, provenance (git SHA + sha256), reproducible bit-exact builds, fully offline test suites, policy-as-code hooks

---

### Reach me

[LinkedIn](https://www.linkedin.com/in/samir-anbri/) · [samir.anbri@gmail.com](mailto:samir.anbri@gmail.com) · [anbri-tools-ia.online](https://anbri-tools-ia.online)
