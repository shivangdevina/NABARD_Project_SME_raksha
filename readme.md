# SME Raksha

> An agentic, graph-enhanced credit intelligence engine for thin-file rural micro-enterprises, smallholder farmers, self-help groups, and agricultural cooperatives.

![Project status](https://img.shields.io/badge/status-active%20development-F59E0B)
![Python](https://img.shields.io/badge/backend-Python%20%7C%20FastAPI-009688)
![Agent orchestration](https://img.shields.io/badge/agents-LangGraph-4B5563)
![Databases](https://img.shields.io/badge/data-PostgreSQL%20%7C%20TimescaleDB%20%7C%20Neo4j-336791)
![Frontend](https://img.shields.io/badge/frontend-React%20PWA-61DAFB)

SME Raksha replaces a single opaque credit score with an explainable, multi-agent assessment of physical, financial, operational, policy, and community signals. Independent analyst agents use live tools, a supervisor preserves contradictions between their findings, and a Neo4j mutual-guarantee graph adds a network-aware risk adjustment.

The result is a traceable credit recommendation designed for environments where conventional bureau histories and formal collateral are incomplete or unavailable.

> [!IMPORTANT]
> SME Raksha is decision-support infrastructure, not a substitute for regulated underwriting, human review, fair-lending controls, or borrower consent. It must not use protected characteristics or unverified community claims to make lending decisions.

## Table of contents

- [Why SME Raksha](#why-sme-raksha)
- [Core capabilities](#core-capabilities)
- [System architecture](#system-architecture)
- [Agentic orchestration](#agentic-orchestration)
- [Analyst agents](#analyst-agents)
- [Mutual-guarantee graph](#mutual-guarantee-graph)
- [End-to-end assessment flow](#end-to-end-assessment-flow)
- [Data and audit model](#data-and-audit-model)
- [Borrower and field experiences](#borrower-and-field-experiences)
- [Technology stack](#technology-stack)
- [Reference repository structure](#reference-repository-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API examples](#api-examples)
- [Testing and evaluation](#testing-and-evaluation)
- [Security, privacy, and responsible lending](#security-privacy-and-responsible-lending)
- [Deployment](#deployment)
- [Business model](#business-model)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Why SME Raksha

Traditional underwriting usually assumes that a borrower has structured financial statements, a long credit history, formal collateral, and reliable digital connectivity. Many viable rural businesses do not.

SME Raksha evaluates alternative, permissioned evidence such as:

- Expected yield, cultivated area, and commodity price scenarios.
- Weather, crop calendar, soil, irrigation, and production-completion risk.
- SHG or FPO membership, ledger health, and repayment discipline.
- UPI cash-flow seasonality, volatility, and liquidity gaps.
- Government schemes, sector policy, price shocks, and disease advisories.
- Community guarantees, repayment outcomes, and suspicious vouching patterns.

Instead of compressing every observation into an unexplained number, the system records each source, tool invocation, confidence estimate, risk driver, contradiction, and score adjustment.

## Core capabilities

- **Parallel evidence analysis:** Five specialized agents evaluate independent risk dimensions concurrently.
- **Tool-grounded reasoning:** Agents retrieve source data and return schema-validated outputs instead of free-form opinions.
- **Contradiction preservation:** The supervisor highlights tensions such as strong expected yield alongside an immediate liquidity shortage.
- **Graph-aware adjustment:** Community guarantees can inform risk while collusion checks limit circular or coordinated vouching.
- **End-to-end traceability:** Every material input, transformation, model version, rationale, and decision is available for audit.
- **Offline-first field operation:** The PWA caches authorized records and queues consented updates when connectivity is unreliable.
- **Accessible borrower communication:** A read-only voice assistant explains finalized results in plain language and regional languages.
- **Human-in-the-loop review:** Low-confidence, conflicting, or policy-sensitive cases are routed to an authorized officer.

## System architecture

```mermaid
flowchart TD
    subgraph sources["Permissioned External Data Sources"]
        weather["Weather and IMD feeds"]
        market["Mandi and commodity prices"]
        policy["Government schemes and advisories"]
        payments["UPI or PSP sandbox"]
        cooperative["SHG and FPO records"]
    end

    ingest["Ingestion and ETL<br/>Validation, anonymization, consent checks, offline sync"]

    weather --> ingest
    market --> ingest
    policy --> ingest
    payments --> ingest
    cooperative --> ingest

    subgraph storage["Storage Layer"]
        postgres["PostgreSQL<br/>Profiles, consent, assessments"]
        timescale["TimescaleDB<br/>Transactions and time series"]
        vectors["pgvector<br/>Schemes, policies, advisories"]
        neo4j["Neo4j<br/>Guarantees and repayment graph"]
        objectstore["Object storage<br/>Evidence artifacts"]
    end

    ingest --> postgres
    ingest --> timescale
    ingest --> vectors
    ingest --> neo4j
    ingest --> objectstore

    subgraph analysts["Parallel ReAct Analyst Agents"]
        yield["Yield and worth"]
        production["Production probability"]
        credibility["Cooperative credibility"]
        liquidity["UPI pattern and liquidity"]
        sector["Policy and sector risk"]
    end

    postgres --> yield
    postgres --> production
    postgres --> credibility
    timescale --> liquidity
    vectors --> sector
    objectstore --> analysts

    analysts --> supervisor["Supervisor Engine<br/>Confidence weighting, policy rules, tension detection"]
    supervisor --> graphProcessor["Mutual-Guarantee Graph Post-Processor<br/>Vouch weighting, propagation, collusion checks"]
    neo4j --> graphProcessor
    graphProcessor --> results["Final Assessment and Immutable Audit Trail"]
    results --> farmer["Borrower PWA and Voice Assistant"]
    results --> officer["Field Officer Dashboard"]
    results --> lender["Lender API and Portfolio Monitoring"]
```

## Agentic orchestration

The orchestration layer separates evidence collection, domain analysis, synthesis, graph adjustment, and presentation. This separation makes each stage independently testable and prevents a conversational interface from silently recomputing a score.

```mermaid
flowchart LR
    request["Assessment request"] --> validate["Identity, consent, and data validation"]
    validate --> fanout{"Parallel fan-out"}

    fanout --> a1["Yield and worth"]
    fanout --> a2["Production probability"]
    fanout --> a3["Cooperative credibility"]
    fanout --> a4["UPI liquidity"]
    fanout --> a5["Policy and sector risk"]

    a1 --> contract["Validated analyst output"]
    a2 --> contract
    a3 --> contract
    a4 --> contract
    a5 --> contract

    contract --> supervisor["Supervisor synthesis"]
    supervisor --> review{"Review required?"}
    review -->|"Yes"| human["Authorized human review"]
    review -->|"No"| graphAdjustment["Graph adjustment"]
    human --> graphAdjustment
    graphAdjustment --> decision["Final recommendation and audit record"]
```

Each analyst follows a bounded ReAct loop:

```mermaid
flowchart LR
    reason["Reason about required evidence"] --> tool["Execute approved tool"]
    tool --> observe["Validate observation and provenance"]
    observe --> update["Update domain assessment"]
    update -->|"More evidence needed"| tool
    update -->|"Evidence sufficient or budget reached"| output["Return structured output"]
```

### Analyst output contract

Every analyst returns a schema-validated object. The exact ranges and enums should be enforced in code, not only in the prompt.

```json
{
  "agent": "upi_liquidity",
  "score": 64,
  "confidence": 0.82,
  "rationale": "Seasonal inflows are stable, but a 21-day liquidity gap overlaps the next input-purchase window.",
  "key_risk_driver": "short_term_liquidity_gap",
  "evidence_refs": [
    "upi-summary:borrower_8f2:2026-06",
    "crop-calendar:district_17:kharif"
  ],
  "model_version": "upi-risk-1.3.0",
  "completed_at": "2026-07-22T09:30:00Z"
}
```

The supervisor consumes only validated outputs. It applies deterministic policy constraints, calculates a confidence-aware base score, records unresolved tensions, and decides whether the case requires manual review.

One possible aggregation rule is:

```text
effective_weight_i = policy_weight_i * confidence_i
base_score = sum(score_i * effective_weight_i) / sum(effective_weight_i)
final_score = clamp(base_score + graph_adjustment, 0, 100)
```

Weights, thresholds, and graph adjustments must be versioned and approved under the lender's model-risk policy.

## Analyst agents

### 1. Yield and Worth Agent

Estimates gross cycle value and downside exposure using cultivated area, crop type, historical yield ranges, local price data, and scenario forecasts.

Typical tools:

- Land parcel and crop-cycle lookup.
- Mandi price history and commodity forecasts.
- Historical district yield data.
- Revenue, cost, and sensitivity calculators.

### 2. Production Probability Agent

Estimates the probability that the current production cycle completes successfully.

Typical tools:

- Open-Meteo or authorized IMD forecast retrieval.
- Crop calendar and phenological-stage lookup.
- Soil, irrigation, and water-availability checks.
- Monte Carlo yield-loss simulation.

### 3. Cooperative Credibility Agent

Evaluates the stability and repayment capacity of the borrower's SHG, FPO, or cooperative context without treating group membership as a substitute for individual due process.

Typical tools:

- Membership and tenure verification.
- Permissioned group-ledger analysis.
- Delinquency, reserve, and concentration metrics.
- Deterministic credibility rules.

### 4. UPI Pattern and Liquidity Agent

Analyzes consented transaction aggregates for cash-flow stability and near-term repayment capacity.

Typical tools:

- TimescaleDB transaction retrieval.
- Seasonal-Trend decomposition using LOESS.
- Frequency and periodicity analysis.
- Volatility, runway, and liquidity-gap calculations.

Raw payment descriptions should be minimized or tokenized. The scoring pipeline should prefer aggregates and derived features whenever possible.

### 5. Policy and Sector Risk Agent

Retrieves current, location-relevant schemes and sector advisories while separating borrower eligibility from sector risk.

Typical tools:

- Retrieval-augmented search over approved policy documents.
- Scheme eligibility rules.
- Commodity and input-cost monitoring.
- Pest, disease, and local disruption advisories.

## Mutual-guarantee graph

The graph module operates after supervisor synthesis. It models borrowers, groups, guarantees, repayments, and defaults as a time-aware network while preserving the base assessment for comparison.

```mermaid
flowchart LR
    borrowerA(("Borrower A")) -->|"MEMBER_OF"| fpo["FPO 12"]
    borrowerB(("Borrower B")) -->|"VOUCHES_FOR"| borrowerA
    borrowerC(("Borrower C")) -->|"VOUCHES_FOR"| borrowerA
    borrowerA -->|"HAS_LOAN"| loan["Loan 731"]
    loan -->|"HAS_EVENT"| repayment["Repayment event"]
    repayment --> propagation["Time-decayed graph update"]
    propagation --> borrowerB
    propagation --> borrowerC
    borrowerB -.->|"circular vouch check"| borrowerC
```

The graph post-processor performs four bounded functions:

1. **Vouch weighting:** Weighs eligible guarantees using relationship age, verified repayment history, exposure, and centrality signals.
2. **Dynamic propagation:** Applies time-decayed updates after verified repayment or default events.
3. **Collusion detection:** Flags reciprocal loops, dense closed rings, synthetic identity patterns, and concentrated exposure.
4. **Score adjustment:** Produces a capped, explainable adjustment while retaining the unmodified supervisor score.

Graph centrality is not equivalent to trustworthiness. It should never independently approve or deny credit, and sparse or new networks must not be penalized merely for lacking connections.

## End-to-end assessment flow

```mermaid
sequenceDiagram
    autonumber
    actor Officer as Field Officer
    participant API as Assessment API
    participant Consent as Consent Service
    participant Agents as Analyst Agents
    participant Supervisor as Supervisor
    participant Graph as Neo4j Processor
    participant Audit as Audit Store
    participant App as Borrower App

    Officer->>API: Submit assessment request
    API->>Consent: Verify identity, purpose, and active consent
    Consent-->>API: Authorized data scopes
    par Domain assessments
        API->>Agents: Yield and worth
        API->>Agents: Production probability
        API->>Agents: Cooperative credibility
        API->>Agents: UPI liquidity
        API->>Agents: Policy and sector risk
    end
    Agents-->>Supervisor: Validated scores, confidence, evidence
    Supervisor->>Supervisor: Aggregate and detect tensions
    Supervisor->>Graph: Base score and eligible graph context
    Graph-->>Supervisor: Capped adjustment and graph flags
    Supervisor->>Audit: Persist recommendation and provenance
    Audit-->>API: Immutable assessment identifier
    API-->>Officer: Score, rationale, alerts, review status
    API-->>App: Plain-language finalized explanation
```

### Example assessment summary

The following is illustrative and contains no real borrower data.

```json
{
  "assessment_id": "asmt_demo_001",
  "status": "manual_review",
  "base_score": 71,
  "graph_adjustment": 3,
  "final_score": 74,
  "confidence": 0.78,
  "tensions": [
    {
      "type": "yield_vs_liquidity",
      "summary": "Strong crop-value forecast conflicts with a near-term input-purchase liquidity gap."
    }
  ],
  "primary_risk_drivers": [
    "short_term_liquidity_gap",
    "rainfall_variability"
  ],
  "required_actions": [
    "Verify irrigation backup",
    "Review repayment start date against harvest window"
  ]
}
```

## Data and audit model

### PostgreSQL

Stores borrower and enterprise profiles, consent grants, assessment state, final recommendations, human-review actions, model versions, and policy versions.

### TimescaleDB

Stores time-series data such as permissioned transaction aggregates, price histories, weather observations, and cooperative ledger metrics.

### pgvector

Stores embeddings for approved government schemes, policy circulars, eligibility documents, and agricultural advisories. Every retrieved passage should retain its source URL or document identifier, effective date, jurisdiction, and ingestion time.

### Neo4j

Stores relationship and event topology. Suggested node types include `Borrower`, `Enterprise`, `SHG`, `FPO`, `Loan`, and `RepaymentEvent`. Suggested relationship types include `MEMBER_OF`, `VOUCHES_FOR`, `HAS_LOAN`, and `HAS_EVENT`.

### Audit record

Each final assessment should preserve:

- Assessment, borrower, and request identifiers using pseudonymous internal IDs.
- Active consent scope and purpose at execution time.
- Input feature snapshots or immutable evidence references.
- Tool names, source provenance, timestamps, and failures.
- Agent, prompt, model, feature, policy, and graph-rule versions.
- Domain scores, confidence values, rationales, and risk drivers.
- Supervisor weights, thresholds, tensions, and overrides.
- Graph adjustment, supporting relationships, and collusion flags.
- Human reviewer actions and reason codes.
- Final recommendation and borrower-facing explanation.

## Borrower and field experiences

### Borrower PWA

- Offline-first access to consent receipts and finalized assessments.
- Plain-language explanations of major positive and negative factors.
- Context-aware voice interaction using speech-to-text, translation, and text-to-speech.
- Actionable guidance such as missing documents, scheme eligibility, or repayment-window alignment.
- A clear correction, reconsideration, and grievance path.

The conversational agent is read-only. It can explain finalized records and retrieve approved policy information, but it cannot modify, recompute, or override a credit assessment.

### Field Officer Dashboard

- Portfolio-level risk and geographic views.
- Individual analyst scores and evidence-backed rationales.
- Contradiction and low-confidence alerts.
- Manual-review queues and structured reason codes.
- Data freshness, model version, and consent status.
- Full comparison of base score, graph adjustment, and final score.

## Technology stack

| Category | Reference technology |
| --- | --- |
| Backend API | FastAPI, Python 3.10+ |
| Agent orchestration | LangGraph or LangChain |
| LLM reasoning | Tool-capable GPT-4-class or equivalent models |
| Statistical analysis | SciPy, statsmodels, Prophet or ARIMA |
| Relational data | PostgreSQL |
| Time-series data | TimescaleDB |
| Vector retrieval | pgvector; ChromaDB for local development |
| Graph processing | Neo4j |
| Borrower application | React PWA, IndexedDB |
| Officer dashboard | React, Recharts |
| Voice and localization | Whisper, IndicTrans2, Coqui TTS or Google Cloud TTS |
| External data | Open-Meteo, authorized IMD data, mandi price feeds |
| Infrastructure | Docker, Docker Compose, AWS or GCP |
| Observability | OpenTelemetry-compatible traces, metrics, and structured logs |

Technology choices are intentionally replaceable. Production deployments should select providers based on data-residency, latency, language coverage, licensing, and lender compliance requirements.

## Reference repository structure

This structure is a recommended implementation layout. Adjust it to match the actual repository before treating the setup commands below as authoritative.

```text
sme-raksha/
├── apps/
│   ├── borrower-pwa/             # Offline-first borrower experience
│   └── officer-dashboard/        # Field officer and portfolio interface
├── services/
│   ├── api/                      # FastAPI routes and application services
│   ├── orchestrator/             # Fan-out, supervisor, and review routing
│   ├── graph-engine/             # Neo4j queries and graph adjustments
│   ├── ingestion/                # ETL, validation, and sync workers
│   └── voice-gateway/            # STT, translation, and TTS adapters
├── agents/
│   ├── yield_worth/
│   ├── production_probability/
│   ├── cooperative_credibility/
│   ├── upi_liquidity/
│   └── policy_sector_risk/
├── packages/
│   ├── schemas/                  # Shared request and response contracts
│   ├── scoring/                  # Deterministic scoring utilities
│   └── observability/            # Logging, tracing, and audit helpers
├── data/
│   ├── fixtures/                 # Synthetic development fixtures only
│   └── policies/                 # Approved local policy corpus
├── infrastructure/
│   ├── docker/
│   ├── migrations/
│   └── terraform/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── evaluation/
│   └── fairness/
├── .env.example
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

## Getting started

> [!NOTE]
> The commands in this section assume the reference structure above. Update them to match the implementation in your repository.

### Prerequisites

- Python 3.10 or newer.
- Node.js 20 or newer.
- Docker Engine and Docker Compose.
- An LLM provider key with tool-calling access.
- Credentials for any external data provider you enable.

### 1. Clone the repository

```bash
git clone https://github.com/your-org/sme-raksha.git
cd sme-raksha
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Populate only the providers you intend to use. Never commit `.env`, borrower data, payment records, access tokens, or production exports.

### 3. Start local dependencies

```bash
docker compose up -d postgres timescaledb neo4j
```

### 4. Install the backend

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Apply migrations and run the API

```bash
alembic upgrade head
uvicorn services.api.main:app --reload
```

### 6. Run a frontend

```bash
cd apps/officer-dashboard
npm install
npm run dev
```

Open the URL printed by the development server. Interactive API documentation is normally available at `http://localhost:8000/docs`.

## Configuration

Use `.env.example` as the canonical list of supported variables. A typical local configuration may include:

```dotenv
APP_ENV=development
API_PORT=8000

POSTGRES_URL=postgresql+psycopg://user:password@localhost:5432/sme_raksha
TIMESCALE_URL=postgresql+psycopg://user:password@localhost:5433/sme_raksha_ts
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=change-me

LLM_PROVIDER=openai
OPENAI_API_KEY=replace-locally

WEATHER_PROVIDER=open_meteo
POLICY_VECTOR_COLLECTION=agri_policy
AUDIT_LOG_MODE=append_only

ENABLE_GRAPH_ADJUSTMENT=true
MAX_GRAPH_ADJUSTMENT=8
MANUAL_REVIEW_CONFIDENCE_THRESHOLD=0.65
```

Production secrets must be supplied through a managed secret store rather than environment files baked into images.

## API examples

### Create an assessment

```http
POST /v1/assessments
Content-Type: application/json
Idempotency-Key: 8919e0c5-74d6-4adc-a79b-121d09e5ad77
```

```json
{
  "borrower_id": "borrower_8f2",
  "enterprise_id": "enterprise_193",
  "loan_request": {
    "amount_inr": 120000,
    "purpose": "kharif_input_finance",
    "tenure_months": 8
  },
  "consent_receipt_id": "consent_014",
  "requested_language": "hi"
}
```

Example response:

```json
{
  "assessment_id": "asmt_01J2XYZ",
  "status": "processing",
  "submitted_at": "2026-07-22T09:25:00Z"
}
```

### Retrieve an assessment

```http
GET /v1/assessments/asmt_01J2XYZ
```

```json
{
  "assessment_id": "asmt_01J2XYZ",
  "status": "manual_review",
  "score": {
    "base": 71,
    "graph_adjustment": 3,
    "final": 74,
    "confidence": 0.78
  },
  "tensions": ["yield_vs_liquidity"],
  "primary_risk_drivers": ["short_term_liquidity_gap"],
  "audit_ref": "audit_01J2YZA"
}
```

### Explain a finalized assessment

```http
GET /v1/assessments/asmt_01J2XYZ/explanation?language=hi
```

This endpoint must read the stored, finalized assessment. It must not trigger a new score calculation.

## Testing and evaluation

The system needs more than conventional unit tests because score quality, tool grounding, fairness, and operational failure modes all affect real borrowers.

### Test layers

- **Unit tests:** Scoring functions, schema validation, feature calculations, and policy rules.
- **Contract tests:** Agent tool inputs, tool outputs, analyst schemas, and API compatibility.
- **Integration tests:** PostgreSQL, TimescaleDB, pgvector, Neo4j, and orchestration flows.
- **Scenario tests:** Drought, price shocks, missing ledgers, sparse payment history, and offline synchronization.
- **Agent evaluations:** Tool selection, source grounding, hallucination rate, citation integrity, and rationale consistency.
- **Graph tests:** Propagation caps, temporal decay, circular-vouch detection, and sparse-network neutrality.
- **Fairness tests:** Error rates, approval recommendations, and manual-review rates across lawful evaluation cohorts.
- **Resilience tests:** Provider timeouts, stale data, partial fan-out failure, retries, and idempotency.
- **Security tests:** Authorization boundaries, prompt injection, data leakage, and audit tampering.

### Suggested quality gates

- No assessment can complete without valid consent and source provenance.
- A failed critical tool produces an explicit degraded or manual-review state.
- Low-confidence signals cannot silently receive full aggregation weight.
- Graph adjustment remains within a configured, tested cap.
- Every override records the reviewer, timestamp, and structured reason.
- Borrower explanations match the finalized assessment and never introduce new adverse factors.

## Security, privacy, and responsible lending

SME Raksha handles sensitive financial and livelihood data. Privacy, security, and fair-lending controls are product requirements, not deployment add-ons.

### Required controls

- Obtain granular, revocable consent for every external data scope.
- Collect the minimum data required for the declared lending purpose.
- Separate identity data from scoring features using pseudonymous identifiers.
- Encrypt data in transit and at rest with managed key rotation.
- Enforce tenant isolation and role-based access with least privilege.
- Apply retention schedules and verifiable deletion workflows.
- Use append-only, integrity-protected audit logs.
- Defend RAG and tool pipelines against prompt injection and untrusted documents.
- Exclude protected characteristics and unlawful proxies from decision features.
- Provide adverse-action reasons, correction workflows, and human reconsideration.
- Monitor model drift, cohort-level outcomes, and data-source degradation.
- Document every model, policy, threshold, and graph-rule change.

### Responsible graph use

Community relationships are context, not reputation currency. A borrower must not be disadvantaged for being new to a community, belonging to a small network, refusing to vouch for others, or having limited digital connectivity. Negative propagation should require verified events, temporal limits, bounded impact, and an appeal path.

## Deployment

A production deployment typically separates public APIs, internal orchestration, data services, and asynchronous workers.

```mermaid
flowchart TB
    edge["API Gateway and WAF"] --> api["FastAPI service"]
    api --> queue["Assessment work queue"]
    queue --> workers["Autoscaled agent workers"]
    workers --> data["Private data services"]
    data --> postgres["PostgreSQL and TimescaleDB"]
    data --> vector["pgvector"]
    data --> neo4j["Neo4j"]
    workers --> providers["Approved external providers"]
    api --> audit["Append-only audit sink"]
    workers --> audit
    api --> telemetry["Metrics, traces, and alerts"]
    workers --> telemetry
```

Recommended production practices:

- Run data services in private networks with encrypted backups.
- Use workload identities and a managed secrets platform.
- Pin container images and generate software bills of materials.
- Apply per-provider timeouts, retries, circuit breakers, and freshness limits.
- Make assessment creation idempotent to prevent duplicate underwriting runs.
- Scale analyst workers independently from the API.
- Define recovery-point and recovery-time objectives for every stateful service.
- Redact sensitive fields from logs, traces, and error reporting.

## Business model

SME Raksha is designed as explainable alternative-credit infrastructure for institutions serving thin-file rural borrowers.

### Target customers

1. **Apex and development banks:** Underwriting infrastructure for affiliated SHGs, FPOs, cooperatives, and development programs.
2. **Regional rural banks and NBFC-MFIs:** API-based assessments and portfolio monitoring without building a specialized agent platform internally.
3. **Agri-fintechs and commercial lenders:** Configurable risk intelligence for agricultural loan products.

### Commercial models

- Pay per completed assessment.
- Subscription pricing by active portfolio size.
- Subsidized public-interest access for eligible cooperative programs.
- Managed full-stack service including the borrower PWA and officer dashboard.
- Enterprise deployment with institution-specific policies, integrations, and audit controls.

The defensible asset is not the volume of personal data collected. It is the quality of consented outcomes, time-aware local calibration, transparent evidence lineage, and independently validated risk performance.

## Roadmap

- [ ] Publish the versioned assessment and analyst JSON schemas.
- [ ] Add synthetic demo data and a reproducible local assessment flow.
- [ ] Implement consent receipts and purpose-bound data access.
- [ ] Add all five analyst tool registries and failure policies.
- [ ] Implement supervisor tension taxonomy and manual-review routing.
- [ ] Add bounded Neo4j propagation and collusion detection.
- [ ] Ship the offline-first borrower PWA and field sync queue.
- [ ] Add multilingual voice explanations and accessibility testing.
- [ ] Build fairness, robustness, and agent-grounding evaluation suites.
- [ ] Add portfolio monitoring, drift alerts, and policy-version dashboards.
- [ ] Pilot with a regulated lending partner using independent model validation.

## Contributing

Contributions should preserve explainability, consent boundaries, deterministic policy controls, and human review.

1. Open an issue describing the problem and intended behavior.
2. Keep changes focused and include tests for new scoring or policy logic.
3. Document data provenance, assumptions, and failure behavior.
4. Run unit, integration, evaluation, fairness, and security checks relevant to the change.
5. Submit a pull request with screenshots or trace samples for user-visible or orchestration changes.

Do not include real borrower information, production credentials, proprietary lender policies, or unlicensed datasets in issues, fixtures, or pull requests.

## License

No license was specified in the source project description. Add a `LICENSE` file and update this section before distributing or accepting external contributions. For open-source releases, select a license only after reviewing the obligations of all models, datasets, translation systems, and external APIs used by the project.

---

Built to make rural credit decisions more explainable, evidence-grounded, and accountable.
