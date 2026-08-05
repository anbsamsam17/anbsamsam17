# Samir Anbri

**Senior Data Engineer · Machine Learning · RAG · LLM · MLOps** · Bordeaux, France

I build the neural networks that turn partial Floating Car Data into all-vehicle traffic flow, calibrated against permanent and temporary road sensors and deployed across 23 territories. I own that chain end to end: eight years of data engineering and machine learning in one domain, from raw ingestion through model serving. The repositories below are public engineering work; headline numbers there come with a reproducible harness and a confidence interval.

---

### Featured work

Two of these repositories close one MLOps loop: multi-agent-orchestrator emits typed TraceSpans, Eval-dataset-generator mines those spans into a labeled dataset, and that dataset scores the next orchestrator build.

#### [Eval-dataset-generator](https://github.com/anbsamsam17/Eval-dataset-generator)

A six-stage pipeline from raw production logs to a validated evaluation dataset: boundary PII redaction, union-find dedup, HDBSCAN coverage, LLM-as-judge labeling, sha256 provenance.

Human-vs-judge agreement: **Cohen's κ 0.804**, CI95 [0.652, 0.933], with 0.870 on task type. I measure agreement double-blind; the judge never sees the human label. The gate blocked my first run at κ 0.263; I rewrote the annotation guideline and re-measured. I report that sequence as it happened, not as a controlled A/B. 677 offline tests, 6 ADRs.

#### [multi-agent-orchestrator](https://github.com/anbsamsam17/multi-agent-orchestrator)

An LLM agent orchestrator built as production-grade infrastructure: LangGraph planner-executor, a fail-closed race-safe tool registry, an HMAC-authenticated human-in-the-loop gate, Redis/Qdrant memory.

Worst-case execution is **96 node runs against a pinned ceiling of 229**, and a test fails the build if that bound moves. Deterministic replay rebuilds any run span by span from its trace. Stored memory re-enters prompts as quarantined untrusted content, and the quarantine holds even when that content forges its own closing tag. 255 offline tests, 7 ADRs.

#### [hybrid-rag-pipeline](https://github.com/anbsamsam17/hybrid-rag-pipeline)

Hybrid retrieval with the full chain: dense Qdrant plus sparse BM25, hand-written RRF fusion at k=60, cross-encoder reranking, citation-enforced generation.

Citation attribution: **1.000 (55/55)**, faithfulness 0.981. I compared four retrieval configs on recall@k, nDCG, and MRR with paired bootstrap CI95; deltas inside the interval stay labeled non-significant. The LangGraph corrective loop fired 0 times in 50 runs; I publish that as a non-gain. 370 offline tests, 9 ADRs.

#### [machine-learning-traffic-redressement-platform](https://github.com/anbsamsam17/machine-learning-traffic-redressement-platform)

The full-stack ML platform behind the traffic redressement: neural networks with custom multi-quantile losses, statistical evaluation with bootstrap CI95 and paired McNemar, bit-exact reproducible builds, Next.js + FastAPI + Docker.

Measured on Saint-Étienne sensor data: **82.5% of predictions within ±15%**, R² 0.88, GEH under 5 on 98.4% of cases, with comparable results across 23 territories. 509 tests.

---

### Also on this profile

**[Strofe_ProspectionAgent](https://github.com/anbsamsam17/Strofe_ProspectionAgent)**: a side project, an autonomous B2B prospecting agent for carbon-assessment (BEGES) consulting. LLM email drafting, a multi-API data pipeline, GitHub Actions scheduling, a deduplicated and scored mirror of public registries.

---

### What I work with

**ML & data**: Python 3.11 (typed, Pydantic v2), TensorFlow/Keras, scikit-learn (HDBSCAN), NumPy/SciPy, pandas
**LLM systems**: Anthropic SDK, LangGraph, MCP, hybrid RAG (Qdrant + BM25 + RRF), LLM-as-judge
**Serving & infra**: FastAPI (async, SSE), Redis, Qdrant, Docker, GitHub Actions
**Evaluation gates**: Cohen's κ, paired bootstrap CI95, McNemar, double-blind annotation protocols
**Reproducibility & provenance**: bit-exact builds, git SHA + sha256 lineage, offline test suites, policy-as-code hooks, ADRs

---

### Reach me

[LinkedIn](https://www.linkedin.com/in/samir-anbri/) · [samir.anbri@gmail.com](mailto:samir.anbri@gmail.com) · [anbri-tools-ia.online](https://anbri-tools-ia.online)
