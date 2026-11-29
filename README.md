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

### 🛰️ AstraQ

[Code](https://github.com/Gowri-Arun/Astra_Q_Backend) · [Live Demo](https://astraq-am.onrender.com)

**Hybrid retrieval · LLM evaluation · Knowledge-grounded intelligence**

Developed backend and retrieval infrastructure for an ISRO MOSDAC satellite-data assistant, combining knowledge-graph querying, semantic retrieval, deterministic routing, and grounded LLM synthesis.

- Implemented hybrid dense and BM25 retrieval with reciprocal rank fusion.
- Built retrieval evaluation infrastructure with reproducible benchmark splits, source normalization, and failure analysis.
- Fixed context-dependent answer-cache isolation by restricting shared caching to context-independent response modes.
- Unified retrieval for response generation and citations to maintain evidence consistency.

**Architecture:** Query → Intent routing → Graph / Hybrid retrieval → Grounded synthesis → Citations

`Python` `FastAPI` `Neo4j` `FAISS` `BM25` `Gemini` `Firebase` `Docker`

### 🔍 JANUS

[Code](https://github.com/GradienttAscent/JANUS)

**Compatibility-aware Code RAG · Static analysis · Retrieval safety**

Built static compatibility and retrieval-gating infrastructure for a research prototype that identifies outdated Python API usage in retrieved code context using Git provenance and AST-based signature binding.

- Implemented Python-style argument binding to filter incompatible historical calls while preserving compatible examples.
- Developed structural lineage analysis for API moves, aliases, wrappers, and re-exports.
- Added exact-target retrieval validation, conservative abstention, and evaluation leakage-prevention tests.
- Contributed to a research pipeline spanning 9 repositories, 15,387 Git commits, 700 API evolution events, and 2,269 historical usages.

**Recorded experimental results:**

| Metric | Result |
|---|---:|
| Harmful retrieval targets removed | 94.74% (36/38) |
| Useful retrieval targets retained | 100% (26/26) |
| Structural resolution coverage | 95.09% (1,260/1,325) |
| Targeted tests | 24/24 passed |

*Retrieval results are scoped to audited target slots within exact-API candidate pools. Structural resolution coverage is not classification accuracy.*

**Architecture:** Git history → AST analysis → Provenance-aware corpus → Retrieval → Static compatibility gate → Filtered context

`Python` `AST` `Git Mining` `Static Analysis` `BM25` `PyTorch` `Code RAG`

### 🧠 NeuroBridge

[Code](https://github.com/Civora-Forge/NeuroBridge) · [Live Demo](https://neuro-bridge-4339e.web.app/)

**Adaptive AI · Persistent memory · Feedback-driven personalization**

Engineered a closed-loop intervention-learning subsystem that converts structured user outcomes into deterministic reflections, confidence-gated memory, and evidence-backed personalization.

- Built shared lifecycle transitions, user-scoped persistence, idempotency guards, and evidence thresholds.
- Connected terminal intervention outcomes to the personalization engine.
- Implemented per-user single-flight synchronization, coalescing 32 concurrent calls into one mocked remote write across 30 benchmark runs.
- Reconciled 3,330 queued records across 90 controlled recovery runs without duplication.

**Architecture:** Intervention → Outcome → Reflection → Confidence-gated memory → Adaptation

`JavaScript` `React` `Supabase` `PostgreSQL`

### 📊 Veridian AI

[Code](https://github.com/Gowri-Arun/veridianAI_v2)

**Constrained natural-language analytics · Transparent execution**

Built a natural-language analytics system that translates user intent into validated, structured database operations rather than relying on unrestricted LLM-generated SQL.

- Designed a typed semantic registry and deterministic query planner.
- Implemented parameterized SQL compilation and read-only DuckDB execution.
- Built BM25-based retrieval and an inspectable execution trace.

**Architecture:** Natural language → Semantic resolution → Validated plan → SQL compilation → Read-only execution

`Python` `FastAPI` `DuckDB` `BM25` `Streamlit`

### 🌕 LUMEN

[Code](https://github.com/D-Hack1/Lumen) · [Live Demo](https://lumen.dhack.in/)

**Scientific computing · Numerical validation · Performance engineering**

Contributed scientific computation and validation infrastructure to a lunar illumination and visibility analysis platform.

- Vectorized lunar geometry calculations, eliminating 43,200 scalar geometry calls per 30-day site run.
- Achieved a 29.5× median speedup (46.35 s → 1.57 s) with identical daily availability outputs in controlled benchmarks.
- Fixed stale segment-tree indexing in terrain uncertainty calculations, reducing incorrect visibility decisions from 3,600 to zero in a controlled boundary benchmark.
- Verified 20/20 targeted regression tests.

`Python` `NumPy` `SPICE` `Scientific Computing` `GitHub Actions`

### 📚 LazyLift

[Code](https://github.com/GradienttAscent/ll) · [Live Demo](https://ll-three-gilt.vercel.app/)

**Evidence-grounded document intelligence · Full-stack engineering**

Contributed to a study-planning platform that transforms academic documents into source-traceable questions, topic priorities, and conflict-aware schedules.

- Built a full-stack revision-scheduling workflow with server-side revalidation, stale-plan rejection, and duplicate prevention.
- Reduced median PPTX rendering endpoint latency by 99.83% (3.49 s → 5.94 ms) through content-addressed caching in local benchmarks.
- Reduced renderer invocations from 10 to 1 for 10 concurrent identical requests using in-flight deduplication.

`TypeScript` `React` `Node.js` `Express` `SQLite` `Gemini` `Docker`

---

## Research & Experiments

### Research Intern — NIT Tiruchirappalli

*May – July 2026*

#### ST-HF-VVI-ReID

[Code](https://github.com/Gowri-Arun/ST-HF-VVI-ReID)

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

---

## Other Engineering Work

| Project | Focus | Links |
|---|---|---|
| **Aegis** | Network intrusion detection, Zeek traffic analysis, feature engineering, and SHAP-based explanations | [Code](https://github.com/D-Hack1/Aegis) |
| **Vanta AI** | Deepfake detection and legal-support prototype | [Code](https://github.com/AnitaGeorge404/VantaAI) · [Live Demo](https://vanta-ai-eight.vercel.app/) |
| **ToN-IoT Rare-Class IDS** | Minority-attack detection using KMeansSMOTE and tree-based learning | [Code](https://github.com/Gowri-Arun/ToN-IoT-rareclass-IDS) |

---

## Technical Toolkit

| Domain | Technologies |
|---|---|
| Languages | Python, TypeScript, JavaScript, C++, SQL |
| AI & Machine Learning | PyTorch, scikit-learn, NumPy, XGBoost, LLM APIs |
| Retrieval & Knowledge Systems | FAISS, BM25, LangChain, Neo4j, Cypher |
| Static Analysis & Provenance | Python AST, Signature Binding, Git Mining |
| Backend Engineering | FastAPI, Node.js, Express, Fastify, REST APIs |
| Data Systems | PostgreSQL, DuckDB, SQLite, Supabase, Firebase |
| Frontend | React, Streamlit, HTML, CSS |
| Infrastructure & Testing | Docker, GitHub Actions, Pytest, Vitest, Playwright |

---

## Research Interests

- **Reliable LLM systems:** Retrieval evaluation, evidence grounding, context isolation, failure analysis, and deterministic fallbacks.
- **Code intelligence:** Compatibility-aware retrieval, temporal provenance, static analysis, and reliable coding assistants.
- **Adaptive intelligence:** Persistent memory, feedback-driven learning, confidence thresholds, and evidence-backed personalization.
- **Agentic AI:** Agent evaluation, tool-use reliability, memory and state management, and controllable execution.
- **Applied ML research:** Cross-modal representation learning, rare-class detection, and reproducible experimentation.

---

I am particularly interested in building AI systems whose behavior can be evaluated, understood, and improved systematically.

**Open to AI/ML and Software Engineering internships, research collaborations, and meaningful open-source contributions.**

[Email](mailto:gowriarun2006@gmail.com) · [LinkedIn](https://www.linkedin.com/in/gowri-arun-/) · [Portfolio](https://gowriii-portfolio.vercel.app/)
