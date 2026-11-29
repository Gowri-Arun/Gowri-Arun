# Hi, I'm Gowri Arun 👋🏽

**AI Systems Engineering · Applied AI · Research**

I build AI systems that reason over evidence, learn from feedback, and remain reliable under failure.

My interests lie at the intersection of machine learning research, backend engineering, evaluation, and trustworthy AI systems.

🎓 Third-year B.Tech CSE @ IIIT Kottayam  
🔬 Research experience @ NIT Tiruchirappalli  
🌱 Open to remote AI/ML and Software Engineering internships, Summer 2027 opportunities, and research collaborations.

[Portfolio](https://gowriii-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/gowri-arun-/) · [Email](mailto:gowriarun2006@gmail.com)

---

## Featured Engineering

### 🛰️ [AstraQ](https://github.com/Gowri-Arun/Astra_Q_Backend)

**Hybrid retrieval · LLM evaluation · Knowledge-grounded intelligence**

Developed backend and retrieval infrastructure for an ISRO MOSDAC satellite-data assistant, combining knowledge-graph querying, semantic retrieval, deterministic routing, and grounded LLM synthesis.

- Implemented hybrid dense and BM25 retrieval with reciprocal rank fusion.
- Built retrieval evaluation infrastructure with reproducible benchmark splits, source normalization, and failure analysis.
- Fixed context-dependent answer-cache isolation by restricting shared caching to context-independent response modes.
- Unified retrieval for response generation and citations to maintain evidence consistency.

**Architecture:** Query → Intent routing → Graph / Hybrid retrieval → Grounded synthesis → Citations

`Python` `FastAPI` `Neo4j` `FAISS` `BM25` `Gemini` `Firebase` `Docker`

### 🧠 [NeuroBridge](https://github.com/Civora-Forge/NeuroBridge)

**Adaptive AI · Persistent memory · Feedback-driven personalization**

Engineered a closed-loop intervention-learning subsystem that converts structured user outcomes into deterministic reflections, confidence-gated memory, and evidence-backed personalization.

- Built shared lifecycle transitions, user-scoped persistence, idempotency guards, and evidence thresholds.
- Connected terminal intervention outcomes to the personalization engine.
- Implemented per-user single-flight synchronization, coalescing 32 concurrent calls into one mocked remote write across 30 benchmark runs.
- Reconciled 3,330 queued records across 90 controlled recovery runs without duplication.

**Architecture:** Intervention → Outcome → Reflection → Confidence-gated memory → Adaptation

`JavaScript` `React` `Supabase` `PostgreSQL`

### 📊 [Veridian AI](https://github.com/Gowri-Arun/veridianAI_v2)

**Constrained natural-language analytics · Transparent execution**

Built a natural-language analytics system that translates user intent into validated, structured database operations rather than relying on unrestricted LLM-generated SQL.

- Designed a typed semantic registry and deterministic query planner.
- Implemented parameterized SQL compilation and read-only DuckDB execution.
- Built BM25-based retrieval and an inspectable execution trace.

**Architecture:** Natural language → Semantic resolution → Validated plan → SQL compilation → Read-only execution

`Python` `FastAPI` `DuckDB` `BM25` `Streamlit`

### 🌕 [LUMEN](https://lumen.dhack.in/)

**Scientific computing · Numerical validation · Performance engineering**

Contributed scientific computation and validation infrastructure to a lunar illumination and visibility analysis platform.

- Vectorized lunar geometry calculations, eliminating 43,200 scalar geometry calls per 30-day site run.
- Achieved a 29.5× median speedup (46.35 s → 1.57 s) with identical daily availability outputs in controlled benchmarks.
- Fixed stale segment-tree indexing in terrain uncertainty calculations, reducing incorrect visibility decisions from 3,600 to zero in a controlled boundary benchmark.
- Verified 20/20 targeted regression tests.

`Python` `NumPy` `SPICE` `Scientific Computing` `GitHub Actions`

### 📚 [LazyLift](https://github.com/GradienttAscent/ll) · [Live](https://ll-three-gilt.vercel.app/)

**Evidence-grounded document intelligence · Full-stack engineering**

Contributed to a study-planning platform that transforms academic documents into source-traceable questions, topic priorities, and conflict-aware schedules.

- Built a full-stack revision-scheduling workflow with server-side revalidation, stale-plan rejection, and duplicate prevention.
- Reduced median PPTX rendering endpoint latency by 99.83% (3.49 s → 5.94 ms) through content-addressed caching in local benchmarks.
- Reduced renderer invocations from 10 to 1 for 10 concurrent identical requests using in-flight deduplication.

`TypeScript` `React` `Node.js` `Express` `SQLite` `Gemini` `Docker`

### 🔐 [SafeKeep](https://github.com/Gowri-Arun/SafeKeep)

**Secure backend architecture · Data isolation · API reliability**

Built authenticated REST APIs for a cross-platform document organization system.

- Implemented token-derived ownership, user-scoped queries, PostgreSQL row-level security policies, and hierarchical integrity constraints.
- Validated API guards across 22,500 synthetic requests, rejecting 13,500 invalid or unauthenticated requests before mocked persistence.
- Verified controlled HTTP 503 responses for 4,500 injected storage failures.

`TypeScript` `Node.js` `Fastify` `PostgreSQL` `Supabase`

---

## Research & Experiments

### Research Intern — NIT Tiruchirappalli

*May – July 2026*

#### [ST-HF-VVI-ReID](https://github.com/Gowri-Arun/ST-HF-VVI-ReID)

**Spectral deep learning for visible-infrared video person re-identification**

- Reconstructed a dual-stream ResNet-50 research pipeline incorporating 3D FFT filtering, spatiotemporal feature refinement, and cross-modal metric learning.
- Explored adaptive spectral filtering for modality-invariant representation learning.
- Achieved a 2.11× CPU speedup through shared FFT computation and reduced peak CPU memory growth by 64% through chunked spatial attention in isolated benchmarks.

`Python` `PyTorch` `Computer Vision` `Spectral Learning`

### Student Researcher — IIIT Kottayam

*January 2026 – Present*

**Machine learning for network intrusion detection**

- Developed leakage-controlled ML/DL pipelines incorporating feature selection, dimensionality reduction, class balancing, and stratified validation.
- Investigated rare-class attack detection and class imbalance across cybersecurity datasets.
- Achieved 96.66% multiclass accuracy using a DNN on UNSW-NB15.

`Python` `Scikit-learn` `Deep Learning` `Cybersecurity`

### Publication

**Hybrid Feature Engineering and Class Imbalance Techniques for Network Intrusion Detection**

International Conference on Information and Communication Technology for Competitive Strategies (ICTCS-2026).

Co-author · Accepted · Publication pending

### [JANUS](https://github.com/GradienttAscent/JANUS)

**Provenance-aware compatibility analysis for evolving Python APIs**

Built the AST-based static compatibility core and contributed to structural callable resolution and retrieval-safety evaluation.

JANUS uses Git provenance and signature-binding analysis to distinguish compatible historical code examples from outdated API usage.

`Python` `AST` `Git Mining` `BM25` `PyTorch`

---

## Other Engineering Work

| Project | Focus |
|---|---|
| **Aegis** | Network intrusion detection, Zeek traffic analysis, feature engineering, and SHAP-based explanations |
| **Vanta AI** | Deepfake detection and legal-support prototype |
| **ToN-IoT Rare-Class IDS** | Minority-attack detection using KMeansSMOTE and tree-based learning |

---

## Recognition

- Shortlisted — Google Startup Buildathon 2026, Kochi
- Top 10 — NMIT Hacks 2026
- First Runner-Up — Girlathon 2024 & 2025
- Top 10 — She Builds Tech 2.0

---

## Technical Toolkit

| Domain | Technologies |
|---|---|
| Languages | Python, TypeScript, JavaScript, C++, SQL |
| AI & Machine Learning | PyTorch, scikit-learn, NumPy, XGBoost, LLM APIs |
| Retrieval & Knowledge Systems | FAISS, BM25, LangChain, Neo4j, Cypher |
| Backend Engineering | FastAPI, Node.js, Express, Fastify, REST APIs |
| Data Systems | PostgreSQL, DuckDB, SQLite, Supabase, Firebase |
| Frontend | React, Streamlit, HTML, CSS |
| Infrastructure & Testing | Docker, GitHub Actions, Pytest, Vitest, Playwright |

---

## Research Interests

- **Reliable LLM systems:** Retrieval evaluation, evidence grounding, context isolation, failure analysis, and deterministic fallbacks.
- **Adaptive intelligence:** Persistent memory, feedback-driven learning, confidence thresholds, and evidence-backed personalization.
- **Agentic AI:** Agent evaluation, tool-use reliability, memory and state management, and controllable execution.
- **Applied ML research:** Cross-modal representation learning, rare-class detection, and reproducible experimentation.

---

I am particularly interested in building AI systems whose behavior can be evaluated, understood, and improved systematically.

**Open to AI/ML and Software Engineering internships, research collaborations, and meaningful open-source contributions.**

[Email](mailto:gowriarun2006@gmail.com) · [LinkedIn](https://www.linkedin.com/in/gowri-arun-/) · [Portfolio](https://gowriii-portfolio.vercel.app/)
