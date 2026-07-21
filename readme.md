# AgriCredit AI: Multi-Agent Credit Intelligence Engine

> **An agentic, graph-enhanced credit evaluation architecture designed for thin-file rural micro-enterprises, smallholder farmers, and agricultural cooperatives.**

---

## Table of Contents
- [Executive Summary](#executive-summary)
- [System Architecture & Process Flow](#system-architecture--process-flow)
- [Agentic Architecture & Orchestration](#agentic-architecture--orchestration)
  - [1. ReAct Analyst Agents](#1-react-analyst-agents-parallel-fan-out)
  - [2. Supervisor Orchestration Engine](#2-supervisor-orchestration-engine)
  - [3. Mutual-Guarantee Graph Module](#3-mutual-guarantee-graph-module-neo4j)
  - [4. Farmer Conversational Agent](#4-farmer-conversational-agent)
- [Key Features & Technical Highlights](#key-features--technical-highlights)
- [Technology Stack Breakdown](#technology-stack-breakdown)
- [Repository Directory Structure](#repository-directory-structure)
- [Business Model & Commercial Potential](#business-model--commercial-potential)

---

## Executive Summary

Traditional credit scoring models rely heavily on structured financial histories, credit bureau scores, and formal collateral—mechanisms that systematically exclude thin-file rural micro-enterprises and smallholder farmers. 

**AgriCredit AI** replaces the opaque single-score paradigm with a **multi-agent, tool-using orchestration system**. Five autonomous analyst agents evaluate real-time physical, social, and operational signals—ranging from satellite weather models and mandi price forecasts to UPI transaction liquidity and SHG/FPO ledger health. A central Supervisor Agent synthesizes these signals, explicitly surfacing operational tensions and contradictions rather than averaging them away. 

Overlaid on this is a **Mutual-Guarantee Graph Network** powered by Neo4j, which converts informal community trust and vouching relationships into a dynamic, continuously updated, and auditable risk adjustment signal.

---

## System Architecture & Process Flow

[ External Data Sources ]
(Open-Meteo/IMD, Mandi Price Feeds, Govt Scheme Docs, UPI/PSP Sandbox)
│
▼
[ Ingestion & ETL Pipeline ]
(Scheduled Pulls, Anonymization, Offline Sync Queue)
│
▼
[ Storage Layer ]
┌────────────────────────┼────────────────────────┐
│                        │                        │
▼                        ▼                        ▼
[ PostgreSQL ]       [ TimescaleDB ]          [ pgvector ]
SME Profiles &       UPI Transactions         Scheme Vectors &
Master Data          & Time-Series            Policy Advisory
│                        │                        │
└────────────────────────┼────────────────────────┘
│
▼
[ Parallel ReAct Analyst Agents ]
┌──────────────────────────────────────────────────┐
│ 1. Yield / Worth Agent                           │
│ 2. Production Probability Agent                  │
│ 3. Cooperative Credibility Agent                │
│ 4. UPI Pattern & Liquidity Agent                │
│ 5. Policy & Sector Risk Agent                   │
└─────────────────────────┬────────────────────────┘
│
▼
[ Supervisor Agent ]
(Parallel Fan-Out, Weighted Aggregations, Tension Flagging)
│
▼
[ Mutual-Guarantee Graph Engine ]
(Neo4j - Dynamic Repayment/Default Score Propagation)
│
▼
[ Scores & Audit Trail DB ]
│
┌────────────────┴────────────────┐
▼                                 ▼
[ SME Web App (PWA) ]            [ Field Officer Dashboard ]
• Offline-First (IndexedDB)      • Portfolio-Wide Risk Map
• Context-Aware Voice Agent      • Unfiltered Agent Rationales
(Whisper + IndicTrans2 + TTS)   • Tension & Contradiction Alerts
---

## Agentic Architecture & Orchestration

The system intentionally separates data gathering, score synthesis, network propagation, and user presentation into decoupled layers to ensure deterministic auditability, ultra-low latency, and consistency across interfaces.
+-------------------------------------------------------------------------------+
|                           AGENT PIPELINE DESIGN                              |
+-------------------------------------------------------------------------------+
|                                                                               |
|   [ Analyst Agents ] ────(Parallel Fan-Out)────> [ Real-Time Tool Execution ]   |
|            │                                              │                   |
|            └────────────>  JSON Output Object <───────────┘                   |
|                           {score, confidence, rationale, risk_driver}         |
|                                     │                                         |
|                                     ▼                                         |
|                           [ Supervisor Engine ]                               |
|                     (Contradiction & Tension Detection)                       |
|                                     │                                         |
|                                     ▼                                         |
|                        [ Neo4j Graph Post-Processor ]                         |
|                    (Community Vouching & Collusion Check)                     |
|                                     │                                         |
|                                     ▼                                         |
|                          [ Immutable Audit Log ]                              |
|                                     │                                         |
|                    ┌────────────────┴────────────────┐                        |
|                    ▼                                 ▼                        |
|        [ Field Officer View ]             [ Read-Only Chat Agent ]            |
|                                                                               |
+-------------------------------------------------------------------------------+
### 1. ReAct Analyst Agents (Parallel Fan-Out)
Each analyst operates as a **ReAct-style loop** (*Reasoning -> Tool Execution -> Observation -> Reasoning*). Rather than generating unstructured text or ungrounded completions, every agent must query live tools and return a structured response object containing:
`{ score, confidence, rationale, key_risk_driver }`

* **Yield / Worth Agent:** Queries lot size, runs commodity price forecasting models, checks historical yield databases, and calculates gross cycle revenue.
* **Production Probability Agent:** Ingests live Open-Meteo/IMD weather forecasts, checks crop-calendar phase, inspects soil and irrigation metrics, and runs Monte-Carlo risk simulations to measure cycle completion probability.
* **Cooperative Credibility Agent:** Queries group membership registers, inspects digital ledgers (SHG/FPO), and evaluates group financial health using deterministic scoring rules.
* **UPI Pattern Agent:** Retrieves transaction streams from TimescaleDB, applies Seasonal-Trend decomposition using LOESS (STL) and Fast Fourier Transforms (FFT), measures volatility, and flags liquidity gaps.
* **Policy / Sector Risk Agent:** Executes RAG over policy and government scheme vectors (pgvector), monitors sector price trends, and pulls local agricultural disease advisory reports.

### 2. Supervisor Orchestration Engine
The supervisor dispatches all five analyst agents concurrently via parallel fan-out to minimize latency. Upon receiving responses, it performs three distinct steps:
1. **Weighted Aggregation:** Applies dynamic weights based on agent confidence metrics to compute a base score.
2. **Tension & Contradiction Detection:** Explicitly surfaces conflicting signals (e.g., *high forecasted crop yield vs. severe short-term UPI liquidity gap*) rather than averaging them into a deceptively neutral score.
3. **Rationale Traceability:** Constructs a step-by-step audit trail showing the precise contribution and tool outputs of each analyst.

### 3. Mutual-Guarantee Graph Module (Neo4j)
A distinct post-processing stage operating on network topology rather than individual business data.
* **Vouch Weighting:** Evaluates community trust using graph centrality algorithms (PageRank, eigenvector centrality).
* **Dynamic Propagation:** Automatically updates connected nodes' credit standing upon repayment or default events.
* **Collusion Flagging:** Identifies closed-loop vouching rings and circular financial dependencies to mitigate fraud.
* **Final Adjustment:** Modifies the Supervisor’s base score to produce the finalized credit score.

### 4. Farmer Conversational Agent
An isolated, downstream conversational assistant built for rural end-users:
* **Read-Only Access:** Reads directly from the finalized scores database and policy vector store; cannot alter, compute, or re-derive credit scores, eliminating discrepancies between field officers and borrowers.
* **Multilingual Voice Capabilities:** Integrated with **Whisper** (Speech-to-Text), **IndicTrans2** (Translation across regional Indian languages), and **Coqui / Google TTS** (Text-to-Speech).
* **Grounded Responses:** Translates complex financial rationale into simple, plain-language audio alerts and guidance.

---

## Key Features & Technical Highlights

* **Parallel Low-Latency Execution:** Independent agent execution ensures pipeline completion speeds suitable for real-time loan underwriting.
* **Contradiction Preservation:** Prevents critical localized risks from being obscured by high scores in other categories.
* **Decoupled Architecture:** Modifying individual agent tools or tuning supervisor weights can be done without refactoring the core graph engine or conversational frontend.
* **Offline-First PWA:** Field officers and farmers can access cached assessments, record offline data, and queue sync operations seamlessly when connectivity drops.
* **Auditable Reasoning:** Replaces "black-box" machine learning predictions with step-by-step tool logs and transparent rationale traces.

---

## Technology Stack Breakdown

| Category | Component / Technology |
| :--- | :--- |
| **Backend Framework** | FastAPI (Python 3.10+) |
| **Agent Orchestration** | LangChain / LangGraph |
| **LLM Reasoning Engine** | Claude / GPT-4 Class Models |
| **Statistical & ML Engines** | Prophet, ARIMA, SciPy, statsmodels |
| **Primary Relational DB** | PostgreSQL (SME Profile & System Data) |
| **Time-Series Engine** | TimescaleDB (UPI & Ledger Streams) |
| **Vector Storage** | pgvector / ChromaDB (Government Schemes & Policy Docs) |
| **Graph Database** | Neo4j (Mutual-Guarantee Social Graph) |
| **SME Frontend** | React PWA + IndexedDB (Offline Storage) |
| **Dashboard Frontend** | React + Recharts (Analytical Visualization) |
| **Voice & Localization** | OpenAI Whisper (STT), IndicTrans2, Coqui / Google TTS |
| **External Integrations** | Open-Meteo API, IMD Data Feeds, Mandi Price Feeds |
| **Infrastructure** | Docker, AWS / GCP |

---
---

## Business Model & Commercial Potential

The primary output of AgriCredit AI is a **defensible, explainable alternative credit scoring infrastructure** designed for thin-file borrowers.

### Target Customers & Distribution
1. **Apex & Development Banks (e.g., NABARD):** Integration as core underwriting infrastructure to score affiliated SHGs, FPOs, and regional cooperatives under developmental mandates.
2. **Regional Rural Banks (RRBs) & NBFC-MFIs:** B2B API licensing for institutional lenders who need robust alt-credit evaluation without building custom agent pipelines internally.
3. **Agri-Fintechs & Commercial Lenders:** Paid API tiers for private agricultural lenders seeking lower default rates in thin-file segments.

### Monetization Model
* **API Access Tiers:** Pay-per-score or pay-per-active-portfolio model for commercial financial institutions.
* **Subsidized / Public Tier:** Low-cost or subsidized access for NABARD-affiliated cooperative groups.
* **Managed Full-Stack Service:** Premium tier for smaller regional lenders providing the end-to-end PWA and Field Officer Dashboard suite.

### Data Moat Strategy
The system's competitive advantage compounds over time: every scored business, recorded vouching link, and repayment/default outcome continuously updates edge weights within the **Neo4j Mutual-Guarantee Graph**. This creates an auditable, highly localized social credit asset that increases in accuracy and defensibility the longer it operates.