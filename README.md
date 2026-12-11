<div align="center">

<img src="assets/KnowledgePipelineAI_Banner.svg" alt="KnowledgePipeline AI — Project 91" width="100%" />

# 🧠 KnowledgePipeline AI
### Enterprise Agentic AI Data Analytics & Intelligent Business Recommendation System
**PROJECT 91 / 92 · DATA ENGINEERING WITH AI · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQLite-Read_Only_SQL-003B57?style=for-the-badge&logo=sqlite) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas) ![LangGraph](https://img.shields.io/badge/LangGraph-4%2F4_PASS-7C3AED?style=for-the-badge)

![Tests](https://img.shields.io/badge/Tests-61%2F62_PASS-16A34A?style=for-the-badge) ![Data](https://img.shields.io/badge/Synthetic_Leads-2880-2563EB?style=for-the-badge) ![LLM](https://img.shields.io/badge/Qwen_0.5B-Loaded-EA580C?style=for-the-badge) ![Known failure](https://img.shields.io/badge/LLM_Route-1_FAIL-D97706?style=for-the-badge) ![Knowledge](https://img.shields.io/badge/Knowledge-TF--IDF-9333EA?style=for-the-badge)

![FastAPI](https://img.shields.io/badge/FastAPI-5_Endpoints-009688?style=for-the-badge&logo=fastapi) ![Gradio](https://img.shields.io/badge/Gradio-6_Tabs-EA580C?style=for-the-badge) ![Former service](https://img.shields.io/badge/Former_Service-Govt_of_India-FF9933?style=for-the-badge) ![Ordnance Factories](https://img.shields.io/badge/Former_Service-Ordnance_Factories-138808?style=for-the-badge)

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**  
Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Chennai (Pursuing)**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> Independent personal portfolio. Former government employment is biographical, not official endorsement. The emblem URLs are retained from the approved Project 88 style; external availability has not been checked. Actual Colab execution, 10 December 2026 (IST): **61 passed, 1 failed, 0 skipped**. All core and native LangGraph tests passed; one optional Qwen route classification failed safely.

---
## 🟣 Executive summary
KnowledgePipeline AI joins independently generated synthetic CRM lead and advertising records into a clean analytical Gold view. It answers bounded business questions through approved read-only SQL tools, retrieves internal policy notes, and presents evidence-grounded recommendations. The implementation is a controlled agent-style workflow, not an unrestricted autonomous LLM system. Optional local Qwen classification is accepted only when it agrees with the deterministic supported intent; otherwise the rule-based fallback is labeled. SQL and response figures are never authored by the model.

| Business requirement | Implemented approach |
|---|---|
| Lead and advertising integration | 2,880 leads and 48 distinct ad groups, pre-aggregated before join |
| Natural-language analytics | Six supported intents, explicit filters and read-only tools |
| Agent orchestration | Conditional guard, planner, tool, knowledge and response nodes; native LangGraph path validated |
| Knowledge retrieval | TF-IDF and cosine similarity over six synthetic policy notes |
| Recommendations | ROAS-based controlled-experiment policy with minimum volume and threshold |
| Safety | Fixed SQL templates, parameterized filters, read-only database, basic scoped request guard |
| API & dashboard | FastAPI TestClient and six-tab Gradio UI |

## 🔵 System architecture
```mermaid
flowchart TD
 A[Synthetic leads and ads] --> B[SQL Gold aggregates]
 Q[Business question and filters] --> G[Request guard]
 G -->|Blocked| R[Grounded refusal]
 G -->|Allowed| P[Intent planner]
 P -->|Analytics| T[Approved read-only SQL tools]
 B --> T
 P -->|Policy only| K[Policy retrieval]
 T --> K
 K --> O[Grounded response and recommendation]
 O --> U[FastAPI / Gradio]
 R --> U
 classDef purple fill:#e9ddff,stroke:#7c3aed,color:#171717;
 classDef gold fill:#ffe6a5,stroke:#d97706,color:#171717;
 classDef green fill:#c7f9de,stroke:#059669,color:#171717;
 classDef red fill:#ffd4d4,stroke:#dc2626,color:#171717;
 class A,B gold;
 class G,P,K,T purple;
 class O,U green;
 class R red;
```

## 🟢 Actual Colab execution
| Metric | Result |
|---|---:|
| Synthetic leads | 2,880 |
| Conversions | 900 |
| Conversion rate | 31.25% |
| Gold monthly-region-channel groups | 48 |
| Synthetic revenue | 649,223.87 |
| Synthetic advertising spend | 326,333.26 |
| ROAS | 1.9895x |
| Knowledge documents | 6 |
| Controlled intent/refusal fixtures | 20/20 |
| Core tests | 56/56 PASS |
| Native LangGraph tests | 4/4 PASS |
| Optional Qwen tests | 1 PASS / 1 FAIL |
| Full suite | 61/62 PASS (98.39%) |

All values are synthetic; no real marketing account is connected.

## 🟠 Agent tool examples
| Prompt | Expected path |
|---|---|
| Show overall revenue and conversions | Summary SQL |
| Compare marketing channels | Channel aggregates |
| Compare regions | Regional aggregates |
| Show monthly trend | Monthly aggregates |
| Recommend budget allocation | Channel SQL + policy KP-02/KP-05 |
| What is ROAS? | Policy retrieval only |
| DROP TABLE leads | Blocked; no SQL executed |

Actual Colab recommendation: Search has the strongest observed ROAS (2.2675x, 720 leads), qualifying for a controlled experiment under the synthetic policy. No budget changes are executed. Historical metrics do not prove causality.

## 🟡 Validation and API
Full run logs: [test results](evidence/test_results.csv), [intent evaluation](evidence/intent_evaluation.csv), [agent examples](evidence/agent_examples.json), [API examples](evidence/api_examples.json), [run summary](evidence/run_summary.json), [SQL templates](evidence/sql_templates.txt). All six Gradio tabs are demonstrated in ten submitted screenshots. API tests use FastAPI TestClient, not an externally deployed service.

| Endpoint | Method | Purpose |
|---|---|---|
| /health | GET | Engine status |
| /summary | GET | Filtered KPIs |
| /channels | GET | Channel aggregates |
| /ask | POST | Bounded workflow; blocked requests return status BLOCKED |
| /knowledge | GET | Internal policy retrieval |

Protected endpoints use a demonstration key. Invalid and missing keys return HTTP 401. Invalid filter parameters on summary/channels return 422. The ask endpoint reports blocked business requests in its JSON response. This is not production IAM.

## 🟣 Execution and limitations
Run the private single-cell notebook in Colab CPU. `ENABLE_LOCAL_LLM=True` attempts a Qwen2.5-0.5B-Instruct download and two optional route checks; set False for the faster graph-only path. Native graph setup is attempted automatically. Missing native dependencies or model weights are reported as skipped rather than claimed as passed. No unrestricted text-to-SQL, MCP server, external LLM API, Databricks deployment or production security certification is claimed. The regex guard is scoped to the demo; it is not a general prompt-injection defense. The knowledge corpus is six synthetic notes, not enterprise-wide semantic retrieval. The response renderer is deterministic; the optional LLM is an intent classifier, not an answer generator.

Original `.ipynb` and `.py` source are kept private and may be shared for recruiter review on request. This package includes the actual Colab V1 evidence and all ten submitted screenshots. The proposed V2 recovery has not been validated in the submitted run.

## 🟢 Independently reconciled business analytics

| Channel | Leads | Conversions | Conversion | Revenue | Spend | ROAS |
|---|---:|---:|---:|---:|---:|---:|
| Direct | 720 | 207 | 28.75% | 150,857.01 | 77,573.17 | 1.9447x |
| Email | 720 | 280 | 38.89% | 196,713.35 | 87,509.32 | 2.2479x |
| Search | 720 | 252 | 35.00% | 183,708.12 | 81,018.21 | 2.2675x |
| Social | 720 | 161 | 22.36% | 117,945.39 | 80,232.56 | 1.4700x |

All 48 Gold groups were independently recomputed by grouping the submitted Silver lead records and joining the unique advertising groups. Lead counts, conversions, revenue and spend matched exactly. Cost per lead: 113.3102 synthetic units (11,331.02 cents). No live account is connected.

## 🟠 Actual LLM evaluation & safe fallback

| Scope | PASS | FAIL | SKIP |
|---|---:|---:|---:|
| Core | 56 | 0 | 0 |
| Native LangGraph | 4 | 0 | 0 |
| Optional Qwen | 1 | 1 | 0 |
| Total | 61 | 1 | 0 |

| Prompt | Expected label | Raw model output | Outcome |
|---|---|---|---|
| Compare marketing channels | channel | channel | Accepted; PASS |
| Recommend budget allocation | recommendation | budget suggestions | Rejected; strict test FAIL; rule fallback succeeded |

The second trace shows the guard passed, the invalid label was rejected, the approved recommendation SQL tool ran, KP-02/KP-05/KP-01 were retrieved, and the deterministic response renderer produced the recommendation. This is a successful fallback demonstration, not a successful model classification. The V2 constrained classifier is an unverified remediation and is not represented as a completed fix. [Actual model traces](evidence/llm_route_examples.json).

The 20/20 controlled intent/refusal fixtures test the scoped reference routing, not general-purpose Qwen accuracy. The six-note TF-IDF corpus has limited ranking quality: the screenshot for “What is ROAS?” ranks the budget policy ahead of the measurement policy. No broad retrieval-accuracy claim is made.

## 🟣 Actual application screenshots

### 01. Business analytics — all channels
![Business analytics — all channels](screenshots/Project-91.1.png)

### 02. Local Qwen recommendation — rejected label and safe fallback
![Local Qwen recommendation — rejected label and safe fallback](screenshots/Project-91.2.png)

### 03. Rule-based recommendation — verified SQL evidence
![Rule-based recommendation — verified SQL evidence](screenshots/Project-91.3.png)

### 04. Knowledge retrieval — TF-IDF policy results
![Knowledge retrieval — TF-IDF policy results](screenshots/Project-91.4.png)

### 05. Evaluation and guardrails — controlled intent fixtures
![Evaluation and guardrails — controlled intent fixtures](screenshots/Project-91.5.png)

### 06. Authenticated Summary API — HTTP 200
![Authenticated Summary API — HTTP 200](screenshots/Project-91.6.png)

### 07. Authenticated Knowledge API — HTTP 200
![Authenticated Knowledge API — HTTP 200](screenshots/Project-91.7.png)

### 08. Invalid key — HTTP 401
![Invalid key — HTTP 401](screenshots/Project-91.8.png)

### 09. Architecture and execution evidence
![Architecture and execution evidence](screenshots/Project-91.9.png)

### 10. Run summary and evidence export
![Run summary and evidence export](screenshots/Project-91.10.png)

## 🟢 Repository structure

```text
README.md
assets/KnowledgePipelineAI_Banner.svg
screenshots/                 # 10 original Gradio screenshots
evidence/                    # 12 actual Colab artifacts
KnowledgePipelineAI_Execution_Report.html
```

Original implementation source is not included. The cover portrait is a separate deliverable.

### References
- [LangGraph StateGraph API](https://reference.langchain.com/python/langgraph/graph/state/StateGraph)
- [Qwen2.5-0.5B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)
