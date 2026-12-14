# Open Decisions

## Document Status

| Field | Value |
|-------|-------|
| **Status** | Draft |
| **Version** | 0.3 |
| **Owner** | PinkCurve Product Team |
| **Last Reviewed** | 2026-12-13 |
| **Related Components** | All platform components |

---

## Overview

This document tracks important decisions, unresolved questions, and hypotheses that require additional research, experimentation, evidence, or operational experience before PinkCurve should make a final commitment.

The purpose of this document is not simply to maintain a list of unanswered questions.

Chapter 19 provides a structured process for turning uncertainty into:

**Evidence → Decisions → Documentation → Implementation → Validation**

PinkCurve should not silently turn assumptions into product behavior, architecture, business policy, or operational practice.

Important uncertainty should be visible.

Important decisions should be made at the appropriate time.

Important decisions should be documented.

And important decisions should ultimately be validated through implementation and real-world evidence.

Not every decision needs to be made immediately.

Some decisions must be made before Alpha.

Some should be informed by Alpha.

Others should wait until Beta, production scale, or actual market evidence exists.

The objective is therefore not to eliminate uncertainty prematurely.

The objective is to **manage uncertainty deliberately**.

---

## Decision Management Principles

### 1. Decide When the Decision Is Needed

PinkCurve should avoid making decisions prematurely when additional evidence will materially improve the decision.

Every significant Open Decision should therefore identify:

> **Decision Needed By**

Where possible, this should reference a milestone or dependency rather than an arbitrary calendar date.

Examples:

- Before Alpha Buyer registration implementation
- Before Discovery Event instrumentation
- Before Alpha begins
- Before paid Seller Beta
- Before production scaling
- Before international expansion

---

### 2. Decisions Should Be Evidence-Informed

Some decisions can be made through engineering analysis or product judgment.

Others require:

- Research
- Prototypes
- Experiments
- Alpha testing
- Beta testing
- Buyer feedback
- Seller feedback
- Operational experience
- Market validation
- Financial evidence

The required evidence should be documented before making major decisions whenever practical.

---

### 3. Decisions Must Lead to Implementation

A decision is not complete merely because PinkCurve has selected an option.

The decision must eventually be reflected in:

- Product requirements
- Architecture
- Data models
- User experience
- Security controls
- Business processes
- Operational procedures
- Engineering implementation
- Testing
- Measurement

---

### 4. Decisions Are Not Necessarily Permanent

A previously correct decision may become incorrect as PinkCurve changes.

Decisions may be reopened when there are material changes in:

- Buyer behavior
- Seller needs
- Technology
- AI capabilities
- Cost
- Market conditions
- Competitive conditions
- Regulation
- Security risks
- Fraud patterns
- Operational experience
- Business economics

PinkCurve should remain consistent in its principles while remaining flexible in implementation.

---

### 5. Preserve Decision History

Resolved decisions should remain traceable.

Future PinkCurve team members should be able to understand:

- What was decided
- Why it was decided
- What evidence supported it
- Where it was implemented
- Whether the result worked
- Whether the decision was later changed

When an approved decision is superseded, PinkCurve SHALL preserve
the original decision record and identify the subsequent approved
decision that replaces it.

Superseded decisions SHALL NOT remain authoritative for future
implementation.

Where only part of a previous decision is superseded, PinkCurve
SHALL identify the affected requirements and preserve the remaining
applicable requirements.

---

## How to Use This Document

Each significant Open Decision should identify:

- What needs to be decided
- Why the decision matters
- What options are being considered
- What work is required before making the decision
- What evidence is needed
- When the decision must be made
- Who owns the decision
- Which Blueprint chapters are affected
- What implementation work depends on the decision
- What final decision was made
- Why the decision was made
- Whether implementation later validated the decision

Not every decision requires the same amount of documentation.

Major decisions affecting PinkCurve architecture, discovery, Buyers, Sellers, trust, privacy, economics, or operations should use the full decision format.

Smaller implementation decisions may use a shorter record.

Significant decisions should generally follow this lifecycle:

```text
Open Question
      ↓
Determine Why It Matters
      ↓
Identify Options
      ↓
Define Work Required
      ↓
Research / Prototype / Experiment
      ↓
Collect Evidence
      ↓
Make Decision
      ↓
Record Decision + Rationale
      ↓
Update Affected Blueprint Chapters
      ↓
Create Implementation Requirements
      ↓
Implement
      ↓
Validate
      ↓
Revisit When Necessary
```

---

## Where Final Decisions Are Documented

Chapter 19 is the decision-management location.

It should not become the permanent specification for every part of PinkCurve.

Once a decision is made, the final decision should also be reflected in the appropriate permanent documentation.

| Decision Type | Permanent Documentation |
|---------------|-------------------------|
| Architecture | ADR + relevant architecture chapter |
| Product | Relevant product chapter |
| Discovery | Discovery Engine / Buyer Experience |
| Data | Data Architecture / schema |
| AI / ML | AI Platform / relevant implementation documentation |
| Security / Trust | Security, Privacy, and Trust |
| Business / Pricing | Business Model |
| Metrics | Success Metrics |
| Buyer Experience | Buyer Experience / design documentation |
| Seller Experience | Relevant Seller documentation |
| Operations | Operational procedure or policy |
| Experiment | Experiment record and results |

Not every decision requires an Architecture Decision Record.

ADRs should primarily be used for significant architectural and technical decisions.

---

## Decision Status Legend

| Status | Meaning |
|--------|---------|
| **Open** | Question identified; evaluation has not started |
| **Researching** | Information and alternatives are being investigated |
| **Testing** | Prototype, experiment, Alpha, Beta, or other validation is underway |
| **Tentative** | Preliminary direction exists but additional evidence is required |
| **Decided** | Final decision has been made and documented |
| **Implementing** | Decision is being implemented |
| **Validated** | Implementation results support the decision |
| **Reopened** | New evidence or circumstances require reconsideration |
| **Superseded** | A previously approved decision has been replaced by a subsequent approved decision |

---

# Technical Decisions

## TD-001: Vector Database Selection

**Status:** Open

**Question:** Which vector storage and search technology should PinkCurve use for semantic Offering retrieval and similarity search?

**Why This Matters:**

Vector retrieval may become an important part of the Discovery Engine.

The choice affects:

- Discovery performance
- Infrastructure complexity
- Cost
- Scalability
- Operational burden
- Vendor dependency

**Options:**

| Option | Advantages | Considerations |
|--------|------------|----------------|
| pgvector | Simple, PostgreSQL integration | May require scaling strategy at high volume |
| Pinecone | Managed vector infrastructure | Additional service and cost |
| Weaviate | Flexible vector platform | Additional operational complexity |
| Other future solutions | May provide better capabilities | Requires evaluation |

**Work Required:**

- Estimate Alpha and Beta Offering volume
- Benchmark retrieval quality
- Benchmark latency
- Estimate operational cost
- Evaluate scaling requirements
- Evaluate migration difficulty

**Evidence Required:**

- Retrieval benchmarks
- Cost estimates
- Alpha performance requirements
- Operational complexity assessment

**Decision Needed By:**

Before vector infrastructure becomes a production dependency.

Alpha may begin with the simplest solution that satisfies requirements.

**Decision Owner:**

Engineering / AI Platform

**Affected Chapters:**

- 06-discovery-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 15-product-roadmap.md

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## TD-002: Embedding Strategy

**Status:** Open

**Question:** Which embedding model or embedding strategy should PinkCurve use for Offering representation and semantic discovery?

**Why This Matters:**

Embedding quality may directly affect discovery relevance.

The strategy also affects:

- Cost
- Latency
- Multimodal support
- Vendor dependency
- Model migration
- International expansion

**Options:**

- Managed commercial embedding model
- Specialized embedding provider
- Open-source/self-hosted model
- Multimodal embedding model
- Hybrid approach

**Work Required:**

- Build representative Offering test dataset
- Define retrieval evaluation metrics
- Compare candidate models
- Measure latency
- Measure cost
- Test semantic Offering matching
- Evaluate multimodal requirements

**Evidence Required:**

- Retrieval-quality benchmark
- Cost comparison
- Latency comparison
- Discovery relevance evaluation

**Decision Needed By:**

Before embedding infrastructure becomes a dependency for Alpha or Beta discovery.

**Decision Owner:**

AI Platform

**Affected Chapters:**

- 04-offering-knowledge.md
- 06-discovery-engine.md
- 10-ai-platform.md
- 15-product-roadmap.md

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## TD-003: Discovery Event Processing Architecture

**Status:** Open

**Question:** How should PinkCurve capture, process, store, and analyze Discovery Events as the platform grows?

**Why This Matters:**

Discovery Events are the evidence foundation for:

- Discovery Analytics
- Learning Engine
- Buyer Discovery Profiles
- Seller Intelligence
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Brand Recognition measurement
- Fraud detection
- Trust
- Operational investigation

PinkCurve must also be able to reconstruct meaningful portions of a Buyer Discovery Journey.

**Core Event Information May Include:**

- Event ID
- Event type
- Timestamp
- Actor identity ID
- Actor type
- Buyer ID when the actor is or represents a Buyer, where applicable
- Delegation or authorization context where applicable
- Session ID
- Offering ID when applicable
- Seller ID when applicable
- Discovery source
- Device context
- Permitted location context
- Event metadata
- Trace or correlation ID

**Options:**

- Direct database writes
- Cloud Pub/Sub
- Managed streaming
- Dataflow
- Kafka-based architecture
- Hybrid architecture

**Work Required:**

- Define canonical Discovery Event schema
- Estimate Alpha event volume
- Define reliability requirements
- Define event ordering requirements
- Define retention requirements
- Define privacy requirements
- Define real-time versus batch requirements
- Determine Learning Engine requirements
- Define Discovery Event actor identity and actor-type representation
- Define how direct human Buyer events remain distinguishable from
  agent-mediated or other automated events
- Define delegation and attribution requirements where applicable
- Support the approved Human Buyer and authorized AI-agent
  Discovery measurement boundaries defined in Chapter 7.
- Preserve request identity, authorization context, and
  actor-specific attribution for Post-MVP AI-agent Discovery.
- Support regular and complimentary AI-agent usage classification,
  deduplication, and financial reconciliation requirements.
- Preserve the separation between Discovery Event measurement,
  qualification, usage accounting, and Billing Qualification.
- Keep Post-MVP AI-agent processing requirements from creating
  unnecessary implementation complexity for MVP.

**Evidence Required:**

- Alpha instrumentation requirements
- Load estimates
- Cost analysis
- Latency requirements
- Reliability testing

**Decision Needed By:**

The Alpha Discovery Event schema must be decided before Alpha instrumentation implementation.

Production-scale processing architecture can evolve later.

**Decision Owner:**

Data / Engineering

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## TD-004: AI and Machine Learning Infrastructure

**Status:** Open

**Question:** How should PinkCurve train, evaluate, deploy, and serve AI and machine-learning capabilities?

**Why This Matters:**

PinkCurve may eventually use:

- LLMs
- Embeddings
- Ranking models
- Recommendation models
- Fraud detection models
- Trust models
- Creative models
- Other future AI systems

Different capabilities may require different infrastructure.

**Options:**

- Managed AI platform
- Serverless inference
- Cloud-hosted models
- External AI APIs
- Self-hosted models
- Hybrid architecture

**Work Required:**

- Identify Alpha model requirements
- Estimate inference volume
- Define latency targets
- Define evaluation requirements
- Compare infrastructure cost
- Define model monitoring
- Define fallback strategies

**Decision Needed By:**

Incrementally as Alpha AI capabilities are implemented.

PinkCurve does not need to select one permanent AI infrastructure architecture before Alpha.

**Decision Owner:**

AI Platform / Engineering

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## TD-005: AI Inference and Model Cost Strategy

**Status:** Tentative

**Question:**

How should PinkCurve select and use AI models and other computational
methods so that required quality, safety, trust, and latency are achieved
without unnecessary inference cost?

**Why This Matters:**

PinkCurve may eventually process large volumes of:

- Seller submissions
- Offering Knowledge
- Discovery requests
- Discovery Events
- Creative generation
- Verification and approval activity
- Buyer and Seller interactions
- Learning and analytical workloads

Using the most capable or expensive AI model for every operation would
create unnecessary cost and may make PinkCurve economically difficult
to scale.

At the same time, selecting computational methods based only on cost
could reduce Discovery quality, safety, trust, or reliability.

PinkCurve therefore needs an explicit strategy for choosing the least
expensive computational method that can satisfy the requirements of each
task.

**Core Principle:**

> PinkCurve should use the least expensive computational method that
> satisfies the required quality, safety, trust, reliability, and latency
> for the task.

Cost optimization must not override required safety, trust, or quality
thresholds.

**Method Selection Direction:**

AI models should not automatically be the default solution for every
PinkCurve capability.

Depending on the task, PinkCurve may use:

- Deterministic application logic
- Rules and heuristics
- Database queries
- Metadata filtering
- Search indexes
- Caching
- Embeddings
- Vector retrieval
- Traditional machine-learning models
- Ranking models
- Classifiers
- Smaller or lower-cost AI models
- Larger or more capable AI models
- Human review

The appropriate method depends on the requirements and risk of the
specific capability.

**Escalation Strategy:**

Where appropriate, PinkCurve should use progressive escalation rather
than immediately invoking the most expensive model or human process.

A conceptual escalation path may be:

```text
Deterministic checks
        ↓
Rules / heuristics
        ↓
Lower-cost model or classifier
        ↓
More capable model when uncertainty or complexity requires it
        ↓
Human review when risk or uncertainty justifies it
```

Not every workflow must use every level.

Capabilities should define the appropriate escalation path for their
own requirements.

**Precomputation and Reuse:**

PinkCurve should avoid repeatedly computing expensive intelligence that
can safely be derived once and reused.

For example, when an Offering is submitted or materially changed,
PinkCurve may perform appropriate processing such as:

```text
Offering submission
        ↓
Understand
        ↓
Classify
        ↓
Extract or validate metadata
        ↓
Generate embeddings
        ↓
Verify
        ↓
Store approved derived intelligence
```

The resulting intelligence may then be reused by Discovery and other
authorized capabilities until a change, expiration, confidence issue,
policy requirement, or other trigger requires recomputation.

This is particularly important for Offering Knowledge because the same
Offering may participate in many Buyer discovery interactions.

**Discovery Request Path:**

The high-volume Buyer Discovery path should avoid unnecessary LLM
inference where lower-cost methods can satisfy the requirement.

A conceptual request path may use:

```text
Buyer request / context
        ↓
Intent and context interpretation where required
        ↓
Candidate retrieval
        ↓
Metadata and policy filtering
        ↓
Ranking
        ↓
Feed composition
        ↓
Buyer experience
```

Embeddings, retrieval systems, metadata filters, learned ranking models,
rules, caches, and other efficient methods should perform high-volume
work where appropriate.

LLMs or other expensive models should be used when their reasoning,
language understanding, multimodal understanding, generation, or other
capabilities provide sufficient incremental value to justify their cost.

**Seller-Side Processing:**

Seller submission and approval workflows may tolerate somewhat more
processing latency than interactive Buyer Discovery.

This allows PinkCurve to perform more Offering understanding,
classification, verification, creative processing, and risk analysis
before an Offering participates in Discovery.

However, Real-Time Discovery introduces stronger latency requirements.

For Real-Time Offerings, PinkCurve should balance:

- Publication speed
- Verification quality
- Trust and safety
- AI processing cost
- Human review cost
- Offering lifetime
- Seller value

The model and workflow selected should reflect the risk and time
sensitivity of the Offering.

**Offline and Online Processing:**

Where practical, PinkCurve should separate expensive offline or
background intelligence from latency-sensitive online Discovery.

Examples of work that may be performed outside the Buyer request path
include:

- Offering classification
- Offering embeddings
- Metadata enrichment
- Creative analysis
- Verification analysis
- Risk scoring
- Seller intelligence
- Model training
- Aggregate analytics
- Learning Engine processing

Precomputed results may then support faster and less expensive online
Discovery.

**Caching and Reuse:**

PinkCurve should use caching where doing so does not create unacceptable
freshness, privacy, security, or correctness risks.

Caching strategy must respect:

- Offering changes
- Real-Time Offering expiration
- Availability changes
- Buyer privacy
- Authorization boundaries
- Trust decisions
- Policy changes
- Model-version changes where relevant

Real-Time Discovery must not continue serving stale cached information
after an Offering is no longer valid or available.

**Model Independence:**

PinkCurve capabilities should avoid unnecessary dependence on a single
AI model or provider where practical.

Capabilities should consume AI functionality through defined platform
interfaces rather than embedding provider-specific assumptions
throughout product logic.

This allows PinkCurve to evaluate models based on:

- Capability
- Quality
- Cost
- Latency
- Reliability
- Privacy
- Security
- Availability
- Operational requirements

Model selection may therefore change over time without requiring major
changes to consuming PinkCurve products.

**Cost Measurement:**

PinkCurve should measure AI and computational cost at meaningful
operational boundaries.

At minimum, PinkCurve should be able to estimate or measure:

- AI cost per Seller submission
- AI cost per Offering approval
- AI cost per creative-generation workflow
- AI cost per Buyer Discovery interaction
- AI cost per Real-Time Offering
- AI cost per Seller
- AI cost per Buyer where meaningful
- Human review cost
- Infrastructure cost associated with major AI workloads

Aggregate model-provider invoices alone are insufficient for
understanding PinkCurve unit economics.

**Quality and Cost Evaluation:**

Lower cost is useful only when required capability is preserved.

PinkCurve should evaluate model or method choices using both quality and
cost measures.

A lower-cost model may replace a more expensive model when evidence
shows that it satisfies the required task thresholds.

A more capable model may be justified when evidence shows meaningful
improvement in Discovery quality, safety, trust, operational efficiency,
or Seller/Buyer value.

**Work Required:**

- Define AI capability interfaces
- Define task-specific quality thresholds
- Define task-specific latency requirements
- Define task-specific safety and trust requirements
- Define model escalation rules
- Define fallback behavior
- Define precomputation strategy
- Define caching strategy
- Define model-routing strategy
- Define cost telemetry
- Define model-quality evaluation
- Define human-escalation criteria
- Define model/provider substitution requirements
- Define Real-Time Discovery latency and cost requirements
- Establish cost monitoring by major PinkCurve capability

**Evidence Required:**

- Model-quality evaluations
- Latency measurements
- AI inference cost
- Infrastructure cost
- Human review cost
- Failure and fallback rates
- Discovery-quality impact
- Seller workflow impact
- Buyer experience impact
- Real-Time Discovery publication latency
- Evidence that lower-cost alternatives satisfy required thresholds

**Decision Needed By:**

The basic cost-measurement, model-routing, and capability-interface
strategy should be established before Alpha implementation creates
unnecessary dependencies on specific expensive models or providers.

Exact model selections and routing thresholds may evolve continuously as
models, costs, workloads, and PinkCurve requirements change.

**Decision Owner:**

AI Platform / Engineering / Product / Operations

**Affected Chapters:**

- 03-product-architecture.md
- 04-offering-knowledge.md
- 05-creative-studio.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 09-seller-intelligence.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md

**Related Open Decisions:**

- TD-002: Embedding Strategy
- TD-004: AI and Machine Learning Infrastructure
- PD-007: Seller and Offering Approval Model
- PD-011: Real-Time Discovery Model

**Final Decision:**

TBD — PinkCurve will optimize AI and computational cost through
task-appropriate method selection, precomputation, reuse, routing, and
progressive escalation while preserving required quality, safety, trust,
reliability, and latency.

**Decision Rationale:**

PinkCurve's economic scalability depends not only on what AI can do but
on how efficiently AI is used.

High-volume operations should not repeatedly invoke expensive models
when equivalent or sufficient results can be produced through
precomputation, retrieval, deterministic processing, smaller models, or
other lower-cost methods.

Establishing these boundaries early reduces operating cost and avoids
architectural dependence on unnecessarily expensive inference while
preserving the ability to use more capable models where they create
meaningful additional value.

**Validation Result:**

TBD

---

# Product Decisions

## PD-001: Offering Knowledge Completeness and Discovery Readiness

**Status:** Open

**Question:**

How should PinkCurve determine whether Offering Knowledge is sufficiently
complete, useful, reliable, and relevant to support Meaningful Discovery,
and how should that determination be implemented before Alpha?

**Why This Matters:**

Offering Knowledge is foundational to PinkCurve.

The Discovery Engine, Adaptive Metadata Navigation, AI matching,
Creative Studio, Learning Engine, Seller Intelligence, and trust
processes depend on having sufficient high-quality knowledge about
each Offering.

Completeness must therefore measure more than whether database fields
contain values.

A technically populated Offering may still contain incomplete,
low-quality, irrelevant, misleading, or unusable information.

PinkCurve must distinguish between:

- Field presence
- Information completeness
- Information quality
- Offering-type requirements
- Trust and verification requirements
- Discovery readiness

**Key Principle:**

> The Offering Knowledge Completeness Score measures whether PinkCurve
> has sufficient useful, reliable, and relevant knowledge about an
> Offering to understand it and support Meaningful Discovery.

The score should not simply represent the percentage of populated
database fields.

**Potential Evaluation Dimensions:**

- Offering identity
- Category and classification
- Description and purpose
- Features or characteristics
- Buyer benefits
- Target audience
- Price or cost information where applicable
- Location where applicable
- Timing and validity period where applicable
- Freshness where applicable
- Current availability or availability status where applicable
- Quantity or capacity where relevant
- Expiration conditions where applicable
- Images and visual assets
- Destination URL
- Seller information
- Trust and verification information
- Discovery metadata
- Offering-type-specific information

**Discovery Readiness:**

Completeness Score and Discovery Readiness should be treated as related
but potentially separate concepts.

An Offering may have a high Completeness Score but still be blocked from
discovery because of a critical issue such as:

- Seller verification incomplete
- Offering verification incomplete
- Invalid destination URL
- Required information missing
- Fraud or trust concern
- Policy violation
- Critical Offering-type requirement missing

Therefore PinkCurve may represent Offering readiness as:

Completeness Score + Blocking Conditions → Discovery Readiness

Discovery Readiness requirements should depend on the Offering type,
lifecycle, and Discovery context.

PinkCurve should not require every Offering to satisfy every possible
Offering Knowledge dimension. Instead, each Offering should satisfy the
information, trust, validity, and operational requirements necessary for
its particular form of Discovery.

For time-sensitive and Real-Time Offerings, Discovery Readiness must also
reflect whether the Offering is still timely, valid, available, and
appropriate to present to a Buyer.

Additional blocking conditions may include:

- Discovery period has not yet started
- Discovery period has expired
- Seller has ended Discovery early
- Offering is no longer available
- Required location information is missing or invalid
- Required time or validity information is missing or invalid
- Required availability information is missing or stale
- Quantity or capacity has been exhausted where applicable
- PinkCurve has suspended the Offering because of trust, policy, safety,
  or operational concerns

A Real-Time Offering may therefore transition from Discovery Ready to
Not Discovery Ready without any change to its underlying descriptive
Completeness Score.

Freshness, validity, availability, and lifecycle state should be evaluated
as operational Discovery Readiness conditions rather than being treated
only as static completeness attributes.

---

## PD-002: Multiple Offering Knowledge Versions

**Status:** Decided

**Question:**

Should PinkCurve support multiple simultaneously active
Offering Knowledge versions for the same Offering?

**Final Decision:**

PinkCurve SHALL NOT support multiple simultaneously
approved Offering Knowledge versions for MVP.

Offering Knowledge SHALL follow the established lifecycle:

Draft → Review → Approved

Modification of approved Offering Knowledge SHALL return
the existing Offering Knowledge entity to Draft.

The modified Offering Knowledge SHALL require resubmission
and approval before becoming eligible for Discovery.

The existing Offering identity SHALL be preserved.

PinkCurve SHALL NOT maintain separate approved Offering
Knowledge versions solely for audit or rollback purposes.

Applicable audit and approval records SHALL remain
subject to PinkCurve governance requirements.

**Decision Owner:**

Product / Engineering

**Decision Rationale:**

A single authoritative Offering Knowledge record reduces
implementation complexity, Seller confusion, Discovery
inconsistency, and analytical attribution complexity.

Multiple active versions may be reconsidered through a
future formal decision if actual operating evidence
demonstrates sufficient Buyer or Seller value.

**Affected Chapters:**

- 03-product-architecture.md
- 04-offering-knowledge.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 11-data-architecture.md

**Validation Result:** TBD

---

## PD-003: Seller Free Allowances and Free Service Boundaries

**Status:** Open

**Question:**

What free allowances and free Service boundaries should
PinkCurve establish to provide meaningful Seller value
while maintaining sustainable operating economics?

**Established Policy:**

PinkCurve SHALL NOT require a mandatory Seller subscription
or free-to-paid subscription tier upgrade during MVP.

Human Buyer Discovery Services may provide applicable
Service-specific free USD allowances under the approved
commercial policies defined in Chapter 13.

Creative Preparation Services SHALL be available without
production charges.

Activation of the paid Creative Studio production
feature SHALL be free and SHALL NOT create a
subscription obligation.

Paid Creative Production Services SHALL require
applicable Seller Owner financial authorization,
production price acceptance, authoritative production
charge recording, and a valid Creative Services
entitlement.

Immediate payment SHALL NOT be required.

Applicable production charges SHALL be included
in the consolidated monthly Seller invoice.

Subsequent modifications within the purchased
Creative Services entitlement SHALL NOT generate
additional production charges.

Seller Intelligence SHALL initially be available without
additional charges.

Post-MVP authorized AI-agent Discovery SHALL follow its
independent commercial participation, shared count-based
usage allowance, and complimentary usage policies.

**Work Required:**

- Determine sustainable Service-specific free USD allowances.
- Evaluate Seller adoption and actual Seller value.
- Measure AI, infrastructure, and operational costs.
- Evaluate free Creative Preparation Services usage.
- Define appropriate abuse-prevention controls.
- Evaluate Seller Intelligence operating costs.
- Validate Seller understanding of free and paid Services.
- Evaluate conversion from free Discovery usage to paid usage.
- Establish appropriate Seller notifications and controls.

Real-Time Discovery commercial pricing and applicable
financial allowances remain subject to PD-012.

**Evidence Required:**

- Actual Seller usage.
- Seller feedback.
- Qualified Discovery activity.
- Seller value evidence.
- Service-level operating costs.
- Abuse and fraud observations.
- Free-to-paid usage conversion.

**Decision Needed By:**

Before activation of the applicable paid Seller Services.

**Decision Owner:**

Product / Business / Operations

**Affected Chapters:**

- 05-creative-studio.md
- 09-seller-intelligence.md
- 13-business-model.md
- 14-success-metrics.md
- 22-pricing-strategy.md

**Final Decision:**

The established commercial model is defined in Chapter 13.

Specific free allowance amounts and applicable operational
limits remain open pending evidence and commercial approval.

**Decision Rationale:**

Sellers should be able to experience PinkCurve value without
being required to purchase a subscription.

Free allowances and free Services must nevertheless remain
economically sustainable.

**Validation Result:** TBD

---

## PD-004: Pre-Registration Buyer Discovery Experience

**Status:** Decided

**Question:** What should prospective Buyers be able to experience before registering for PinkCurve?

**Why This Matters:**

A new Buyer may want to understand PinkCurve's value before creating an account.

At the same time, the full discovery experience benefits from Buyer identity, preferences, continuity, trust, and learning.

**Final Direction:**

Buyer registration is required before a Buyer may participate in PinkCurve Discovery during MVP.

PinkCurve may provide public informational or demonstration content before registration, but this does not constitute participation in the Buyer Discovery experience.

**Work Required:**

- Design desktop preview experience
- Design mobile preview experience
- Determine what discovery capabilities are available
- Define transition to registration
- Test registration conversion
- Test whether preview communicates PinkCurve's value

**Evidence Required:**

- Alpha usability testing
- Preview-to-registration conversion
- Buyer feedback
- Registration abandonment

**Decision Needed By:**

Before Alpha public-facing Buyer experience.

**Decision Owner:**

Product / Buyer Experience

**Affected Chapters:**

- 06-discovery-engine.md
- 12-security-privacy-and-trust.md
- 15-product-roadmap.md
- 20-buyer-experience.md

**Final Decision:**

Buyer registration is required before participation in PinkCurve Discovery during MVP.

Public informational or demonstration content may be available before registration, but it does not constitute participation in the Buyer Discovery experience.

**Decision Rationale:**

Requiring registration establishes a known Buyer identity before Discovery participation and supports Buyer continuity, personalization, trust, learning, fraud prevention, and abuse prevention.

Public informational or demonstration content may still communicate PinkCurve's value without allowing unregistered participation in Discovery.

**Validation Result:** TBD

---

## PD-005: Buyer Registration Model

**Status:** Tentative

**Question:** What information should PinkCurve require when a Buyer registers, and how should the Buyer Discovery Profile develop after registration?

**Why This Matters:**

Buyer registration affects:

- Meaningful Discovery
- Buyer Discovery Profile
- Personalization
- Brand Recognition
- Trust
- Fraud prevention
- Bot and abuse prevention
- Privacy
- Learning Engine
- Buyer continuity across sessions
- Buyer Experience

PinkCurve currently expects Buyer registration to become an important part of the discovery experience.

However, registration should not unnecessarily burden Buyers or require information before its value has been demonstrated.

**Options:**

- Minimal registration
- Registration with basic discovery interests
- Progressive profiling after registration
- Combination of minimal registration followed by progressive profiling

**Tentative Direction:**

Require Buyer registration for the full PinkCurve discovery experience while keeping initial registration simple.

Buyer registration is required before participation in PinkCurve Discovery during MVP.

Public informational or demonstration content may be available before registration, but it does not constitute participation in the Buyer Discovery experience.

Build the Buyer Discovery Profile progressively through:

- Buyer-provided information
- Buyer-selected interests
- Adaptive Metadata Navigation
- Explicit preferences
- Permitted discovery interactions
- Buyer feedback

Buyers should be able to view, modify, or reset appropriate discovery preferences.

**Established Registration Requirements:**

- Only Human Buyers may register as Buyers.
- Buyer registration is required before Discovery participation.
- Buyer registration SHALL include phone number verification
  using a One-Time Password (OTP).
- Initial registration should minimize unnecessary information
  collection and Buyer friction.
- Buyer Intelligence should develop progressively through
  permitted Buyer information, preferences, Discovery
  interactions, and feedback.
- External AI agents SHALL NOT register as Buyers.
- Post-MVP authorized AI-agent access SHALL require separate
  PinkCurve provider approval and explicit Buyer-specific
  delegation.

Detailed registration information requirements, authentication
implementation, privacy controls, and progressive Buyer
Intelligence development remain subject to further design
and validation.

**Work Required:**

- Define minimum required Buyer registration information
- Define optional Buyer profile information
- Define initial discovery-interest collection
- Define progressive profiling strategy
- Define privacy and consent requirements
- Define Buyer verification requirements
- Define pre-registration public informational or demonstration experience
- Design registration UX
- Design Buyer Discovery Profile controls
- Determine what information the Discovery Engine may use
- Determine what information the Learning Engine may use
- Determine what information may support Brand Recognition
- Determine what Buyers can view, change, remove, or reset
- Test registration friction during Alpha
- Test whether additional profile information materially improves discovery

**Evidence Required:**

- Alpha usability testing
- Registration completion rate
- Registration abandonment rate
- Buyer feedback
- Buyer return rate
- Discovery-quality comparison
- AMN effectiveness
- Trust and abuse observations
- Effect of progressive profile information on Meaningful Discovery

**Decision Needed By:**

Initial registration requirements must be decided before Alpha Buyer registration implementation.

The broader progressive profiling model may continue to evolve during Alpha and Beta.

**Decision Owner:**

Product

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 20-buyer-experience.md

**Implementation Impact:**

- Buyer database schema
- Buyer registration UI
- Authentication and verification
- Buyer Discovery Profile
- Discovery Engine
- Adaptive Metadata Navigation
- Discovery Events
- Learning Engine
- Brand Recognition
- Privacy and consent controls
- Trust and fraud systems

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## PD-006: Adaptive Metadata Navigation Initial Design

**Status:** Open

**Question:** What should the first Alpha implementation of Adaptive Metadata Navigation (AMN) include?

**Why This Matters:**

AMN is a central part of PinkCurve's approach to helping Buyers navigate large numbers of Offerings without becoming overwhelmed.

The first implementation must be useful enough to test the fundamental hypothesis without becoming unnecessarily complex.

**Established AMN Design Principles:**

Adaptive Metadata Navigation (AMN) SHALL support
PinkCurve's visual-first Discovery experience.

AMN SHALL NOT require Buyers to follow a predetermined
category hierarchy or fixed navigation path.

Buyers SHALL be able to select one or multiple applicable
metadata values to guide their Discovery.

Buyers SHALL be able to add, remove, or modify selected
metadata values as their Discovery Journey progresses.

PinkCurve should adapt available metadata choices according
to the applicable Discovery context and Buyer selections.

Discovery results SHALL remain visual Discovery Media,
including images, posters, and videos.

Metadata choices support navigation and Discovery refinement
rather than replacing visual Discovery Media.

The detailed AMN interaction design, metadata selection
logic, presentation, ranking behavior, and implementation
requirements remain subject to prototyping and Buyer
validation.

**Work Required:**

- Define metadata sources
- Define adaptive metadata selection, combination, removal,
  and refinement behavior without requiring a predetermined
  hierarchical navigation path.
- Define AI role in generating navigation choices
- Define Buyer control
- Define interaction design
- Define how AMN supports PinkCurve's visual-first discovery experience
- Define mobile presentation
- Define Discovery Events generated by AMN
- Define fallback behavior
- Prototype with representative Offering datasets

**Evidence Required:**

- Buyer usability testing
- Navigation completion
- Time to worthwhile Offering
- Buyer confusion or abandonment
- Discovery-quality improvement
- Comparison with conventional filters/search where useful

**Decision Needed By:**

Before Alpha Discovery Experience implementation.

**Decision Owner:**

Product / Discovery / AI

**Affected Chapters:**

- 04-offering-knowledge.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 20-buyer-experience.md

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## PD-007: Seller and Offering Approval Model

**Status:** Open

**Question:**

What approval, reapproval, monitoring, and risk-proportional review process
should PinkCurve use for Sellers and Offerings?

**Why This Matters:**

Buyer trust depends heavily on preventing fake Sellers, fraudulent
Offerings, misleading destinations, unsafe or deceptive content, and
deteriorating Seller quality.

Approval should not be considered permanent.

At the same time, requiring the same approval process for every Seller
action or Offering submission could create unnecessary operational cost
and make time-sensitive Discovery impractical.

This is particularly important for Real-Time Discovery, where an
Offering may remain useful for only a few hours.

PinkCurve therefore needs an approval model that preserves required
trust and safety while adjusting review effort according to risk,
uncertainty, Seller history, and material change.

**Core Principle:**

> Approval rigor should be proportional to risk, uncertainty, and
> material change—not simply whether a submission is new.

Risk-proportional approval does not mean lowering PinkCurve's trust
standards.

It means using the appropriate verification and review process for the
risk presented by the Seller, Offering, change, and context.

**Seller and Offering Approval Separation:**

Seller approval and Offering approval are separate trust decisions.

Approval of a Seller does not automatically approve every Offering
submitted by that Seller.

However, verified Seller identity, history, behavior, previous approval
results, and risk profile may become inputs to the review process for
subsequent Offerings.

**Initial Seller Approval:**

A new Seller should receive appropriate verification and approval before
participating in Discovery.

The approval process should evaluate factors such as:

- Seller identity
- Seller legitimacy
- Required business information
- Ownership and authorized actors
- Destination legitimacy
- Relevant policy requirements
- Fraud indicators
- Risk indicators
- Other verification requirements defined by PinkCurve

Higher-risk or uncertain cases should receive additional review.

**Initial Offering Approval:**

A new Offering should be evaluated before participating in Discovery.

The review should determine, where applicable:

- Whether the Offering complies with PinkCurve policy
- Whether required Offering Knowledge is present
- Whether Seller-provided claims are sufficiently supported
- Whether media is appropriate and consistent with the Offering
- Whether destination information is legitimate
- Whether location information is credible
- Whether time and availability information is internally consistent
- Whether the Offering presents fraud, safety, trust, or regulatory risk
- Whether additional human review is required

**Established Content Approval Lifecycle:**

Offering Knowledge and Discovery Media SHALL follow
the established lifecycle:

Draft → Review → Approved

Modification of approved Offering Knowledge or Discovery
Media SHALL return the applicable entity to Draft and
require resubmission and approval.

The applicable entity identity SHALL be preserved.

Risk-proportional review may determine the depth,
method, and processing time of the approval process,
but SHALL NOT bypass mandatory approval requirements.

Creative Production Services authorization, production
charges, or Creative Services entitlements SHALL NOT
constitute content approval or guarantee Discovery
eligibility.

**Material Change Principle:**

PinkCurve should distinguish between routine changes and material
changes.

Examples of potentially material changes may include:

- Destination URL changes
- Seller identity changes
- Seller ownership changes
- Significant Offering-category changes
- Location changes
- Material changes to Offering claims
- Changes affecting legal or regulatory treatment
- Changes affecting trust or safety
- Changes to previously verified information

Material changes SHALL receive the applicable required
review, reapproval, and reverification before the changed
content becomes eligible for Discovery.

Routine changes may qualify for a faster review path,
but SHALL remain subject to the established content
approval lifecycle.

Routine changes may qualify for a faster review path when risk remains
low.

**Real-Time Offering Approval:**

Real-Time Discovery requires an approval process capable of operating
within the useful lifetime of the Offering.

For example, a previously verified restaurant publishing a lunch special
for the next several hours may present a different approval problem from
a new Seller submitting its first Offering.

Where appropriate, PinkCurve should consider factors such as:

- Seller verification status
- Seller approval history
- Seller violation history
- Offering category
- Whether the Offering is new or a variation of an approved Offering
- Whether Seller identity changed
- Whether location changed
- Whether destination URL changed
- Whether important factual claims changed
- Whether Seller-provided media is new
- Whether the Offering is unusually high risk
- AI review confidence
- Fraud and anomaly signals

A verified Seller with a strong history submitting a low-risk,
time-sensitive Offering with no material changes to trusted identity,
location, or destination information may qualify for a faster approval
path.

A faster path does not eliminate required checks.

**Risk-Proportional Review:**

PinkCurve should use progressive review where appropriate.

A conceptual review path may be:

```text id="90tjjr"
Deterministic verification and policy checks
        ↓
AI-assisted classification and risk analysis
        ↓
Additional AI analysis when uncertainty requires it
        ↓
Human review when risk, uncertainty, or policy requires it
        ↓
Approval / rejection / suspension
```

Not every submission must pass through every stage.

Review depth should depend on the risk and uncertainty associated with
the specific Seller, Offering, or change.

**Approval Checklists and Audit Evidence:**

PinkCurve should define an explicit approval checklist for each approval,
verification, or reverification service where appropriate.

Examples may include:

- Seller approval
- Offering approval
- Real-Time Offering approval
- Destination URL verification and reverification
- Seller ownership change
- Seller account recovery
- Material Offering change
- Other trust-sensitive approval workflows

Each checklist should define the checks required for that particular
service.

Individual checklist items should identify the required review method,
which may include:

- Deterministic system check
- AI-assisted review
- Human review required
- Human approval required
- Conditional escalation based on risk or uncertainty

A checklist may combine multiple review methods.

For example, AI may perform an initial evaluation while a particular
check still requires explicit human approval before the overall approval
can be completed.

Checklist requirements should be determined by the risk and trust
requirements of the service rather than by a general assumption that
all checks can be automated.

**Checklist Versioning:**

Approval checklists should be versioned.

PinkCurve should be able to determine which checklist and checklist
version governed a particular approval decision.

Changes to approval requirements should create a new checklist version
rather than silently changing the historical meaning of previous
approval records.

**Executed Checklist Record:**

PinkCurve should retain an auditable record of the checklist executed
for an approval decision.

Where applicable, the record should capture:

- Approval or review identifier
- Seller identifier
- Offering identifier where applicable
- Approval service or workflow type
- Checklist identifier
- Checklist version
- Checklist items executed
- Result of each check
- Review method used for each check
- Evidence or evidence references
- AI model or automated capability used where relevant
- Confidence or risk result where relevant
- Human reviewer where required
- Human approver where required
- Escalations
- Exceptions
- Submission timestamp
- Review timestamps
- Final decision
- Decision timestamp
- Reason for rejection, suspension, or escalation where applicable

Sensitive information should be retained and accessed according to
PinkCurve privacy, security, retention, and access-control requirements.

**Audit Principle:**

> PinkCurve should be able to reconstruct how a trust-sensitive approval
> decision was made.

The audit record should support:

- Fraud investigation
- Scam investigation
- Security incidents
- Buyer complaints
- Seller disputes and appeals
- Internal quality review
- Approval-process improvement
- AI evaluation
- Human-review evaluation
- Compliance and legal review where required

**Approval Completion:**

An approval should not be considered complete until all mandatory
checklist requirements for the applicable checklist version have been
satisfied.

A required human-approval item must not be bypassed merely because AI
produces a high-confidence result.

Similarly, a failed or uncertain automated check should follow the
escalation rules defined by the checklist rather than being silently
ignored.

**Checklist Evolution:**

Approval checklists should improve as PinkCurve learns from:

- Fraud attempts
- Scams
- Security incidents
- False positives
- False negatives
- Buyer reports
- Seller disputes
- Human reviewer findings
- AI evaluation results
- Operational experience
- Changes in PinkCurve policy
- Changes in legal or regulatory requirements

When a new fraud or scam pattern is discovered, PinkCurve should
evaluate whether the relevant approval checklist, monitoring controls,
or both should be updated.

**Human Review:**

Human review remains an important PinkCurve trust control.

Human reviewers should focus especially on:

- Uncertain cases
- Higher-risk Sellers or Offerings
- Material changes
- Conflicting evidence
- Suspected fraud
- Policy ambiguity
- Appeals
- Cases where automated systems cannot reach sufficient confidence

The objective of AI-assisted review is not necessarily to eliminate
human review.

The objective is to allow human attention to be concentrated where it
provides the greatest trust and risk-reduction value.

**Destination URL Integrity:**

PinkCurve should define and enforce destination controls including:

- Destination legitimacy
- URL integrity
- Redirect behavior
- Enforcement of the established destination URL
  requirement permitting zero or one redirect.
- Change detection
- Reverification after material URL changes
- Detection of suspicious redirect behavior
- Phishing and malicious destination detection
- Mobile destination quality requirements where applicable

A previously approved Offering should not remain trusted automatically
after its destination materially changes.

**Continuous Monitoring:**

Approval is not permanent.

PinkCurve should continuously monitor and risk-assess Sellers,
Offerings, and destination URLs where appropriate.

Monitoring should look for conditions such as:

- Seller fraud
- Compromised Seller accounts
- Malicious redirects
- Destination changes after approval
- Previously legitimate destinations becoming malicious
- Phishing
- Offering-policy violations
- Suspicious Seller behavior
- Repeated Buyer complaints
- Material Offering changes
- Other trust or abuse signals

Detected risk may trigger:

- Additional verification
- Reapproval
- Temporary suspension
- Offering removal
- Seller restriction
- Human review
- Other appropriate protective action

**Reverification Triggers:**

PinkCurve should define explicit triggers for Seller and Offering
reverification.

Potential triggers include:

- Seller identity changes
- Ownership changes
- Destination URL changes
- Material Offering changes
- Significant location changes
- Suspicious behavior
- Fraud signals
- Security incidents
- Buyer reports
- Policy changes
- Extended inactivity where appropriate
- Changes in legal or regulatory requirements

**Approval Latency:**

Approval latency is a product and operational requirement, not only an
internal operations metric.

PinkCurve should measure:

```text id="ld9j0y"
Approval latency =
publication approval time - submission time
```

Acceptable latency may differ by Offering type and risk.

Real-Time Offerings require especially careful latency measurement
because excessive approval time may eliminate the value of the Offering
before Discovery begins.

**Approval Cost:**

PinkCurve should measure the complete cost of approval.

A conceptual measure is:

```text id="s12b30"
Approval Cost per Published Offering =
AI processing cost
+ human review cost
+ attributable verification and operational cost
```

Approval cost should be measured separately for different review paths
so PinkCurve can determine whether risk-proportional review reduces cost
without weakening trust.

**Work Required:**

- Define Seller approval checklist
- Define Offering approval checklist
- Define Real-Time Offering approval requirements
- Define routine versus material changes
- Define risk classification
- Define fast-path eligibility
- Define destination URL legitimacy, integrity, redirect,
  change-detection, and reverification checks
- Define mobile destination quality requirements
- Define AI-assisted review
- Define AI review confidence thresholds
- Define risk-proportional human review and approval responsibilities
- Define human escalation criteria
- Define reverification triggers
- Define continuous monitoring and risk-based reapproval triggers for
  Sellers, Offerings, and destination URLs
- Define approval latency requirements
- Define approval-cost measurement
- Define suspension and appeal process
- Define approval-service-specific checklists
- Define checklist versioning and change control
- Define executed-checklist audit records and retention

**Evidence Required:**

- Alpha approval workload
- Approval latency
- Approval cost per published Offering
- AI processing cost
- Human review rate
- Human review time
- Fast-path approval rate
- Escalation rate
- False-positive rate
- False-negative findings where measurable
- Fraud detection results
- Buyer reports
- Seller support cases
- Real-Time Offering expiration before or shortly after approval
- Trust incidents associated with different approval paths

**Decision Needed By:**

Initial approval requirements must be established before external Sellers
enter Alpha.

The minimum Real-Time Offering approval path must be established before
Real-Time Discovery is tested with external Sellers.

Approval thresholds and escalation rules may be refined during Alpha and
Beta using operational evidence.

**Decision Owner:**

Trust / Product / Operations / AI Platform

**Affected Chapters:**

- 04-offering-knowledge.md
- 05-creative-studio.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 09-seller-intelligence.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 14-success-metrics.md
- 15-product-roadmap.md
- Seller Experience documentation

**Related Open Decisions:**

- TD-005: AI Inference and Model Cost Strategy
- PD-001: Offering Knowledge Completeness and Discovery Readiness
- PD-009: Adult-Only and Age-Restricted Offering Policy
- PD-011: Real-Time Discovery Model
- PD-012: Real-Time Discovery Pricing Model

**Final Decision:**

TBD — PinkCurve will use risk-proportional Seller and Offering approval
with continuous monitoring, while specific approval thresholds,
fast-path eligibility rules, and escalation criteria remain to be
validated.

**Decision Rationale:**

PinkCurve requires strong Seller and Offering trust controls, but
applying maximum review effort to every submission would create
unnecessary cost and may make time-sensitive Discovery impractical.

Risk-proportional approval allows PinkCurve to preserve required trust
standards while concentrating AI and human review resources on material,
uncertain, or higher-risk cases.

This approach is particularly important for Real-Time Discovery, where
approval must be sufficiently fast for the Offering to remain useful.

**Validation Result:**

TBD

---

## PD-008: Buyer Minimum Age and Teen Experience

**Status:** Tentative

**Question:**

What minimum age should PinkCurve require for Buyer accounts,
and what additional protections should apply to Buyers under 18?

**Tentative Direction:**

PinkCurve Buyer accounts should initially require Buyers to be
at least 13 years old.

Buyers under 13 should not be permitted to create PinkCurve accounts
during Alpha, Beta, or initial U.S. production.

Buyers ages 13–17 should be treated as Teen Buyers and may require
additional privacy, safety, personalization, data-use, and discovery
protections.

**Why This Matters:**

PinkCurve collects information used for Meaningful Discovery,
including Buyer identity, Buyer Discovery Profiles, interests,
Discovery Events, preferences, and potentially location and device
information.

Age therefore affects:

- Privacy
- Registration
- Consent
- Buyer Discovery Profiles
- Personalization
- Location use
- Discovery Events
- Advertising and Brand Recognition
- Data retention
- Safety
- Trust
- Legal compliance

**Work Required:**

- Confirm applicable U.S. federal requirements
- Confirm applicable state requirements
- Define minimum account age
- Define Teen Buyer protections
- Define neutral age-screening method
- Determine what age information must be stored
- Minimize retention of date-of-birth information
- Define permitted Teen Buyer profile information
- Define Teen Buyer personalization rules
- Define location-data rules
- Define Brand Recognition rules for Teen Buyers
- Define Seller interaction restrictions where appropriate
- Define handling when PinkCurve learns a Buyer is under 13
- Design registration UX
- Obtain appropriate legal review
- Implement and test before Alpha

**Evidence Required:**

- Legal/compliance review
- Registration UX testing
- Age-screen testing
- Privacy review
- Security review
- Teen Buyer protection testing

**Decision Needed By:**

Final policy, registration rules, and required protections must be
decided, implemented, and tested before external Alpha Buyer
registration begins.

**Decision Owner:**

Product / Legal / Security / Trust

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 15-product-roadmap.md
- 20-buyer-experience.md

**Related Open Decisions:**

- PD-005: Buyer Registration Model
- CL-001: U.S. Privacy and Regulatory Compliance
- CL-002: Cookie, Tracking, and Consent Approach

**Final Decision:**

TBD

**Decision Rationale:**

TBD

**Validation Result:**

TBD

---

## PD-009: Adult-Only and Age-Restricted Offering Policy

**Status:** Tentative

**Question:**

Should PinkCurve permit adult-only, age-restricted, or other
Offerings that require Buyer age verification?

**Tentative Direction:**

PinkCurve will not accept adult-only or age-restricted Offerings
for the foreseeable future.

PinkCurve is intended to be a general-audience Discovery Platform
focused on Meaningful Discovery.

PinkCurve does not need adult-only or age-restricted Offerings to
fulfill this mission.

Excluding these Offerings reduces unnecessary legal, safety,
privacy, trust, age-verification, Seller-approval, and operational
risks while creating a more broadly appropriate discovery
environment for Buyers.

**Core Principle:**

> A legitimate Seller does not automatically make every Offering
> from that Seller eligible for PinkCurve.

Seller approval and Offering approval are separate decisions.

**Initial Excluded Categories:**

The policy should evaluate and define categories including:

- Adult-oriented and sexually explicit Offerings
- Alcohol
- Tobacco and nicotine products
- Cannabis and controlled substances
- Gambling-related Offerings
- Weapons and other highly regulated products
- Products or services legally requiring minimum-age verification
- Other Offerings presenting comparable age-related regulatory risk

The precise prohibited-category definitions must receive appropriate
legal and compliance review.

**Offering Approval Requirement:**

Every Offering submitted to PinkCurve should be evaluated against
the prohibited and restricted Offering policy before publication.

AI may perform initial classification and risk screening.

Uncertain or potentially restricted Offerings should be escalated
for human review.

**Ongoing Monitoring:**

Approval is not permanent.

PinkCurve should continuously monitor and risk-assess approved Offerings
and Seller destinations, with reevaluation triggered when appropriate, to identify:

- Offering changes
- Category changes
- Misclassification
- Seller destination changes
- Attempts to bypass Offering restrictions
- New legal or regulatory concerns

An Offering that becomes inconsistent with PinkCurve policy should
be suspended or removed pending review.

**Decision Needed By:**

The prohibited Offering policy, classification rules, approval
workflow, and enforcement procedures must be finalized,
implemented, and tested before external Alpha.

**Long-Term Direction:**

PinkCurve intends to exclude adult-only and age-restricted
Offerings for the foreseeable future.

Any future proposal to permit such Offerings should require a new
formal Open Decision, legal review, risk assessment, technical
assessment, and explicit approval before the existing policy is
changed.

**Decision Owner:**

Product / Trust / Legal / Seller Operations

**Related Open Decisions:**

- PD-008: Buyer Minimum Age and Teen Experience
- CL-001: U.S. Privacy and Regulatory Compliance

**Final Decision:**

TBD — pending legal/compliance review before Alpha

**Decision Rationale:**

Protect Buyers and PinkCurve from unnecessary age-related,
regulatory, privacy, trust, and operational risks while keeping
the platform focused on its core mission of Meaningful Discovery.

**Validation Result:**

TBD

---

## PD-010: Delegated Buyer Agent Access

**Status:** Tentative

**Approved Architectural Constraint:** AG-018 — Structured AI-Agent
Discovery API (Decided; Post-MVP).

**Question:**

Should PinkCurve eventually allow an AI agent or other automated system
to participate in Discovery on behalf of an authorized Buyer, and if so,
under what identity, authorization, security, discovery, learning, and
commercial rules?

**Why This Matters:**

PinkCurve's MVP requires Buyer registration before participation in
Discovery.

This remains the correct MVP direction.

However, AI agents may increasingly act on behalf of people by helping
them discover products, services, events, opportunities, and other
useful resources.

PinkCurve should therefore distinguish legitimate delegated Buyer agents
from unauthorized automated traffic rather than treating all automated
access as equivalent.

The architectural distinction may become important even if delegated
Buyer agents are not permitted during MVP.

**Actor Distinction:**

PinkCurve should distinguish among at least:

- Registered Human Buyer
- Unauthorized bot or automated traffic
- Crawler or indexer governed by PinkCurve policy
- Authorized Delegated Buyer Agent
- Seller Agent
- PinkCurve Internal Agent

These actors may require different identities, permissions, capabilities,
rate limits, trust controls, data-access boundaries, and Discovery
policies.

**Tentative Direction:**

Registered Human Buyers remain the only Buyer actors permitted to
participate directly in PinkCurve Discovery during MVP.

Unauthorized bots and automated traffic should remain blocked or
restricted according to PinkCurve security and abuse-prevention policy.

Crawler and indexer access, if permitted, should be explicitly governed
by PinkCurve policy.

Authorized Delegated Buyer Agents are outside MVP scope.

PinkCurve has approved post-MVP support for authorized external AI agents through secure, structured Discovery APIs under AG-018.

The detailed implementation, rollout timing, and remaining operational requirements will be determined during post-MVP planning and System Design.

PinkCurve should preserve architectural boundaries that allow this
future capability to be evaluated without requiring fundamental redesign
of Buyer identity, authorization, Discovery Events, Offering Knowledge,
Learning Engine signals, or Seller value measurement.

An authorized Delegated Buyer Agent should not automatically receive all
capabilities available to the human Buyer it represents.

Agent permissions should be explicitly defined and limited.

PinkCurve Discovery should remain focused on helping Buyers discover
worthwhile Offerings.

Allowing delegated agents in the future would not by itself change
PinkCurve into an autonomous purchasing or transaction platform.

**Approved Architectural Decision:**

The authoritative architectural decision for
post-MVP authorized external AI-agent Discovery
is established in
[AG-018: Structured AI-Agent Discovery API](#ag-018-structured-ai-agent-discovery-api).

AG-018 establishes:

- Secure, authenticated, structured Discovery APIs.
- Two-level AI-agent authorization.
- Buyer-specific authorization and revocation.
- Structured Discovery request requirements.
- Two-stage metadata and visual-media retrieval.
- Proactive Discovery within valid Buyer authorization.
- Security, privacy, and data-access boundaries.
- Actor-specific Discovery attribution.

AG-018 remains outside MVP implementation scope.

Applicable commercial and operational policies
are established in AG-010 through AG-017.

**Established AI-Agent Discovery Policies:**

Post-MVP authorized AI-agent Discovery SHALL comply with
the approved measurement, commercial, and operational
policies defined in Chapters 6, 7, and 13.

Seller participation SHALL require explicit opt-in and
applicable Seller Owner financial authorization.

Seller authorization SHALL remain independent of
PinkCurve provider approval and Buyer-specific
agent authorization.

Qualified AI-agent visual access SHALL remain
distinguishable from verified Human Buyer exposure.

The applicable AI-agent commercial measurement units are:

- Offering Discovery: Qualified Offering Impressions (QOIs).
- Brand Recognition: Qualified Brand Impressions (QBIs).
- Real-Time Discovery: Qualified Real-Time Impressions (QRIs),
  subject to commercial approval under PD-012.

Authorized AI-agent Qualified Offering Visits (QOVs)
and Real-Time Discovery destination visits SHALL be
measured for statistical and analytical purposes only.

Metadata-only retrieval, unauthorized activity, technical
duplicates, and unverified cached media presentation
SHALL NOT generate Seller charges.

Authorized AI-agent Discovery SHALL use the approved
shared Seller-wide count-based usage allowance,
Service-specific pricing, and uniform AI-agent discount.

Regular and complimentary qualified usage SHALL remain
separately identifiable.

Complimentary usage SHALL NOT consume additional regular
usage allowance or generate Seller charges.

Human Buyer Discovery and authorized AI-agent Discovery
SHALL remain financially independent.

The detailed commercial policies are established through
AG-010 through AG-017 and Chapter 13.

**Work Required:**

- Define Delegated Buyer Agent identity
- Define Buyer authorization and revocation
- Define agent authentication
- Define agent capabilities and permission boundaries
- Define rate limits and abuse controls
- Define data-access boundaries
- Define privacy and consent requirements
- Define Discovery Event attribution
- Separate agent-mediated signals from direct human Buyer signals
- Determine permitted Learning Engine uses of agent-mediated
  signals while preserving actor-specific attribution.
- Ensure authorized AI-agent activity does not influence
  Creative Studio creative recommendations, creative
  effectiveness evaluation, or learning-driven creative
  improvements.
- Determine what Offering Knowledge agents may access
- Determine Seller visibility into agent-mediated Discovery
- Implement and validate the approved actor-specific
  measurement and commercial policies.
- Validate qualified visual access measurement.
- Validate shared usage allowance accounting, request
  admission, concurrency safety, and complimentary usage.
- Validate applicable Service pricing and the uniform
  AI-agent discount.
- Validate daily estimated charges and monthly financial
  reconciliation.
- Evaluate actor-specific Seller value and Return on
  Discovery (ROD).
- Validate economic sustainability before commercial
  activation.
- Define monitoring, audit, suspension, and incident-response requirements
- Evaluate emerging agent protocols and industry standards before
  implementation

**Evidence Required:**

- Buyer demand for delegated-agent discovery
- Seller acceptance
- Security and fraud assessment
- Privacy assessment
- Agent ecosystem maturity
- Relevant technical standards
- Evidence that delegated-agent access improves Meaningful Discovery
- Operational-cost assessment
- Business-model impact
- Evidence that agent-mediated signals can be interpreted without
  degrading human Buyer learning

**Decision Trigger:**

PinkCurve should formally reconsider Delegated Buyer Agent access when
one or more of the following becomes material:

- Buyers increasingly use personal AI agents for discovery
- Major AI platforms establish practical delegated-agent standards
- Sellers expect discovery platforms to support agent-mediated demand
- Agent-mediated discovery becomes competitively important
- PinkCurve receives meaningful Buyer or Seller demand for such access
- PinkCurve can establish sufficiently strong identity, authorization,
  security, privacy, trust, and abuse controls

**Decision Needed By:**

No final decision is required for MVP.

Architectural boundaries required to avoid expensive future redesign
should be established before Alpha implementation creates dependencies
that assume every Discovery actor must always be a human Buyer.

**Decision Owner:**

Product / AI Platform / Security / Trust

**Affected Chapters:**

- 03-product-architecture.md
- 04-offering-knowledge.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 09-seller-intelligence.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 16-competitive-positioning.md
- 20-buyer-experience.md

**Final Decision:**

PinkCurve has approved Post-MVP support for authorized
external AI agents acting on behalf of registered
Human Buyers.

AG-018 establishes the secure, structured AI-Agent
Discovery API architecture and two-level authorization
requirements.

AG-010 through AG-017 establish the applicable shared
usage allowance, pricing, estimated charges, allowance
adjustment, notification, complimentary usage, and
request admission policies.

Chapters 6, 7, and 13 establish the applicable Discovery,
measurement, usage accounting, and commercial boundaries.

Delegated Buyer Agents remain outside MVP scope.

Detailed technical implementation, commercial parameter
values, operational readiness, economic sustainability,
and rollout timing remain subject to Post-MVP design,
testing, and validation.

Real-Time Discovery commercial pricing and billing
activation remain pending under PD-012.

**Decision Rationale:**

Human-first Discovery provides the clearest and safest MVP environment
for validating PinkCurve's fundamental Meaningful Discovery hypothesis.

At the same time, preserving explicit actor, identity, authorization,
event-attribution, and signal boundaries now reduces the risk of
expensive architectural redesign if delegated Buyer agents become an
important future Discovery channel.

**Validation Result:**

TBD

---

## PD-011: Real-Time Discovery Model

**Status:** Tentative

**Question:**

How should PinkCurve support Real-Time Discovery of worthwhile Offerings
whose value depends strongly on location, availability, freshness, or time?

**Why This Matters:**

Many worthwhile Offerings have a short useful lifetime.

Examples may include:

- Restaurant specials
- New or limited menu items
- Excess food or inventory
- Flash discounts
- Free products or services
- Last-minute appointments
- Local events
- Community giveaways
- Public announcements
- Time-sensitive community resources
- Other temporary or rapidly changing opportunities

These Offerings may lose much or all of their value if Buyers discover
them too late.

The information may exist on Seller websites, social media, signs,
messages, or other fragmented channels, but Buyers often do not know
that the Offering exists and therefore may not know to search for it.

PinkCurve has an opportunity to help close this discovery gap.

**Core Principle:**

> Real-Time Discovery should help relevant Buyers discover worthwhile
> Offerings while those Offerings are still useful.

The objective is not simply to publish information quickly.

The objective is to connect timely, trustworthy Offering information
with appropriate Buyers before the opportunity expires.

**MVP Direction:**

Real-Time Discovery should be included in PinkCurve MVP.

The MVP should test whether PinkCurve can support a simple flow such as:

```text
Something worthwhile becomes available
        ↓
Seller submits the Offering quickly
        ↓
PinkCurve understands and verifies the Offering
        ↓
Discovery media is prepared or accepted
        ↓
Seller approves where required
        ↓
Offering becomes discoverable
        ↓
Relevant Buyers discover it
        ↓
Buyer may take a positive action
        ↓
Offering expires or is ended
```

Real-Time Discovery should not require the same creative complexity as
long-lived Offering discovery.

Speed, truth, locality, relevance, freshness, trust, and cost efficiency
are more important than creative sophistication for short-lived
Offerings.

**Seller Submission Direction:**

PinkCurve SHALL support Seller creation, submission,
editing, and management of Real-Time Discovery Media
through the Seller web browser experience.

Seller mobile application access SHALL remain consistent
with the established Seller access policies.

The Real-Time Discovery submission experience should
minimize Seller effort and unnecessary complexity.

A Seller may provide information such as:

- Photo or approved visual asset
- Short description
- Price or discount where applicable
- Availability or quantity where applicable
- Location
- Valid-from time
- Valid-until or expiration time
- Destination or contact action where applicable

PinkCurve may use Creative Studio capabilities to transform Seller-
provided information into clear visual discovery media.

Creative Preparation Services and Creative Production
Services SHALL remain subject to the established
Creative Studio policies defined in Chapters 5 and 13.

Free Creative Preparation Services SHALL NOT include
paid visual media production.

PinkCurve-produced images and posters SHALL require
explicit activation of the paid Creative Studio
production feature, applicable Seller Owner financial
authorization, production price acceptance,
authoritative production charge recording, and
a valid Creative Services entitlement.

Activation of the production feature SHALL be free.

Immediate payment SHALL NOT be required.

Applicable Creative Production Services charges
SHALL be included in the consolidated monthly
Seller invoice together with applicable
Discovery Services charges.

Seller-provided or externally produced visual Discovery
Media may be submitted without purchasing PinkCurve
Creative Production Services.

PinkCurve-provided video production remains outside
MVP scope.

A possible workflow is:

```text
Seller web browser
    ↓
Photo + essential Offering facts
    ↓
PinkCurve-generated visual presentation
    ↓
Seller approval
    ↓
Verification / approval
    ↓
Publish
    ↓
Real-Time Discovery
    ↓
Automatic expiration or Seller termination
```

**Truth and Presentation Principle:**

> Seller supplies truth. PinkCurve supplies presentation.

PinkCurve should not invent factual characteristics of an Offering merely
to make discovery media more attractive.

For example, PinkCurve should not generate an image depicting a specific
food item, product, condition, quantity, or other factual characteristic
as though it were the actual Offering when the Seller has not supplied
or verified that information.

Where appropriate, PinkCurve may create typography, layout, graphics,
branding, or other presentation elements around verified Seller-
provided content.

An existing Seller poster or other approved media may also be used
directly where appropriate.

**Media Richness Principle:**

> The richness of discovery media should be proportional to the lifetime,
> purpose, and expected value of the Offering.

Short-lived Offerings should generally favor inexpensive, fast visual
presentation.

Longer-lived Offerings may justify richer creative development,
including more sophisticated graphics, storytelling, or video.

Visual-first does not mean video-only.

**Freshness and Lifecycle:**

Freshness should be treated as a first-class property of Real-Time
Offerings.

PinkCurve should be able to understand and enforce, where applicable:

- When an Offering becomes valid
- When it expires
- Whether availability remains current
- Whether the Seller ended it early
- Whether quantity or availability changed
- Whether the Offering should remain discoverable
- Whether stale information must be removed from active Discovery

Real-Time Offerings should automatically stop participating in active
Discovery when their validity period ends.

Sellers should be able to end Discovery earlier when the Offering is no
longer available.

**Discovery Period:**

A Real-Time Offering has a defined Discovery period during which it is
eligible for active distribution to relevant Buyers.

The Discovery period may begin immediately or at a defined future time
and ends when:

- The defined expiration time is reached
- The Seller ends Discovery early
- The Offering is no longer available
- PinkCurve suspends or removes the Offering for trust, policy, or
  operational reasons

The Discovery period is part of the value delivered to the Seller and
may therefore become an input to the Real-Time Discovery pricing model.

However, duration alone should not be assumed to determine price.

Pricing should be evaluated together with qualified Buyer reach,
Seller-controlled budget, targeting or discovery context, PinkCurve
operating cost, and demonstrated Seller value.

### Real-Time Discovery Timing

For MVP, Sellers should submit a Real-Time Offering at least 30 minutes
before the requested Discovery start time.

The 30-minute advance-submission period gives PinkCurve time to perform
required automated checks, AI-assisted review, human review where
required, and other approval processes.

The 30-minute period is an advance-submission requirement and does not
represent a guaranteed approval or publication time.

A Real-Time Offering cannot begin active Discovery until all required
approval requirements have been completed.

A Seller may specify a requested Discovery start time, but the actual
Discovery start time is:

Actual Discovery Start Time =
later of (Requested Discovery Start Time, Approval Time)

For MVP, a Real-Time Offering should have at least three hours of usable
Discovery time after the Actual Discovery Start Time.

PinkCurve should calculate:

Remaining Usable Discovery Period =
Discovery End Time - Actual Discovery Start Time

The Seller should be informed of this timing policy before submission.
By submitting the Real-Time Offering, the Seller accepts the timing
policy. PinkCurve should not require another Seller approval merely
because approval delay changes the Actual Discovery Start Time.

Where the Offering's stated availability permits it, PinkCurve may
automatically adjust the Discovery End Time according to the disclosed
timing policy so that the three-hour minimum usable Discovery period is
preserved.

PinkCurve must not automatically extend Discovery beyond a hard
real-world expiration or availability deadline specified by the Seller.

If a hard expiration or availability deadline leaves fewer than three
hours of usable Discovery time after approval, the Offering is not
eligible for Real-Time Discovery under the MVP three-hour minimum rule.

The Seller submission experience should clearly communicate:

- Submit at least 30 minutes before the requested Discovery start time
- Approval and publication time are not guaranteed
- Discovery cannot begin before required approval is completed
- Approval delay may change the Actual Discovery Start Time
- PinkCurve may automatically adjust the Discovery period according to
  the disclosed timing policy where the Offering's availability permits
- At least three hours of usable Discovery time is required for MVP
- A hard real-world expiration or availability deadline will not be
  automatically extended

The 30-minute advance-submission requirement and three-hour minimum usable
Discovery period are MVP operating assumptions and should be validated
using actual approval latency, Buyer response, Seller experience, and
Real-Time Discovery performance.

**Offering Knowledge Boundary:**

Real-Time discovery media is presentation.

It should not become the authoritative source of Offering truth.

The underlying Offering Knowledge should remain the structured source
for facts such as:

- Seller identity
- Offering identity
- Offering type
- Location
- Price or cost where applicable
- Availability where applicable
- Valid-from time
- Valid-until time
- Destination information
- Media provenance
- Verification status
- Approval status
- Other Offering-type-specific knowledge

This separation allows PinkCurve to change presentation without changing
the underlying truth about the Offering.

**Approval Direction:**

Real-Time Discovery must not eliminate PinkCurve's trust and approval
requirements merely because an Offering is short-lived.

However, applying the same review process to every Offering may make
Real-Time Discovery too slow or too expensive.

PinkCurve should therefore investigate risk-proportional approval.

Potential factors include:

- Seller verification status
- Seller history
- Offering category
- Whether the Offering is new or a variation of an existing Offering
- Whether location changed
- Whether destination URL changed
- Whether the Seller-provided media is new
- Whether important factual claims changed
- AI review confidence
- Fraud or policy risk
- Previous Seller violations

Trusted Sellers publishing low-risk Real-Time Offerings may eventually
qualify for faster approval paths while uncertain or higher-risk
Offerings receive additional AI or human review.

Human review should remain available where risk or uncertainty justifies
it.

**Cost-Efficiency Direction:**

Real-Time Discovery must be economically practical for both PinkCurve
and Sellers.

PinkCurve should use the least expensive computational method that
satisfies required quality, safety, trust, and latency.

Expensive AI models should not automatically be used for every step.

Where appropriate, processing may escalate through:

```text
Deterministic checks
        ↓
Low-cost model or classifier
        ↓
More capable model when needed
        ↓
Human review when necessary
```

Expensive Offering understanding should be computed once where practical
and reused across subsequent Buyer discovery interactions.

Real-Time Discovery should avoid unnecessary LLM use in high-volume
Buyer request paths where retrieval, metadata filtering, embeddings,
ranking models, rules, caching, or other lower-cost methods can satisfy
the requirement.

**Measurement Requirements:**

The MVP should measure at least:

- Seller submission-to-publication time
- Approval latency
- AI approval cost
- Human review time and cost
- Total approval cost per published Real-Time Offering
- Real-Time Offering lifetime
- Qualified Real-Time Impressions (QRIs)
- Qualified Human Buyer reach
- Post-MVP authorized AI-agent qualified visual access
- Buyer interactions
- Qualified positive Buyer actions
- Real-Time Discovery destination visits where applicable
- Time to first meaningful Buyer response
- Seller early termination because availability ended
- Automatic expiration
- Buyer reports
- Trust and fraud incidents
- Seller repeat use
- Seller-perceived value

Qualified Real-Time Impression (QRI) is the established
Real-Time Discovery measurement unit.

Human Buyer and Post-MVP authorized AI-agent QRIs SHALL
remain separately identifiable.

Real-Time Discovery destination visits SHALL be measured
for statistical and analytical purposes only.

Real-Time Discovery destination visits SHALL NOT generate
Qualified Offering Visit (QOV) charges or consume
AI-agent usage allowance.

QRI measurement SHALL NOT independently authorize
Seller charges.

Commercial pricing and billing activation remain subject
to PD-012.

**Work Required:**

- Define Real-Time Offering eligibility
- Define minimum required Offering Knowledge
- Define Real-Time Offering lifecycle
- Define freshness and expiration semantics
- Define efficient Seller web browser submission experience
- Define Creative Studio quick-presentation workflow
- Define Seller approval requirements
- Define risk-proportional PinkCurve approval
- Define automatic expiration
- Define Seller early termination
- Define availability-update behavior
- Define Discovery Engine freshness and locality treatment
- Define Discovery Events
- Define Real-Time Discovery analytics
- Define trust and fraud controls
- Define AI cost controls
- Define operational review workflow
- Define MVP Real-Time Discovery test scenarios
- Define Seller and Buyer success measures

**Evidence Required:**

- Seller ability to submit Real-Time Offerings quickly
- Acceptable submission-to-publication latency
- Acceptable approval cost
- Reliable expiration and freshness handling
- Buyer discovery of Offerings before they lose usefulness
- Buyer response
- Seller-perceived value
- Seller repeat use
- Trust and fraud results
- Operating-cost evidence
- Evidence that Real-Time Discovery contributes to Meaningful Discovery

**Decision Needed By:**

The minimum Real-Time Discovery model must be defined before MVP scope
and implementation are finalized.

Detailed operational processes, approval thresholds, AI model choices,
and commercial pricing may continue to evolve through Alpha, Beta, and
real-world evidence.

**Decision Owner:**

Product / Discovery / Seller Experience / Trust / Operations

**Affected Chapters:**

- 02-design-principles.md
- 03-product-architecture.md
- 04-offering-knowledge.md
- 05-creative-studio.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 09-seller-intelligence.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 16-competitive-positioning.md
- 20-buyer-experience.md
- Seller Experience documentation

**Related Open Decisions:**

- PD-001: Offering Knowledge Completeness and Discovery Readiness
- PD-007: Seller and Offering Approval Model
- BD-001: Standard Discovery Qualified Buyer Action Pricing Validation
- AV-001: Alpha Scope
- AV-002: Alpha Success Criteria
- PD-012: Real-Time Discovery Pricing Model

**Final Decision:**

TBD — Real-Time Discovery is included in MVP direction, while detailed
implementation, approval, measurement, and commercial rules remain to
be validated.

**Decision Rationale:**

Many worthwhile Offerings are useful only within a limited time,
location, or availability window.

Traditional search and fragmented information channels may fail to
connect these Offerings with relevant Buyers before their value
disappears.

Including Real-Time Discovery in MVP allows PinkCurve to test whether
its visual, knowledge-driven, trustworthy discovery model can create
meaningful value in situations where freshness and timing are essential.

**Validation Result:**

TBD

---

## PD-012: Real-Time Discovery Pricing Model

**Status:** Tentative

**Question:**

How should PinkCurve establish and validate commercial pricing for Real-Time Discovery using Qualified Real-Time Impressions (QRIs), while keeping Seller pricing simple, understandable, and economically sustainable?

A **Qualified Real-Time Impression (QRI)** is the established Real-Time Discovery measurement unit, as defined in Chapter 13.

The commercial use of QRIs as billable units, the applicable unit price, and the resulting financial treatment remain open under PD-012.

PinkCurve SHALL NOT charge Sellers for QRIs until the commercial pricing policy has been approved and the applicable Seller Owner financial authorization requirements have been satisfied.

**Tentative Direction:**

**Why This Matters:**

Real-Time Discovery creates a different form of Seller value from
Standard Discovery.

Its purpose is to help relevant Buyers discover a time-sensitive
Offering while the Offering is still useful, available, and actionable.

Real-Time Discovery destination visits and other
applicable Buyer actions should be measured for
statistical and analytical purposes.

Real-Time Discovery destination visits SHALL NOT
constitute independently billable events.

Qualified Real-Time Impression (QRI) remains the
established measurement unit and the intended basis
for evaluating Real-Time Discovery commercial pricing.

PinkCurve therefore needs a pricing model that is simple for Sellers to
understand, reflects measurable value, supports Seller-controlled
spending, and can remain economically sustainable as Real-Time Discovery
usage grows.

The current direction is a unit-based pricing model using Qualified Real-Time Impressions (QRIs), with a consistent unit price across the United States rather than different prices by industry, Offering type, Seller size, or geography.

QRI is the established Real-Time Discovery measurement unit. Whether QRIs become commercially billable, the applicable unit price, and the financial treatment remain subject to validation and approval under PD-012.

Qualified Real-Time Impressions may be measured and reported before commercial billing is enabled. QRI measurement does not itself authorize Seller charges.

PinkCurve should initially evaluate pricing economics using a major
Real-Time Discovery Buyer use case with sufficient potential Buyer demand
to provide meaningful evidence. This provides a practical baseline for
understanding Seller value, PinkCurve operating cost, Buyer response, and
sustainable unit economics before introducing unnecessary pricing
complexity.

The pricing model should allow Sellers to estimate their expected cost
using a simple relationship:

Seller Cost = Billable Real-Time Discovery Units × Unit Price

Where Seller-controlled spending limits are supported, the Seller may
also define a maximum amount PinkCurve is permitted to spend for the
Real-Time Discovery activity.

A nationally consistent unit price does not imply uniform Discovery
distribution. Discovery relevance, ranking, geographic applicability,
freshness, availability, and Buyer context remain responsibilities of the
Discovery Engine and are independent of pricing.

The MVP should collect evidence needed to determine and validate the
appropriate unit definition and unit price, including Buyer response,
Seller value, Seller willingness to pay, operating cost, fraud and invalid
traffic, and repeat Seller usage.

PinkCurve should prefer pricing simplicity unless market evidence later
demonstrates that additional pricing differentiation creates sufficient
Seller or platform value to justify the added complexity.

**Work Required:**

- Validate whether established Qualified Real-Time Impressions (QRIs) should become the commercial billing unit, and determine the conditions under which QRI-based charging may be approved.
- Define qualification, deduplication, fraud, and invalid-traffic rules for that unit.
- Determine an initial unit price for MVP validation.
- Define Seller-controlled spending limits and related notifications.
- Measure Real-Time Discovery operating cost, including approval, AI, infrastructure, and monitoring costs.
- Measure Buyer response and meaningful Buyer actions,
  including Real-Time Discovery destination visits
  where applicable.
- Measure Seller-perceived value, willingness to pay, and repeat Real-Time Discovery usage.
- Validate whether a nationally consistent unit price remains practical across representative Real-Time Discovery use cases.
- Validate whether the pricing model can remain simple for Sellers while supporting sustainable PinkCurve unit economics.

**Evidence Required:**

- Buyer response to representative Real-Time Discovery Offerings
- Qualified positive Buyer actions and Real-Time
  Discovery destination visits where applicable
- Seller-perceived value of Real-Time Discovery
- Seller willingness to pay through actual or simulated pricing tests
- Seller repeat usage and retention
- Seller spending behavior under defined budget limits
- Approval and publication cost per Real-Time Offering
- AI, infrastructure, monitoring, and operational cost attributable to Real-Time Discovery
- Fraud, invalid-traffic, duplicate, and measurement-error rates
- Evidence from representative Real-Time Discovery use cases sufficient to evaluate whether nationally consistent unit pricing remains practical
- Qualified Real-Time Impression (QRI) volume under the established qualification rules
- Cost per qualified QRI, including attributable Real-Time Discovery operating costs
- Revenue potential per QRI under candidate commercial pricing policies, without assuming that QRI billing has been approved

**Decision Needed By:**

Before production Real-Time Discovery charging begins.

Alpha may measure and simulate candidate billing units and pricing without
charging Sellers.

The final MVP pricing decision should use evidence from Alpha and, where
necessary, controlled Beta validation rather than assuming the initial
pricing hypothesis is correct.

**Owner:**

Product / Business Model / Discovery Analytics / Seller Experience / Finance

**Related Open Decisions:**

- PD-007: Seller and Offering Approval Model
- PD-011: Real-Time Discovery Model
- BD-001: Standard Discovery Qualified Buyer Action Pricing Validation
- BD-003: Payment Processing and Seller Billing
- AV-001: Alpha Scope
- AV-002: Alpha Success Criteria
- AV-003: Test Data Strategy
- H-007: Real-Time Discovery Validity

**Final Decision:**

TBD — Qualified Real-Time Impression (QRI) is the established measurement unit for Real-Time Discovery.

PinkCurve's tentative commercial direction is simple, nationally consistent, unit-based pricing using QRIs. Whether QRIs become billable, the applicable unit price, and the associated financial controls remain subject to validation and approval under PD-012.

QRI measurement may operate before commercial billing is enabled. No QRI-derived Seller charges are permitted until the commercial policy is approved and the applicable Seller Owner financial authorization requirements are satisfied.

**Commercial Activation Requirements:**

Real-Time Discovery SHALL NOT generate Billable Events
or Seller charges until:

- The applicable commercial pricing policy is approved.
- Applicable Seller Owner financial authorization
  requirements are satisfied.
- Required measurement and Billing Qualification
  controls are implemented and validated.
- Applicable spending, usage accounting, notification,
  and financial reconciliation controls are operational.

Post-MVP authorized AI-agent Real-Time Discovery SHALL
follow the approved shared usage allowance and uniform
AI-agent discount policies.

Regular qualified AI-agent QRI usage may be accounted
for under the applicable authorized usage allowance
without independently establishing Billing Qualification.

Complimentary AI-agent QRIs SHALL NOT generate Seller
charges or consume additional regular usage allowance.

Real-Time Discovery destination visits SHALL NOT
generate separate Seller charges for either Human
Buyer or authorized AI-agent activity.

**Decision Rationale:**

Real-Time Discovery creates value differently from Standard Discovery,
so PinkCurve should not assume that Qualified Offering Visit billing is
the appropriate primary commercial model.

A simple unit-based model is the current direction because it can make
Seller cost easier to understand, calculate, budget, and control.

Qualified Real-Time Impression (QRI) is already established as the Real-Time Discovery measurement unit. However, PinkCurve does not yet have sufficient market and operating evidence to approve QRI-based commercial billing or determine its unit price.

Those commercial decisions should be based on measured Buyer response, Seller value, willingness to pay, operating cost, fraud and measurement quality, and sustainable unit economics.

Until the commercial policy is approved and applicable Seller Owner financial authorization requirements are satisfied, QRIs may be measured and analyzed but must not generate Seller charges.

**Validation Result:**

TBD

---

# Business Decisions

## BD-001: Offering Discovery QOV Pricing Validation

**Status:** Open

**Question:** What should Sellers pay for Qualified Offering Visits (QOVs) generated through Offering Discovery, and how should PinkCurve validate QOV pricing through actual Seller behavior, willingness to pay, and market evidence?

**Scope:**

This decision applies to Human Buyer Offering Discovery,
where the established billing unit is the Qualified
Offering Visit (QOV).

Human Buyer Qualified Offering Impressions (QOIs)
are measured but are not billable.

Post-MVP authorized AI-agent Offering Discovery follows
the separate QOI-based measurement, usage allowance,
and commercial policies defined in Chapters 7 and 13.

AI-agent QOVs are measured for statistical and analytical
purposes only and SHALL NOT generate Seller charges
or consume AI-agent usage allowance.

BD-001 determines how QOVs should be priced and packaged commercially.
It does not reopen QOV qualification rules or the eligibility of
independently qualified repeat Buyer visits.

Real-Time Discovery may require a different commercial model because the
Seller's objective may be timely qualified awareness or reach before an
Offering expires rather than only a subsequent Buyer action.

Real-Time Discovery pricing is intentionally not decided by BD-001.

Real-Time Discovery uses Qualified Real-Time Impressions
(QRIs) as its established measurement unit.

Real-Time Discovery destination visits are measured
for statistical and analytical purposes only.

Real-Time Discovery commercial pricing and billing
activation remain subject to PD-012.

PinkCurve should not assume that a single billing unit is appropriate for
all forms of Discovery.

Pricing and billing rules must remain separate from Discovery relevance
and ranking. The Discovery Engine should determine what is worthwhile and
relevant to a Buyer rather than favoring an Offering because of its
pricing or billing model.

**Why This Matters:**

QOV pricing must reflect meaningful value for Sellers while generating
sustainable revenue for PinkCurve.

Although QOV is the established Offering Discovery billing unit, the
economic value of a qualified visit may vary across Offering categories,
Seller businesses, and market contexts.

PinkCurve should validate QOV unit pricing based on
Seller value, willingness to pay, pricing simplicity,
and sustainable unit economics.

The MVP commercial model SHALL follow the established
service-specific free monetary allowance, per-unit
pricing, and Seller-controlled spending policies
defined in Chapter 13.

Mandatory Seller subscriptions and subscription-tier
upgrades are not part of the established MVP
commercial model.

**Variables:**

- QOV unit price
- Service-specific free monetary allowance
- Seller-controlled spending limit
- Independently qualified Human Buyer QOV volume
- Billable QOV volume
- Offering category
- Geography
- Seller size
- QOV quality and qualification evidence
- Seller conversion and estimated monetary value
- PinkCurve operating cost
- Seller Return on Discovery (ROD)

**Work Required:**

- Interview early Sellers
- Measure Seller-perceived value from Qualified Offering Visits (QOVs), including legitimate repeat visits, and assess how that value varies by Offering category and Seller business
- Estimate conversion and Seller-value economics
- Compare alternative Seller acquisition and discovery costs
- Validate commercially sustainable QOV unit pricing
- Validate service-specific free monetary allowances
- Evaluate Seller willingness to pay after applicable
  free monetary allowances are consumed
- Validate pricing simplicity and Seller-controlled
  spending effectiveness
- Validate independent QOV qualification and billing
  eligibility for legitimate repeat Human Buyer visits,
  including visits within 24 hours, while excluding
  technical duplicates, unauthorized automation,
  invalid activity, and fraud
- Test pricing during Beta
- Measure PinkCurve cost per billable QOV
- Measure PinkCurve revenue per billable QOV
- Measure Seller adoption of paid Offering Discovery
  after applicable free monetary allowances
- Measure invalid and fraudulent QOV attempts, technical duplicate events, and duplicate QOV-derived Billable Event attempts, while distinguishing these from legitimate independently qualified repeat visits
- Test Seller willingness to pay using actual paid behavior where practical
- Evaluate Seller-controlled spending and budget limits

**Evidence Required:**

- Seller-perceived value of Qualified Offering Visits (QOVs), including legitimate repeat visits
- Seller willingness to pay for QOVs, supported by actual paid behavior where practical
- Actual paid usage where available
- Seller renewal and retention
- Total independently qualified QOV volume, QOV-derived Billable Event volume, and the proportion of qualified QOVs that become billable
- Seller adoption of paid Offering Discovery after
  applicable free monetary allowances
- Seller acquisition or conversion outcomes where measurable
- Invalid and fraudulent QOV attempt rates, technical duplicate event rates, and duplicate QOV-derived Billable Event prevention effectiveness
- PinkCurve cost per QOV-derived Billable Event
- PinkCurve revenue per QOV-derived Billable Event
- PinkCurve gross margin
- Competitive Seller acquisition and discovery costs

**Decision Needed By:**

Before paid Seller Beta.

**Decision Owner:**

Business / Product

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## BD-002: Enterprise Pricing Model

**Status:** Open

**Question:** How should Enterprise Sellers be priced?

**Scope:**

This decision concerns future Enterprise-specific
commercial pricing and packaging.

Enterprise-specific pricing and packaging are not
required for MVP.

Enterprise Sellers participating in MVP SHALL follow
the applicable established Seller commercial policies
defined in Chapter 13.

Future Enterprise pricing decisions SHALL NOT
automatically change the established MVP commercial
model.

**Options:**

- Volume-based
- Feature-based
- Subscription
- Custom negotiated pricing
- Combination

**Decision Needed By:**

Before Enterprise offering development.

**Decision Owner:**

Business

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## BD-003: Payment Processing and Seller Billing

**Status:** Decided

**Question:**

What minimum Seller billing capability and Stripe integration must PinkCurve implement and validate during Alpha?

**Why This Matters:**

Seller billing is a fundamental part of PinkCurve's ability to become a sustainable business.

Although Alpha primarily validates whether PinkCurve's approach to Meaningful Discovery works, PinkCurve should also validate that the economic path from discovery activity to Seller billing is technically workable.

MVP Seller billing includes:

- Human Buyer Offering Discovery billing based on
  Qualified Offering Visits (QOVs), subject to approved
  pricing policies and Seller financial authorization
- Independent QOV accounting by Buyer, Offering, and
  qualified visit, with a unique `qov_id` for each
  independently qualified QOV
- Eligibility of legitimate repeat QOVs, including
  repeat visits within 24 hours, without an arbitrary
  time-based billing exclusion
- Technical duplicate prevention, fraud controls,
  and idempotent QOV-derived Billable Event creation
  based on `qov_id`
- Human Buyer Brand Recognition billing based on
  Qualified Brand Impressions (QBIs), under its
  separately approved billing policy
- Service-specific free monetary allowance accounting
- Seller-controlled spending limits
- Seller notification when applicable allowances
  or spending limits are approached or reached
- Applicable spending-limit and Discovery pause
  behavior as defined in Chapter 13
- Verified Seller Owner financial authorization
- Monthly reconciliation of Discovery usage and
  Creative Studio production charges
- Automatic payment processing
- Per-Discovery-Media production charge accounting
  for paid Creative Studio image and poster production
- Consolidated monthly invoicing of Discovery usage
  and Creative Studio production charges
- Creative Studio production entitlement accounting
- Consolidated Seller financial reporting
- Ability to support additional PinkCurve billing
  models without requiring fundamental redesign
- Credits
- Adjustments
- Refunds
- Taxes
- Invoices
- Payment records and history

Qualified Real-Time Impressions (QRIs) are the
established Real-Time Discovery measurement unit
and intended commercial billing basis.

Real-Time Discovery pricing and commercial activation
requirements remain subject to PD-012.

Real-Time Discovery SHALL NOT generate Billable Events
or Seller charges until the applicable commercial
policies, Seller financial authorization, and billing
controls are approved and operational.

Real-Time Discovery destination visits are measured
for statistical and analytical purposes only and
SHALL NOT generate independent Seller charges.

The Seller billing architecture should therefore separate general billing capabilities from the qualification, pricing, and billability rules used by each Discovery billing model.

Stripe integration should be implemented and validated as part of PinkCurve's larger Seller billing architecture rather than treated as an isolated payment API.

**Current State:**

Stripe has previously been configured but is not actively used.

**Final Direction:**

PinkCurve will use Stripe as the MVP payment processor.

PinkCurve retains responsibility for its Seller billing
model, including:

- Billable-usage determination
- Service-specific pricing
- Free monetary allowance accounting
- Seller-controlled spending limits
- Verified Seller Owner financial authorization
- Monthly Discovery usage reconciliation
- Monthly Creative Studio production charge reconciliation
- Consolidated monthly Seller invoice generation
- Invoice calculation
- Creative Studio production feature activation
- Creative Studio financial authorization and price acceptance
- Creative Studio production charge accounting
- Creative Studio production entitlement management
- Consolidated Seller financial reporting
- Billing records
- Adjustments
- Credits
- Refunds
- Billing auditability

These responsibilities SHALL comply with the established
commercial and financial policies defined in Chapter 13.

For Human Buyer Offering Discovery, this includes
independent Qualified Offering Visit (QOV) accounting,
with each legitimate independently qualified Human
Buyer visit eligible for billing, including repeat
visits within 24 hours.

Each independently qualified QOV SHALL have a unique `qov_id`. QOV-derived Billable Event creation SHALL be idempotent by `qov_id`, preventing duplicate charges from retries or repeated processing of the same QOV.

A single QOV may produce zero or one QOV-derived Billable Event. Actual billing remains subject to applicable Seller authorization, approved pricing policies, spending limits, and billing integrity controls.

Baseline Human Buyer QOV qualification and billing
do not require confirmation that the Seller's website
successfully loaded or that the Human Buyer engaged
with Seller-side content.

For Brand Recognition, Qualified Brand Impressions (QBIs) are governed by their own qualification and billing rules, as defined in Chapter 13 and BD-004.

The billing architecture SHALL allow additional Discovery billing models to define their own billable event or usage rules without changing PinkCurve's underlying payment-processing architecture.

Stripe provides the external payment-processing capability, including payment-method handling, payment execution, processor-side retry behavior, and refund execution.

**Creative Studio Payment Processing:**

Sellers SHALL explicitly activate the paid Creative
Studio production feature and provide the applicable
financial authorization before using paid production
services.

Activation of the production feature SHALL NOT itself
generate a Seller charge or subscription obligation.

Sellers SHALL explicitly accept the applicable
production price for each Discovery Media item
before paid production begins.

PinkCurve SHALL record the applicable production
charge and grant the corresponding production
entitlement before production begins.

Immediate payment SHALL NOT be required.

Free Creative Preparation Services and Seller-provided
or externally produced Discovery Media SHALL NOT
generate Creative Studio production charges.

Edits to the same Discovery Media within its purchased
production entitlement SHALL NOT generate additional
production charges.

Creative Studio production charges SHALL be included
in the consolidated monthly Seller invoice together
with applicable Discovery usage charges.

Creative Studio production charges and Discovery
usage charges SHALL remain separately identifiable
within the consolidated monthly invoice.

Applicable credits, refunds, and financial adjustments
SHALL be included in monthly financial reconciliation.

PinkCurve-provided video production remains outside
the MVP scope.

**Post-MVP Authorized AI-Agent Discovery Billing:**

Authorized AI-agent Discovery commercial participation
SHALL remain outside MVP implementation scope.

The billing architecture SHALL support future
authorized AI-agent Discovery without requiring
fundamental redesign of the underlying financial
and payment-processing architecture.

Authorized AI-agent Discovery SHALL require explicit
Seller commercial opt-in and applicable verified
Seller Owner financial authorization.

Authorized AI-agent Discovery SHALL use an independent
shared Seller-wide count-based usage allowance rather
than Human Buyer free monetary allowances and
spending limits.

Applicable billing-eligible regular qualified visual
accesses may generate Seller charges based on:

- Qualified Offering Impressions (QOIs).
- Qualified Brand Impressions (QBIs).
- Qualified Real-Time Impressions (QRIs), subject
  to commercial approval under PD-012.

Authorized AI-agent QOVs and Real-Time Discovery
destination visits SHALL be measured for statistical
and analytical purposes only.

Metadata-only retrieval, technical duplicates,
unauthorized activity, unverified cached access,
and complimentary qualified usage SHALL NOT
generate Seller charges.

Regular and complimentary qualified usage SHALL
remain separately identifiable.

AI-agent billing records SHALL preserve the applicable
Buyer, AI-agent, request, authorization, Seller,
Discovery Service, and qualified visual access
attribution.

Applicable AI-agent Discovery charges SHALL be
included in the consolidated monthly Seller invoice
while remaining separately identifiable from Human
Buyer Discovery and Creative Production charges.

Detailed AI-agent commercial policies SHALL comply
with AG-010 through AG-017 and Chapter 13.

Post-MVP commercial implementation and validation
SHALL NOT become prerequisites for MVP billing
implementation or Alpha validation.

**Work Required:**

- Define Alpha Seller billing requirements
- Define Seller billing-account
- Define verified Seller Owner financial authorization
  requirements and financial authorization records
- Define free Creative Studio production feature
  activation
- Define per-Discovery-Media production price
  acceptance and production charge accounting
- Define Creative Services entitlement establishment
  and applicable service tier upgrade handling
- Define monthly reconciliation of Discovery usage
  and Creative Production Services charges
- Define consolidated monthly Seller invoice
  generation with separately identifiable charges
- Define automatic payment of finalized consolidated
  monthly Seller invoices through Stripe
- Define monthly billing visibility and financial
  reporting requirements
- Define enforcement of the approved monthly
  financial hard-close policy
- Define independent QOV accounting and qualification-to-billing requirements
- Define unique `qov_id` assignment and idempotent QOV-derived Billable Event creation, including legitimate repeat visits and technical duplicate prevention
- Define Brand Recognition QBI billing integration under its separately approved policy
- Define Service-specific free monetary allowance
  accounting for Human Buyer Discovery Services
- Define free allowance exhaustion and transition
  to authorized paid Discovery usage
- Define applicable allowance and spending-limit
  notifications, grace amounts, and Discovery
  pause behavior
- Define Human Buyer Offering Discovery per-QOV
  pricing under approved commercial policies
- Define promotional-credit handling where applicable
- Define credits, adjustments, and refund handling
- Define payment-failure handling
- Define billing audit trail
- Define Seller billing UI requirements
- Validate Stripe integration against PinkCurve's MVP billing requirements
- Implement Stripe in test/sandbox mode
- Implement basic Seller billing workflow
- Test end-to-end billing
- Define Beta production-payment requirements
- Define security and financial controls
- Define separation between Discovery Events, qualified measurement records, Billable Events, and financial records
- Define billing-policy interfaces so different Discovery billing models can coexist
- Define Seller-controlled budget and spending-limit enforcement
- Define billing-policy versioning and historical traceability
- Define how future Real-Time Discovery billing rules can be introduced without changing the underlying payment-processing architecture
- Ensure the billing architecture can accommodate
  future authorized AI-agent Discovery commercial
  participation without fundamental redesign
- Preserve architectural separation between Human
  Buyer monetary allowance accounting and future
  authorized AI-agent count-based usage accounting
- Preserve extensibility for actor-specific pricing,
  financial attribution, reconciliation, and
  consolidated monthly invoicing
- Defer authorized AI-agent commercial implementation
  and validation until the applicable post-MVP
  development phase

**Evidence Required:**

- Successful end-to-end Alpha billing tests
- Accurate independent QOV accounting
- Verified billing eligibility for legitimate repeat QOVs, including visits within 24 hours
- No duplicate QOV-derived Billable Events for the same `qov_id`
- Correct separation between qualified QOVs and QOV-derived Billable Events
- Accurate Brand Recognition QBI billing under its approved policy
- Accurate Service-specific free monetary allowance
  accounting for Human Buyer Discovery Services
- Correct transition from free allowance usage to
  authorized paid Discovery usage
- Correct allowance and spending-limit notifications,
  grace enforcement, and Discovery pause behavior
- Verified Seller Owner financial authorization
  enforcement
- Correct free Creative Studio production feature
  activation without generating Seller charges
- Correct per-Discovery-Media production price
  acceptance and charge recording
- Correct Creative Services entitlement establishment
  without requiring immediate payment
- No additional production charges for modifications
  covered by an existing valid entitlement
- Accurate service tier upgrade charge accounting
- Prevention of duplicate Creative Production charges
- Correct monthly reconciliation of Discovery usage
  and Creative Production Services charges
- Accurate consolidated monthly Seller invoice
  generation
- Correct financial separation of Discovery Services
  and Creative Production Services charges within
  the consolidated monthly invoice
- Complete financial lineage from invoice line items
  to authoritative underlying charge records
- Correct month-to-date billing visibility
- Correct enforcement of the monthly financial
  hard-close policy
- Correct credits and adjustments
- Successful automatic payment processing of
  consolidated monthly Seller invoices through
  Stripe test mode
- Correct payment-result handling and reconciliation
- Accurate Seller payment records and receipts
- Prevention of duplicate payment collection
- Seller billing usability feedback
- Billing auditability
- Cost assessment
- Operational complexity assessment
- Correct separation of Discovery Events, qualified measurements, Billable Events, and financial records
- Correct enforcement of Seller-controlled spending limits
- Evidence that billing rules can change without corrupting historical billing records
- Evidence that multiple billing models can be supported without changing the underlying payment-processing integration
- Architectural evidence that future authorized
  AI-agent Discovery billing can be accommodated
  without fundamental redesign

Authorized AI-agent commercial implementation and
operational validation SHALL remain post-MVP
requirements and SHALL NOT be required for Alpha
or MVP billing validation.

Real-Time Discovery commercial billing validation
SHALL remain subject to the applicable approved
pricing and commercial activation requirements
under PD-012.

**Decision Needed By:**

The initial Seller billing architecture and Stripe integration requirements must be defined before Alpha billing implementation.

A minimum end-to-end billing workflow should be implemented and tested during Alpha.

Applicable MVP production charging, approved pricing
rules, tax handling, consolidated monthly invoicing,
automatic payment processing, and required financial
controls must be ready before paid Beta.

Real-Time Discovery commercial billing readiness
remains subject to PD-012.

Authorized AI-agent commercial implementation and
validation remain outside MVP scope.

**Decision Owner:**

Business / Finance / Engineering

**Affected Chapters:**

- 07-discovery-analytics.md
- 09-seller-intelligence.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md

**Implementation Impact:**

- Seller accounts
- Seller billing accounts
- Independent QOV accounting and unique `qov_id` tracking
- Idempotent QOV-derived Billable Event creation
- Legitimate repeat QOV handling and technical duplicate prevention
- Brand Recognition QBI billing integration
- Service-specific Human Buyer free monetary
  allowance accounting
- Free allowance exhaustion and authorized paid
  Discovery usage transition
- Allowance and spending-limit notifications
- Spending-limit, grace, and Discovery pause enforcement
- Verified Seller Owner financial authorization
- Creative Studio production feature activation
- Per-Discovery-Media production price acceptance
- Creative Production Services charge accounting
- Creative Services entitlement management
- Creative Production service tier upgrade accounting
- Production charge duplicate prevention
- Monthly Discovery usage and Creative Production
  charge reconciliation
- Consolidated monthly Seller invoice generation
- Separately identifiable Discovery Services and
  Creative Production Services invoice line items
- Invoice-to-charge financial lineage
- Automatic monthly Stripe payment processing
- Payment-result handling and receipt generation
- Month-to-date Seller billing visibility
- Monthly financial hard-close enforcement
- Credits and adjustments
- Seller billing history
- Financial reporting
- Audit logs
- Seller Intelligence
- Customer support
- Billable usage records
- Billing-policy evaluation
- Billing-rule versioning
- Seller spending controls
- Separation of Discovery Events, qualified measurements, Billable Events, and financial billing records
- Support for multiple Discovery billing models
- Architectural extensibility for future authorized
  AI-agent Discovery billing
- Extensibility for independent actor-specific
  usage accounting, pricing, financial attribution,
  and monthly reconciliation

Authorized AI-agent commercial implementation
remains outside MVP scope.

Real-Time Discovery commercial billing implementation
remains subject to the approved requirements
under PD-012.

**Final Decision:**

PinkCurve will use Stripe as the MVP payment processor.

PinkCurve SHALL retain authoritative ownership of
its Seller billing model, commercial policies,
usage accounting, production charge accounting,
Creative Services entitlements, invoices, financial
records, and billing auditability.

Stripe SHALL provide external payment-processing
capabilities, including sensitive payment-method
handling, payment execution, processor-side retry
behavior, and refund execution.

PinkCurve SHALL generate one consolidated monthly
invoice per Seller covering applicable Discovery
Services and Creative Production Services charges.

Creative Production Services SHALL follow the
approved per-Discovery-Media production charging
and entitlement model without requiring immediate
payment before production.

Automatic payment of finalized consolidated monthly
Seller invoices SHALL be processed through Stripe.

Human Buyer Discovery billing SHALL follow the
applicable Service-specific qualification, pricing,
free monetary allowance, spending-limit, and
financial authorization policies defined in Chapter 13.

Real-Time Discovery commercial billing activation
remains subject to PD-012.

Authorized AI-agent Discovery commercial participation
SHALL remain outside MVP scope and follow the
independent commercial policies established in
AG-010 through AG-017 and Chapter 13.

The underlying billing and payment-processing
architecture SHALL accommodate future commercial
models without requiring fundamental redesign.

**Decision Rationale:**

Stripe has already been configured and represents an existing investment. It is a widely used and well-supported platform for payment processing, which reduces operational risk.

While PinkCurve will implement its own Seller billing model and financial logic, offloading the complexity of payment-method handling, payment execution, and processor-side retry behavior to Stripe is a sensible architectural choice for MVP.

Separating Service-specific billing policies from
payment processing allows PinkCurve to support
Human Buyer Offering Discovery QOV billing,
Brand Recognition QBI billing, Creative Production
Services charges, and future approved Real-Time
Discovery billing without redesigning the
payment-processing architecture.

Consolidated monthly invoicing simplifies the
Seller financial experience while preserving
independent Service-level charge accounting,
financial attribution, and auditability.

Separating Creative Production authorization,
charge accounting, and entitlement establishment
from payment execution allows Sellers to use
authorized production capabilities without
requiring an individual payment transaction
for each production purchase.

Architectural extensibility also allows PinkCurve
to introduce authorized AI-agent Discovery billing
after MVP without prematurely implementing
post-MVP commercial capabilities.

**Validation Result:**

TBD

---

## BD-004: Brand Recognition Billing

**Status:** Decided

**Question:**

What measurement, qualification, and billing model should PinkCurve use for Brand Recognition Discovery, and how should independently qualified repeat impressions be treated?

**Final Decision:**

PinkCurve will use the **Qualified Brand Impression
(QBI)** as the measurement and billing unit for
Brand Recognition Discovery.

QBI qualification SHALL distinguish between Human
Buyer Discovery and post-MVP authorized AI-agent
Discovery.

For Human Buyer Discovery, a QBI represents a
verified presentation of approved Brand Recognition
Discovery Media to a registered Human Buyer that
satisfies PinkCurve's applicable visibility, quality,
Trust, Security, and fraud-prevention requirements.

For post-MVP authorized AI-agent Discovery, a QBI
represents an independently qualified, observable
visual media access by an authorized AI agent
acting on behalf of a registered Human Buyer.

An authorized AI-agent QBI SHALL NOT be represented
as verified visual exposure to a Human Buyer.

Human Buyer and authorized AI-agent QBIs SHALL
remain separately identifiable throughout measurement,
qualification, usage accounting, billing, and
Seller Intelligence.

A QBI does not require:

- Buyer clicking or intentionally selecting the Discovery Media
- A Qualified Offering Visit (QOV)
- An external Seller destination
- Confirmation of Seller-side activity
- A purchase or transaction

Brand Recognition measures qualified exposure to approved Discovery Media, not verified brand awareness, brand recall, or purchase intent.

For Human Buyer Discovery, qualified exposure
represents verified presentation to a Human Buyer.

For authorized AI-agent Discovery, qualified
visual access represents verified access by the
authorized AI agent, not verified Human Buyer
exposure.

Neither measurement SHALL independently establish
brand awareness, brand recall, purchase intent,
or downstream commercial outcomes.

### QBI Qualification and Repeat Impressions

Each independently qualified Human Buyer Brand
Recognition presentation may generate a QBI.

Legitimate repeated presentations to the same
registered Human Buyer may qualify independently,
including presentations within 24 hours.

PinkCurve SHALL NOT impose an arbitrary rolling
24-hour exclusion on legitimate repeated Human
Buyer QBIs.

However, repeated technical events do not automatically establish new qualified impressions.

The Human Buyer QBI qualification process must
distinguish between:

- A genuinely new qualified presentation
- Continuous visibility during the same presentation
- Technical duplicate events
- Automated refreshes
- Invalid or fraudulent impressions
- Unauthorized automated traffic

Continuous visibility without a distinct new qualified presentation SHALL NOT create additional QBIs.

Discovery Analytics owns QBI qualification using applicable presentation, visibility, quality, and integrity evidence.

The detailed qualification thresholds and event-processing rules are defined by the applicable Discovery Analytics and Brand Recognition policies.

For post-MVP authorized AI-agent Discovery, each
independently qualified visual access to approved
Brand Recognition Discovery Media may generate
an authorized AI-agent QBI.

Qualification SHALL require:

- Valid AI-agent provider authorization.
- Valid Buyer-specific AI-agent authorization.
- Applicable Discovery Media eligibility.
- Applicable Seller commercial participation
  and Service authorization.
- Valid request admission.
- Actual observable visual media access.
- Applicable Trust, Security, quality, and
  fraud-prevention requirements.

Legitimate repeated authorized AI-agent visual
accesses may qualify independently without an
arbitrary rolling 24-hour exclusion.

Metadata-only retrieval, candidate retrieval,
technical duplicates, unauthorized activity,
and unverified cached access SHALL NOT
independently generate qualified AI-agent QBIs.

Authorized AI-agent activity SHALL NOT be
disqualified solely because it is automated.

Discovery Analytics SHALL distinguish Human
Buyer presentation evidence from authorized
AI-agent visual access evidence.

### QBI Billing Integrity

Each independently qualified QBI SHALL have a unique `qbi_id`.

This requirement applies to both Human Buyer
QBIs and post-MVP authorized AI-agent QBIs.

QBI records SHALL preserve the applicable actor
type and measurement provenance.

Authorized AI-agent QBI records SHALL additionally
preserve the applicable Buyer identity, AI-agent
identity, Buyer-specific authorization reference,
request identifier, and qualified visual access
lineage.

A single QBI may produce zero or one QBI-derived Billable Event.

Billing SHALL use `qbi_id` as the idempotency key for QBI-derived Billable Event creation.

Retries, duplicate event delivery, or repeated processing of the same QBI SHALL NOT generate additional Billable Events.

Separate legitimate qualified presentations must retain distinct `qbi_id` values and remain independently eligible for billing.

For Human Buyer Discovery, actual QBI-derived
Billable Event creation remains subject to:

- Approved Brand Recognition pricing policy.
- Applicable verified Seller Owner financial
  authorization.
- Service-specific free monetary allowance accounting.
- Seller-controlled spending limits and applicable
  authorized grace amounts.
- Billing Qualification.
- Trust, Security, and fraud-prevention controls.
- Applicable financial and billing integrity
  requirements.

For post-MVP authorized AI-agent Discovery, actual
QBI-derived Billable Event creation remains subject to:

- Explicit Seller commercial opt-in.
- Applicable verified Seller Owner financial
  authorization.
- Applicable Brand Recognition Service authorization.
- Approved Service unit pricing.
- Applicable uniform AI-agent discount.
- Shared Seller-wide count-based usage allowance.
- Regular qualified usage classification.
- Billing Qualification.
- Applicable Trust, Security, fraud-prevention,
  and financial integrity requirements.

Only billing-eligible regular qualified AI-agent
QBIs may generate Billable Events.

Complimentary qualified AI-agent QBIs SHALL NOT
generate Billable Events or consume additional
regular usage allowance units.

Human Buyer monetary allowance accounting and
authorized AI-agent count-based usage accounting
SHALL remain financially independent.

QBI qualification establishes an eligible measurement unit. It does not, by itself, guarantee that a charge will be created.

### Brand Recognition Pricing and Seller Authorization

Brand Recognition uses a billing policy separate from Offering Discovery.

For Human Buyer Discovery, Offering Discovery
uses Qualified Offering Visits (QOVs), while
Brand Recognition uses Qualified Brand
Impressions (QBIs).

For post-MVP authorized AI-agent Discovery,
Brand Recognition uses independently qualified
AI-agent QBIs under the applicable AI-agent
commercial policy.

Authorized AI-agent QOVs remain statistical
measurements and SHALL NOT generate charges
or consume regular AI-agent usage allowance units.

A QBI does not become a QOV merely because the Buyer subsequently visits an Offering.

Likewise, an Offering Discovery QOV does not automatically establish a QBI.

For Human Buyer Discovery, the applicable
Brand Recognition free monetary allowance,
approved unit pricing, Seller-controlled
spending limits, applicable grace amounts,
and verified Seller Owner financial
authorization SHALL be enforced in accordance
with Chapter 13.

For post-MVP authorized AI-agent Discovery,
Brand Recognition commercial participation
SHALL require explicit Seller opt-in and
applicable verified Seller Owner financial
authorization.

Authorized AI-agent Brand Recognition usage
SHALL participate in the shared Seller-wide
count-based usage allowance established
in AG-010 through AG-017.

Billing-eligible regular qualified AI-agent
QBIs SHALL use the approved Brand Recognition
unit price and applicable uniform AI-agent
discount.

Complimentary qualified AI-agent QBIs SHALL
NOT generate Seller charges.

Human Buyer and authorized AI-agent commercial
authorization, allowance accounting, and
charge calculation SHALL remain independent.

Applicable charges from both actor types
SHALL be separately identifiable within
the consolidated monthly Seller invoice.

Brand Recognition pricing does not purchase preferential Discovery ranking.

The Brand Recognition billing model SHALL NOT automatically determine the commercial treatment of Real-Time Discovery, Community Service Discovery, or Public Announcement Discovery.

Human Buyer Brand Recognition billing is
within the MVP commercial scope.

Authorized AI-agent Brand Recognition billing
is outside MVP scope and SHALL remain subject
to the approved post-MVP policies defined
in AG-010 through AG-017 and Chapter 13.

The MVP architecture SHALL preserve appropriate
extensibility for future actor-specific
measurement, usage accounting, and billing
without requiring implementation of post-MVP
AI-agent commercial capabilities.

### Measurement and Seller Intelligence

PinkCurve SHALL provide Sellers with meaningful,
auditable Human Buyer Brand Recognition
measurements, including where applicable:

- Qualified Brand Impression volume
- Independently qualified repeat impression volume
- QBI-derived Billable Event volume
- Nonbillable QBI volume
- Invalid or rejected impression attempts
- Billing usage against authorized allowances and spending limits
- Historical qualified exposure and billing records

For post-MVP authorized AI-agent Discovery,
Seller Intelligence SHALL separately report
applicable Brand Recognition measurements,
including:

- Qualified AI-agent QBI volume.
- Independently qualified repeat AI-agent QBI volume.
- Regular qualified AI-agent QBI volume.
- Billing-eligible regular AI-agent QBI volume.
- Complimentary qualified AI-agent QBI volume.
- QBI-derived AI-agent Billable Event volume.
- Invalid or rejected AI-agent access attempts.
- Brand Recognition contribution to shared
  Seller-wide regular usage allowance consumption.
- Applicable estimated and reconciled
  Brand Recognition charges.

Shared Seller-wide AI-agent usage allowance
consumption and remaining allowance SHALL
be reported in accordance with AG-010 through
AG-017 and Chapter 13.

Human Buyer and authorized AI-agent measurements
SHALL remain separately identifiable.

Complimentary qualified AI-agent QBIs SHALL
be reported separately without representing
additional Seller charges or regular usage
allowance consumption.

Authorized AI-agent QBIs SHALL NOT be included
in Human Buyer qualified exposure measurements.

Seller Intelligence SHALL distinguish between:

- Verified Human Buyer qualified exposure.
- Qualified authorized AI-agent visual access.
- Actual brand awareness, recall, or consideration.
- Independently supported downstream commercial
  outcomes.

Qualified authorized AI-agent visual access
SHALL NOT be represented as verified Human
Buyer exposure.

Authorized AI-agent Brand Recognition activity
and statistics SHALL NOT influence Creative
Studio creative recommendations, effectiveness
evaluation, or learning-driven improvements.

Creative Studio SHALL use applicable Human
Buyer evidence for these purposes.

PinkCurve SHALL NOT represent a QBI as proof that a Buyer remembered the brand, developed purchase intent, visited the Seller's website, or completed a transaction.

Additional outcomes may be reported only when supported by appropriate authorized evidence.

### Decision History

The previous BD-004 decision treated Brand Recognition and Quality Brand Exposures as nonbillable awareness measurements.

That decision has been superseded by the QBI-based Brand Recognition billing model established in Chapter 13.

The original concern about charging Sellers for unverified or low-quality exposure remains addressed through QBI qualification, Seller authorization, spending controls, and billing integrity requirements.

The subsequent approved post-MVP authorized
AI-agent Discovery policies extend the QBI
measurement and billing model to independently
qualified AI-agent visual media accesses.

This extension does not supersede the established
Human Buyer QBI measurement and billing model.

Human Buyer monetary allowances and authorized
AI-agent count-based usage allowances remain
independent under the commercial policies
established in Chapter 13 and AG-010 through
AG-017.

Authorized AI-agent commercial implementation
remains outside MVP scope.

### Decision Rationale

Brand Recognition can create measurable Seller value through qualified exposure even when a Buyer does not intentionally visit an Offering.

Requiring a Buyer click or outbound visit would incorrectly make Brand Recognition dependent on the Offering Discovery billing model.

PinkCurve therefore uses a separate Human Buyer
QBI qualification and billing model that recognizes
independently qualified presentations while
excluding technical duplicates, automated
refreshes, unauthorized automated traffic,
and fraudulent impressions.

For post-MVP authorized AI-agent Discovery,
independently qualified visual media accesses
may generate AI-agent QBIs under the applicable
authorization, qualification, and integrity
requirements.

Authorized AI-agent activity SHALL NOT be
considered invalid solely because it is automated.

Allowing legitimate repeat impressions preserves the value of repeated brand exposure without assuming that every technical presentation event deserves a charge.

The separation of QBI qualification from Billable Event creation protects Seller financial authorization and supports auditable billing.

Separating Human Buyer qualified exposure from
authorized AI-agent qualified visual access
preserves measurement integrity and prevents
unsupported claims of Human Buyer exposure.

Separating Human Buyer and authorized AI-agent
commercial accounting protects Seller financial
control and supports independent evaluation
of Seller value and economic sustainability.

The distinction between regular and complimentary
qualified AI-agent usage allows previously
admitted requests to complete under the approved
usage allowance policies without creating
unauthorized Seller charges.

Deferring authorized AI-agent commercial
implementation until after MVP allows PinkCurve
to prioritize actual Human Buyer and Seller
feedback while preserving architectural
extensibility.

### Implementation Requirements

#### MVP — Human Buyer Brand Recognition

Before paid Human Buyer Brand Recognition
operation, PinkCurve SHALL verify:

- Discovery Analytics owns QBI qualification.
- Buyer Experience supplies presentation and visibility evidence.
- Trust and Security supply applicable eligibility and integrity evidence.
- Each independently qualified QBI receives a unique `qbi_id`.
- QBI qualification distinguishes legitimate repeat presentations from continuous visibility and technical duplicates.
- Billing uses `qbi_id` for idempotent QBI-derived Billable Event creation.
- Each QBI produces no more than one QBI-derived Billable Event.
- Billing enforces approved Brand Recognition
  pricing, verified Seller Owner financial
  authorization, service-specific free monetary
  allowances, spending limits, and applicable
  authorized grace amounts.
- Qualification and billing records preserve traceable lineage.
- Seller Intelligence reports qualified exposure without asserting unverified brand awareness or Seller-side outcomes.
- QBI-based billing remains independent of QOV-based Offering Discovery billing.
- Real-Time Discovery billing remains governed by its separately approved commercial policy.

#### Post-MVP — Authorized AI-Agent Brand Recognition

Future authorized AI-agent Brand Recognition
implementation SHALL support:

- Actor-specific QBI qualification.
- AI-agent provider and Buyer-specific authorization.
- Applicable Seller commercial participation
  and Service authorization.
- Qualified observable visual media access.
- Independent qualification of legitimate
  repeated visual accesses.
- Unique QBI identity and request-level attribution.
- Idempotent usage accounting and billing.
- Shared Seller-wide count-based usage allowances.
- Concurrency-safe request admission and
  allowance consumption.
- Separate regular and complimentary qualified
  usage classification.
- Approved Service pricing and applicable
  uniform AI-agent discount.
- Applicable usage notifications and allowance
  adjustment controls.
- Daily estimated charges and monthly
  financial reconciliation.
- Separately identifiable charges within
  the consolidated monthly Seller invoice.
- Actor-specific Seller Intelligence reporting.

These capabilities SHALL comply with AG-010
through AG-017 and Chapters 6, 7, and 13.

The MVP architecture SHALL preserve appropriate
extensibility without requiring implementation
of these post-MVP capabilities.

### Validation Requirements

#### Post-MVP — Authorized AI-Agent Brand Recognition

Future authorized AI-agent Brand Recognition
implementation SHALL support:

- Actor-specific QBI qualification.
- AI-agent provider and Buyer-specific authorization.
- Applicable Seller commercial participation
  and Service authorization.
- Qualified observable visual media access.
- Independent qualification of legitimate
  repeated visual accesses.
- Unique QBI identity and request-level attribution.
- Idempotent usage accounting and billing.
- Shared Seller-wide count-based usage allowances.
- Concurrency-safe request admission and
  allowance consumption.
- Separate regular and complimentary qualified
  usage classification.
- Approved Service pricing and applicable
  uniform AI-agent discount.
- Applicable usage notifications and allowance
  adjustment controls.
- Daily estimated charges and monthly
  financial reconciliation.
- Separately identifiable charges within
  the consolidated monthly Seller invoice.
- Actor-specific Seller Intelligence reporting.

These capabilities SHALL comply with AG-010
through AG-017 and Chapters 6, 7, and 13.

The MVP architecture SHALL preserve appropriate
extensibility without requiring implementation
of these post-MVP capabilities.

- Correct QBI qualification using approved presentation and visibility criteria
- Independent qualification of legitimate repeat presentations
- Exclusion of continuous visibility and technical duplicates from additional QBI creation
- Rejection of invalid impressions, automated
  refreshes, unauthorized automated traffic,
  and fraudulent impressions
- Unique `qbi_id` assignment
- Idempotent Billable Event creation
- Correct enforcement of Seller authorization
- Correct application of service-specific free
  monetary allowances, spending limits, and
  applicable authorized grace amounts
- Accurate billing records and audit lineage
- Consistency between Discovery Analytics, Billing, and Seller Intelligence
- Accurate Seller-facing descriptions of qualified exposure

#### Post-MVP — Authorized AI-Agent Brand Recognition

Before commercial activation of authorized
AI-agent Brand Recognition, PinkCurve SHALL
validate:

- Correct provider and Buyer-specific authorization.
- Correct Seller commercial opt-in and applicable
  verified Seller Owner financial authorization.
- Correct qualification of observable visual
  media accesses.
- Independent qualification of legitimate
  repeated visual accesses.
- Exclusion of metadata-only retrieval,
  technical duplicates, unauthorized activity,
  and unverified cached accesses.
- Accurate actor-specific QBI attribution.
- Idempotent usage accounting and billing.
- Correct shared allowance consumption.
- Concurrency-safe request admission.
- Correct regular and complimentary usage
  classification.
- Correct allowance adjustments and notifications.
- Prevention of charges for complimentary usage.
- Correct Service pricing and AI-agent discount.
- Accurate daily estimates and monthly reconciliation.
- Accurate consolidated invoice attribution.
- Financial independence between Human Buyer
  and authorized AI-agent Discovery.
- Accurate Seller Intelligence reporting without
  unsupported claims of Human Buyer exposure.
- Exclusion of AI-agent activity from Creative
  Studio effectiveness evaluation and
  learning-driven improvements.

Post-MVP authorized AI-agent implementation
and operational validation SHALL NOT constitute
MVP, Alpha, or Beta release prerequisites.

**Decision Needed By:**

Human Buyer Brand Recognition billing is decided
for the current MVP business model.

Applicable Human Buyer implementation and
validation SHALL be completed before paid
Human Buyer Brand Recognition operation.

Authorized AI-agent Brand Recognition policies
are established for post-MVP implementation.

Applicable authorized AI-agent implementation
and validation SHALL be completed before
commercial activation of authorized AI-agent
Brand Recognition.

**Decision Owner:**

Business / Product

**Affected Chapters:**

- 05-creative-studio.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 09-seller-intelligence.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 14-success-metrics.md

**Final Decision:**

Brand Recognition uses independently qualified
QBIs as its measurement and billing unit under
the approved actor-specific commercial policies
defined in Chapter 13.

Human Buyer QBIs represent verified qualified
presentations of approved Brand Recognition
Discovery Media to registered Human Buyers.

Legitimate repeat Human Buyer QBIs remain
independently eligible for billing without
a rolling 24-hour exclusion.

Post-MVP authorized AI-agent QBIs represent
independently qualified observable visual
media accesses, not verified Human Buyer
exposure.

Legitimate repeat authorized AI-agent QBIs
may qualify independently under the applicable
authorization, qualification, and integrity
requirements.

Each QBI SHALL be uniquely identified by
`qbi_id`, and QBI-derived Billable Event
creation SHALL be idempotent.

Human Buyer monetary allowances and authorized
AI-agent count-based usage allowances SHALL
remain financially independent.

Only billing-eligible regular qualified
AI-agent QBIs may generate Seller charges.

Complimentary qualified AI-agent QBIs SHALL
NOT generate Seller charges or consume
additional regular usage allowance units.

Applicable Human Buyer and authorized AI-agent
Brand Recognition charges SHALL remain
separately identifiable within the consolidated
monthly Seller invoice.

Human Buyer Brand Recognition billing is
within MVP scope.

Authorized AI-agent Brand Recognition billing
remains outside MVP scope and SHALL comply
with AG-010 through AG-017 and Chapter 13.

**Validation Result:**

TBD

---

**Decision Needed By:**

The initial Seller recruitment strategy, Human
Buyer acquisition strategy, and applicable
Alpha acquisition budget SHALL be established
before external Alpha recruitment.

Alpha SHALL prioritize validation of PinkCurve's
approach to discovery through actual Human
Buyer and Seller participation.

Beta acquisition strategy and budget decisions
SHALL incorporate applicable Alpha evidence.

Beta SHALL validate applicable product,
commercial, operational, and scalability
requirements before the public MVP launch.

Public MVP launch readiness SHALL be determined
using the applicable Alpha and Beta validation
requirements established in Chapter 19.

Larger acquisition commitments SHALL be supported
by demonstrated discovery quality, Buyer retention,
Seller participation, Seller value, and sustainable
acquisition economics.

**Decision Owner:**

Business / Product

**Affected Chapters:**

- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 16-competitive-positioning.md

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## BD-005: Cold-Start Strategy and Initial Acquisition Budget

**Status:** Open

**Question:**

How should PinkCurve obtain enough initial Sellers,
Offerings, Discovery Media, and Human Buyers to
create a useful discovery ecosystem without
unsustainable acquisition spending?

**Why This Matters:**

PinkCurve faces a two-sided cold-start problem.

Without enough worthwhile Offerings and Discovery
Media, Buyers may not return.

Without enough Buyers, Sellers may not see
sufficient value.

Awareness of PinkCurve itself must also be created.

**Cold-Start Strategic Principles:**

PinkCurve should prioritize establishing a useful
and worthwhile discovery experience before
committing to large-scale Buyer acquisition.

Initial Seller recruitment and Buyer acquisition
should be coordinated to establish sufficient
Discovery Media availability and meaningful
Human Buyer activity within selected launch markets.

Initial acquisition efforts should prioritize:

- Worthwhile and relevant Discovery Media.
- Sufficient local discovery density where applicable.
- Meaningful diversity of discovery opportunities.
- Active Seller participation.
- Actual Human Buyer discovery behavior.
- Buyer and Seller feedback.
- Buyer return behavior and Seller retention.
- Sustainable acquisition economics.

Alpha should prioritize product learning and
validation rather than maximizing registration
volume or short-term revenue.

Acquisition spending should increase progressively
based on demonstrated discovery quality, Buyer
retention, Seller participation, and Seller value.

Post-MVP authorized AI-agent Discovery SHALL NOT
be treated as a prerequisite for resolving the
MVP cold-start problem.

The United States is the initial geographic
market for PinkCurve.

The initial launch SHALL focus on the following
Discovery Services:

- Offering Discovery.
- Real-Time Discovery.
- Brand Recognition Discovery.

Creative Studio SHALL support initial Seller
participation through free creative preparation
services and paid visual poster production.

Creative Studio production feature activation
SHALL be free of charge.

Sellers may also provide their own or externally
produced Discovery Media, subject to applicable
approval and eligibility requirements.

PinkCurve-produced video production remains
outside MVP scope.

Initial Seller recruitment and Buyer acquisition
strategies SHALL support these initial services.

Real-Time Discovery commercial pricing and
billing activation remain subject to PD-012.

Specific geographic concentration of initial
Seller recruitment and Buyer acquisition within
the United States remains open.

Initial Offering categories, Seller recruitment
methods, Buyer acquisition channels, and
acquisition budgets remain open pending further
planning and validation.

**Work Required:**

- Define initial geographic concentration within
  the United States.
- Define initial Offering categories and
  representative discovery opportunities.
- Identify early Seller segments for Offering
  Discovery, Real-Time Discovery, and Brand
  Recognition Discovery.
- Define Seller recruitment and onboarding
  strategies.
- Evaluate whether Creative Studio reduces
  Discovery Media preparation effort and
  Seller participation barriers.
- Define Human Buyer acquisition strategies.
- Establish sufficient Discovery Media
  availability, relevance, quality, and diversity.
- Evaluate advertising requirements.
- Explore referrals and partnerships.
- Establish mechanisms for obtaining actual
  Buyer and Seller feedback.
- Determine Alpha and Beta acquisition budgets.
- Define evidence requirements for progressively
  increasing acquisition spending.
- Evaluate Buyer and Seller acquisition economics.
- Align acquisition activities with applicable
  Alpha and Beta validation objectives.

**Evidence Required:**

- Seller acquisition cost.
- Human Buyer acquisition cost.
- Buyer activation and return behavior.
- Seller activation and continued participation.
- Offering and Discovery Media density.
- Discovery Media availability, diversity,
  relevance, and quality.
- Creative Studio adoption.
- Visual poster production usage.
- Seller Discovery Media preparation effort.
- Qualified Human Buyer Offering Visits (QOVs).
- Qualified Human Buyer Brand Impressions (QBIs).
- Qualified Human Buyer Real-Time Impressions (QRIs).
- Actual Buyer and Seller feedback.
- Buyer and Seller retention.
- Seller-perceived value.
- Acquisition economics by acquisition channel
  and geographic concentration where applicable.

Service-specific evidence SHALL be collected
where the applicable service is included in
the relevant Alpha or Beta validation scope.

QRI measurement and evaluation SHALL remain
independent of commercial billing activation
under PD-012.

Authorized AI-agent activity SHALL NOT substitute
for actual Human Buyer evidence when evaluating
the MVP cold-start strategy.

**Decision Needed By:**

The initial Seller recruitment strategy, Human
Buyer acquisition strategy, and applicable
Alpha acquisition budget SHALL be established
before external Alpha recruitment.

Alpha SHALL prioritize validation of PinkCurve's
approach to discovery through actual Human
Buyer and Seller participation.

Beta acquisition strategy and budget decisions
SHALL incorporate applicable Alpha evidence.

Beta SHALL validate applicable product,
commercial, operational, and scalability
requirements before the public MVP launch.

Public MVP launch readiness SHALL be determined
using the applicable Alpha and Beta validation
requirements established in Chapter 19.

Larger acquisition commitments SHALL be supported
by demonstrated discovery quality, Buyer retention,
Seller participation, Seller value, and sustainable
acquisition economics.

**Decision Owner:**

Business / Product

**Affected Chapters:**

- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 16-competitive-positioning.md

**Final Decision:**

The following initial launch decisions have
been established:

- Initial geographic market: United States.
- Offering Discovery.
- Real-Time Discovery.
- Brand Recognition Discovery.
- Creative Studio with free creative preparation
  and paid visual poster production.

Real-Time Discovery commercial pricing and
billing activation remain subject to PD-012.

PinkCurve SHALL conduct Alpha and Beta validation
before the public MVP launch.

Initial acquisition efforts SHALL prioritize
establishing worthwhile discovery experiences
and obtaining actual Human Buyer and Seller
feedback.

Alpha and Beta acquisition activities SHALL
support their respective validation objectives.

The following decisions remain open:

- Geographic concentration within the United States.
- Initial Offering categories.
- Initial Seller segments.
- Seller recruitment and onboarding strategies.
- Human Buyer acquisition strategies.
- Advertising, referral, and partnership strategies.
- Alpha and Beta acquisition budgets.
- Criteria for progressive acquisition expansion.

The overall cold-start strategy remains open
pending further planning and validation.

Detailed Alpha and Beta scope, success criteria,
and release readiness requirements SHALL be
established under the Alpha and Beta Validation
Decisions in Chapter 19.

**Decision Rationale:**

PinkCurve must establish sufficient worthwhile
Discovery Media and meaningful Human Buyer
participation to create a sustainable
two-sided discovery ecosystem.

Offering Discovery, Real-Time Discovery, and
Brand Recognition Discovery provide complementary
discovery opportunities.

Creative Studio can potentially reduce Seller
participation barriers by facilitating visual
Discovery Media preparation and poster production.

The effectiveness of these services in resolving
the cold-start problem must be evaluated through
actual Buyer and Seller experience.

Alpha should prioritize product learning and
validation rather than maximizing registration
volume or short-term revenue.

Beta should build upon Alpha evidence and
validate PinkCurve's readiness for public
MVP operation.

Progression from Alpha to Beta and from Beta
to the public MVP launch should be supported
by applicable validation evidence rather than
scheduled dates alone.

Progressive acquisition spending based on
observed evidence reduces the risk of premature
large-scale acquisition investment.

**Validation Result:** TBD

---

# Authorized AI-Agent Discovery Decisions

## Overview

This section records the architectural, commercial,
usage management, and operational decisions governing
post-MVP authorized AI-agent Discovery.

The AG decision identifier prefix represents
AI-Agent Discovery decisions.

Authorized AI-agent Discovery remains outside the
scope of Alpha, Beta, and the public MVP launch.

PinkCurve SHALL preserve architectural extensibility
for future authorized AI-agent Discovery without
introducing unnecessary MVP implementation complexity.

Authorized AI-agent Discovery SHALL operate under
explicit authorization, applicable Seller participation
requirements, trust and security controls, and
actor-specific measurement and commercial policies.

Human Buyer Discovery and authorized AI-agent
Discovery SHALL remain distinguishable in measurement,
analytics, usage accounting, commercial authorization,
and billing.

## Decision Scope and Governance

The decisions recorded in this section establish
approved policies for future authorized AI-agent
Discovery.

Approval of a decision does not establish that its
implementation, operational validation, or commercial
activation has been completed.

Applicable implementation, validation, security,
privacy, financial authorization, and operational
readiness requirements SHALL be satisfied before
authorized AI-agent Discovery is commercially activated.

These decisions SHALL be interpreted consistently
with the applicable policies established in:

- Chapter 6 — Discovery Engine.
- Chapter 7 — Discovery Analytics.
- Chapter 12 — Security, Privacy, and Trust.
- Chapter 13 — Business Model.
- PD-010 — Delegated Buyer Agent Access.
- PD-012 — Real-Time Discovery Pricing Model.

## Decision Responsibilities

AG-010 through AG-017 establish the approved
commercial, usage management, and operational
policies for authorized AI-agent Discovery.

AG-018 establishes the approved structured
AI-agent Discovery API architecture, two-level
authorization requirements, and applicable
security and data-access boundaries.

AG-018 also establishes the two-stage metadata
and visual-media retrieval approach and permits
proactive Discovery within valid Buyer authorization.

PD-010 establishes the overarching product
direction for Delegated Buyer Agent Access.

The authoritative AG-010 through AG-018 decision
records are maintained within this section.

Real-Time Discovery commercial pricing and billing
activation remain subject to approval under PD-012.

---

## AG-010: Shared Seller-Wide AI-Agent Usage Allowance

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve manage Seller-authorized
AI-agent Discovery usage across eligible
Discovery Services?

**Why This Matters:**

Authorized AI-agent Discovery introduces a
different usage pattern from Human Buyer
Discovery.

Sellers require a simple and understandable
mechanism for controlling authorized AI-agent
Discovery usage across eligible services.

PinkCurve must also preserve service-specific
measurement, pricing, billing attribution,
and financial accountability.

**Final Decision:**

A Seller explicitly opting into paid authorized
AI-agent Discovery SHALL configure one shared
Seller-wide count-based usage allowance across
eligible and authorized Discovery Services.

The shared allowance SHALL apply to independently
qualified AI-agent visual-media accesses
associated with:

- Offering Discovery — QOI.
- Brand Recognition Discovery — QBI.
- Real-Time Discovery — QRI.

Each regular qualified AI-agent visual-media
access SHALL consume one usage allowance unit,
regardless of the applicable Discovery Service.

Regular usage allowance consumption SHALL remain
distinct from commercial Billing Qualification.

Real-Time Discovery commercial pricing and
billing activation remain subject to PD-012.

The following SHALL NOT consume regular
AI-agent usage allowance units:

- Metadata-only retrieval.
- Candidate selection without qualified
  visual-media access.
- Technical retries.
- Duplicate delivery events.
- Invalid or unauthorized accesses.
- Unverified cached-media presentations.
- Complimentary qualified AI-agent accesses
  permitted under AG-016 and AG-017.
- AI-agent Qualified Offering Visits.
- AI-agent Real-Time Discovery destination visits.

Usage allowance consumption SHALL be enforced
atomically and SHALL remain concurrency-safe.

PinkCurve SHALL preserve service-specific
measurement, attribution, qualification,
usage accounting, pricing, and audit evidence.

Human Buyer monetary allowances, spending
controls, and applicable monetary grace
policies SHALL remain independent of the
authorized AI-agent usage allowance.

Exhaustion of the authorized AI-agent usage
allowance SHALL NOT independently suspend
eligible Human Buyer Discovery.

The applicable allowance period, estimated
charges, allowance adjustments, notifications,
complimentary usage, and request admission
policies SHALL comply with AG-011 through
AG-017.

**Decision Rationale:**

A shared Seller-wide allowance simplifies
Seller configuration and usage management
across eligible Discovery Services.

Count-based usage control provides a consistent
measurement unit without requiring separate
allowances for each Discovery Service.

Service-specific attribution preserves
commercial pricing flexibility, billing
integrity, and financial transparency.

Separating Human Buyer and authorized AI-agent
usage policies preserves the established
MVP Human Buyer commercial model.

**Work Required:**

- Implement Seller opt-in and applicable
  financial authorization controls.
- Implement shared Seller-wide allowance
  configuration.
- Implement atomic usage accounting.
- Implement actor-specific and service-specific
  measurement and attribution.
- Implement technical retry and duplicate
  suppression.
- Implement regular and complimentary usage
  classification.
- Preserve independent Human Buyer monetary
  allowance and spending controls.
- Integrate applicable policies established
  in AG-011 through AG-017.
- Implement Seller usage visibility and
  auditable usage records.

**Evidence Required:**

- Correct shared allowance consumption across
  eligible Discovery Services.
- Correct service-specific attribution.
- Correct concurrent usage accounting.
- No duplicate allowance consumption.
- No allowance consumption for metadata-only
  retrieval.
- No allowance consumption for invalid or
  unauthorized accesses.
- Correct regular and complimentary usage
  classification.
- Correct separation of usage accounting
  and Billing Qualification.
- Correct independence from Human Buyer
  monetary allowances and spending controls.
- Accurate Seller usage visibility and
  audit records.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP authorized
AI-agent Discovery commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Business Model / Discovery Engine /
Discovery Analytics / Finance

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md

**Related Decisions:**

- PD-010
- PD-012
- AG-011 through AG-018

**Validation Result:** TBD

---

## AG-011: AI-Agent Usage Allowance Period

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve define and manage the
applicable usage allowance period for
Seller-authorized AI-agent Discovery?

**Why This Matters:**

Different Sellers may have different business
objectives, operating schedules, and Discovery
campaign requirements.

Sellers require flexibility in determining
the period over which their authorized
AI-agent usage allowance applies.

PinkCurve must also ensure predictable
allowance boundaries, accurate usage accounting,
and reliable financial reconciliation.

**Final Decision:**

A participating Seller SHALL select one of
the following AI-agent usage allowance periods:

- Daily.
- Monthly.
- Campaign-based.

Only one shared AI-agent usage allowance
configuration SHALL be active per Seller
at any given time.

The applicable usage allowance SHALL be
shared across eligible and authorized
Discovery Services under AG-010.

Daily and monthly usage allowances SHALL
reset at their applicable period boundaries.

Campaign-based usage allowances SHALL have
explicit start and end boundaries.

A new campaign allowance period SHALL be
established explicitly rather than through
an automatic reset of an expired campaign.

The applicable time zone, period boundaries,
and reset behavior SHALL be defined and
communicated clearly to the Seller.

Regular usage consumption SHALL NOT reset
merely because:

- The Seller increases or decreases the
  configured allowance.
- Authorized AI-agent Discovery is paused.
- Authorized AI-agent Discovery is resumed.
- Authorized AI-agent Discovery is stopped
  and subsequently reactivated within the
  same applicable allowance period.

Allowance adjustments SHALL comply with
AG-014.

Usage allowance exhaustion and previously
admitted request completion SHALL comply
with AG-016 and AG-017.

The selected AI-agent usage allowance period
SHALL remain independent of the monthly
Seller financial billing period.

Applicable AI-agent charges SHALL be
reconciled through the consolidated monthly
Seller invoice regardless of the selected
usage allowance period.

Historical allowance configurations,
applicable period boundaries, usage records,
and financial attribution SHALL remain
auditable.

Human Buyer monetary allowances and spending
controls SHALL remain independent of the
authorized AI-agent usage allowance period.

**Decision Rationale:**

Daily, monthly, and campaign-based allowance
periods provide flexibility for different
Seller business requirements.

Maintaining only one active configuration
per Seller simplifies usage management,
enforcement, and Seller visibility.

Explicit period boundaries prevent unintended
usage resets and preserve reliable usage
accounting.

Separating the usage allowance period from
the financial billing period preserves
consistent monthly financial reconciliation
and consolidated Seller invoicing.

**Work Required:**

- Implement daily allowance periods.
- Implement monthly allowance periods.
- Implement campaign-based allowance periods.
- Enforce one active allowance configuration
  per Seller.
- Define applicable time-zone behavior.
- Define period start and end boundaries.
- Implement reliable allowance reset behavior.
- Define campaign expiration and subsequent
  campaign activation behavior.
- Define period transition behavior for
  previously admitted requests.
- Prevent unauthorized or unintended
  allowance resets.
- Integrate mid-period allowance adjustments
  under AG-014.
- Preserve historical allowance configurations
  and usage attribution.
- Implement Seller visibility of applicable
  allowance periods and boundaries.
- Integrate monthly financial reconciliation
  independently of allowance period selection.

**Evidence Required:**

- Correct daily allowance period behavior.
- Correct monthly allowance period behavior.
- Correct campaign-based allowance behavior.
- Enforcement of one active configuration
  per Seller.
- Correct time-zone and period boundary
  handling.
- Correct allowance reset behavior.
- No unintended resets following allowance
  adjustments, pauses, or reactivation.
- Correct handling of previously admitted
  requests across applicable period boundaries.
- Accurate historical usage attribution.
- Accurate Seller visibility of applicable
  allowance periods.
- Correct monthly financial reconciliation
  across different usage allowance periods.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP authorized
AI-agent Discovery commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Business Model / Discovery Engine /
Discovery Analytics / Finance

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 13-business-model.md

**Related Decisions:**

- AG-010
- AG-012
- AG-013
- AG-014
- AG-015
- AG-016
- AG-017

**Validation Result:** TBD

---

## AG-012: Estimated Charges and Final Reconciliation

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve calculate, communicate,
and reconcile Seller charges for authorized
AI-agent Discovery under a shared count-based
usage allowance?

**Why This Matters:**

Authorized AI-agent Discovery uses a shared
Seller-wide usage allowance across eligible
Discovery Services.

Different Discovery Services may have different
applicable unit prices.

Consequently, the configured usage allowance
does not directly establish a fixed maximum
monetary charge.

Sellers must clearly understand the relationship
between usage allowance consumption, estimated
charges, and final financial obligations.

**Final Decision:**

The authorized AI-agent usage allowance SHALL
be a count-based usage control rather than
a guaranteed maximum monetary charge.

PinkCurve SHALL clearly communicate this
distinction before obtaining Seller opt-in
and applicable Seller Owner financial
authorization.

Authorized AI-agent Discovery charges SHALL
be calculated using:

- Independently qualified regular AI-agent
  visual-media accesses.
- Applicable service-specific Billing
  Qualification requirements.
- Applicable service-specific unit prices.
- The approved uniform AI-agent discount.

The uniform AI-agent discount SHALL apply
consistently across eligible and commercially
authorized Discovery Services.

The applicable effective AI-agent unit price
SHALL be calculated as:

Effective AI-agent Unit Price =
Service-specific Unit Price x
(1 - Uniform AI-agent Discount Rate)

Estimated charges SHALL be calculated from
billing-eligible regular qualified AI-agent
visual-media accesses and their applicable
effective AI-agent unit prices.

Regular usage allowance consumption SHALL
remain distinguishable from commercial
Billing Qualification.

The following SHALL NOT generate Seller
AI-agent Discovery charges:

- Metadata-only retrieval.
- Candidate selection without qualified
  visual-media access.
- Technical retries and duplicate events.
- Invalid or unauthorized accesses.
- Unverified cached-media presentations.
- Complimentary qualified AI-agent accesses.
- AI-agent Qualified Offering Visits.
- AI-agent Real-Time Discovery destination visits.

Real-Time Discovery commercial pricing and
billing activation SHALL remain subject
to PD-012.

Applicable QRI measurement and regular usage
accounting SHALL NOT independently authorize
Seller charges.

Seller-facing estimated charges SHALL be
updated under AG-013.

Estimated charges SHALL remain provisional
until applicable qualification review,
financial adjustments, and monthly
reconciliation have been completed.

PinkCurve SHALL reconcile applicable authorized
AI-agent Discovery charges through the
consolidated monthly Seller invoice.

Authorized AI-agent Discovery charges SHALL
remain separately identifiable by applicable
Discovery Service.

PinkCurve SHALL preserve applicable:

- Qualified access identifiers.
- Seller and Buyer attribution.
- AI-agent and authorization attribution.
- Discovery Service attribution.
- Regular or complimentary classification.
- Billing Qualification status.
- Applicable unit price.
- Applicable discount rate.
- Effective AI-agent unit price.
- Pricing policy attribution.
- Financial adjustments.
- Invoice attribution.

Complimentary qualified AI-agent accesses
SHALL be excluded from both estimated
Seller charges and final Seller charges.

Human Buyer monetary allowances, spending
limits, and applicable monetary grace
policies SHALL remain independent of
authorized AI-agent Discovery usage
allowances and estimated charges.

Creative Production charges SHALL remain
independent of authorized AI-agent Discovery
usage allowances and discounts.

Applicable Human Buyer Discovery charges,
authorized AI-agent Discovery charges,
and Creative Production charges SHALL
remain separately identifiable within
the consolidated monthly Seller invoice.

**Superseded Policy:**

The earlier AG-005 requirement for a
mandatory hard monetary spending cap
for authorized AI-agent Discovery is
superseded by the approved count-based
usage allowance and estimated billing
model established under AG-010 through
AG-017.

This supersession applies specifically
to the mandatory monetary spending cap
requirement for authorized AI-agent Discovery.

It SHALL NOT supersede applicable Human
Buyer monetary spending controls or
other independently established
authorization and financial safeguards.

**Decision Rationale:**

A shared count-based usage allowance
provides Sellers with a consistent
mechanism for controlling authorized
AI-agent Discovery usage.

Service-specific unit prices preserve
the commercial characteristics of
individual Discovery Services.

A uniform AI-agent discount simplifies
the authorized AI-agent commercial model.

Estimated charge visibility provides
Sellers with financial transparency
without incorrectly representing a
usage allowance as a guaranteed
monetary spending cap.

Monthly reconciliation preserves
financial accuracy, billing integrity,
and consolidated Seller invoicing.

**Work Required:**

- Implement explicit Seller opt-in and
  Seller Owner financial authorization.
- Communicate the distinction between
  count-based usage control and monetary
  spending control.
- Establish applicable service-specific
  unit prices.
- Establish the uniform AI-agent
  discount rate.
- Implement effective AI-agent unit
  price calculation.
- Implement actor-specific Billing
  Qualification.
- Implement estimated charge calculation.
- Preserve applicable pricing and
  discount policy attribution.
- Exclude complimentary qualified
  accesses from Seller charges.
- Implement qualification review and
  financial adjustment processing.
- Integrate monthly financial reconciliation.
- Integrate consolidated monthly
  Seller invoicing.
- Preserve independent Human Buyer
  and Creative Production financial
  policies.
- Ensure authorized AI-agent Discovery
  implementation follows the approved
  count-based usage allowance and
  estimated billing model rather than
  the superseded AG-005 mandatory
  monetary spending cap requirement.
- Preserve applicable Human Buyer
  monetary spending controls and
  independently established financial
  safeguards.

**Evidence Required:**

- Correct service-specific pricing.
- Correct uniform discount application.
- Correct effective AI-agent unit
  price calculation.
- Correct distinction between regular
  usage consumption and Billing
  Qualification.
- Accurate estimated charge calculation.
- No charges for complimentary accesses.
- No charges for metadata-only retrieval,
  duplicate events, or unauthorized accesses.
- No charges for AI-agent Qualified
  Offering Visits or Real-Time Discovery
  destination visits.
- No QRI-derived charges before applicable
  commercial activation under PD-012.
- Accurate pricing and discount attribution.
- Accurate monthly financial reconciliation.
- Accurate consolidated Seller invoice
  line items.
- Correct handling of financial adjustments.
- No duplicate financial charges.
- Correct independence from Human Buyer
  and Creative Production financial policies.
- Seller understanding of the distinction
  between usage allowances and estimated
  monetary charges.

**Decision Needed By:**

Policy established.

Applicable service-specific prices,
the uniform AI-agent discount rate,
financial authorization requirements,
implementation, and validation SHALL
be established before post-MVP authorized
AI-agent Discovery commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Business Model / Discovery Analytics /
Finance

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 13-business-model.md

**Related Decisions:**

- PD-010
- PD-012
- BD-001
- BD-003
- BD-004
- AG-005
- AG-010
- AG-011
- AG-013
- AG-014
- AG-016
- AG-017

**Validation Result:** TBD

---

## AG-013: Daily Seller Billing Visibility

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve provide Sellers with
visibility into authorized AI-agent Discovery
usage and estimated financial charges?

**Why This Matters:**

The shared AI-agent usage allowance controls
usage rather than establishing a guaranteed
maximum monetary charge.

Sellers require sufficient visibility into
their usage consumption and estimated charges
to make informed business decisions.

PinkCurve must distinguish real-time usage
accounting from estimated financial charges
and final reconciled financial obligations.

**Final Decision:**

PinkCurve SHALL provide participating Sellers
with visibility into authorized AI-agent
Discovery usage and estimated charges.

Regular usage allowance consumption SHALL
be tracked in real time.

Seller-facing estimated AI-agent Discovery
charges SHALL be updated once daily.

Seller-facing usage and financial visibility
SHALL include:

- Applicable allowance period.
- Configured usage allowance.
- Regular allowance units consumed.
- Remaining regular allowance units.
- Allowance utilization percentage.
- Daily estimated AI-agent Discovery charges.
- Month-to-date estimated AI-agent Discovery
  charges.
- Service-specific usage and estimated charges.
- Complimentary qualified AI-agent accesses.
- Estimated charge as-of timestamp.
- Applicable provisional or final financial
  status.

Real-time usage allowance consumption SHALL
remain distinguishable from daily estimated
financial charges.

The daily financial update SHALL NOT delay
real-time allowance enforcement, request
admission controls, or applicable usage
threshold notifications.

Estimated charges SHALL be calculated in
accordance with AG-012.

Only billing-eligible regular qualified
AI-agent visual-media accesses SHALL
contribute to estimated Seller charges.

Complimentary qualified AI-agent accesses
SHALL be reported separately and SHALL NOT
contribute to estimated or final Seller
charges.

Estimated charges MAY change following:

- Qualification review.
- Invalid event identification.
- Duplicate event reconciliation.
- Applicable financial corrections.
- Credits and adjustments.
- Monthly financial reconciliation.

PinkCurve SHALL clearly identify estimated
charges as provisional financial information.

Estimated charges SHALL NOT constitute
a separate invoice or an additional
payment obligation.

Final reconciled AI-agent Discovery charges
SHALL be included in the consolidated
monthly Seller invoice under Chapter 13.

Human Buyer Discovery charges, authorized
AI-agent Discovery charges, and Creative
Production charges SHALL remain separately
identifiable in Seller financial visibility.

Human Buyer monetary allowances and spending
controls SHALL remain independent of
authorized AI-agent usage accounting.

**Decision Rationale:**

Real-time usage accounting enables reliable
allowance enforcement and timely Seller
usage management.

Daily estimated financial updates provide
Sellers with financial transparency without
requiring continuous financial reconciliation.

Separating provisional estimates from final
reconciled charges preserves financial
accuracy and prevents misleading Seller
financial information.

Separate reporting of complimentary usage
provides transparency without incorrectly
attributing complimentary accesses to
Seller financial obligations.

**Work Required:**

- Implement real-time allowance consumption
  tracking.
- Implement remaining allowance calculation.
- Implement allowance utilization calculation.
- Implement daily estimated charge processing.
- Implement service-specific usage and
  estimated charge reporting.
- Implement daily and month-to-date
  estimated charge visibility.
- Implement estimated charge as-of timestamps.
- Implement provisional and final financial
  status identification.
- Implement separate complimentary usage
  reporting.
- Implement qualification review and
  financial adjustment processing.
- Integrate monthly financial reconciliation.
- Integrate Seller financial visibility
  with consolidated monthly invoicing.
- Preserve independent Human Buyer
  and Creative Production financial
  reporting.

**Evidence Required:**

- Accurate real-time allowance consumption.
- Accurate remaining allowance calculation.
- Accurate allowance utilization percentage.
- Successful daily estimated charge updates.
- Accurate service-specific estimated charges.
- Accurate month-to-date estimated charges.
- Accurate estimated charge as-of timestamps.
- Correct provisional and final financial
  status identification.
- Correct exclusion of complimentary usage
  from estimated and final charges.
- Correct handling of qualification review
  and financial adjustments.
- No delay in real-time allowance enforcement
  caused by daily financial processing.
- Accurate monthly financial reconciliation.
- Clear separation of Human Buyer Discovery,
  authorized AI-agent Discovery, and
  Creative Production charges.
- Seller understanding of usage consumption,
  estimated charges, and final charges.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP authorized
AI-agent Discovery commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Seller Experience / Discovery Analytics /
Business Model / Finance

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 13-business-model.md

**Related Decisions:**

- BD-003
- AG-010
- AG-011
- AG-012
- AG-014
- AG-015
- AG-016
- AG-017

**Validation Result:** TBD

---

## AG-014: Mid-Period Allowance Changes

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve manage Seller-authorized
changes to the shared AI-agent usage allowance
during an active allowance period?

**Why This Matters:**

Sellers may need to adjust their authorized
AI-agent usage allowance in response to
business requirements, Discovery performance,
estimated charges, or changing commercial
objectives.

PinkCurve must support these adjustments
without compromising usage accounting,
request admission integrity, or financial
reconciliation.

**Final Decision:**

An appropriately authorized Seller actor
SHALL be permitted to increase or decrease
the configured AI-agent usage allowance
during an active allowance period.

Applicable Seller Owner financial authorization
requirements SHALL be satisfied.

Approved allowance changes SHALL take
effect immediately for subsequent request
admission and usage accounting.

An allowance adjustment SHALL NOT:

- Reset previously consumed regular
  allowance units.
- Reverse previously qualified usage.
- Reverse valid previously incurred charges.
- Change the applicable allowance period.
- Convert previously classified complimentary
  accesses into regular usage.
- Generate retroactive Seller charges for
  previously complimentary accesses.

### Allowance Increase

When the Seller increases the configured
allowance, PinkCurve SHALL calculate the
remaining regular allowance using the
revised allowance and previously consumed
regular usage.

New authorized AI-agent Discovery requests
MAY be admitted when regular allowance
capacity becomes available, subject to
applicable authorization, eligibility,
and operational controls.

An allowance increase SHALL NOT override
an explicit Seller pause, suspension,
authorization withdrawal, or applicable
trust and security restriction.

### Allowance Decrease

When the Seller decreases the configured
allowance, PinkCurve SHALL preserve all
previously consumed regular usage.

If the revised allowance is greater than
previously consumed regular usage, the
remaining regular allowance SHALL be
calculated using the revised allowance.

If the revised allowance is equal to or
less than previously consumed regular
usage, PinkCurve SHALL:

- Record zero remaining regular allowance.
- Prevent admission of new AI-agent
  Discovery requests for the affected Seller.
- Preserve valid previously consumed
  regular usage and associated charges.
- Permit eligible previously admitted
  requests to complete under AG-017.
- Classify applicable qualified accesses
  beyond the revised allowance as
  complimentary under AG-016.

An allowance decrease SHALL NOT result
in negative remaining allowance units.

### Allowance Change Integrity

Allowance changes, request admission,
and regular usage accounting SHALL be
coordinated atomically and SHALL remain
concurrency-safe.

PinkCurve SHALL preserve an auditable
record of each allowance adjustment,
including:

- Seller identifier.
- Authorized actor identifier.
- Applicable authorization evidence.
- Previous allowance value.
- Revised allowance value.
- Effective timestamp.
- Applicable allowance period.
- Regular usage consumed at the time
  of the adjustment.
- Remaining regular allowance following
  the adjustment.

Seller-facing usage visibility SHALL
reflect the revised allowance and
remaining regular usage.

Applicable threshold notifications SHALL
be managed under AG-015.

Previously admitted request completion
SHALL comply with AG-016 and AG-017.

Human Buyer monetary allowances and spending
controls SHALL remain independent of
authorized AI-agent allowance adjustments.

**Decision Rationale:**

Immediate allowance adjustments provide
Sellers with flexibility to respond to
changing business requirements.

Preserving previously consumed usage
and valid financial charges prevents
retroactive manipulation of usage
accounting and billing.

Preserving previously admitted requests
supports reliable authorized AI-agent
Discovery operations.

Atomic enforcement and auditable adjustment
records protect usage accounting integrity
and financial accountability.

**Work Required:**

- Implement authorized allowance increases.
- Implement authorized allowance decreases.
- Validate applicable Seller financial
  authorization.
- Implement immediate allowance adjustment
  processing.
- Implement remaining allowance recalculation.
- Implement concurrency-safe coordination
  of allowance changes, request admission,
  and usage accounting.
- Preserve previously consumed regular usage.
- Preserve valid previously incurred charges.
- Preserve historical complimentary usage
  classification.
- Implement request admission suspension
  when the revised allowance is exhausted.
- Implement eligible request admission
  following an allowance increase.
- Preserve explicit Seller pause and
  suspension controls.
- Integrate previously admitted request
  completion under AG-017.
- Integrate threshold notifications
  under AG-015.
- Implement auditable allowance adjustment
  records.
- Update Seller-facing usage visibility.

**Evidence Required:**

- Correct immediate allowance increases.
- Correct immediate allowance decreases.
- Correct remaining allowance calculation.
- No negative remaining allowance units.
- No unauthorized allowance adjustments.
- No unintended allowance resets.
- No retroactive reversal of valid usage
  or charges.
- No retroactive charges for previously
  complimentary accesses.
- Correct request admission behavior
  following allowance adjustments.
- Correct preservation of explicit Seller
  pause and suspension controls.
- Correct handling of previously admitted
  requests.
- Correct concurrent allowance adjustment
  and usage accounting.
- Accurate allowance adjustment audit records.
- Accurate Seller-facing usage visibility.
- Correct independence from Human Buyer
  monetary spending controls.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP authorized
AI-agent Discovery commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Seller Experience / Business Model /
Discovery Engine / Discovery Analytics / Finance

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 13-business-model.md

**Related Decisions:**

- AG-010
- AG-011
- AG-012
- AG-013
- AG-015
- AG-016
- AG-017

**Validation Result:** TBD

---

## AG-015: Usage Threshold Notifications

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

When and how should PinkCurve notify Sellers
about authorized AI-agent usage allowance
consumption and exhaustion?

**Why This Matters:**

Sellers require timely visibility into
their authorized AI-agent usage consumption
to manage Discovery participation effectively.

Without timely notifications, Sellers may
experience unexpected suspension of new
AI-agent Discovery request admissions.

PinkCurve must provide actionable notifications
without generating unnecessary or repetitive
Seller communications.

**Final Decision:**

PinkCurve SHALL notify participating Sellers
when regular AI-agent usage consumption
reaches the following thresholds:

- 80% of the configured usage allowance.
- 100% of the configured usage allowance.

Threshold evaluation SHALL be based on
regular usage allowance consumption rather
than estimated monetary charges.

Threshold notifications SHALL be independent
of the daily estimated financial charge
processing established under AG-013.

### 80% Usage Threshold Notification

When regular usage consumption reaches
80% of the configured allowance, PinkCurve
SHALL notify the Seller.

The notification SHALL communicate:

- The configured usage allowance.
- Regular allowance units consumed.
- Remaining regular allowance units.
- The applicable allowance period.
- The approaching allowance exhaustion.
- The option to consider increasing
  the configured allowance.

The notification SHALL NOT automatically
increase the Seller's usage allowance.

Any allowance increase SHALL require
applicable authorization under AG-014.

### 100% Usage Threshold Notification

When regular usage consumption reaches
100% of the configured allowance, PinkCurve
SHALL notify the Seller.

The notification SHALL communicate:

- Exhaustion of the regular usage allowance.
- Suspension of new authorized AI-agent
  Discovery request admissions for the
  affected Seller.
- Permitted completion of eligible
  previously admitted requests under
  AG-017.
- Complimentary classification of
  applicable qualified accesses beyond
  the regular allowance under AG-016.
- The option to increase the configured
  allowance.
- The applicable allowance period and
  next reset boundary, where applicable.

PinkCurve SHALL clearly communicate that
complimentary qualified accesses permitted
under AG-016 SHALL NOT generate additional
Seller charges.

The notification SHALL NOT imply that
all authorized AI-agent Discovery activity
has immediately stopped.

Eligible previously admitted requests
MAY continue under AG-017.

### Notification Integrity

Threshold notifications SHALL be generated
from authoritative regular usage accounting.

Threshold detection SHALL accommodate
concurrent qualified AI-agent accesses
and allowance adjustments.

PinkCurve SHALL suppress duplicate
notifications for the same threshold
within the applicable allowance period.

Allowance adjustments under AG-014 SHALL
be handled without generating unnecessary
or repetitive notifications.

PinkCurve SHALL preserve auditable records
of applicable threshold notifications.

Notification delivery failures SHALL NOT
prevent or delay applicable usage allowance
enforcement or request admission controls.

Notification delivery SHALL NOT constitute
Seller financial authorization or approval
of an allowance increase.

### Independence from Human Buyer Discovery

Authorized AI-agent usage threshold
notifications SHALL remain distinguishable
from Human Buyer monetary allowance and
spending notifications.

Exhaustion of the authorized AI-agent
usage allowance SHALL NOT independently
suspend eligible Human Buyer Discovery.

**Decision Rationale:**

The 80% threshold provides Sellers with
an opportunity to review usage before
allowance exhaustion.

The 100% threshold informs Sellers of
the applicable request admission restrictions
and available allowance management options.

Clear communication of complimentary usage
prevents misunderstanding of additional
financial obligations.

Duplicate notification suppression reduces
unnecessary Seller communications.

Separating usage threshold notifications
from daily estimated financial processing
preserves timely operational visibility.

**Work Required:**

- Implement 80% usage threshold detection.
- Implement 100% usage threshold detection.
- Implement concurrency-safe threshold
  evaluation.
- Implement Seller notification generation.
- Establish applicable notification channels
  and delivery requirements.
- Implement duplicate notification suppression.
- Define notification behavior following
  allowance increases and decreases.
- Implement notification handling across
  allowance period boundaries.
- Implement notification delivery failure
  handling.
- Integrate Seller allowance management
  capabilities.
- Communicate complimentary usage treatment.
- Implement auditable notification records.
- Preserve independent Human Buyer monetary
  spending notifications.

**Evidence Required:**

- Correct 80% threshold detection.
- Correct 100% threshold detection.
- Correct notification generation when
  concurrent accesses cross a threshold.
- Correct threshold evaluation following
  allowance adjustments.
- No unnecessary duplicate notifications.
- Correct notification behavior across
  allowance period boundaries.
- Accurate communication of remaining
  regular allowance units.
- Accurate communication of request
  admission restrictions.
- Accurate communication of complimentary
  usage treatment.
- No unauthorized automatic allowance
  increases.
- No delay in allowance enforcement caused
  by notification delivery failures.
- Accurate notification audit records.
- Seller understanding of notification
  meaning and available actions.
- Correct separation from Human Buyer
  monetary spending notifications.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP authorized
AI-agent Discovery commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Seller Experience / Business Model /
Discovery Engine / Discovery Analytics

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 13-business-model.md

**Related Decisions:**

- AG-010
- AG-011
- AG-012
- AG-013
- AG-014
- AG-016
- AG-017

**Validation Result:** TBD

---

## AG-016: Complimentary Overage

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve manage qualified
AI-agent visual-media accesses beyond
a Seller's configured usage allowance
when previously admitted requests
are permitted to complete?

**Why This Matters:**

Multiple authorized AI-agent Discovery
requests may be admitted concurrently
before a Seller's regular usage allowance
becomes exhausted.

Interrupting previously admitted requests
solely because the Seller's allowance
becomes exhausted may negatively affect
Discovery reliability and Buyer experience.

However, Sellers SHALL NOT incur additional
financial charges for qualified accesses
beyond their authorized regular usage
allowance.

PinkCurve requires a controlled mechanism
for completing eligible previously admitted
requests while preserving Seller financial
protection and usage accounting integrity.

**Final Decision:**

PinkCurve SHALL permit complimentary
qualified AI-agent visual-media accesses
beyond the Seller's configured regular
usage allowance only when permitted
under AG-017.

Complimentary usage SHALL apply only
to eligible requests admitted before
the applicable regular usage allowance
became exhausted.

PinkCurve SHALL absorb the applicable
operational costs associated with
complimentary qualified AI-agent
visual-media accesses.

Complimentary qualified accesses SHALL NOT:

- Consume additional regular usage
  allowance units.
- Generate Seller financial charges.
- Contribute to daily estimated
  Seller charges.
- Contribute to final reconciled
  Seller charges.
- Generate additional Seller payment
  obligations.
- Be carried forward as regular usage
  consumption into a subsequent
  allowance period.

Complimentary usage SHALL remain subject
to applicable authorization, eligibility,
qualification, trust, security, and
request completion requirements.

Complimentary classification SHALL NOT
make an otherwise invalid or unauthorized
access qualified.

### Complimentary Usage Boundaries

PinkCurve SHALL NOT establish a fixed
percentage-based complimentary grace
allowance.

PinkCurve SHALL NOT establish a guaranteed
minimum complimentary usage count.

The number of complimentary qualified
accesses SHALL result from eligible
previously admitted requests completing
under AG-017.

Complimentary usage SHALL NOT constitute
an additional Seller-configured usage
allowance.

Complimentary usage SHALL NOT authorize
admission of new AI-agent Discovery
requests after regular allowance exhaustion.

Applicable request scope and operational
safeguards SHALL prevent indefinite
request continuation or abuse.

### Usage Classification Integrity

PinkCurve SHALL distinguish between:

- Regular qualified AI-agent accesses.
- Billing-eligible regular qualified
  AI-agent accesses.
- Complimentary qualified AI-agent
  accesses.
- Invalid or otherwise non-qualified
  AI-agent accesses.

Regular and complimentary usage
classification SHALL be concurrency-safe.

Technical retries and duplicate delivery
events SHALL NOT generate additional
regular or complimentary qualified
usage records.

Subsequent allowance increases SHALL NOT
retroactively convert previously classified
complimentary accesses into regular usage.

Previously classified complimentary
accesses SHALL NOT become billable solely
because additional regular allowance
capacity subsequently becomes available.

### Seller Visibility and Audit

Complimentary qualified AI-agent accesses
SHALL be reported separately from regular
usage allowance consumption.

Seller-facing reporting SHALL identify:

- Applicable Discovery Service.
- Complimentary qualified access count.
- Applicable allowance period.
- Applicable reporting period.
- Zero associated Seller charges.

PinkCurve SHALL preserve applicable
request admission, authorization,
qualification, attribution, and usage
classification evidence.

Complimentary usage SHALL remain
auditable through monthly financial
reconciliation.

### Economic Accountability

PinkCurve SHALL separately measure
the operational costs attributable
to complimentary AI-agent usage.

Complimentary usage SHALL be included
in applicable PinkCurve operational
cost and economic sustainability
analysis.

Complimentary usage SHALL NOT be
represented as Seller revenue.

PinkCurve SHALL evaluate complimentary
usage patterns to identify excessive
operational costs, abnormal behavior,
or potential abuse.

Any future modification of the
complimentary usage policy SHALL
require an explicitly approved
commercial policy decision.

### Independence from Human Buyer Discovery

Complimentary AI-agent usage SHALL
remain independent of Human Buyer
monetary allowances, spending controls,
and Seller-authorized monetary grace
policies.

The complimentary AI-agent usage
policy SHALL NOT modify established
Human Buyer financial policies.

**Decision Rationale:**

Allowing eligible previously admitted
requests to complete supports reliable
authorized AI-agent Discovery operations.

Complimentary classification protects
Sellers from additional charges beyond
their authorized regular usage allowance.

Avoiding a fixed percentage or minimum
grace count prevents creation of an
additional guaranteed usage entitlement.

Separate usage classification and
reporting preserve financial transparency,
billing integrity, and operational
accountability.

Measuring complimentary operational
costs supports evaluation of PinkCurve's
long-term economic sustainability.

**Work Required:**

- Implement complimentary qualified
  access classification.
- Validate previously admitted request
  eligibility under AG-017.
- Implement concurrency-safe regular
  and complimentary usage accounting.
- Prevent duplicate complimentary
  usage records.
- Exclude complimentary accesses
  from estimated Seller charges.
- Exclude complimentary accesses
  from final Seller charges.
- Prevent retroactive conversion
  into billable regular usage.
- Implement separate Seller-facing
  complimentary usage reporting.
- Implement complimentary usage
  audit records.
- Measure attributable operational
  costs.
- Implement applicable abuse detection
  and operational safeguards.
- Integrate monthly financial
  reconciliation.
- Preserve independent Human Buyer
  monetary grace policies.

**Evidence Required:**

- Correct complimentary classification
  following regular allowance exhaustion.
- Complimentary usage limited to
  eligible previously admitted requests.
- Correct concurrent regular and
  complimentary usage accounting.
- No duplicate complimentary usage
  records.
- No additional regular allowance
  consumption from complimentary accesses.
- No estimated Seller charges for
  complimentary accesses.
- No final Seller charges for
  complimentary accesses.
- No retroactive Seller charges following
  subsequent allowance increases.
- No unauthorized new request admission
  based on complimentary usage.
- Accurate separate Seller reporting.
- Accurate complimentary usage
  audit records.
- Accurate attributable operational
  cost measurement.
- Effective abuse prevention.
- Correct independence from Human
  Buyer monetary grace policies.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP
authorized AI-agent Discovery
commercial activation.

Economic sustainability of complimentary
usage SHALL be evaluated before
commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Business Model / Discovery Engine /
Discovery Analytics / Finance / Operations

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 13-business-model.md

**Related Decisions:**

- AG-010
- AG-011
- AG-012
- AG-013
- AG-014
- AG-015
- AG-017

**Validation Result:** TBD

---

## AG-017: Request-Based Visits and In-Progress Completion

**Status:** Decided

**Scope:** Post-MVP authorized AI-agent Discovery.

**Question:**

How should PinkCurve define authorized
AI-agent Discovery visits, manage request
admission, and handle previously admitted
requests when a Seller's regular usage
allowance becomes exhausted?

**Why This Matters:**

Authorized AI agents may submit Discovery
requests on behalf of registered Human Buyers.

The Discovery Engine may identify multiple
relevant Discovery Media associated with
different Sellers and Discovery Services.

Multiple authorized AI-agent Discovery
requests may also execute concurrently.

PinkCurve requires a consistent mechanism
for defining visits, controlling request
admission, enforcing Seller usage allowances,
and preserving reliable request completion.

**Final Decision:**

### Request-Based Visit Definition

One authorized AI-agent Discovery request
SHALL constitute one AI-agent Discovery visit.

Each visit SHALL have a unique request
identifier.

Technical retries, duplicate requests,
and repeated delivery attempts associated
with the same logical request SHALL NOT
constitute additional visits.

An AI-agent Discovery visit SHALL NOT
be defined by an arbitrary fixed session
duration.

PinkCurve SHALL NOT require a five-minute,
ten-minute, or other arbitrary session
window to establish a visit.

An AI-agent Discovery visit SHALL remain
distinct from:

- Qualified Offering Impressions.
- Qualified Brand Impressions.
- Qualified Real-Time Impressions.
- Qualified Offering Visits.
- Real-Time Discovery destination visits.

A request-based visit SHALL NOT independently
constitute a billable event.

### Authorization and Eligibility

Before admitting an authorized AI-agent
Discovery request, PinkCurve SHALL validate
applicable:

- AI-agent provider approval.
- AI-agent identity.
- Registered Human Buyer identity.
- Buyer-specific agent authorization.
- Authorization scope and validity.
- Request identity and idempotency.
- Seller participation and opt-in.
- Seller financial authorization.
- Discovery Service authorization.
- Discovery Media eligibility.
- Trust and security requirements.

Seller-specific admission eligibility SHALL
be evaluated independently for each
participating Seller.

Exhaustion of one Seller's usage allowance
SHALL NOT independently prevent Discovery
of eligible media associated with other
participating Sellers.

### Discovery Engine Result Selection

The Discovery Engine SHALL determine
the relevant Discovery Media selection
and appropriate number of results for
each authorized AI-agent Discovery request.

PinkCurve SHALL NOT establish a fixed
product-level Discovery Media count
quota per authorized request.

Discovery Media selection SHALL remain
subject to applicable:

- Buyer Discovery requirements.
- Structured Discovery request attributes.
- Discovery relevance.
- Discovery Media eligibility.
- Applicable Discovery Service requirements.
- Authorization scope.
- Trust and security controls.
- Operational safeguards.

Discovery Media candidate selection
SHALL NOT independently consume regular
usage allowance units.

Metadata-only retrieval SHALL NOT
independently consume regular usage
allowance units or generate Seller charges.

Only observable and independently
qualified AI-agent visual-media accesses
SHALL qualify for applicable regular
or complimentary usage accounting.

An AI agent's unobservable downstream
presentation of previously cached media
SHALL NOT independently constitute a
new qualified visual-media access.

### Seller-Specific Request Admission

PinkCurve SHALL admit new authorized
AI-agent Discovery requests for a Seller
only when:

- Applicable authorization and eligibility
  requirements are satisfied.
- The Seller's regular usage allowance
  has not been exhausted.
- Applicable operational controls permit
  request admission.

Request admission SHALL be atomic and
concurrency-safe.

PinkCurve SHALL preserve Seller-specific
request admission evidence.

Request admission SHALL NOT independently
consume a regular usage allowance unit.

Regular usage allowance consumption
SHALL occur only upon an independently
qualified AI-agent visual-media access.

Admission of a request SHALL NOT guarantee
that sufficient regular usage allowance
units remain available for every subsequent
qualified visual-media access associated
with that request.

### Regular Allowance Consumption

Each independently qualified regular
AI-agent visual-media access SHALL
consume one shared Seller usage allowance
unit under AG-010.

Regular usage allowance consumption
SHALL be atomic and concurrency-safe.

PinkCurve SHALL prevent concurrent
requests from consuming more regular
usage allowance units than are available
under the applicable allowance configuration.

Previously consumed valid regular usage
SHALL remain preserved following allowance
adjustments under AG-014.

Regular usage allowance consumption
SHALL remain distinct from commercial
Billing Qualification.

### Allowance Exhaustion

When a Seller's regular usage allowance
becomes exhausted, PinkCurve SHALL prevent
admission of new authorized AI-agent
Discovery requests for that Seller.

Allowance exhaustion SHALL include
situations where:

- Regular usage reaches the configured
  allowance.
- An authorized allowance decrease
  results in a revised allowance equal
  to or below previously consumed
  regular usage.

PinkCurve SHALL issue applicable Seller
notifications under AG-015.

New request admission MAY resume when
regular allowance capacity becomes
available through:

- An authorized allowance increase.
- An applicable new allowance period.

Resumption SHALL remain subject to
applicable authorization, eligibility,
Seller participation, and operational
controls.

An allowance increase or reset SHALL NOT
override an explicit Seller pause,
authorization withdrawal, suspension,
or applicable trust and security restriction.

### Previously Admitted Request Completion

Eligible authorized AI-agent Discovery
requests admitted for a Seller before
regular allowance exhaustion SHALL be
permitted to complete.

PinkCurve SHALL NOT interrupt an eligible
previously admitted request solely because
the Seller's regular usage allowance
has become exhausted.

Qualified visual-media accesses associated
with eligible previously admitted requests
SHALL consume remaining regular allowance
units while such units remain available.

Applicable qualified visual-media accesses
beyond the available regular allowance
SHALL be classified as complimentary
under AG-016.

Complimentary qualified accesses SHALL NOT:

- Consume additional regular allowance units.
- Generate estimated Seller charges.
- Generate final Seller charges.
- Authorize admission of new requests.

Previously admitted request completion
SHALL remain subject to applicable
authorization, eligibility, trust,
security, and operational safeguards.

Prior request admission SHALL NOT override
subsequent authorization withdrawal,
applicable media ineligibility, or
mandatory trust and security restrictions.

### Request Scope and Operational Safeguards

Each authorized AI-agent Discovery request
SHALL have a bounded and identifiable
operational scope.

PinkCurve SHALL implement appropriate
API and operational safeguards to prevent:

- Indefinite request continuation.
- Unauthorized request scope expansion.
- Reuse of previously admitted requests
  to bypass allowance exhaustion.
- Duplicate request admission.
- Duplicate qualified access accounting.
- Unauthorized visual-media retrieval.
- Abuse of complimentary usage.

Applicable technical request timeouts
and execution safeguards SHALL be
established during implementation.

Such safeguards SHALL NOT redefine
an AI-agent Discovery visit as an
arbitrary fixed-duration session.

### Request Identity and Auditability

PinkCurve SHALL preserve applicable
request and qualified access lineage,
including:

- Unique request identifier.
- Request idempotency evidence.
- Registered Buyer identifier.
- AI-agent identifier.
- Buyer authorization identifier.
- Seller identifier.
- Seller authorization evidence.
- Applicable Discovery Service.
- Discovery Media identifier.
- Request admission status.
- Request admission timestamp.
- Applicable allowance configuration.
- Applicable allowance period.
- Qualified visual-media access identifier.
- Qualified access timestamp.
- Regular or complimentary classification.
- Billing Qualification status.
- Request completion status.

Request admission, allowance adjustments,
regular usage accounting, and complimentary
classification SHALL remain concurrency-safe
and auditable.

### Concurrent Request Example

Consider a Seller with:

- Configured regular allowance: 1,000 units.
- Previously consumed regular usage: 995 units.
- Remaining regular allowance: 5 units.

Three eligible authorized AI-agent
Discovery requests have already been
admitted for the Seller.

These requests subsequently generate
12 independently qualified visual-media
accesses in total.

PinkCurve SHALL classify:

- Five accesses as regular usage.
- Seven accesses as complimentary usage.

The resulting usage records SHALL reflect:

- Total regular usage: 1,000 units.
- Complimentary usage: 7 units.
- Total qualified accesses: 1,007.
- Remaining regular allowance: 0 units.

No additional Seller charges SHALL
result from the seven complimentary
qualified accesses.

New request admission for the Seller
SHALL remain blocked until applicable
regular allowance capacity becomes
available.

The numerical values in this example
are illustrative and SHALL NOT establish
default allowance values.

### Independence from Human Buyer Discovery

Authorized AI-agent request admission,
request completion, and usage allowance
enforcement SHALL remain independent
of Human Buyer Discovery monetary
allowances and spending controls.

Exhaustion of an authorized AI-agent
usage allowance SHALL NOT independently
suspend eligible Human Buyer Discovery.

**Decision Rationale:**

Request-based visit identification
provides a consistent operational
boundary for authorized AI-agent
Discovery.

Allowing the Discovery Engine to determine
relevant Discovery Media selection
preserves Discovery relevance without
introducing arbitrary media-count quotas.

Atomic request admission and usage
accounting protect Seller usage
allowance integrity during concurrent
request execution.

Permitting eligible previously admitted
requests to complete supports reliable
Discovery operations and Buyer experience.

Complimentary classification protects
Sellers from additional financial
charges beyond their authorized regular
usage allowance.

Bounded request scope, idempotency,
authorization validation, and operational
safeguards protect PinkCurve against
abuse and uncontrolled operational costs.

**Work Required:**

- Implement unique request identification.
- Implement request idempotency.
- Implement applicable AI-agent and
  Buyer authorization validation.
- Implement Seller-specific participation
  and authorization validation.
- Implement Seller-specific request
  admission.
- Implement atomic request admission.
- Implement Discovery Engine-controlled
  media selection.
- Distinguish metadata retrieval from
  qualified visual-media access.
- Implement atomic regular usage accounting.
- Implement allowance exhaustion detection.
- Prevent new request admission following
  allowance exhaustion.
- Implement eligible previously admitted
  request completion.
- Implement complimentary usage
  classification under AG-016.
- Integrate allowance adjustments
  under AG-014.
- Integrate threshold notifications
  under AG-015.
- Define bounded request scope.
- Establish technical request timeouts
  and operational safeguards.
- Define request completion behavior
  across allowance period boundaries.
- Implement authorization withdrawal
  and eligibility change enforcement.
- Implement retry and duplicate suppression.
- Implement request and access lineage.
- Implement operational monitoring
  and abuse detection.
- Integrate usage accounting and monthly
  financial reconciliation.

**Evidence Required:**

- Correct identification of one logical
  request as one AI-agent Discovery visit.
- No duplicate visits caused by retries.
- Correct AI-agent and Buyer authorization.
- Correct Seller-specific request admission.
- Correct independent treatment of
  multiple participating Sellers.
- Correct Discovery Engine media selection.
- No usage consumption from metadata-only
  retrieval.
- No usage consumption from request
  admission alone.
- No duplicate qualified access accounting.
- Correct concurrent regular usage
  accounting.
- Correct allowance exhaustion detection.
- No unauthorized new request admission
  following allowance exhaustion.
- Correct completion of eligible previously
  admitted requests.
- Correct regular and complimentary
  usage classification.
- No Seller charges for complimentary
  qualified accesses.
- Correct behavior following authorized
  allowance adjustments.
- Correct handling of allowance period
  boundaries.
- Correct enforcement of authorization
  withdrawal and eligibility changes.
- Effective prevention of indefinite
  request continuation.
- Effective prevention of request reuse
  to bypass allowance controls.
- Accurate request and access audit records.
- Accurate monthly financial reconciliation.
- Correct independence from Human Buyer
  monetary spending controls.

**Decision Needed By:**

Policy established.

Applicable implementation and validation
SHALL be completed before post-MVP
authorized AI-agent Discovery commercial
activation.

Request scope, technical safeguards,
concurrency behavior, and economic
sustainability SHALL be validated before
commercial activation.

This implementation SHALL NOT be a prerequisite
for Alpha, Beta, or the public MVP launch.

**Decision Owner:**

Product / Discovery Engine / Discovery Analytics /
Architecture / Security / Business Model /
Finance / Operations

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md

**Related Decisions:**

- PD-010
- PD-012
- AG-010
- AG-011
- AG-012
- AG-013
- AG-014
- AG-015
- AG-016
- AG-018

**Validation Result:** TBD

---

## AG-018: Structured AI-Agent Discovery API

**Status:** Decided

**Scope:** Post-MVP

PinkCurve will provide secure, authenticated, structured Discovery APIs for authorized external AI agents acting on behalf of registered Buyers.

**Core Principles:**

- External AI agents are responsible for interpreting Human Buyer requests and converting them into structured discovery attributes.
- PinkCurve's external AI-Agent Discovery API accepts structured discovery requests only.
- PinkCurve will not accept free-form natural-language discovery inquiries or provide conversational LLM services through this API.
- Structured discovery attributes must remain flexible and extensible, consistent with PinkCurve's Adaptive Metadata Navigation principles.
- PinkCurve's Discovery Engine remains responsible for candidate retrieval, filtering, ranking, and discovery eligibility.
- Discovery follows a two-stage approach: compact structured metadata retrieval, followed by authorized retrieval of selected visual Discovery Media.
- Discovery Media remains visual-first: images and videos, not text-only listings.
- Metadata-only retrieval is not billable. Qualified visual-media access may be billable according to approved AI-agent discovery policies.
- Every request must satisfy applicable agent authentication, Buyer consent, authorization scope, Seller eligibility, Trust, privacy, and abuse-prevention requirements.
- Agent activity must remain distinguishable from direct Human Buyer activity for analytics, learning, and billing.
- PinkCurve will not grant external agents direct access to internal databases, Learning Engine models, or unrestricted Buyer Intelligence.

**Two-Level AI-Agent Authorization:**

PinkCurve requires two distinct levels of authorization before an external AI agent may perform Discovery on behalf of a registered Buyer.

**Level 1 — External AI-Agent Provider Approval**

- PinkCurve must approve and register each external AI-agent provider before permitting access to the AI-Agent Discovery API.
- Provider approval establishes the provider's eligibility to integrate with PinkCurve.
- Provider approval does not grant access to individual Buyer accounts or Buyer Discovery Profiles.

**Level 2 — Buyer-Specific Agent Authorization**

- Each registered Buyer must explicitly authorize each external AI agent to represent them within PinkCurve.
- Authorization granted to an agent outside PinkCurve does not automatically establish PinkCurve authorization.
- Authorization must identify the registered Buyer, authorized agent, permitted capabilities, and validity period.
- Buyers may grant authorization for a fixed period or until revoked.
- Buyers must be able to revoke authorization.
- An agent may perform proactive Discovery without a new Buyer request only while valid authorization permits it.

**Authorization Enforcement:**

- Every AI-Agent API request must authenticate the agent and validate the represented Buyer's authorization.
- An agent cannot obtain access merely by supplying a Buyer ID.
- Each discovery request must operate within one represented Buyer's authorization context.
- PinkCurve must prevent unauthorized access and information leakage between Buyers.
- Authorization does not bypass Seller eligibility, Trust, security, privacy, or AI-agent usage-allowance requirements.

**Core Security Principle:**

Approval of an AI-agent provider and authorization to represent a particular Buyer are separate permissions. Both must be valid before PinkCurve permits delegated Discovery.

**Security Rationale:**

Structured APIs reduce the external attack surface by limiting requests to validated data and explicitly authorized operations.

They also support deterministic validation, access control, rate limiting, request attribution, monitoring, and billing integrity.

Structured requests do not eliminate security risks. PinkCurve must continue to enforce authentication, authorization, input validation, resource limits, fraud detection, and operational security controls.

**Implementation Direction:**

The initial implementation should use a defined structured API contract. The exact endpoints, schemas, authentication mechanisms, and protocols will be determined during System Design.

An MCP-compatible interface may be evaluated later but must preserve the same authorization and security boundaries.

**Affected Chapters:**

- Chapter 3 — Product Architecture
- Chapter 6 — Discovery Engine
- Chapter 7 — Discovery Analytics
- Chapter 8 — Learning Engine
- Chapter 10 — AI Platform
- Chapter 11 — Data Architecture
- Chapter 12 — Security, Privacy, and Trust
- Chapter 13 — Business Model

**Validation Result:** Pending post-MVP implementation and testing.

**Post-MVP Authorized AI-Agent Discovery Flow:**

```text
PinkCurve approves external AI-agent provider
                    ↓
Registered Buyer authorizes that specific agent
                    ↓
External AI agent acts within authorization scope
                    ↓
Agent constructs structured discovery attributes
                    ↓
PinkCurve Secure AI-Agent Discovery API
                    ↓
Authenticate agent and validate Buyer authorization
                    ↓
Discovery Engine retrieves and ranks candidates
                    ↓
PinkCurve returns structured candidate metadata
                    ↓
AI agent selects relevant candidates
                    ↓
Agent requests selected visual Discovery Media
                    ↓
PinkCurve validates Seller eligibility,
authorization, usage allowance, and media access
                    ↓
PinkCurve returns authorized images / videos
                    ↓
AI agent may recommend media to represented Buyer
                    ↓
Buyer may visit Seller destination
```

**Discovery Flow Principles:**

- The external AI agent handles natural-language interaction with the Human Buyer.
- PinkCurve accepts structured discovery attributes, not conversational inquiries.
- PinkCurve controls discovery eligibility, ranking, authorization, and visual-media access.
- Metadata retrieval and visual-media access are separate API operations.
- Visual-media access must follow applicable Seller opt-in, usage allowance, and billing policies.
- Agent retrieval does not establish that the Human Buyer viewed the media.
- The Human Buyer remains the beneficiary of Discovery.
- PinkCurve does not conduct purchases or transactions on behalf of the Buyer.

Authorized agents may also initiate discovery proactively within the scope of valid Buyer authorization, without a new Buyer request for every discovery operation.

---

# Alpha and Beta Validation Decisions

## AV-001: Alpha Scope

**Status:** Open

**Question:**

What exact capabilities, registered human Buyers, Sellers, Discovery classifications, Offering categories, and initial U.S. geographic concentration should be included in PinkCurve Alpha?

**Guiding Purpose:**

> **The purpose of Alpha is to determine whether PinkCurve's approach to Meaningful Discovery works.**

Alpha should remain sufficiently constrained to produce understandable evidence while validating the core Buyer and Seller experiences, Discovery Engine, Adaptive Metadata Navigation (AMN), Discovery Analytics, and necessary Trust and Security controls.

The primary Alpha objective is to test whether registered human Buyers can discover worthwhile Offerings relevant to their interests, needs, intent, or context.

Alpha should not attempt to validate every possible Discovery classification, commercial model, or advanced platform capability simultaneously.

**Buyer Eligibility:**

Alpha is limited to registered human Buyers.

Anonymous Buyers and autonomous AI agents are excluded from MVP Alpha.

Buyer registration, identity integrity, and appropriate consent requirements must be implemented before qualified Buyer activity is used for validation or Seller billing simulation.

**Discovery Classification Scope:**

PinkCurve's Discovery classifications include:

- Offering Discovery
- Brand Recognition
- Real-Time Discovery
- Community Service Discovery
- Public Announcement Discovery

Alpha must explicitly identify which classifications are included in end-to-end testing and which are deferred or tested only through limited scenarios.

The existence of a Discovery classification in the architecture does not automatically require its complete production implementation during Alpha.

**Offering Discovery Alpha Scope:**

Offering Discovery should validate the core Meaningful Discovery hypothesis through a constrained set of Sellers, Offerings, Buyers, and geographic areas.

Alpha should test at minimum:

- Registered Buyer onboarding and access
- Mobile-first, visual-first Buyer Discovery experience
- Buyer Search, Browse, Intent, and AMN interactions as included in the approved Alpha scope
- Offering relevance and Discovery Fit
- AMN usefulness
- Offering Knowledge and metadata quality
- Discovery Media presentation and navigation
- Buyer feedback, including negative feedback where supported
- Qualified Offering Visit (QOV) measurement
- Legitimate repeat QOV qualification
- Discovery Event reliability and auditability
- Trust, fraud, and security controls
- Seller submission and approval workflows
- Buyer and Seller usability
- Platform latency, reliability, and operating cost

A QOV represents an independently qualified intentional outbound Buyer visit from PinkCurve to an approved Seller destination associated with an Offering.

QOV qualification does not require proof of Seller-side page loading, engagement, or conversion.

Legitimate repeat QOVs, including visits within 24 hours, must remain independently measurable.

Technical duplicates, invalid activity, and fraud must be excluded.

**Brand Recognition Alpha Scope:**

If Brand Recognition is included in Alpha, testing should validate:

- Approved Brand Recognition Discovery Media
- Buyer presentation and visibility evidence
- Qualified Brand Impression (QBI) measurement
- Legitimate repeat QBI qualification
- Distinction between a new qualified presentation and continuous visibility
- Technical duplicate and invalid-impression exclusion
- Unique QBI identification
- QBI billing eligibility and idempotency simulation where applicable
- Seller-facing qualified-exposure reporting
- Trust, fraud, and operational controls

Brand Recognition must not require a QOV or outbound Seller visit to establish a QBI.

Qualified exposure must not be represented as proof of brand awareness, recall, or purchase intent.

**Real-Time Discovery Alpha Scope:**

Because Real-Time Discovery is part of PinkCurve's MVP direction, Alpha should include a constrained end-to-end Real-Time Discovery capability.

The purpose is not to validate every possible Real-Time Offering type or commercial model. It is to determine whether PinkCurve can reliably complete the core Real-Time Discovery lifecycle:

Seller submits time-sensitive Offering  
→ PinkCurve validates and reviews it  
→ required approval is completed  
→ actual Discovery start time is established  
→ Offering becomes discoverable to relevant Buyers  
→ Buyer response is measured  
→ Offering expires or is ended early  
→ Discovery stops

Alpha should use a limited number of Real-Time Offering scenarios, Sellers, Buyers, and geographic areas so that PinkCurve can understand the resulting evidence.

The Alpha should test at minimum:

- Mobile-friendly Seller submission
- Seller-supplied truthful Offering information and media
- Required Offering Knowledge for Real-Time Discovery
- Approval workflow and approval latency
- Requested versus actual Discovery start time
- Minimum usable Discovery-period enforcement
- Freshness and current availability
- Geographic relevance
- Real-Time Discovery ranking and distribution
- Automatic expiration
- Seller early termination when an Offering becomes unavailable
- Buyer response measurement
- Qualified Real-Time Impression (QRI) measurement
- Qualified Offering Visit (QOV) measurement where applicable as a separate Buyer response metric
- Real-Time Discovery operating cost
- Trust, fraud, and audit controls
- Seller and Buyer experience

QRIs should be measured during Alpha where Real-Time Discovery is tested.

Potential QRI-based commercial pricing may be simulated without charging Sellers.

The purpose is to collect evidence needed to determine whether QRI-based billing should be approved, evaluate potential unit prices, assess Seller value, and validate sustainable unit economics.

QRI measurement does not itself authorize Seller charges.

Commercial billing remains subject to PD-012 and applicable Seller Owner financial authorization requirements.

**Community Service and Public Announcement Scope:**

If included in Alpha, Community Service Discovery and Public Announcement Discovery should use explicitly defined, limited validation scenarios.

Their inclusion must not automatically imply commercial billing.

Each classification should be evaluated according to its approved purpose, eligibility requirements, Discovery behavior, and applicable Trust and Security controls.

**Work Required:**

- Define Alpha Buyer population, limited to registered human Buyers
- Define Alpha Seller population
- Define included Discovery classifications
- Define Offering categories and representative scenarios
- Define initial U.S. geographic concentration
- Define representative purposeful and exploratory discovery scenarios
- Define required AI capabilities
- Define minimum mobile-first, visual-first Buyer Discovery experience
- Define AMN scope
- Define Seller submission and approval scope
- Define Trust and Security controls
- Define Discovery Analytics instrumentation
- Define QOV measurement and repeat-visit qualification requirements
- Define QBI measurement and repeat-impression qualification requirements where Brand Recognition is included
- Define support process
- Define constrained Alpha Real-Time Discovery scenarios
- Define Real-Time Seller submission and approval scope
- Define Real-Time Offering lifecycle and expiration testing
- Define initial minimum usable Discovery period for Alpha
- Define Real-Time geographic and Buyer-population scope
- Define QRI instrumentation and measurement
- Define Real-Time pricing and billing simulation requirements
- Define the boundary between Alpha validation and production financial charging
- Define Alpha operating-cost and reliability requirements

**Decision Needed By:**

Before Alpha implementation scope is finalized.

**Decision Owner:**

Product

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## AV-002: Alpha Success Criteria

**Status:** Open

**Question:**

What quantitative and qualitative evidence will demonstrate that PinkCurve's Alpha Discovery approach is working well enough to proceed to Beta?

**Guiding Principle:**

Alpha success must be based on evidence of Meaningful Discovery, not simply activity volume.

A Buyer who quickly discovers one worthwhile Offering may represent a better outcome than a Buyer who views many irrelevant Offerings.

Success criteria must distinguish Discovery quality, Buyer behavior, Seller value, operational reliability, and billing-measurement integrity.

**Potential Measures:**

**Buyer Discovery Value:**

- Buyers discover worthwhile Offerings relevant to their interests, needs, intent, or context
- Buyers can navigate without excessive confusion
- Buyers return to PinkCurve
- AMN improves Discovery usefulness
- AI improves relevance and Discovery Fit
- Buyers can provide meaningful feedback
- Mobile Buyer experience is usable and reliable

**Offering Discovery Measurement:**

- Qualified Offering Visit (QOV) volume
- QOV qualification accuracy
- Legitimate repeat QOV measurement
- Technical duplicate and fraudulent-activity exclusion
- QOV attribution to the appropriate Buyer and Offering
- Reliable distinction between Discovery Events, QOVs, and QOV-derived Billable Events

QOV volume alone does not establish Meaningful Discovery success.

QOV evidence should be considered together with Buyer relevance, satisfaction, return behavior, and Seller value.

**Brand Recognition Measurement, Where Included:**

- Qualified Brand Impression (QBI) volume
- QBI qualification accuracy
- Legitimate repeat QBI measurement
- Correct exclusion of continuous visibility, technical duplicates, and invalid impressions
- Reliable distinction between QBIs and QBI-derived Billable Events
- Seller understanding of qualified-exposure reporting

QBI volume measures qualified exposure, not verified brand awareness or purchase intent.

**Seller Value:**

- Sellers perceive meaningful value from Discovery
- Sellers understand the Discovery results reported to them
- Seller submission and approval processes are manageable
- Sellers express willingness to continue participating
- Seller-facing metrics are understandable and auditable

**Trust and Platform Reliability:**

- Trust remains strong
- Fraud is manageable
- Discovery Events are reliable
- Qualification records are accurate and traceable
- Platform performance is acceptable
- Operating costs are manageable
- Privacy and security controls operate as intended

**Real-Time Discovery:**

- Real-Time Offerings reach relevant Buyers while the Offerings are still useful and available
- Real-Time Offerings begin Discovery only after required approval and with sufficient usable Discovery time remaining
- Real-Time Offering expiration and Seller early termination reliably stop further Discovery
- Qualified Real-Time Impressions (QRIs) can be measured reliably
- Buyers take meaningful actions on relevant Real-Time Offerings where appropriate
- Time from Real-Time publication to meaningful Buyer response is measurable and useful
- Sellers perceive sufficient value from Real-Time Discovery to consider using it again
- Real-Time approval latency and operating cost are manageable
- Real-Time fraud, invalid traffic, stale information, and availability errors are manageable
- PinkCurve can reliably simulate candidate Real-Time billing models without requiring production charging during Alpha

For Real-Time Discovery, success should not be measured by impression volume alone.

A successful Real-Time Discovery occurs when PinkCurve helps a relevant Buyer discover a worthwhile time-sensitive Offering while that Offering is still valid and useful.

Real-Time Discovery evaluation should therefore consider relevance, freshness, timeliness, Buyer response, Seller value, Trust, and delivery cost together rather than optimizing any single activity metric.

High impression volume with low relevance, expired availability, weak Buyer response, or poor Seller value should not be interpreted as successful Real-Time Discovery.

**Billing and Measurement Validation:**

Alpha should validate that qualified measurement records can be accurately distinguished from financial Billable Events.

For Offering Discovery, QOV-derived Billable Event creation must be idempotent by `qov_id`.

For Brand Recognition, QBI-derived Billable Event creation must be idempotent by `qbi_id` where that classification is included.

Real-Time Discovery QRI measurement must not automatically create Seller charges before the applicable commercial billing policy is approved.

Billing simulation should evaluate accounting accuracy, duplicate prevention, Seller authorization, and spending-limit enforcement where applicable.

**Work Required:**

- Define quantitative metrics
- Define qualitative feedback
- Define minimum sample sizes
- Define test duration
- Define criteria for success, significant modification, reconsideration, or inconclusive results
- Define Beta readiness criteria
- Define Buyer relevance and Meaningful Discovery measures
- Define Buyer return and retention measures
- Define AMN effectiveness measures
- Define QOV measurement and qualification criteria
- Define QBI measurement and qualification criteria where Brand Recognition is included
- Define Seller perceived-value measures
- Define platform reliability and operating-cost measures
- Define Trust, fraud, and invalid-activity measures
- Define Real-Time Discovery Alpha success criteria
- Define Real-Time relevance, freshness, and availability measures
- Define approval-latency and publication-latency measures
- Define time-to-meaningful-Buyer-response measures
- Define Real-Time Seller repeat-use and perceived-value measures
- Define Real-Time operating-cost and unit-economics measures
- Define QRI measurement and candidate billable-unit evaluation for PD-012
- Define stale, expired, unavailable, fraudulent, and invalid Real-Time Discovery measures
- Define qualification-to-billing reconciliation and auditability measures

**Decision Needed By:**

Before Alpha begins.

**Decision Owner:**

Product / Analytics

**Affected Chapters:**

- 07-discovery-analytics.md
- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## AV-003: Test Data Strategy

**Status:** Open

**Question:**

What data should PinkCurve use for development, offline testing, Alpha validation, Discovery Analytics, billing-measurement validation, and AI evaluation?

**Why This Matters:**

Discovery quality cannot be evaluated without representative Offering and Buyer scenarios.

Test data must support both successful and unsuccessful Discovery outcomes, including cases where no suitable Offering exists.

Test data must also support validation of classification-specific measurement, repeat activity, billing integrity, Trust, and operational state changes.

**Test Data Principles:**

Test data should represent:

- Registered human Buyers with different interests, needs, intent, and contexts
- Sellers and approved Discovery services
- Representative Offering Knowledge and metadata
- Visual Discovery Media of varying quality
- Relevant and irrelevant Discovery results
- Purposeful and exploratory Buyer Discovery behavior
- Legitimate repeat Buyer activity
- Invalid, automated, duplicate, and fraudulent activity
- Different Discovery classifications where included in Alpha
- Different geographic and operational contexts

Synthetic test data should be used where appropriate to provide controlled, repeatable scenarios.

Real Seller Offering data may be used where authorized and appropriate privacy, security, and data-quality controls are satisfied.

**Offering Discovery Measurement Test Data:**

Test data should allow PinkCurve to verify:

- Intentional outbound Buyer visits to approved Seller destinations
- Qualified Offering Visit (QOV) creation
- Unique `qov_id` assignment
- Legitimate repeat QOVs, including repeat visits within 24 hours
- Technical duplicate prevention
- Invalid and fraudulent visit rejection
- Correct Buyer and Offering attribution
- QOV qualification without requiring Seller-side page-load or conversion evidence
- Idempotent QOV-derived Billable Event creation
- Correct treatment of nonbillable QOVs where Seller authorization or billing policy does not permit a charge

**Brand Recognition Measurement Test Data:**

Where Brand Recognition is included, test data should allow PinkCurve to verify:

- Qualified Brand Impression (QBI) creation
- Presentation and visibility evidence
- Unique `qbi_id` assignment
- Legitimate independently qualified repeat presentations
- Continuous visibility without an additional qualified presentation
- Technical duplicate prevention
- Invalid and fraudulent impression rejection
- QBI qualification without a Buyer click or QOV
- Idempotent QBI-derived Billable Event creation
- Correct treatment of nonbillable QBIs

**Time-Dependent Test Data Principle:**

Real-Time Discovery testing requires time-dependent test data rather than only static Offering records.

Test data should allow PinkCurve to simulate Offering lifecycle changes, approval delays, changing availability, expiration, Seller early termination, and Buyer activity at different points in the Discovery period.

Testing should verify not only whether PinkCurve selects the correct Offering, but also whether PinkCurve stops selecting an Offering when it is no longer valid, available, approved, or eligible for Discovery.

**Real-Time Discovery Test Data:**

Test data should allow PinkCurve to verify:

- Requested start time, approval time, and actual Discovery start time
- Minimum usable Discovery-period enforcement
- Future-start, active, expired, ended-early, unavailable, and suspended Offering states
- Geographic relevance
- Availability, quantity, and capacity changes where applicable
- Stale or conflicting Offering information
- Approval delays
- Buyer response and no-response scenarios
- Qualified Real-Time Impression (QRI) measurement
- Repeat Real-Time presentation and invalid-traffic scenarios
- Candidate Real-Time billing-unit simulation without production charging
- Correct separation of QRI measurement from unapproved commercial billing
- Technical duplicate, automated, and fraudulent Real-Time activity
- Correct termination of Discovery after expiration or Seller early termination

**Work Required:**

- Define synthetic test data
- Define real Seller Offering data
- Define registered Buyer test profiles
- Define representative purposeful and exploratory Discovery scenarios
- Define expected Discovery outcomes
- Define unsuccessful, irrelevant, ambiguous, and no-suitable-Offering Discovery outcomes
- Define fraud and Trust test cases
- Define AMN test cases
- Define representative visual Offering assets and visual-quality test cases
- Define AI evaluation datasets
- Define privacy protections
- Define QOV qualification, repeat-visit, and billing-idempotency test cases
- Define QBI qualification, repeat-impression, and billing-idempotency test cases where applicable
- Define separation of Discovery Events, qualified measurement records, and Billable Events
- Define Seller authorization and spending-limit simulation cases
- Define representative Real-Time Offering test data
- Define Real-Time Offering lifecycle and state-transition test cases
- Define requested start time, approval time, actual Discovery start time, and expiration test cases
- Define minimum usable Discovery-period test cases
- Define future-start, active, expired, ended-early, unavailable, and suspended Offering scenarios
- Define Real-Time location and geographic-relevance test cases
- Define availability, quantity, and capacity-change scenarios where applicable
- Define stale or conflicting Offering-information scenarios
- Define Real-Time approval-delay scenarios
- Define Real-Time Buyer response and no-response scenarios
- Define QRI measurement and candidate Real-Time billing-unit simulation data without requiring production charging
- Define duplicate, invalid, automated, and fraudulent Real-Time activity test cases
- Define repeatable datasets for regression testing and comparison of Discovery Engine changes

**Decision Needed By:**

Before systematic Discovery Engine and Alpha testing.

**Decision Owner:**

Product / Data / AI

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

# Hypotheses to Validate

Hypotheses differ from Open Decisions.

An Open Decision asks:

> **What should PinkCurve do?**

A hypothesis asks:

> **What does PinkCurve believe may be true, and what evidence is required to determine whether it is actually true?**

PinkCurve should not treat an important hypothesis as fact simply because it appears reasonable.

Important hypotheses should be tested through evidence from prototypes, experiments, Alpha, Beta, Buyer behavior, Seller behavior, platform measurements, or other appropriate validation methods.

Each significant hypothesis should identify:

- Why the hypothesis matters
- How it will be validated
- What evidence is required
- When validation is needed
- Who owns the validation
- Which Blueprint chapters may be affected
- What the validation actually found
- What PinkCurve should do as a result

Hypotheses should generally follow this lifecycle:

```text
Hypothesis
    ↓
Why It Matters
    ↓
Define Validation Approach
    ↓
Define Evidence Required
    ↓
Experiment / Alpha / Beta
    ↓
Collect Evidence
    ↓
Analyze Results
    ↓
Validation Result
    ↓
Determine Outcome
    ↓
Update Affected Decisions / Chapters
    ↓
Implement Improvements
    ↓
Continue Monitoring
```

Possible hypothesis outcomes include:

- **Supported**
- **Partially Supported**
- **Not Supported**
- **Inconclusive**
- **Continue Testing**

A hypothesis that is not supported should not be treated as a failure of the project.

Discovering that an assumption is incorrect before PinkCurve invests heavily in it is itself valuable learning.

---

## H-000: Meaningful Discovery Validity

**Status:** Not Yet Validated

**Hypothesis:**

PinkCurve can help Buyers discover worthwhile Offerings that are relevant
to their interests, needs, intent, or context through a simple, visual,
and trustworthy discovery experience.

**Why This Matters:**

Meaningful Discovery is the fundamental value PinkCurve intends to create.

Individual capabilities such as Adaptive Metadata Navigation, Offering
Knowledge, Buyer Discovery Profiles, AI matching, ranking, and the
Learning Engine are mechanisms intended to support that objective.

Those capabilities may function technically without demonstrating that
PinkCurve itself creates meaningful value for Buyers.

Alpha should therefore test the broader question:

> Does PinkCurve help Buyers discover worthwhile Offerings they might
> reasonably want to explore or act upon?

Success should not be measured primarily by the number of Offerings
shown, impressions generated, navigation steps completed, or time spent
on the platform.

A Buyer who quickly discovers a worthwhile Offering may represent a
better discovery outcome than a Buyer who views many irrelevant
Offerings.

**Validation Approach:**

Evaluate whether representative Buyers can use PinkCurve to discover
Offerings they consider worthwhile across representative discovery
scenarios.

Evaluate both:

- Purposeful discovery where the Buyer has an identifiable need or intent
- Exploratory discovery where the Buyer may not initially know exactly
  what they want

Observe the contribution of supporting capabilities including:

- Offering Knowledge
- Adaptive Metadata Navigation
- Buyer Discovery Profile
- AI matching and ranking
- Visual discovery experience
- Buyer feedback
- Learning Engine where sufficient interaction data exists

**Evidence Required:**

- Successful discovery outcomes
- Buyer feedback
- Buyer satisfaction
- Qualified Offering Visits (QOVs) for Offering Discovery
- Qualified Brand Impressions (QBIs) where Brand Recognition is included
- Qualified Real-Time Impressions (QRIs) where Real-Time Discovery is included
- Buyer return behavior
- Discovery relevance
- Discovery abandonment
- Trust indicators
- Evidence from representative discovery scenarios
- Evidence that Buyers discover Offerings they consider worthwhile

**Validation Needed By:**

Meaningful Discovery must be a primary Alpha validation objective.

Alpha should produce sufficient evidence to determine whether PinkCurve's
fundamental discovery approach is promising enough to proceed to Beta,
requires significant modification, or requires reconsideration.

Validation should continue during Beta and production as PinkCurve
expands to additional Buyers, Sellers, Offering types, and discovery
contexts.

**Validation Owner:**

Product / Discovery Engine / Buyer Experience / Discovery Analytics

**Affected Chapters:**

- 01-vision-and-mission.md
- 02-design-principles.md
- 03-product-architecture.md
- 04-offering-knowledge.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 20-buyer-experience.md

**Related Open Decisions:**

- PD-001: Offering Knowledge Completeness and Discovery Readiness
- PD-005: Buyer Registration Model
- PD-006: Adaptive Metadata Navigation Initial Design
- AV-001: Alpha Scope
- AV-002: Alpha Success Criteria

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-001: Discovery Score Validity

**Status:** Not Yet Validated

**Hypothesis:**

Discovery Score can provide a meaningful high-level measure of Meaningful Discovery and discovery effectiveness and may correlate with Buyer and Seller value.

**Why This Matters:**

PinkCurve needs reliable ways to understand whether discovery is actually improving.

A composite Discovery Score could provide a useful high-level indicator, but only if the score reflects Meaningful Discovery rather than simply combining convenient engagement metrics.

A Buyer viewing many Offerings does not necessarily represent successful discovery.

Likewise, a high click rate does not necessarily mean Sellers are receiving valuable Buyer interest.

Discovery Score should therefore not become an important platform KPI until its relationship to meaningful outcomes has been tested.

**Validation Approach:**

Compare Discovery Score with independent indicators of discovery value, including:

- Qualified Offering Visits (QOVs) for Offering Discovery, with other classification-specific qualified measurements where relevant
- Buyer satisfaction
- Buyer feedback
- Buyer return behavior
- Successful discovery outcomes
- Seller retention
- Seller-reported value
- Other Meaningful Discovery indicators

Test whether changes in Discovery Score correspond to actual improvements in Buyer and Seller outcomes.

**Evidence Required:**

- Discovery Event data
- Qualified positive Buyer action data, including Qualified Offering Visit data where applicable
- Buyer feedback
- Buyer return behavior
- Seller feedback
- Seller retention
- Sufficient Alpha/Beta discovery activity
- Statistical or analytical evidence of meaningful correlation

**Validation Needed By:**

Initial validation should occur during Alpha.

Stronger validation is required before Discovery Score is treated as a major Beta, business, or executive KPI.

Discovery Score should continue to be recalibrated as PinkCurve accumulates more evidence.

**Validation Owner:**

Product / Discovery Analytics

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 09-seller-intelligence.md
- 14-success-metrics.md

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-002: Creative Studio Effectiveness

**Status:** Not Yet Validated

**Hypothesis:**

AI-assisted creative guidance, evaluation, and recommendations can help Sellers produce more effective visual storytelling and discovery media for PinkCurve.

**Why This Matters:**

Creative presentation affects whether Buyers understand and become interested in Offerings.

PinkCurve's Creative Studio may help Sellers improve discovery content through AI-assisted guidance, evaluation, and recommendations, but those capabilities should not be assumed to improve discovery effectiveness until validated through Buyer and Seller evidence.

The objective is not to maximize AI-generated content.

The objective is to help Buyers understand worthwhile Offerings and support Meaningful Discovery.

**Validation Approach:**

Compare different creative approaches using controlled discovery experiments where practical.

Possible comparisons include:

- Seller discovery media before and after Creative Studio guidance
- Seller-produced media using PinkCurve recommendations
- Externally produced media using PinkCurve recommendations
- Media that receives different Creative Studio recommendations
- Different storytelling approaches recommended by Creative Studio

Evaluate both quantitative performance and qualitative Buyer response.

**Evidence Required:**

- Offering views
- Buyer engagement
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Buyer feedback
- Seller feedback
- Creative-quality review
- Discovery effectiveness
- Cost of using Creative Studio guidance and evaluation
- Time required for Sellers to improve discovery media using Creative Studio recommendations

**Validation Needed By:**

Initial validation should occur during Alpha where sufficient creative content exists.

Stronger validation should occur during Beta before PinkCurve treats Creative Studio guidance, evaluation, and recommendations as a proven Seller value proposition.

Creative Studio effectiveness should continue to be evaluated as AI models, creative technologies, and Seller needs evolve.

**Validation Owner:**

Creative Studio / Product / Discovery Analytics

**Affected Chapters:**

- 04-offering-knowledge.md
- 05-creative-studio.md
- 07-discovery-analytics.md
- 09-seller-intelligence.md
- 10-ai-platform.md
- 14-success-metrics.md

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-003: Learning Engine Impact

**Status:** Not Yet Validated

**Hypothesis:**

The Learning Engine can materially improve Meaningful Discovery over time by learning from Buyer, Seller, Offering, and Discovery Event signals.

**Why This Matters:**

Continuous learning is one of PinkCurve's fundamental platform capabilities.

PinkCurve expects discovery to improve as the platform learns from real interactions.

If the Learning Engine does not produce measurable improvement, PinkCurve must understand whether the problem lies in:

- Signal quality
- Discovery Event quality
- Buyer profile quality
- Offering Knowledge
- Ranking
- Model selection
- Feedback interpretation
- Insufficient data
- Learning methodology

PinkCurve should not claim that the platform continuously improves unless that improvement can be demonstrated.

**Validation Approach:**

Measure discovery performance before and after learning-driven changes.

Where practical:

- Establish baseline discovery performance
- Apply Learning Engine improvements
- Use controlled comparisons
- Measure changes in discovery relevance
- Measure changes in Buyer outcomes
- Measure changes in Seller outcomes
- Evaluate unintended effects

**Evidence Required:**

- Reliable Discovery Events
- Baseline discovery measurements
- Model or ranking versions
- Buyer feedback
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Buyer return behavior
- Seller outcomes
- Before/after or controlled comparison results
- Sufficient interaction volume

**Validation Needed By:**

Initial validation should begin during Alpha as soon as sufficient interaction data exists.

Meaningful evidence of Learning Engine improvement should be available before PinkCurve makes strong Beta or market claims that discovery continuously improves through learning.

Validation should continue throughout the life of the platform.

**Validation Owner:**

Learning Engine / AI Platform / Discovery Analytics

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 09-seller-intelligence.md
- 10-ai-platform.md
- 14-success-metrics.md
- 15-product-roadmap.md

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-004: Offering Knowledge Correlation

**Status:** Not Yet Validated

**Hypothesis:**

Higher-quality and more complete Offering Knowledge improves PinkCurve's ability to understand Offerings and produce better Meaningful Discovery.

**Why This Matters:**

Offering Knowledge is foundational to PinkCurve.

It supports:

- AI understanding
- Discovery matching
- Adaptive Metadata Navigation
- Creative guidance and evaluation
- Ranking
- Seller Intelligence
- Learning

However, PinkCurve should not assume that simply collecting more information produces better discovery.

The quality, relevance, reliability, and usefulness of the information may matter more than raw quantity.

This hypothesis is closely related to PD-001: Offering Knowledge Completeness and Discovery Readiness.

**Validation Approach:**

Compare Offering Knowledge completeness and quality with discovery outcomes.

Evaluate whether Offerings with stronger Offering Knowledge demonstrate improvements in:

- Discovery relevance
- AMN usefulness
- Buyer understanding
- Buyer engagement
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Buyer satisfaction
- Seller value

Test individual knowledge dimensions where possible rather than relying only on the overall Completeness Score.

**Evidence Required:**

- Completeness Score
- Offering Knowledge quality measures
- Offering-type information
- Discovery Event data
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Buyer feedback
- Discovery relevance measurements
- Seller feedback
- Sufficient Offering diversity

**Validation Needed By:**

Initial validation should occur during Alpha.

Evidence should be available before the Completeness Score is treated as a validated predictor of discovery performance.

The scoring methodology should be recalibrated as Alpha and Beta evidence becomes available.

**Validation Owner:**

Offering Knowledge / Discovery Analytics / Product

**Affected Chapters:**

- 04-offering-knowledge.md
- 05-creative-studio.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 14-success-metrics.md
- 19-open-decisions.md

**Related Open Decision:**

PD-001: Offering Knowledge Completeness and Discovery Readiness

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-005: Adaptive Metadata Navigation Effectiveness

**Status:** Not Yet Validated

**Hypothesis:**

Adaptive Metadata Navigation helps Buyers discover worthwhile Offerings more effectively and with less confusion than conventional navigation alone.

**Why This Matters:**

Adaptive Metadata Navigation is a core part of PinkCurve's approach to Meaningful Discovery.

PinkCurve expects Buyers to encounter potentially large numbers of Offerings.

Simply presenting more Offerings does not necessarily create value and may instead create information overload.

AMN is intended to give Buyers understandable and adaptive tools for navigating Offerings based on relevant metadata, Buyer intent, context, interests, and discovery progress.

If AMN does not materially help Buyers discover worthwhile Offerings, PinkCurve must understand why and improve, modify, or reconsider the approach before scaling it.

**Validation Approach:**

Evaluate AMN during Alpha using representative:

- Buyers
- Buyer Discovery Profiles
- Offerings
- Offering categories
- Discovery tasks
- Browsing scenarios
- Mobile experiences
- Desktop experiences

Where practical, compare AMN with conventional approaches such as:

- Search
- Static filters
- Category navigation
- Conventional browsing

Evaluate both purposeful discovery and exploratory discovery where Buyers may not initially know exactly what they want.

**Evidence Required:**

- Successful discovery rate
- Time to worthwhile Offering
- Navigation abandonment
- Number of unnecessary navigation steps
- Buyer satisfaction
- Buyer feedback
- Buyer return behavior
- Discovery quality
- AMN interaction events
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Comparison with conventional navigation where appropriate
- Mobile usability results

**Validation Needed By:**

Initial AMN validation must be completed before the Alpha-to-Beta readiness decision.

Because AMN is a core part of PinkCurve's discovery approach, Alpha should provide sufficient evidence to determine whether the approach is promising enough to continue, requires significant modification, or should be reconsidered.

AMN should continue to be evaluated and improved during Beta and production.

**Validation Owner:**

Product / Discovery Engine / Discovery Analytics / AI Platform

**Affected Chapters:**

- 04-offering-knowledge.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 20-buyer-experience.md

**Related Open Decision:**

PD-006: Adaptive Metadata Navigation Initial Design

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-006: Buyer Discovery Profile Improves Discovery

**Status:** Not Yet Validated

**Hypothesis:**

A progressively developed Buyer Discovery Profile materially improves discovery relevance and Meaningful Discovery without creating unacceptable registration, privacy, or Buyer Experience friction.

**Why This Matters:**

PinkCurve expects the Buyer Discovery Profile to help the platform understand what may matter to each Buyer.

The profile may incorporate appropriate information from:

- Buyer-provided information
- Buyer-selected interests
- Explicit preferences
- Adaptive Metadata Navigation
- Permitted discovery interactions
- Buyer feedback
- Other consented discovery signals

However, collecting more Buyer information is not automatically beneficial.

PinkCurve should collect and use Buyer information only when it provides sufficient discovery, trust, continuity, or Buyer Experience value to justify the additional complexity and privacy responsibility.

**Validation Approach:**

Compare discovery performance at different levels of Buyer Discovery Profile completeness.

Evaluate:

- Minimal Buyer profile
- Basic interests
- Progressively enriched profile
- Explicit Buyer preferences
- Permitted behavioral discovery signals

Measure whether additional profile information produces meaningful improvement in discovery.

Also measure whether additional profile requirements create:

- Registration abandonment
- Buyer discomfort
- Reduced trust
- Profile-management burden
- Reduced platform usage

**Evidence Required:**

- Registration completion rate
- Registration abandonment rate
- Buyer profile completeness
- Discovery relevance
- Successful discovery rate
- Qualified positive Buyer actions, including Qualified Offering Visits where applicable
- Buyer feedback
- Buyer trust indicators
- Buyer return behavior
- AMN effectiveness
- Comparison across different profile levels

**Validation Needed By:**

Initial validation should occur during Alpha.

Evidence should inform the Buyer registration and progressive profiling model before Beta.

PinkCurve should not significantly expand mandatory Buyer profile requirements without evidence that the additional information materially improves the discovery experience or platform trust.

**Validation Owner:**

Product / Buyer Experience / Discovery Engine / Discovery Analytics

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 14-success-metrics.md
- 20-buyer-experience.md

**Related Open Decision:**

PD-005: Buyer Registration Model

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive / Continue Testing

---

## H-007: Real-Time Discovery Validity

**Status:** Not Yet Validated

**Hypothesis:**

PinkCurve can help relevant Buyers discover worthwhile time-sensitive
Offerings while those Offerings are still valid, available, and useful,
creating meaningful value for both Buyers and Sellers.

**Why This Matters:**

Real-Time Discovery is now part of PinkCurve's MVP direction.

Its value depends not only on relevance but also on whether PinkCurve can
understand, approve, publish, distribute, and stop distributing
time-sensitive Offerings at the appropriate time.

A highly relevant Offering discovered after it expires or becomes
unavailable does not represent successful Real-Time Discovery.

Likewise, generating large numbers of impressions does not by itself
demonstrate Real-Time Discovery value.

PinkCurve must validate whether Real-Time Discovery can connect relevant
Buyers with worthwhile opportunities within their useful lifetime while
maintaining trust and economically manageable operations.

**Validation Approach:**

Evaluate representative Real-Time Discovery scenarios using constrained
Alpha Seller, Buyer, Offering, and geographic populations.

Evaluate whether PinkCurve can:

- Accept Real-Time Offerings through a practical Seller workflow
- Complete required approval with workable latency
- Begin Discovery only after required approval
- Maintain the MVP minimum usable Discovery period
- Present Real-Time Offerings to relevant Buyers while still useful
- Apply location and freshness appropriately
- Respond correctly to availability changes
- Stop Discovery when an Offering expires, becomes unavailable, is ended
  early, or is suspended
- Produce meaningful Buyer response within the useful Discovery period
- Provide Sellers with sufficient value to consider repeated use
- Operate Real-Time Discovery at manageable cost
- Maintain acceptable trust, fraud, and information-quality outcomes

**Evidence Required:**

- Seller submission-to-publication time
- Approval latency
- Actual Discovery start time
- Usable Discovery-period data
- Buyer relevance
- Qualified Buyer reach
- Qualified Real-Time Impressions (QRIs)
- QRI qualification accuracy and invalid-impression exclusion
- Time to first meaningful Buyer response
- Qualified Offering Visits (QOVs) where applicable as a separate Buyer response metric
- Expiration and early-termination accuracy
- Stale or unavailable Offering incidents
- Buyer feedback
- Seller-perceived value
- Seller repeat use
- Trust and fraud results
- Real-Time Discovery operating cost
- Evidence from representative Real-Time Discovery scenarios

Impression volume alone should not be treated as evidence that the
hypothesis is supported.

QRI measurement supports evaluation of Real-Time Discovery reach and
delivery quality. It does not by itself establish meaningful Buyer
response or Seller value.

QRI measurement must remain separate from commercial billing
authorization. The Real-Time Discovery billing model remains
unresolved under PD-012.

**Validation Needed By:**

Initial validation should occur during Alpha.

Alpha should produce sufficient evidence to determine whether Real-Time
Discovery is promising enough to continue into Beta, requires significant
modification, or requires reconsideration.

The initial 30-minute advance-submission requirement and three-hour
minimum usable Discovery period should also be evaluated during Alpha and
adjusted if operating evidence demonstrates that different requirements
would produce better Real-Time Discovery outcomes.

Validation should continue during Beta and production as PinkCurve expands
to additional Real-Time Offering types, Sellers, Buyers, and geographic
areas.

**Validation Owner:**

Product / Discovery Engine / Seller Experience / Discovery Analytics /
Trust / Operations

**Affected Chapters:**

- 04-offering-knowledge.md
- 05-creative-studio.md
- 06-discovery-engine.md
- 07-discovery-analytics.md
- 09-seller-intelligence.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 14-success-metrics.md
- 15-product-roadmap.md
- 20-buyer-experience.md
- Seller Experience documentation

**Related Open Decisions:**

- PD-001: Offering Knowledge Completeness and Discovery Readiness
- PD-007: Seller and Offering Approval Model
- PD-011: Real-Time Discovery Model
- PD-012: Real-Time Discovery Pricing Model
- AV-001: Alpha Scope
- AV-002: Alpha Success Criteria
- AV-003: Test Data Strategy

**Validation Result:**

TBD

**Outcome:**

TBD — Supported / Partially Supported / Not Supported / Inconclusive /
Continue Testing

---

## Hypothesis Review and Resolution

Hypotheses should be reviewed as part of PinkCurve's regular planning and Open Decision review process.

The Planning Lead should identify:

- Hypotheses approaching their Validation Needed By milestone
- Experiments or instrumentation that have not yet been implemented
- Missing evidence
- Insufficient sample sizes
- Conflicting results
- Hypotheses that affect upcoming roadmap decisions
- Hypotheses that should be modified or divided into smaller hypotheses

When sufficient evidence exists, the Validation Owner should document:

1. **Validation Result** — What did the evidence actually show?
2. **Outcome** — Supported, Partially Supported, Not Supported, Inconclusive, or Continue Testing.
3. **Implications** — What should PinkCurve change because of the result?
4. **Affected Decisions** — Which Open Decisions should now be resolved or reopened?
5. **Affected Chapters** — Which Blueprint documents need updating?
6. **Implementation Actions** — What product, technical, business, or operational changes are required?

A hypothesis should not disappear after validation.

Its result becomes part of PinkCurve's institutional knowledge and provides evidence for future decisions.

---

## Alpha Hypothesis Priority

Not all hypotheses have equal importance for Alpha.

The primary purpose of Alpha is:

> **To determine whether PinkCurve's approach to discovery works.**

The overarching Alpha hypothesis is:

**H-000 — Meaningful Discovery Validity**

H-000 evaluates whether PinkCurve's fundamental discovery approach
creates meaningful value for Buyers.

Because Real-Time Discovery is included in MVP, Alpha should also give
high priority to:

**H-007 — Real-Time Discovery Validity**

H-007 evaluates whether PinkCurve can create Meaningful Discovery when
the usefulness of an Offering depends strongly on timing, freshness,
availability, and location.

The remaining hypotheses evaluate important mechanisms, supporting
capabilities, and measurements that may contribute to Meaningful
Discovery.

The initial supporting-hypothesis priority should be:

1. **H-007 — Real-Time Discovery Validity**
2. **H-005 — Adaptive Metadata Navigation Effectiveness**
3. **H-004 — Offering Knowledge Correlation**
4. **H-006 — Buyer Discovery Profile Improves Discovery**
5. **H-001 — Discovery Score Validity**
6. **H-003 — Learning Engine Impact**
7. **H-002 — Creative Studio Effectiveness**

This ordering does not mean lower-priority hypotheses are unimportant.

It means PinkCurve should first establish whether its fundamental
discovery approach creates meaningful value, including under the
time-sensitive conditions introduced by Real-Time Discovery, before
optimizing supporting capabilities.

---

# Compliance and Legal Decisions

## CL-001: U.S. Privacy and Regulatory Compliance

**Status:** Open

**Question:**

What federal and applicable U.S. state privacy, consumer protection,
data security, accessibility, and other regulatory requirements must
PinkCurve implement before Alpha?

**Why This Matters:**

PinkCurve will collect and process information relating to Buyers,
Sellers, Offerings, Discovery Events, Buyer Discovery Profiles,
payments, trust, fraud prevention, and platform operations.

Compliance requirements applicable to real Buyers, Sellers, and their
data must be addressed before external Alpha participation begins.

Privacy, security, consent, data handling, and applicable consumer
rights should be incorporated into PinkCurve's architecture and
Buyer/Seller experiences before external Alpha users begin using
the platform.

PinkCurve MVP is limited to eligible Buyers and Sellers located in
the United States.

Therefore, the MVP compliance program should focus on applicable
U.S. federal and state requirements. International requirements
should be evaluated before PinkCurve expands participation beyond
the United States.

**Initial Areas to Evaluate:**

- Federal privacy and consumer-protection requirements
- Applicable state privacy laws
- California privacy requirements where applicable
- Data security requirements and reasonable safeguards
- Privacy notices
- Buyer and Seller data rights
- Data access
- Data correction
- Data deletion
- Data retention
- Sale/sharing and applicable opt-out requirements
- Sensitive personal information
- Location information
- Cookies and tracking technologies
- Children's privacy and age requirements
- Marketing communications
- Payment-related requirements
- Privacy and data-protection requirements for QOV, QBI, and QRI measurement
- Seller billing records, billing disputes, and financial record retention
- Data minimization and access controls for Buyer-linked billing evidence
- Website and mobile accessibility
- AI-assisted processing and automated decision-making requirements
- Seller and Buyer terms of service
- Third-party service-provider requirements

**Work Required:**

- Identify PinkCurve's initial U.S. operating jurisdictions
- Inventory personal information PinkCurve collects
- Document why each category of information is collected
- Map data flows
- Identify applicable federal requirements
- Identify applicable state requirements
- Determine whether and when state-law applicability thresholds are met
- Define privacy notices
- Define Buyer and Seller rights-request procedures
- Define data access procedures
- Define correction procedures
- Define deletion procedures
- Define retention policies
- Define consent requirements
- Define sensitive-data handling
- Define location-data handling, including Real-Time Discovery use where applicable
- Define third-party data-processing requirements
- Define permitted collection, use, retention, and access to QOV, QBI, and QRI evidence
- Define privacy-preserving linkage between qualified measurements and Seller billing records
- Define billing-record retention and deletion exceptions where legally required
- Define privacy requirements for Stripe and other payment-related integrations
- Define security safeguards
- Define age requirements
- Define accessibility requirements
- Obtain qualified legal review before external Alpha where necessary
- Create compliance test cases
- Verify implementation before Alpha launch

**Evidence Required:**

- Data inventory completed
- Data-flow documentation completed
- Applicable-law assessment completed
- Required privacy notices implemented
- Required Buyer/Seller controls implemented
- Data-rights workflows tested
- Consent mechanisms tested where required
- Security controls tested
- Compliance checklist completed
- Legal review completed where appropriate

**Decision Needed By:**

Applicable U.S. compliance requirements must be identified,
documented, and incorporated into implementation before external Alpha.

Required controls must be implemented and tested before affected
Buyers or Sellers participate in Alpha.

Compliance must continue to be reviewed as PinkCurve changes,
enters additional U.S. states, introduces new data uses, or laws change.

**Decision Owner:**

Legal / Security / Product / Operations

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 13-business-model.md
- 15-product-roadmap.md
- 20-buyer-experience.md

**Implementation Impact:**

- Buyer registration
- Seller registration
- Buyer Discovery Profile
- Discovery Events
- Consent management
- Privacy notices
- Data retention
- Data deletion
- Buyer/Seller account controls
- Location processing, including Real-Time Discovery where applicable
- AI processing
- Security controls
- Audit logging
- Third-party integrations

**Final Decision:**

TBD

**Decision Rationale:**

TBD

**Validation Result:**

TBD

---

## CL-002: Cookie, Tracking, and Consent Approach

**Status:** Open

**Question:**

What cookies, device technologies, analytics, tracking mechanisms,
and consent controls should PinkCurve use during Alpha?

**Why This Matters:**

PinkCurve's discovery experience depends on understanding interactions,
but PinkCurve should not collect information simply because it is
technically possible.

Tracking should have a defined purpose and should support Meaningful
Discovery, security, trust, analytics, learning, or necessary platform
operations.

The approach must comply with applicable U.S. federal and state
requirements and PinkCurve's privacy principles.

**Key Principle:**

Tracking and analytics data should not become general-purpose data
available throughout PinkCurve.

Access and use should be limited to the capabilities that require the
information for an approved purpose, consistent with PinkCurve's
purpose-limitation and capability-based data-access principles.

> Collect and retain only information PinkCurve has a legitimate
> reason to use, explain its purpose clearly, protect it appropriately,
> and provide required Buyer controls.

**Work Required:**

- Inventory all cookies
- Inventory analytics technologies
- Inventory first-party Discovery Event instrumentation used for QOV, QBI, and QRI qualification
- Distinguish necessary billing-integrity and security instrumentation from optional analytics and personalization tracking
- Inventory SDKs and third-party trackers
- Classify essential versus nonessential technologies
- Document the purpose of each
- Identify information collected by each
- Identify third parties receiving information
- Determine applicable notice requirements
- Determine applicable consent requirements
- Determine applicable opt-out requirements
- Determine treatment of advertising or cross-context tracking
- Determine treatment of device identifiers
- Determine treatment of location information
- Define retention periods
- Design Buyer privacy controls
- Implement consent/choice mechanisms where required
- Test controls on mobile and desktop
- Verify third-party behavior

**Evidence Required:**

- Tracking inventory completed
- Data purposes documented
- Third-party review completed
- Required notices implemented
- Required consent/choice controls implemented
- Opt-out behavior tested where applicable
- Consent and preference enforcement verified across Discovery Analytics, Learning Engine, and Seller Intelligence
- Required billing-integrity records remain appropriately protected and accessible only for authorized purposes
- Third-party tracking behavior verified against applicable Buyer choices
- Mobile testing completed
- Desktop testing completed
- Analytics verified after privacy controls are applied

**Decision Needed By:**

The Alpha cookie, tracking, analytics, and consent architecture must
be decided before external Alpha.

Required notices and controls must be implemented and tested before
tracking affected Alpha Buyers.

**Decision Owner:**

Product / Security / Legal / Engineering

**Affected Chapters:**

- 06-discovery-engine.md
- 07-discovery-analytics.md
- 08-learning-engine.md
- 10-ai-platform.md
- 11-data-architecture.md
- 12-security-privacy-and-trust.md
- 20-buyer-experience.md

**Implementation Impact:**

- Web application
- Mobile experience
- Discovery Events
- Buyer Discovery Profile
- Analytics
- Learning Engine
- Consent records
- Privacy controls
- Third-party integrations

**Final Decision:**

TBD

**Decision Rationale:**

TBD

**Validation Result:**

TBD

---

# Operational and Governance Decisions

## OG-001: Risk Register Process

**Status:** Open

**Question:** How should PinkCurve maintain and review its ongoing Risk Register?

**Why This Matters:**

Risks identified in the Blueprint should not be forgotten after planning.

Risk management must become part of PinkCurve's operating discipline.

Risk evaluation should be continuous.

PinkCurve should identify new risks and reassess existing risks as the
platform, technology, market, regulatory environment, threat landscape,
and organization change.

Regular Risk Register reviews provide a formal review point, but they
should not replace continuous identification, monitoring, escalation,
and mitigation of significant risks.

**Work Required:**

- Define Risk Register format
- Define risk categories
- Define severity and probability
- Define owners
- Define early-warning indicators
- Define review cadence
- Define escalation process
- Define risk identification and reporting triggers
- Define risk mitigation actions, deadlines, and accountable owners
- Define how unresolved risks affect Alpha, Beta, and production readiness
- Define how significant incidents and new fraud patterns update the Risk Register

**Decision Needed By:**

Before regular PinkCurve operating reviews begin.

**Decision Owner:**

Operations / Leadership

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## OG-002: Human-in-the-Loop Responsibilities

**Status:** Open

**Question:** Which PinkCurve decisions and operations must require human review rather than fully automated AI action?

**Key Principle:**

AI may assist with analysis, recommendations, prioritization, detection,
and routine operations, but authority for consequential decisions should
depend on the risk and reversibility of the action.

PinkCurve should require human review or approval when an automated
decision could create significant financial, security, trust, legal,
Seller, or Buyer consequences.

Human review requirements should be proportional to risk rather than
applied uniformly to every AI-assisted action.

### Human Review Governance

PinkCurve should explicitly define, for each trust-sensitive workflow,
which actions may be completed automatically, which may use AI-assisted
review, which require human review, and which require human approval.

High AI confidence must not bypass a human approval requirement when
PinkCurve policy defines human approval as mandatory.

Trust-sensitive workflows should use defined and versioned review
checklists where appropriate so that AI, deterministic systems, and
human reviewers evaluate the required controls consistently.

Executed reviews should retain sufficient evidence to reconstruct how a
consequential decision was made, including the applicable checklist or
policy version, review method, material evidence, AI assistance where
used, human reviewer or approver where required, exceptions or
escalations, timestamps, and final decision.

Real-Time Discovery may require faster review, but urgency alone should
not eliminate required trust or human-approval controls.

As PinkCurve gains operational evidence, low-risk and reversible
decisions may move toward greater automation where policy permits, while
higher-risk, uncertain, or consequential decisions should continue to
receive appropriate human oversight.

**Potential Areas:**

- Seller approval
- Offering approval
- Fraud investigation
- Account suspension
- Appeals
- Customer support escalation
- AI quality assurance
- Financial operations
- Security incidents
- Seller ownership changes
- Account recovery
- Material Offering changes
- Destination URL verification and reverification
- Real-Time Offering approval
- Seller billing disputes, refunds, and financial adjustments
- Exceptions to Seller spending limits and financial authorization
- Changes to billing qualification rules and commercial charging policies
- Privacy requests requiring identity verification or exceptional handling

**Work Required:**

- Classify decision risk
- Define AI assistance boundaries
- Define human approval authority
- Define audit requirements
- Define escalation procedures
- Define trust-sensitive workflows requiring review checklists
- Define when human review is required versus when human approval is required
- Define checklist versioning and executed-review records
- Define criteria for risk-proportional automation and escalation

**Decision Needed By:**

Initial responsibilities must be established before external Alpha operations.

**Decision Owner:**

Operations / Product / Security

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

## OG-003: Operational Controls and Separation of Responsibilities

**Status:** Open

**Question:** What controls should PinkCurve establish as the organization grows to protect financial, technical, intellectual-property, security, and administrative responsibilities?

**Why This Matters:**

PinkCurve should not depend solely on personal trust as the organization grows.

During PinkCurve's initial solo-operation stage, traditional separation
of duties may not always be possible.

Where one person must perform multiple responsibilities, PinkCurve should
use compensating controls such as explicit authorization boundaries,
audit logging, change history, backups, security controls, and documented
review procedures.

As additional personnel receive authority, PinkCurve should progressively
separate incompatible responsibilities so that no individual has
unnecessary end-to-end control over sensitive financial, administrative,
security, production, or intellectual-property operations.

Appropriate governance should protect:

- Company assets
- Financial accounts
- Intellectual property
- Source code
- Production systems
- Seller and Buyer data
- Administrative privileges

**Work Required:**

- Define access controls
- Define financial approval controls
- Define administrative roles
- Define IP ownership requirements
- Define code and production permissions
- Define audit logging
- Define role changes and access removal procedures
- Define Stripe and financial-system access permissions
- Define authorization and audit controls for Seller billing adjustments and refunds
- Define separation between qualification measurement, Billable Event creation, and financial reconciliation
- Define emergency administrative access and subsequent review procedures
- Define periodic reviews of privileged access and sensitive operational changes

**Decision Needed By:**

Controls should evolve before additional personnel receive significant financial, administrative, production, or intellectual-property authority.

**Decision Owner:**

Leadership / Operations / Security

**Final Decision:** TBD

**Decision Rationale:** TBD

**Validation Result:** TBD

---

# Process for Resolution

1. **Identify:** Clearly state the unresolved question.

2. **Prioritize:** Determine when the decision must be made.

3. **Research:** Gather technical, product, business, legal, operational, Buyer, or Seller information.

4. **Prototype or Experiment:** Test assumptions when evidence is required.

5. **Evaluate:** Compare alternatives against PinkCurve principles, risks, costs, and evidence.

6. **Decide:** Make the decision when sufficient evidence exists.

7. **Document:** Record the Final Decision and Decision Rationale.

8. **Update:** Modify all affected Blueprint chapters and permanent decision records.

9. **Implement:** Convert the decision into engineering, product, operational, or business work.

10. **Validate:** Measure whether the implemented decision produces the intended result.

11. **Revisit:** Reopen the decision when meaningful new evidence or circumstances justify reconsideration.

A decision is not complete simply because it has been marked **Decided**.

The decision must eventually be reflected in implementation and, where appropriate, validated through actual results.

---

# Decision History

Resolved, implemented, and validated decisions should remain traceable.

| ID | Decision | Outcome | Status / Date | Permanent Record |
|----|----------|---------|---------------|------------------|
| TD-000 | Separate Blueprint repository | Separate repository adopted | Completed | [ADR-0001](../decisions/ADR-0001-separate-blueprint-repository.md) |
| BD-003 | Creative Production advance payment | Successful payment required before paid production | Superseded in part / 2026-12-13 | Superseded by the revised BD-003 Creative Studio commercial policy |
| BD-003 | Creative Production consolidated monthly billing | Free feature activation, Seller Owner financial authorization, per-item price acceptance, production charge recording, and entitlement establishment before production; settlement through consolidated monthly Seller invoicing | Decided / 2026-12-13 | [Chapter 5](05-creative-studio.md), [Chapter 13](13-business-model.md), BD-003 |
| AG-005 | Mandatory AI-agent monetary spending cap | Mandatory hard monetary spending cap requirement superseded by the approved count-based usage allowance and estimated billing model; other independently established safeguards remain applicable | Superseded in part | [AG-012](#ag-012-estimated-charges-and-final-reconciliation) |
| AG-010 | Shared Seller-wide AI-agent usage allowance | One shared count-based usage allowance across eligible authorized AI-agent Discovery Services | Decided | [AG-010](#ag-010-shared-seller-wide-ai-agent-usage-allowance), [Chapter 13](13-business-model.md) |
| AG-011 | AI-agent usage allowance period | Seller-configured daily, monthly, or campaign-based allowance period, independent of the monthly financial billing period | Decided | [AG-011](#ag-011-ai-agent-usage-allowance-period), [Chapter 13](13-business-model.md) |
| AG-012 | Estimated charges and final reconciliation | Service-specific pricing, uniform AI-agent discount, estimated charges, and monthly financial reconciliation; count-based allowance does not constitute a guaranteed monetary spending cap | Decided | [AG-012](#ag-012-estimated-charges-and-final-reconciliation), [Chapter 13](13-business-model.md) |
| AG-013 | Daily Seller billing visibility | Daily estimated charges, current usage allowance visibility, separate complimentary usage reporting, and monthly financial reconciliation | Decided | [AG-013](#ag-013-daily-seller-billing-visibility), [Chapter 13](13-business-model.md) |
| AG-014 | Mid-period allowance changes | Authorized allowance increases and decreases take effect without resetting previously consumed regular usage or retroactively converting complimentary usage | Decided | [AG-014](#ag-014-mid-period-allowance-changes), [Chapter 13](13-business-model.md) |
| AG-015 | Usage threshold notifications | Seller notifications at 80% and 100% of configured regular usage allowance, with duplicate notification suppression | Decided | [AG-015](#ag-015-usage-threshold-notifications), [Chapter 13](13-business-model.md) |
| AG-016 | Complimentary overage | PinkCurve absorbs applicable costs of qualified complimentary accesses from eligible previously admitted requests; no additional regular allowance consumption or Seller charges | Decided | [AG-016](#ag-016-complimentary-overage), [Chapter 13](13-business-model.md) |
| AG-017 | Request-based visits and in-progress completion | One logical authorized AI-agent Discovery request constitutes one visit; concurrency-safe admission and usage accounting; eligible previously admitted requests may complete following allowance exhaustion | Decided | [AG-017](#ag-017-request-based-visits-and-in-progress-completion), [Chapter 6](06-discovery-engine.md), [Chapter 13](13-business-model.md) |
| AG-018 | Structured AI-agent Discovery API | Secure structured Discovery APIs, two-level authorization, two-stage metadata and visual-media retrieval, and proactive Discovery within valid Buyer authorization | Decided | [AG-018](#ag-018-structured-ai-agent-discovery-api), [Chapter 3](03-product-architecture.md), [Chapter 6](06-discovery-engine.md), [Chapter 12](12-security-privacy-and-trust.md) |

Additional decisions should be added as they are completed.

Decisions marked Decided in Chapter 19 should be recorded in the
Decision History when their final decision and rationale are documented.

The Decision History should distinguish between:

- Decided: The decision has been formally approved.
- Implemented: The decision has been reflected in the relevant system or process.
- Validated: Implementation evidence supports the decision.
- Superseded: A subsequent approved decision has replaced all or
  part of the previous decision.

A decision should not be marked Implemented or Validated solely
because its policy has been documented.

The permanent record should reference the relevant Blueprint chapter,
Architecture Decision Record, or other authoritative specification.

---

## Using Chapter 19 During Development

Chapter 19 should become an active document once PinkCurve moves from Blueprint planning into implementation.

Before beginning a major roadmap milestone:

1. Review the milestone in the Product Roadmap.
2. Identify Open Decisions that block the milestone.
3. Prioritize those decisions.
4. Perform the required research, prototypes, or experiments.
5. Make the decisions that must be made before implementation.
6. Update the affected Blueprint chapters.
7. Convert the decisions into implementation requirements.
8. Build and test.
9. Record validation results.
10. Revisit decisions when evidence requires it.

For Alpha, PinkCurve should prioritize decisions that directly affect the ability to test whether Meaningful Discovery works.

Later decisions should remain open until they become necessary or sufficient evidence exists.

---

## Guiding Principle

PinkCurve should neither rush important decisions nor postpone them until they block progress.

The objective is to make the **right decision at the right stage with the best evidence reasonably available**.

Open Decisions make uncertainty visible.

Experiments turn uncertainty into evidence.

Decisions turn evidence into direction.

Implementation turns direction into reality.

Validation determines whether the decision actually worked.

This discipline helps PinkCurve continue moving forward while remaining willing to learn and change.

---

## Related Documents

- [Design Principles](02-design-principles.md)
- [Product Architecture](03-product-architecture.md)
- [Discovery Engine](06-discovery-engine.md)
- [Discovery Analytics](07-discovery-analytics.md)
- [Learning Engine](08-learning-engine.md)
- [AI Platform](10-ai-platform.md)
- [Data Architecture](11-data-architecture.md)
- [Security, Privacy, and Trust](12-security-privacy-and-trust.md)
- [Business Model](13-business-model.md)
- [Success Metrics](14-success-metrics.md)
- [Product Roadmap](15-product-roadmap.md)
- [Competitive Positioning](16-competitive-positioning.md)
- [Long-Term Vision](17-long-term-vision.md)
- [Glossary](18-glossary.md)
- [Buyer Experience](20-buyer-experience.md)
- [Architecture Decision Records](../decisions/)