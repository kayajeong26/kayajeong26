### Hi, I'm Kaya Jeong

**Applied Data Scientist & Forward Deployment Engineer** · MS in Applied Data Science, University of Chicago

I build domain-grounded AI systems that bridge physical/engineering constraints, operational tacit knowledge, and lightweight edge or multi-agent architectures across **Industrial IoT**, **Aerospace MRO**, **Physics-Informed ML**, and **Human-AI Collaboration**.

- **Portfolio Website & Live Demos:** [kayajeong26.github.io](https://kayajeong26.github.io/)
- **Interactive MRO Demo:** [MRO Ontology & Supply Agent Dashboard](https://kayajeong26.github.io/demos/mro_dashboard.html)

---

### Portfolio Pillars

| Pillar | Focus Area | Repository / Status |
| :--- | :--- | :--- |
| **1. MRO Ontology + IIoT / Edge AI** | NASA C-MAPSS FD001, DuckDB SQL, PyTorch → ONNX INT8, FAA Knowledge Graph, Commercial METRIC | [`aircraft-mro-ontology`](https://github.com/kayajeong26/aircraft-mro-ontology) (**Live**) |
| **2. Applied NLP & Text Corpus Systems** | Turn-Aware CoT + Pydantic coding (`SSRN 4266088`) & SERVQUAL Airport Review BI Dashboard (17,721 reviews) | [`when-losers-talk-nlp`](https://github.com/kayajeong26/when-losers-talk-nlp) · [`airport-servqual-nlp`](https://github.com/kayajeong26/airport-servqual-nlp) (**Live**) |
| **3. Core ML (Pricing & Airfoil)** | ~131K airline dynamic pricing (CFD gradient, SHAP) & Airfoil surrogate UQ | *In Preparation* |
| **4. UChicago MS-ADS Coursework** | Applied statistics, ML systems, and reproducible data engineering case studies | *In Preparation* |

---

### Featured Highlight: `aircraft-mro-ontology`

- **Edge Telemetry (`Layer 0`):** DuckDB CTE/Window feature store over NASA FD001 + 1D-CNN quantized to **0.2167 MB ONNX INT8** (`-74.1%` size, `3.0x` faster inference, `14.262` test RMSE capped at 125).
- **Ontology + Tacit SCM + Commercial METRIC (`Layers 1–3`):** 30-day end-to-end simulation reduced AOG downtime from `438.0 h → 24.0 h` and total cost by **91.4%** (`$6.42M → $555.5K`), while optimizing rotable stocking (`S*: 6 → 1`).
