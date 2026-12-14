# Discovery Analytics

## Document Status

| Field                  | Value                                                                        |
| ---------------------- | ---------------------------------------------------------------------------- |
| **Status**             | Draft                                                                        |
| **Version**            | 0.3                                                                          |
| **Owner**              | PinkCurve Product Team                                                       |
| **Last Reviewed**      | 2026-12-09                                                                   |
| **Related Components** | Discovery Engine, Buyer Experience, Adaptive Metadata Navigation,            |
|                        | Learning Engine, Seller Intelligence, Trust & Safety                         |

---

## Overview

Discovery Analytics measures whether PinkCurve is helping buyers discover offerings that are relevant, useful, 
interesting, trustworthy, or worth exploring.

Discovery Analytics is PinkCurve's measurement and interpretation capability. It captures evidence of Buyer discovery activity, evaluates discovery effectiveness, and provides reliable signals to other platform capabilities. It supports continuous improvement of discovery quality while preserving the distinction between observed activity, meaningful Buyer outcomes, and qualified billable Seller activity. Billing eligibility and charging rules are governed by PinkCurve's Business Model and billing policies, not by engagement metrics alone.

It captures and interprets discovery activity across the platform and provides evidence for:

* Discovery Engine improvement
* Adaptive Metadata Navigation improvement
* Buyer Experience improvement
* Creative optimization
* Seller Intelligence
* Brand-recognition measurement
* Trust and fraud detection
* Learning Engine development
* Product and business decisions

Discovery Analytics should measure more than clicks.

Its fundamental question is:

> Did PinkCurve help the buyer discover something worthwhile?

The answer may differ depending on the Offering type, buyer intent, discovery surface, and seller objective.

---

# Analytics Philosophy

PinkCurve should not allow one easy-to-measure metric to define success.

Clicks, viewing time, saves, and click-throughs can all provide useful evidence, but each can also be misleading when interpreted alone.

For example:

```text
Long Viewing Time
```

may mean:

```text
Strong Interest
```

or:

```text
Confusion
```

Similarly:

```text
High Click-Through Rate
```

may indicate:

```text
Strong Relevance
```

or:

```text
Misleading Creative
```

Discovery Analytics must therefore interpret **multiple signals together**.

---

# What Discovery Analytics Must Answer

## For Buyers

Discovery Analytics should help PinkCurve understand whether Buyers are discovering worthwhile Offerings through the unified Buyer Discovery experience, regardless of Discovery Mode, Discovery Surface, or Discovery Classification.

* Are buyers finding relevant offerings?
* Can buyers redirect discovery easily?
* Is Adaptive Metadata Navigation helping?
* Are buyers seeing excessive repetition?
* Are negative signals being respected?
* Are useful new discoveries appearing?
* Is the Daily Discovery Feed worthwhile?
* Are trust signals understandable?

---

## For Sellers and Organizations

Discovery Analytics should help Sellers understand how effectively their submitted Discovery Media reaches relevant Buyers, generates meaningful discovery outcomes, and delivers measurable value. Analytics should distinguish discovery performance from billable activity and provide evidence that Sellers can use to improve their Offerings and other Discovery services.

- Are my Offerings and other Discovery services being discovered?
- Which Discovery Media generates meaningful Buyer interest?
- Which creative works best?
- Which metadata attracts Buyer exploration?
- Which audiences or locations respond?
- Are Buyers providing negative feedback?
- Are Buyers visiting my designated destination?
- How many Qualified Offering Visits (QOV) were generated?
- How many Qualified Real-Time Impressions (QRI) were delivered?
- How many qualified Brand Recognition impressions were delivered?
- How many unique Buyers were reached?
- How frequently do Buyers view my Brand Recognition Discovery Media?
- Which qualified actions and impressions are billable under the applicable Discovery Classification?
- How do billable activities relate to my spending limits and billing records?
- What measurable value is PinkCurve delivering?

---

## For PinkCurve

Platform analytics should answer:

* Is discovery quality improving?
* Are ranking changes helping?
* Is AMN improving intent refinement?
* Are new offerings receiving reasonable exposure?
* Is discovery overly concentrated among a few sellers?
* Is the feed becoming repetitive?
* Are trust problems increasing?
* Are bot or manipulation patterns present?
* Which discovery surfaces are effective?
* Where are buyers abandoning discovery?

---

## For the Learning Engine

Analytics provides evidence about:

* Successful discovery
* Failed discovery
* Metadata usefulness
* Creative effectiveness
* Ranking effectiveness
* Buyer preference signals
* Negative feedback
* Exploration outcomes
* Diversity effects
* Seller outcomes
* Trust patterns

The Learning Engine should use these signals carefully rather than treating all interaction as positive engagement.

---

# Post-MVP: Human Buyer and Authorized AI-Agent Analytics

PinkCurve may support authorized external AI agents acting on behalf of registered Buyers after the MVP.

Discovery Analytics must distinguish direct Human Buyer activity from authorized AI-agent activity while preserving the relationship between an agent and the Buyer it represents.

## Actor Attribution

Each applicable discovery event must identify the actor responsible for the activity.

Supported actor types may include:

- **Human Buyer** — A registered Buyer interacting directly with PinkCurve.
- **Authorized AI Agent** — An external AI agent acting under valid authorization from a registered Buyer.

For authorized AI-agent activity, applicable event attribution should include:

- Registered `buyer_id`.
- Authorized `agent_id`.
- Unique `request_id`.
- Applicable `authorization_id`.
- `actor_type`.
- Relevant `seller_id`.
- Discovery service and Discovery Media identifiers.
- Event identifier and timestamp.

The event model must preserve sufficient evidence to distinguish who performed an action from the Buyer on whose behalf it was performed.

## Distinguishing Discovery Activity

Discovery Analytics must distinguish:

- Discovery Media retrieved as candidates.
- Discovery Media evaluated or selected by an AI agent, where observable.
- Discovery Media recommended by an AI agent, where observable.
- Actual visual-media access by an authorized AI agent.
- Direct Human Buyer presentation and interaction.
- Qualified impressions and independently qualified Buyer actions.

These activities represent different levels of evidence and must not be treated as interchangeable.

Metadata retrieval alone does not establish a qualified visual-media impression.

An AI-agent recommendation does not automatically establish that the represented Human Buyer viewed, approved, or interacted with the recommended Discovery Media.

## Analytics and Learning Separation

Human Buyer and AI-agent measurements should be independently reportable.

Authorized AI-agent discovery signals may help PinkCurve evaluate retrieval quality, recommendation effectiveness, Discovery Media relevance, and agent-mediated discovery outcomes.

However, AI-agent retrieval, evaluation, or recommendation must not automatically become persistent Human Buyer preferences or positive Buyer feedback.

Request-scoped Buyer Intelligence supplied by an external AI agent must not automatically become persistent Buyer Intelligence.

The Learning Engine should consume agent-derived signals only when their meaning, attribution, quality, and permitted use are established.

## Qualification and Trust

Discovery Analytics must validate authorized AI-agent activity before using it for qualified measurements.

Applicable controls include:

- Authorization and request attribution integrity.
- Technical event deduplication.
- Fraud and abuse detection.
- Separation of observable media access from metadata retrieval.
- Classification-specific qualification rules.
- Protection against artificial popularity, engagement, or trending signals.

Qualified AI-agent activity may support Seller billing only under the applicable post-MVP Business Model rules.

Discovery Analytics provides measurement evidence. Billing independently determines applicable charges.

## MVP Boundary

These AI-agent capabilities are post-MVP requirements.

The initial MVP continues to require registered, authenticated Human Buyers and does not support external AI agents acting as Buyers.

---

# Discovery Events

Discovery Analytics begins with structured events.

Events represent what happened during the buyer's discovery journey.

---

## Core Event Types

| Event                 | Meaning                                                                             |
| --------------------- | ----------------------------------------------------------------------------------- |
| `offering_presented`  | Offering was displayed                                                              |
| `creative_started`    | Buyer began viewing creative                                                        |
| `creative_completed`  | Buyer viewed a meaningful portion or completed creative                             |
| `offering_opened`     | Buyer requested more information                                                    |
| `destination_clicked` | Buyer initiated a click-through to the Seller's designated external destination     |
| `offering_saved`      | Buyer saved an offering                                                             |
| `offering_shared`     | Buyer shared an offering                                                            |
| `positive_feedback`   | Buyer explicitly expressed positive interest                                        |
| `negative_feedback`   | Buyer explicitly rejected or reduced similar discovery                              |
| `offering_hidden`     | Buyer hid the offering                                                              |
| `seller_hidden`       | Buyer hid a Seller from future Discovery results                                    |
| `offering_reported`   | Buyer submitted a trust or safety report                                            |

---

## Adaptive Metadata Events

AMN requires its own analytics.

Possible events include:

| Event                     | Meaning                                                     |
| ------------------------- | ----------------------------------------------------------- |
| `metadata_presented`      | Metadata choice was shown                                   |
| `metadata_selected`       | Buyer selected a metadata value                             |
| `metadata_removed`        | Buyer removed a previous choice                             |
| `metadata_path_reset`     | Buyer broadened or reset navigation                         |
| `metadata_path_completed` | Navigation led to deeper offering exploration               |
| `metadata_ignored`        | Presented metadata received no interaction where measurable |

These events allow PinkCurve to understand whether metadata actually helps buyers express intent.

---

## Discovery Navigation Events

Other navigation events may include:

* Search initiated
* Search reformulated
* Category selected
* Location changed
* Similar offerings requested
* Alternatives requested
* Discovery reset
* Feed refreshed
* Discovery mode changed

---

# Event Structure

A discovery event may contain:

| Field | Description |
|---|---|
| `event_id` | Unique event identifier |
| `event_type` | Type of discovery or measurement event |
| `timestamp` | Event timestamp |
| `actor_type` | `human_buyer` or `authorized_ai_agent`; identifies who performed the activity |
| `buyer_id` | Registered Buyer associated with the activity, including the Buyer represented by an authorized AI agent |
| `agent_id` | Authorized external AI-agent identifier, when applicable (post-MVP) |
| `request_id` | Unique AI-agent discovery request identifier, when applicable (post-MVP) |
| `authorization_id` | Buyer authorization identifier associated with the agent request, when applicable (post-MVP) |
| `session_id` | Human Buyer Discovery session identifier; not required for authorized AI-agent requests |
| `discovery_classification` | Offering, Real-Time Discovery, Community Service, Public Announcement, or Brand Recognition |
| `discovery_service_id` | Identifier of the associated Discovery service |
| `offering_id` | Offering identifier, when applicable |
| `seller_id` | Seller responsible for the Discovery service, when applicable |
| `creative_id` | Discovery Media creative identifier, when applicable |
| `surface` | Discovery Surface or authorized agent channel where the activity occurred |
| `discovery_mode` | Search, Browse, Intent, AMN, or applicable agent-mediated discovery mode |
| `position` | Presentation position, when applicable and observable |
| `metadata_context` | Applicable metadata selections or request-scoped discovery context, subject to privacy requirements |
| `discovery_context` | Additional permitted context required for interpretation |
| `qualification_status` | Qualification result for an impression, visit, or other measured activity, when applicable |
| `qualification_reason` | Applicable qualification or exclusion reason, when available |
| `experiment_id` | Experiment identifier, when applicable |

Exact event schemas belong in the Data Architecture and schema definitions.

See:

`../schemas/discovery-event.schema.json`

---

# Event Context

Analytics requires enough context to explain an outcome.

For example, knowing:

```text
Offering X received a click
```

is much less useful than knowing:

```text
Buyer selected:
Trail Running
    ↓
Waterproof
    ↓
Offering X presented
    ↓
Buyer opened Offering X
    ↓
Buyer clicked seller destination
```

Context allows PinkCurve to evaluate **why discovery worked**.

However, context collection must follow data-minimization and privacy principles.

---

# Signal Interpretation

Discovery signals should not automatically be categorized as positive simply because an interaction occurred.

A useful signal model may distinguish:

### Exposure Signals

The buyer had an opportunity to see something.

Examples:

* Offering presented
* Metadata presented
* Creative started

---

### Interest Signals

The buyer demonstrated possible interest.

Examples:

* Meaningful creative viewing
* Offering opened
* Metadata selected

---

### Strong Interest Signals

The buyer intentionally chose to continue exploration.

Examples:

* Offering saved
* Show more like this
* Destination clicked
* Directions requested
* Contact initiated

---

### Negative Signals

The buyer communicated that discovery was undesirable.

Examples:

* Not interested
* Show fewer like this
* Hide offering
* Hide seller
* Irrelevant

---

### Trust Signals

The interaction may indicate a trust problem.

Examples:

* Misleading information
* Incorrect offering
* Suspicious seller
* Report offering
* Broken or inconsistent destination

Trust signals should route to Trust & Safety as well as analytics.

---

# Meaningful Discovery

A **Meaningful Discovery** occurs when PinkCurve provides an offering that creates evidence of genuine buyer value.

No single action universally defines Meaningful Discovery.

Examples may include:

* Buyer explores offering details
* Buyer follows a useful metadata path
* Buyer saves an offering
* Buyer shares an offering
* Buyer follows a Seller-designated external destination
* Buyer requests directions
* Buyer contacts an organization
* Buyer returns to an offering later
* Buyer positively rates an offering
* Buyer discovers a useful public or community resource

Meaningful Discovery is therefore a **conceptual platform outcome**, not necessarily one database event.

---

# Discovery Outcomes by Discovery Classification

Different Discovery Classifications require different success measurements. Discovery Analytics must evaluate outcomes according to the objectives of each classification rather than applying commercial Offering metrics universally.

| Discovery Classification | Possible Meaningful Outcomes                                                        |
| ------------------------ | ----------------------------------------------------------------------------------- |
| Offering                 | Exploration, save, destination visit, contact, directions                           |
| Real-Time Discovery      | Timely Buyer exploration, destination visit, and other evidence of useful discovery |
| Community Service        | Resource exploration, contact, directions                                           |
| Public Announcement      | Information access, resource follow-through                                         |
| Brand Recognition        | Qualified impressions, unique reach, repeat exposure, later exploration             |

This prevents commercial click-through behavior from becoming the universal definition of discovery success.

---

# Qualified Offering Impression (QOI)

A **Qualified Offering Impression (QOI)** is a verified presentation or authorized visual-media access involving approved Offering Discovery Media that satisfies PinkCurve's applicable impression qualification requirements.

QOI measures qualified exposure to Offering Discovery Media. It does not independently establish Buyer interest, a Qualified Offering Visit (QOV), or a completed transaction.

## Human Buyer QOI

A Human Buyer QOI represents a verified presentation of approved Offering Discovery Media to an eligible registered Human Buyer.

Qualification may consider:

- Valid registered Buyer identity and Discovery session.
- Approved and active Offering Discovery Media.
- Actual presentation meeting applicable visibility requirements.
- Technical event deduplication.
- Fraud and manipulation exclusion.

Human Buyer QOI is measured for Discovery Analytics and Learning Engine evaluation but is not currently billable.

## Authorized AI-Agent QOI — Post-MVP

An authorized AI-agent QOI represents an independently qualified visual-media access performed by an external AI agent acting under valid authorization from a registered Buyer.

Qualification requires:

- Valid Buyer authorization and authorized agent identity.
- An admitted AI-agent discovery request.
- Approved and eligible Offering Discovery Media.
- Observable access to the actual visual Discovery Media.
- Valid attribution to the Buyer, agent, request, Seller, and Discovery Media.
- Technical event deduplication and fraud exclusion.
- Applicable classification-specific qualification requirements.

Metadata retrieval, candidate ranking, and metadata-only evaluation do not independently qualify as QOI.

An AI agent selecting or recommending an Offering does not establish QOI unless the applicable visual-media access requirements are independently satisfied.

Legitimate repeated visual-media accesses may qualify independently. Technical retries, duplicate delivery events, and fraudulent activity must not create additional qualified impressions.

## QOI and Billing

Human Buyer QOI remains non-billable under the current Business Model.

Qualified authorized AI-agent QOI may be billable after MVP when:

- The Seller has explicitly opted into paid AI-agent discovery.
- The applicable request was admitted under the Seller's shared AI-agent usage allowance.
- The visual-media access independently satisfies qualification requirements.
- The applicable post-MVP Business Model authorizes charging.

Each independently qualified authorized AI-agent QOI consumes one regular usage unit from the Seller's shared AI-agent usage allowance when regular allowance remains available.

After regular allowance exhaustion, additional qualified QOI arising from previously admitted and still-in-progress requests must be recorded separately as complimentary QOI.

Complimentary QOI must not consume additional regular allowance units and must not generate Seller charges.

Technical retries and duplicate delivery events must not consume additional regular allowance units or create additional complimentary QOI.

Discovery Analytics must distinguish and separately report:

- Qualified Human Buyer QOI.
- Qualified authorized AI-agent QOI.
- Regular AI-agent QOI.
- Regular AI-agent usage allowance consumption.
- Billing-eligible AI-agent QOI.
- Complimentary AI-agent QOI.

Complimentary AI-agent QOI remains part of qualified AI-agent discovery activity but must be excluded from estimated and final Seller charges.

Discovery Analytics determines impression qualification and preserves the applicable usage classification and billing lineage. Billing determines the final financial treatment according to Chapter 13 — Business Model.

Human Buyer QOI and authorized AI-agent QOI use a unified QOI measurement model. The `actor_type` field distinguishes direct Human Buyer presentation from authorized AI-agent visual-media access. Agent-specific attribution fields, including `agent_id`, `request_id`, and `authorization_id`, provide additional context.

Qualification rules depend on the actor type. Billing eligibility is determined separately under the applicable Business Model policy.

Pricing, discounts, usage allowances, and final charges are governed by Chapter 13 — Business Model.

## QOI and Learning

QOI establishes qualified visual-media exposure, not necessarily positive Buyer interest.

Human Buyer QOI and authorized AI-agent QOI must remain distinguishable in Learning Engine inputs.

Agent-generated QOI must not automatically be interpreted as a Human Buyer viewing the media or expressing a positive preference.

QOI should be evaluated alongside meaningful discovery outcomes, explicit feedback, and other appropriately attributed signals.

---

# Qualified Offering Visit (QOV)

A Qualified Offering Visit (QOV) is a verified outbound navigation from PinkCurve Offering Discovery Media to the Seller's designated external destination that satisfies the applicable visit qualification requirements.

QOV measures qualified outbound discovery activity, not confirmed engagement or transactions on the Seller's website.

## Human Buyer QOV

A Human Buyer QOV represents an independently qualified destination visit intentionally initiated by a registered Human Buyer.

Qualification requires applicable controls such as:

- Valid registered Buyer identity.
- Valid Human Buyer Discovery session.
- Intentional Buyer-initiated destination navigation.
- Approved and eligible Offering Discovery Media.
- Valid Seller-designated external destination.
- Technical event deduplication.
- Fraud and manipulation exclusion.
- Applicable interaction qualification requirements.

Legitimate independently initiated repeat visits remain eligible for qualification.

Human Buyer QOV may generate a billable event under the applicable Chapter 13 — Business Model policy.

## Authorized AI-Agent QOV — Post-MVP

An authorized AI-agent QOV represents an independently qualified outbound destination visit performed by an external AI agent acting under valid authorization from a registered Buyer.

Qualification requires applicable controls such as:

- Valid Buyer authorization and authorized agent identity.
- Valid request attribution.
- Approved and eligible Offering Discovery Media.
- Observable navigation to the Seller's designated external destination.
- Valid attribution to the represented Buyer, agent, request, Seller, and Discovery Media.
- Technical event deduplication and fraud exclusion.

Authorized AI-agent QOV is measured for statistical and analytical purposes only.

Authorized AI-agent QOV must not generate Seller charges or consume the Seller's shared AI-agent usage allowance.

An authorized AI agent is not required to visit the Seller's destination to generate an independently qualified AI-agent QOI.

## Unified QOV Event Model

Human Buyer QOV and authorized AI-agent QOV must remain distinguishable through the `actor_type` field and applicable attribution fields.

Agent-originated destination navigation must not automatically be interpreted as direct Human Buyer engagement.

Where measurable and privacy-appropriate, additional destination-quality signals may strengthen qualification.

However, PinkCurve may not always be able to observe behavior after a Human Buyer or authorized AI agent leaves PinkCurve.

QOV qualification should therefore avoid depending on Seller-site measurements that PinkCurve cannot reliably or appropriately collect.

---

## QOV Is Not Universal

QOV is especially useful for sellers because PinkCurve normally does not process the final transaction.

However, it should not become the only platform value measure.

For example:

```text
Public Resource
    ↓
Buyer gets phone number
    ↓
Buyer calls service
```

may represent successful discovery without a QOV.

Similarly:

```text
Brand Recognition Creative
    ↓
Buyer remembers brand
    ↓
Buyer explores brand weeks later
```

requires different measurement.

---

## QOV Repeat Billing Policy

Each independently qualified Human Buyer QOV is eligible for billing under the applicable Chapter 13 — Business Model policy, including legitimate repeat visits by the same registered Buyer to the same Offering.

No rolling 24-hour QOV billing restriction applies.

### Human Buyer Repeat Visits

A Human Buyer may visit the same Offering multiple times, including within a 24-hour period.

Each independently initiated Human Buyer QOV that satisfies the applicable qualification requirements remains eligible for billing, regardless of previous visits to the same Offering.

Applicable Seller financial authorization, pricing, spending limits, and billing qualification requirements must be enforced.

### Authorized AI-Agent Repeat Visits

Legitimate independently qualified repeat AI-agent QOV may be recorded for statistical and analytical purposes.

Authorized AI-agent QOV remains non-billable, regardless of visit frequency.

Authorized AI-agent QOV must not consume the Seller's shared AI-agent usage allowance.

### Billing Integrity

PinkCurve must preserve appropriately attributed visit evidence for analytics, fraud detection, billing reconciliation, and auditing.

Technical retries, duplicate events, unauthorized automated activity, and fraudulent activity must be excluded from qualified measurements.

Suspicious Human Buyer visits may be withheld from billing pending validation.

The billing system must maintain traceability between billing-eligible Human Buyer QOV and resulting Seller charges.

The authoritative QOV billing policy is defined in Chapter 13 — Business Model.

Discovery Analytics provides qualified event evidence but does not independently determine Seller charges.

---

# Qualified Real-Time Impression (QRI)

A **Qualified Real-Time Impression (QRI)** is a verified presentation or authorized visual-media access involving approved Real-Time Discovery Media that satisfies PinkCurve's applicable impression qualification requirements.

QRI measures qualified exposure to time-sensitive Discovery Media.

Unlike a Qualified Offering Visit (QOV), QRI does not require a Buyer or authorized AI agent to visit the Seller's external destination.

## Human Buyer QRI

A Human Buyer QRI represents a verified presentation of approved and active Real-Time Discovery Media to an eligible registered Human Buyer.

Qualification requires applicable controls such as:

- Valid registered Buyer identity and Discovery session.
- Approved and active Real-Time Discovery Media.
- Actual presentation meeting applicable visibility requirements.
- Technical event deduplication.
- Fraud and manipulation exclusion.
- Applicable impression qualification and frequency controls.

Each independently qualified Human Buyer QRI may become eligible for billing only after the applicable Real-Time Discovery commercial pricing policy and Seller financial authorization requirements have been satisfied under Chapter 13 — Business Model.

## Authorized AI-Agent QRI — Post-MVP

An authorized AI-agent QRI represents an independently qualified visual-media access performed by an external AI agent acting under valid authorization from a registered Buyer.

Qualification requires:

- Valid Buyer authorization and authorized agent identity.
- An admitted AI-agent discovery request.
- Approved, active, and eligible Real-Time Discovery Media.
- Observable access to the actual visual Discovery Media.
- Attribution to the represented Buyer, agent, request, Seller, and Discovery Media.
- Technical event deduplication and fraud exclusion.
- Applicable classification-specific qualification requirements.

Metadata retrieval and metadata-only candidate evaluation do not qualify as QRI.

An authorized AI agent may retrieve Real-Time Discovery Media and present it to the represented Buyer without visiting the Seller's destination.

PinkCurve may not directly observe whether an external AI agent actually displayed the retrieved media to the Buyer. Therefore, independently qualified observable visual-media access may establish an agent-channel QRI without requiring proof of external Buyer-visible presentation.

Where reliable and authorized, agent-reported Buyer presentation may be recorded as an additional analytics signal. It must not automatically generate another qualified impression or charge for the same underlying media access.

Legitimate independently qualified repeat accesses may qualify. Technical retries, duplicate delivery events, and fraudulent activity must not generate additional qualified impressions.

## Unified QRI Event Model

Human Buyer and authorized AI-agent QRI use a unified measurement model.

The `actor_type` field distinguishes:

- `human_buyer`
- `authorized_ai_agent`

Agent-specific attribution includes `agent_id`, `request_id`, and `authorization_id`, where applicable.

Qualification rules depend on actor type, while billing eligibility and final charges are determined separately.

## QRI and Billing

**Qualified Real-Time Impressions (QRIs) are the measurement unit and intended billing basis for Real-Time Discovery.**

Commercial pricing and billing policy remain open under PD-012.

Real-Time Discovery SHALL NOT become billable until the applicable commercial pricing policy has been approved and the required Seller financial authorization has been obtained.

Human Buyer QRI qualification remains independent of commercial pricing and billing activation.

Post-MVP authorized AI-agent QRI may be billable when the Seller has explicitly opted into paid AI-agent discovery and the applicable qualification and billing requirements are satisfied.

Each independently qualified authorized AI-agent QRI consumes one regular usage unit from the Seller's shared AI-agent usage allowance when regular allowance remains available.

After regular allowance exhaustion, additional qualified QRI arising from previously admitted and still-in-progress requests must be recorded separately as complimentary QRI.

Complimentary QRI must not consume additional regular allowance units and must not generate Seller charges.

PinkCurve funds complimentary QRI under the approved in-progress request completion policy.

Technical retries and duplicate delivery events must not consume additional regular allowance units or create additional complimentary QRI.

Discovery Analytics must distinguish and separately report:

- Total Real-Time Discovery impressions.
- Qualified Human Buyer QRI.
- Qualified authorized AI-agent QRI.
- Regular AI-agent QRI.
- Regular AI-agent usage allowance consumption.
- Billing-eligible Human Buyer QRI.
- Billing-eligible AI-agent QRI.
- Complimentary AI-agent QRI.
- Unique Buyer reach.
- Legitimate repeat impressions.

Complimentary AI-agent QRI remains part of qualified AI-agent discovery activity but must be excluded from estimated and final Seller charges.

Discovery Analytics determines impression qualification and preserves the applicable usage classification and billing lineage. Billing determines the final financial treatment according to Chapter 13 — Business Model.

Pricing, discounts, usage allowances, spending limits, and final charges are governed by Chapter 13 — Business Model.

## Real-Time Discovery Visits — Statistics Only

A **Real-Time Discovery Visit** is a Buyer-initiated navigation from Real-Time Discovery Media to the Seller's designated external destination.

PinkCurve should record these visits where observable and appropriately attributable.

Visit analytics should distinguish:

- Total destination-click events.
- Qualified Human Buyer destination visits.
- Legitimate repeat visits.
- Authorized AI-agent destination navigation, if it occurs.
- Technical duplicates and suspicious activity.

Real-Time Discovery Visits are used for Seller statistics, discovery effectiveness evaluation, and Learning Engine analysis.

**Real-Time Discovery Visits do not independently generate Seller charges.**

An authorized AI agent is not required to visit the Seller's destination to generate an independently qualified agent-channel QRI.

Agent-originated destination navigation must not automatically be attributed as a Human Buyer visit.

## QRI and Learning

QRI provides evidence of qualified exposure, not necessarily positive Buyer interest or successful discovery.

The Learning Engine should evaluate QRI alongside:

- Buyer exploration.
- Positive and negative feedback.
- Destination visits.
- Discovery context.
- Operational freshness.
- Relevant agent-reported presentation signals, where reliable.

Human Buyer QRI and authorized AI-agent QRI must remain distinguishable.

Agent-generated QRI must not automatically be interpreted as direct Human Buyer viewing or positive Buyer preference.

---

# Discovery Funnel

A conventional commercial discovery funnel may look like:

```text
Offering Presented
      ↓
Creative Viewed
      ↓
Offering Explored
      ↓
Destination Clicked
      ↓
Qualified Offering Visit
```

But PinkCurve should support multiple paths.

For example:

```text
Offering Presented
      ↓
Metadata Selected
      ↓
Alternative Offerings
      ↓
Offering Saved
```

or:

```text
Community Resource Presented
      ↓
Community Service Explored
      ↓
Directions Requested
```

Discovery Analytics must therefore support **journeys**, not merely one fixed funnel.

---

# Discovery Journey

A discovery journey represents a sequence of interactions within a discovery context.

Example:

```text
Open PinkCurve
      ↓
See Running Shoes
      ↓
Select "Trail"
      ↓
Select "Waterproof"
      ↓
View Offering A
      ↓
Not Interested
      ↓
View Offering B
      ↓
Save Offering B
      ↓
Visit Seller
```

This journey contains both negative and positive evidence.

The negative feedback on Offering A is not a failure of the entire session.

It helped the buyer refine the discovery process.

---

# Adaptive Metadata Navigation Metrics

AMN requires metrics beyond click-through rate.

Potential measures include:

### Metadata Selection Rate

How often presented metadata choices are selected.

### Metadata Progression Rate

How often a metadata selection leads to another useful refinement.

### Metadata Path Depth

How far buyers navigate through adaptive metadata before exploring an offering.

### Metadata Exit Rate

Where buyers abandon or reset navigation.

### Metadata Reversal Rate

How often buyers remove a previous metadata selection.

High reversal may indicate confusing or inappropriate metadata.

### Metadata-to-Exploration Rate

How often a metadata path leads to deeper offering exploration.

### Metadata Usefulness

A learned measure of whether a metadata dimension helps buyers reach meaningful discovery.

---

# AMN Example

```text
Shoes
  ↓
Running
  ↓
Trail
  ↓
Waterproof
  ↓
Offering Exploration
```

Analytics should be able to determine:

* Which metadata was presented
* Which metadata was selected
* Which alternatives were available
* How candidate offerings changed
* Whether the path resulted in useful discovery

This evidence will eventually allow the Learning Engine to improve AMN itself.

---

# Negative Feedback Metrics

Negative feedback is one of PinkCurve's most valuable discovery signals.

Important measurements may include:

* Not Interested rate
* Show Fewer Like This rate
* Hide Offering rate
* Hide Seller rate
* Irrelevance rate
* Misleading-content rate
* Report rate
* Repetition complaints

Analytics should distinguish **personal preference rejection** from **platform trust problems**.

For example:

```text
Not Interested
```

does not necessarily indicate a bad offering.

But:

```text
Misleading
```

may indicate a quality or trust problem requiring broader investigation.

---

# Feedback Response Measurement

PinkCurve should also measure whether it respects negative feedback.

Example:

```text
Buyer selects:
"Show fewer like this"
        ↓
Next 20 discoveries
        ↓
How many similar offerings remain?
```

If similar unwanted content continues to dominate the feed, the system has failed to respond appropriately.

This creates a metric for **feedback effectiveness**, not merely feedback collection.

---

# Discovery Relevance

Direct relevance is difficult to observe perfectly.

PinkCurve may estimate relevance using combinations of:

* Metadata selections
* Search alignment
* Positive feedback
* Negative feedback
* Offering exploration
* Saves
* Destination actions
* Repeat interest
* Immediate rejection

The system should avoid assuming that impression or viewing time alone means relevance.

---

# Discovery Diversity

Analytics should measure whether buyers are receiving meaningful variety.

Potential dimensions include:

* Seller diversity
* Brand diversity
* Price diversity
* Attribute diversity
* Category diversity
* Creative diversity
* Location diversity
* New versus established offerings

Useful metrics may include:

### Seller Concentration

How much discovery exposure is dominated by a small number of sellers.

### Repetition Rate

How often buyers see the same or highly similar offerings.

### Alternative Exposure

Whether buyers receive meaningful alternatives during focused discovery.

### Discovery Breadth

How many distinct offering characteristics appear during exploration.

Diversity metrics should measure useful choice rather than random variety.

---

# New Offering Analytics

PinkCurve should specifically measure the opportunity provided to new offerings.

Metrics may include:

* Initial eligible exposure
* Time to first meaningful discovery
* Time to first positive interaction
* New-offering negative-feedback rate
* New-offering QOV rate
* Exposure relative to comparable established offerings

This helps detect a system that unintentionally favors offerings simply because they already have historical data.

---

# Daily Discovery Feed Metrics

The Daily Discovery Feed needs its own measures.

The goal is not maximizing endless scrolling.

Useful feed measures may include:

* Fresh discovery rate
* Repetition rate
* New offering exposure
* Trending-content usefulness
* Local discovery engagement
* Promotion relevance
* Negative-feedback rate
* Feed-to-exploration rate
* Meaningful discoveries per visit

A potentially important future metric is:

### Useful Visit Rate

The percentage of feed visits that produce at least one meaningful discovery action.

This may better represent PinkCurve's goal than total time spent.

---

# Freshness

Analytics should measure whether buyers are seeing genuinely new opportunities.

Possible measures include:

* New-to-buyer offering rate
* Repeat exposure rate
* Time since previous exposure
* New category exposure
* Newly available local offering exposure

Freshness must be balanced with relevance.

---

# Trending Analytics

Trending systems require careful measurement because popularity can be manipulated.

Trending analytics may examine:

* Rate of qualified interest increase
* Geographic spread
* Buyer diversity
* Positive versus negative feedback
* Bot probability
* Seller concentration
* Time-window stability

Trend status should be auditable enough for PinkCurve to investigate suspicious spikes.

---

# Location Analytics

For location-relevant offerings, metrics may include:

* Discovery by city or region
* Distance ranges
* Nearby-offering exploration
* Location-to-click performance
* Directions requests
* Local trend behavior

Location reporting should use appropriate aggregation to avoid exposing unnecessary individual location data.

---

# Creative Analytics

Creative Studio needs evidence about how creative affects discovery.

Potential measurements include:

* Creative start rate
* Meaningful viewing rate
* Completion rate where applicable
* Offering exploration after creative
* Negative feedback after creative
* Destination click-through
* Performance by creative variant
* Performance by discovery context
* Performance by metadata path

A high-performing creative should not be defined solely by viewing time or clicks.

Creative effectiveness should incorporate downstream discovery quality.

Creative Studio creative effectiveness evaluation, creative recommendations, and learning-driven creative improvements must use appropriately qualified Human Buyer activity and feedback.

Authorized AI-agent activity, impressions, usage statistics, and billing measurements must not influence Creative Studio creative effectiveness evaluation or creative optimization.

AI-agent activity must remain separately attributable and may be used for applicable Discovery Analytics, operational evaluation, billing, fraud prevention, and Trust and Security purposes.

---

# Brand Recognition Analytics

Brand Recognition requires different metrics from direct-response discovery.

Potential measures include:

* Qualified brand impressions
* Unique buyer reach
* Repeat brand exposure
* Brand creative exploration
* Brand-page exploration
* Later offering exploration
* Brand saves or follows if supported
* Geographic reach
* Category reach

Longer-term measurement may attempt to determine whether buyers who saw a brand-recognition creative later explore the seller's offerings.

PinkCurve should avoid claiming causal brand lift without sufficient evidence.

---

## Brand Recognition Measurement and Billing

Brand Recognition Discovery uses Qualified Brand Impressions (QBIs) as its measurement and billing basis.

### Human Buyer QBI

A Human Buyer QBI represents an independently qualified presentation of approved Brand Recognition Discovery Media to an eligible registered Human Buyer.

Qualification requires:

- Verified registered Buyer identity.
- Valid Human Buyer Discovery session.
- Approved and eligible Brand Recognition Discovery Media.
- Satisfaction of applicable visual presentation and impression qualification requirements.
- Valid attribution to the Buyer, Seller, and Discovery Media.
- Technical event deduplication and fraud exclusion.

Each independently qualified Human Buyer QBI may generate a billable event subject to applicable Seller financial authorization, pricing, spending limits, and billing qualification requirements defined in Chapter 13 — Business Model.

### Authorized AI-Agent QBI — Post-MVP

An authorized AI-agent QBI represents an independently qualified visual-media access performed by an external AI agent acting under valid authorization from a registered Buyer.

Qualification requires:

- Valid Buyer authorization and authorized agent identity.
- An admitted AI-agent discovery request.
- Approved and eligible Brand Recognition Discovery Media.
- Observable access to the actual visual Discovery Media.
- Valid attribution to the represented Buyer, agent, request, Seller, and Discovery Media.
- Technical event deduplication and fraud exclusion.
- Applicable classification-specific qualification requirements.

Metadata retrieval, candidate ranking, and metadata-only evaluation do not independently qualify as QBI.

An authorized AI-agent QBI does not require proof that the external AI agent subsequently displayed the Discovery Media to the represented Buyer.

Unobservable presentations from an AI agent's own cache do not independently generate additional QBI.

### Unified QBI Event Model

Human Buyer and authorized AI-agent QBI use a unified measurement model.

The `actor_type` field distinguishes:

- `human_buyer`
- `authorized_ai_agent`

Agent-specific attribution includes `agent_id`, `request_id`, and `authorization_id`, where applicable.

Qualification rules depend on actor type. Billing eligibility and final financial treatment are determined separately.

### Repeat Impression Billing

Legitimate repeat Brand Recognition impressions may qualify independently for both Human Buyer and authorized AI-agent discovery.

- Legitimate repeat Human Buyer viewings may generate independently qualified QBI.
- Legitimate repeat authorized AI-agent visual-media accesses may generate independently qualified QBI.
- Legitimate qualified repeat impressions are not subject to a fixed 24-hour exclusion window.
- Technical retries, duplicate delivery events, unauthorized automated activity, and fraudulent impressions must be excluded.
- Human Buyer billing remains subject to applicable Seller-authorized service-specific monetary controls.
- Authorized AI-agent billing remains subject to the approved post-MVP shared Seller-wide usage allowance and applicable commercial policies.

Each independently qualified authorized AI-agent QBI consumes one regular usage unit when regular allowance remains available.

After regular allowance exhaustion, additional qualified QBI arising from previously admitted and still-in-progress requests must be recorded separately as complimentary QBI.

Complimentary QBI must not consume additional regular allowance units and must not generate Seller charges.

PinkCurve funds complimentary QBI under the approved in-progress request completion policy.

Technical retries and duplicate delivery events must not consume additional regular allowance units or create additional complimentary QBI.

### Analytics and Billing Separation

Discovery Analytics must distinguish and separately report:

- Total Brand Recognition impressions.
- Qualified Human Buyer QBI.
- Qualified authorized AI-agent QBI.
- Regular AI-agent QBI.
- Regular AI-agent usage allowance consumption.
- Billing-eligible Human Buyer QBI.
- Billing-eligible AI-agent QBI.
- Complimentary AI-agent QBI.
- Unique Buyer reach.
- Legitimate qualified repeat impressions.
- Subsequent Buyer exploration and feedback.

Complimentary AI-agent QBI remains part of qualified AI-agent discovery activity but must be excluded from estimated and final Seller charges.

Qualified Brand Impressions (QBIs) must remain distinguishable from Qualified Offering Impressions (QOIs) and Qualified Real-Time Impressions (QRIs), since these Discovery Classifications may have different qualification and billing policies.

Discovery Analytics determines impression qualification and preserves the applicable usage classification and billing lineage.

Commercial pricing, discounts, billing qualification, Seller financial controls, and final charges are governed by Chapter 13 — Business Model.

### Brand Recognition and Learning

Human Buyer QBI and authorized AI-agent QBI must remain distinguishable in Learning Engine inputs.

The Learning Engine may use appropriately qualified Human Buyer Brand Recognition exposure, repeat-viewing patterns, subsequent Offering exploration, and explicit feedback to improve discovery relevance.

Repeat exposure alone must not automatically be interpreted as positive Buyer interest.

Authorized AI-agent QBI must not automatically be interpreted as direct Human Buyer exposure, engagement, or preference.

Creative Studio creative effectiveness evaluation, creative recommendations, and learning-driven creative improvements must use appropriately qualified Human Buyer evidence.

Authorized AI-agent activity must not influence Creative Studio creative effectiveness evaluation, creative recommendations, or creative optimization.

---

# Seller Value Metrics

Seller analytics should help answer:

> Is PinkCurve producing value worth what I am paying?

Potential value measures include:

* Qualified Offering Visits
* Meaningful discoveries
* Offering saves
* Contacts
* Directions
* Brand reach
* Relevant audience exposure
* Repeat interest
* Campaign performance

Seller Intelligence may combine these into a future **Seller Value Index** or similar measure.

The exact definition should remain experimental until validated.

---

# Discovery Score

The **Discovery Score** is PinkCurve's experimental attempt to summarize discovery effectiveness.

The v0.2 formula based primarily on:

```text
View Rate
Engagement Rate
CTR
QOV Rate
```

is too narrow for PinkCurve's broader discovery model.

For v0.3, Discovery Score should be treated as a **framework rather than a fixed formula**.

Possible dimensions may include:

```text
Discovery Score
     │
     ├── Relevance
     ├── Meaningful Exploration
     ├── Positive Feedback
     ├── Negative Feedback
     ├── Destination Value
     ├── Diversity
     ├── Trust
     └── Discovery Freshness
```

The final weighting should be derived from real platform evidence.

---

## Important Constraint

Discovery Score should not become a ranking objective automatically.

If one composite score becomes the sole optimization target, the platform may learn unintended behaviors.

Instead, Discovery Score should initially function as:

* A monitoring indicator
* An experimentation measure
* A comparative diagnostic
* A product-learning tool

Its relationship to ranking should be validated separately.

---

# Metric Hierarchy

PinkCurve may organize metrics into several levels.

## Level 1 — Platform Health

Examples:

* Event-delivery health
* Latency
* Error rate
* Data completeness

---

## Level 2 — Discovery Activity

Examples:

* Offerings presented
* Creative views
* Metadata selections
* Searches
* Offering opens

---

## Level 3 — Discovery Quality

Examples:

* Relevance indicators
* Negative-feedback rate
* AMN usefulness
* Diversity
* Freshness
* Repetition

---

## Level 4 — Buyer Value

Examples:

* Saves
* Useful exploration
* Directions
* Contacts
* Destination visits
* Return interest

---

## Level 5 — Seller or Organization Value

Examples:

* QOV
* Qualified reach
* Contacts
* Brand recognition
* Campaign effectiveness
* Value Index

This hierarchy helps prevent raw activity from being confused with actual value.

---

# Experimentation

Discovery Analytics should support controlled experimentation.

Potential experiments include:

* Ranking approaches
* AMN metadata selection
* Creative formats
* Feed composition
* Discovery Signals
* Negative-feedback controls
* Exploration rate
* New-offering exposure
* Ranking diversity
* Location presentation

Experiments should define:

* Hypothesis
* Control
* Treatment
* Success metrics
* Guardrail metrics
* Duration
* Sample requirements
* Decision criteria

---

# Guardrail Metrics

An experiment may improve one metric while damaging another.

For example:

```text
CTR ↑
```

while:

```text
Negative Feedback ↑
Seller Diversity ↓
Trust Reports ↑
```

should not automatically be considered successful.

Useful guardrails may include:

* Negative-feedback rate
* Trust reports
* Seller concentration
* Repetition
* Latency
* Buyer complaints
* Privacy impact

---

# Seller Dashboard

The Seller Dashboard should translate analytics into understandable business information rather than expose raw platform complexity.

Potential views include:

* Offering discovery
* Meaningful discovery
* QOV
* Campaign performance
* Creative performance
* Metadata insights
* Geographic discovery
* Brand recognition
* Trends
* Negative feedback
* Value delivered

Seller Intelligence should convert analytics into recommended actions.

For example:

```text
Observation:
Buyers frequently select "Waterproof"
but your offering does not clearly show this feature.

Possible Recommendation:
Add waterproof information and supporting imagery.
```

See: [Seller Intelligence](09-seller-intelligence.md)

---

# Platform Analytics

Internal PinkCurve analytics may monitor:

* Overall discovery quality
* Ranking behavior
* AMN performance
* Feed health
* New-offering exposure
* Seller concentration
* Bot traffic
* Trust incidents
* Creative performance
* Experiment results
* System anomalies
* Data pipeline health

Internal analytics may contain more technical detail than seller-facing analytics.

---

# Buyer-Facing Analytics

PinkCurve may eventually provide limited buyer-facing controls or insights such as:

* Saved offerings
* Discovery history
* Preference controls
* Hidden offerings
* Hidden sellers
* Metadata interests

The objective should be control and transparency rather than behavioral profiling for its own sake.

---

# Event Processing Architecture

```mermaid
flowchart LR

    subgraph Capture["Event Capture"]
        FE[Frontend Events]
        BE[Backend Events]
        DS[Discovery Engine Events]
    end

    subgraph Validation["Validation"]
        SV[Schema Validation]
        DD[Deduplication]
        BT[Bot / Fraud Screening]
    end

    subgraph Process["Processing"]
        ES[Event Stream]
        EN[Enrichment]
        AG[Aggregation]
    end

    subgraph Store["Storage"]
        RAW[Raw Event Store]
        CUR[Curated Analytics]
        MET[Metric Store]
    end

    subgraph Consumers["Consumers"]
        PA[Platform Analytics]
        SI[Seller Intelligence]
        LE[Learning Engine]
        TS[Trust & Safety]
    end

    FE --> SV
    BE --> SV
    DS --> SV

    SV --> DD
    DD --> BT
    BT --> ES

    ES --> EN
    EN --> RAW
    EN --> AG
    AG --> CUR
    AG --> MET

    MET --> PA
    MET --> SI
    CUR --> LE
    CUR --> TS
```

The exact infrastructure can evolve independently of this logical architecture.

---

# Raw Events and Derived Metrics

PinkCurve should distinguish between:

### Raw Events

What actually happened.

Example:

```text
metadata_selected = "Waterproof"
```

### Derived Metrics

An analytical interpretation.

Example:

```text
Waterproof metadata selection rate = 32%
```

### Learned Signals

Patterns generated by models or statistical analysis.

Example:

```text
"Waterproof" appears highly useful for trail-running discovery.
```

Maintaining this separation improves explainability and auditability.

---

# Data Quality

Analytics is only useful when its underlying data is reliable.

Important controls include:

### Schema Validation

Ensure events conform to expected structures.

### Timestamp Validation

Detect invalid or delayed timestamps.

### Deduplication

Prevent duplicate event counting.

### Session Integrity

Identify corrupted or impossible event sequences.

### Bot Detection

Distinguish unauthorized automated activity from legitimate authorized AI-agent activity

### Attribution Integrity

Avoid assigning one event to the wrong campaign, offering, or discovery path.

### Missing Event Monitoring

Detect sudden drops that may indicate instrumentation problems.

---

# Bot and Manipulation Detection

Discovery metrics influence seller value and eventually learning.

They therefore represent a potential manipulation target.

Analytics should help detect:

* Automated clicks
* Artificial views
* Coordinated engagement
* Seller-generated fake traffic
* Repeated suspicious sessions
* Abnormal geographic patterns
* Unusual event velocity

Suspicious activity should not be counted as normal discovery value.

See: [Security, Privacy, and Trust](12-security-privacy-and-trust.md)

---

# Privacy

Discovery Analytics must follow PinkCurve's privacy principles.

These include:

* Data minimization
* Purpose limitation
* Appropriate consent
* Secure storage
* Access controls
* Retention policies
* Aggregation
* De-identification where appropriate
* Buyer controls

Analytics should collect information because it supports discovery, trust, operations, or legitimate measurement—not because the information might someday be useful.

---

# Identified Buyers

When a buyer account exists and appropriate permissions apply, analytics may support:

* Cross-session preferences
* Saved offerings
* Discovery history
* Feedback effectiveness
* Personalized discovery

Identity should be separated from analytical data where practical.

---

## Post-MVP: Authorized AI-Agent Discovery

PinkCurve plans to support external AI agents acting on behalf of registered Buyers after MVP.

An authorized AI agent must operate under valid, explicitly granted Buyer authorization. Authorization must be scoped, revocable, and subject to applicable expiration and security controls.

Each authorized AI-agent discovery request must have a unique `request_id` and sufficient attribution to identify:

- The registered Buyer represented by the agent (`buyer_id`).
- The authorized external AI agent (`agent_id`).
- The applicable Buyer authorization (`authorization_id`).
- The request responsible for the activity (`request_id`).

An authorized AI-agent discovery request is the unit of agent-mediated discovery activity. It does not require a Human Buyer Discovery session or a time-based agent session.

Discovery Analytics must distinguish authorized agent activity from direct Human Buyer activity through `actor_type` and the applicable attribution fields.

AI-agent discovery activity must satisfy authorization, privacy, fraud-prevention, qualification, and billing-integrity requirements before contributing to qualified measurements.

Request-scoped Buyer intent supplied through an authorized AI agent must not automatically become persistent Buyer Intelligence.

The authoritative identity, authorization, and access-control policies are defined in Chapter 12 — Security, Privacy, and Trust.

## Future Considerations

Anonymous Buyer Discovery remains outside the MVP scope and may be evaluated separately in future platform versions.

Any future anonymous discovery capability must establish appropriate identity, privacy, attribution, fraud-prevention, and billing-integrity requirements before implementation.

---

# Data Retention

Different analytical data may require different retention periods.

For example:

* Raw events
* Aggregated metrics
* Fraud evidence
* Experiment results
* Billing evidence
* Seller reports

should not automatically share the same retention policy.

Retention requirements should be documented in the Data Architecture and privacy policies.

---

# Post-MVP: AI-Agent Usage Analytics and Billing Reconciliation

Discovery Analytics must support accurate measurement of qualified authorized AI-agent visual-media accesses across eligible PinkCurve Discovery services.

The Seller's AI-agent usage allowance is shared across participating Discovery services. It is a count-based allowance, not a guaranteed monetary spending cap.

## Shared Seller Usage Measurement

For each participating Seller, PinkCurve must track:

- The configured AI-agent usage allowance and applicable allowance period.
- Changes to the allowance during the period.
- Admitted AI-agent discovery requests.
- Independently qualified visual-media accesses across eligible Discovery services.
- Allowance consumption and remaining allowance.
- Qualified complimentary overage from previously admitted requests.
- Qualified billable and non-billable activity.
- Estimated charges and final reconciled charges.

Each independently qualified authorized AI-agent visual-media access consumes one regular usage unit when the Seller's regular allowance remains available, regardless of the applicable Discovery Service.

After regular allowance exhaustion, additional qualified visual-media accesses arising from previously admitted and still-in-progress requests must be recorded separately as complimentary usage.

Complimentary usage must not consume additional regular allowance units and must not generate Seller charges.

Metadata-only retrieval, technical retries, duplicate delivery events, unauthorized access, and fraudulent activity must not consume regular allowance units or generate complimentary usage.

## Request Admission and Allowance Exhaustion

PinkCurve must enforce the Seller's shared allowance through concurrency-safe request admission and usage accounting.

When the applicable Seller allowance is exhausted:

- New AI-agent discovery requests involving that Seller must not be admitted.
- Previously admitted requests may complete.
- Independently qualified visual-media accesses arising from previously admitted requests may exceed the allowance.
- Qualified overage beyond the allowance is complimentary and funded by PinkCurve.
- Human Buyer discovery remains unaffected.

Only one AI-agent usage allowance configuration may be active per Seller at a time.

Allowance changes must take effect immediately for new request admissions without reversing previously qualified usage or valid charges.

If the revised allowance is at or below the Seller's already consumed regular usage, new requests involving that Seller must not be admitted until the allowance increases or the applicable allowance period resets.

Previously admitted and still-in-progress requests may complete within the applicable operational safeguards defined in Chapter 6 — Discovery Engine.

Each allowance change must retain the authorized actor, previous allowance, revised allowance, effective timestamp, and applicable allowance period for audit and reconciliation.

## Usage Attribution and Reconciliation

Each qualified AI-agent visual-media access must retain sufficient evidence to support:

- Seller and Discovery service attribution.
- Represented Buyer and authorized agent attribution.
- Request and authorization attribution.
- Discovery Media identification.
- Qualification and deduplication results.
- Applicable allowance configuration and period.
- Regular or complimentary usage classification.
- Regular allowance consumption, where applicable.
- Billing eligibility and applicable financial treatment.
- Applicable pricing policy and discount references, where available.
- Traceability to billing records.

Analytics must distinguish usage qualification from final billing determination.

Regular usage classification does not independently establish final billing eligibility.

Complimentary usage must be excluded from both estimated and final Seller charges.

Discovery Analytics must preserve sufficient evidence to reconcile qualified activity, regular allowance consumption, complimentary usage, billing eligibility, and final financial treatment without double counting.

The billing system applies the applicable service-specific pricing, platform-wide AI-agent discount, allowance rules, and other Business Model policies.

## Seller Reporting

PinkCurve must provide participating Sellers with real-time visibility into:

- Configured AI-agent usage allowance.
- Applicable allowance period.
- Regular usage consumed.
- Remaining regular allowance.
- Qualified complimentary usage.
- Usage by Discovery Service and classification.
- Allowance changes and their effective times.

Seller-facing estimated AI-agent charges must be updated once daily and include:

- Estimate as-of timestamp.
- Daily estimated charges.
- Cumulative estimated charges for the applicable reporting period.
- Billing-eligible regular visual-media accesses.
- Complimentary usage reported separately.
- Provisional or final billing status.

PinkCurve must notify participating Sellers when regular usage reaches 80% and 100% of the configured allowance.

The 80% notification should prompt the Seller to consider increasing the allowance.

The 100% notification must explain that new requests involving the Seller will be blocked while previously admitted and still-in-progress requests may complete, with qualified overage funded by PinkCurve.

Threshold notifications must be deduplicated by threshold and allowance period. Allowance changes must not generate unnecessary repeated notifications.

Estimated charges must be clearly distinguished from final billing records and must not be represented as a guaranteed maximum monetary charge.

Complimentary usage must be excluded from estimated and final Seller charges.

Final charges are reconciled through the regular monthly billing process defined in Chapter 13 — Business Model.

## Integrity and Privacy

AI-agent usage analytics must support:

- Idempotent event processing.
- Concurrency-safe usage accounting.
- Technical duplicate exclusion.
- Fraud and abuse detection.
- Authorization validation.
- Auditable reconciliation.
- Privacy-preserving Buyer and agent attribution.

Qualified agent activity must not be interpreted automatically as direct Human Buyer engagement.

Paid AI-agent participation must not influence organic Discovery Engine ranking in favor of Sellers with larger allowances or higher spending.

## Responsibility Boundaries

Discovery Analytics measures qualified activity and provides trustworthy evidence.

The request-admission and usage-control mechanisms enforce applicable Seller allowances.

The billing system determines final Seller charges under Chapter 13 — Business Model.

These responsibilities must remain logically distinct, even when they share event and usage-accounting infrastructure.

---

# Analytics and Billing

PinkCurve Discovery Analytics provides verified measurement evidence that supports Seller billing. However, Discovery Analytics does not independently determine pricing or execute billing transactions.

Billing eligibility, pricing, spending limits, and charging rules are governed by the Business Model defined in Chapter 13.

## Billing Measurements by Discovery Classification

| Discovery Classification | Human Buyer Measurement and Billing | Authorized AI-Agent Measurement and Billing (Post-MVP) |
|---|---|---|
| Offering | QOI is measured but not billable. Independently qualified QOV is eligible for billing, including legitimate repeat visits. | Independently qualified agent-channel QOI may be billable under the approved post-MVP AI-agent discovery policy. Agent-originated destination visits are measured separately and do not independently generate charges under the shared AI-agent usage allowance model. |
| Real-Time Discovery | QRI is the measurement unit and intended billing basis. Commercial pricing and billing activation remain pending under PD-012. Destination visits are recorded for statistics only. | Independently qualified agent-channel QRI may become billable subject to approved commercial pricing, Seller authorization, and applicable AI-agent discovery policies. Destination navigation is statistical only. |
| Brand Recognition | Qualified Brand Recognition Impressions (QBIs) are eligible for billing, including legitimate qualified repeat impressions. | Independently qualified agent-channel visual-media accesses may be billable under the applicable post-MVP AI-agent discovery policy. |
| Community Service | Qualified discovery activity is measured; billing follows the applicable Community Service policy. | Independently qualified visual-media accesses are measured and may be billable only when the applicable post-MVP policy permits. |
| Public Announcement | Qualified discovery activity is measured; billing follows the applicable Public Announcement policy. | Independently qualified visual-media accesses are measured and may be billable only when the applicable post-MVP policy permits. |

## Billing Event Integrity

Billing-related events require stronger integrity controls than ordinary analytical events.

These controls include:

- Verified registered Buyer identity, including the represented Buyer for authorized AI-agent activity.
- Valid Human Buyer Discovery session for direct Human Buyer activity.
- Valid agent identity, Buyer authorization, and admitted discovery request for post-MVP authorized AI-agent activity.
- Event and attribution integrity
- Technical event deduplication
- Bot and fraud exclusion
- Classification-specific billing qualification
- Enforcement of applicable service-specific Seller-authorized monetary spending limits for Human Buyer discovery.
- Enforcement of the shared Seller-wide count-based usage allowance for authorized AI-agent discovery.
- Accurate separation of regular and complimentary AI-agent usage.
- Exclusion of complimentary AI-agent usage from estimated and final Seller charges.
- Exclusion of authorized AI-agent QOV from Seller charges and AI-agent usage allowance consumption.
- Immutable billing evidence
- Reconciliation and auditability
- Seller-visible billing explanations
- Dispute support

## Separation of Responsibilities

Discovery Analytics records and validates observable Buyer activity.

The billing system applies the applicable Business Model policies to determine which qualified activities are billable.

A single Buyer interaction may therefore produce an analytical event without necessarily producing a billable event.

Likewise, legitimate repeat activity may generate multiple billable events when permitted by the applicable Discovery Classification.

Analytical event records and billing records must remain traceable to their underlying evidence without assuming that every analytical event is billable.

---

# Current Status

## Implemented

* Limited basic offering-view tracking

---

## In Development

* Discovery event model
* Analytics architecture
* Buyer interaction instrumentation
* AMN event definitions

---

## Planned

* Complete discovery event schema
* Event processing pipeline
* Metadata-navigation analytics
* Negative-feedback analytics
* QOV measurement
* Discovery Score experimentation
* Seller dashboard
* Platform analytics
* Diversity metrics
* New-offering metrics
* Daily Discovery Feed metrics
* Creative analytics
* Brand-recognition analytics
* Location analytics
* Bot and manipulation detection
* Experimentation framework
* Seller Value measurement
* Learning Engine integration

---

# Initial MVP Analytics

PinkCurve does not need every analytical metric or advanced learning capability before launching its MVP.

The initial implementation should prioritize reliable event capture, meaningful Buyer feedback, Discovery Classification awareness, and billing measurement integrity.

## Core Discovery Events

The MVP should capture fundamental Buyer discovery activity, including:

- Discovery Media presented
- Creative started or viewed
- Offering opened or explored
- Metadata selected or removed
- Positive Buyer feedback
- Negative Buyer feedback
- Destination clicked
- Buyer-initiated repeat viewing

These events must preserve sufficient context to reconstruct the Buyer discovery journey.

## Classification-Specific Measurements

The MVP should support the following measurements where the corresponding Discovery Classification is enabled:

| Discovery Classification | Initial Measurement |
|---|---|
| Offering | Qualified Offering Impressions (QOI) for non-billable analytics; Qualified Offering Visits (QOV) for billing eligibility; other meaningful Buyer discovery actions |
| Real-Time Discovery | Qualified Real-Time Impressions (QRI) |
| Brand Recognition | Qualified impressions, including legitimate repeat impressions |
| Community Service | Meaningful resource exploration and applicable Buyer actions |
| Public Announcement | Information exposure and applicable Buyer actions |

Billing eligibility must be determined independently according to Chapter 13.

## Minimum Event Context

Events should retain:

- Event identifier and timestamp
- Registered Buyer identifier
- Discovery session identifier
- Discovery Classification
- Relevant Discovery service identifier
- Seller identifier where applicable
- Discovery surface and mode
- Creative identifier
- Active metadata context where applicable
- Impression or interaction qualification status where applicable

## Initial Data Quality Requirements

The MVP should include:

- Schema validation
- Technical event deduplication
- Basic bot and fraud filtering
- Session and attribution integrity
- Classification-specific qualification rules
- Traceability between qualified activity and billing records

## Learning Engine Readiness

The MVP should preserve reliable signals for future Learning Engine improvements without requiring sophisticated machine-learning models at launch.

Initial learning may rely on simple feedback-driven adjustments and validated analytical rules.

The priority is to capture correct, interpretable, and trustworthy discovery evidence before introducing advanced optimization.

---

# Open Questions

See [Open Decisions](19-open-decisions.md) for unresolved questions and decisions requiring cross-chapter alignment.

## Discovery Measurement

- Discovery Score definition and validation
- Meaningful Discovery qualification
- QOV qualification thresholds
- QRI visibility and qualification thresholds
- Brand Recognition impression qualification thresholds
- AMN usefulness metrics
- Seller Value Index
- Daily Discovery Feed usefulness measurement

## Billing Measurement

- Classification-specific impression qualification and frequency controls
- Real-Time Discovery commercial pricing and billing activation policy (PD-012).
- Brand Recognition impression pricing and spending-limit policies
- Attribution windows for qualified Buyer actions
- Reconciliation between analytical events and billing records

## Learning and Experimentation

- Learning Engine signal weighting
- Negative-feedback interpretation
- Discovery ranking experimentation
- Experiment methodology and guardrails

## Data Governance

- Event and billing evidence retention
- Privacy-preserving Buyer history
- Fraud detection and event qualification

## Confirmed MVP Decisions

The following are established policies rather than open questions:

- Buyer registration and authentication are required.
- Anonymous Buyer Discovery is outside MVP scope.
- Autonomous Buyer agents are outside MVP scope.
- Brand Recognition uses qualified impression-based billing.
- Every independently qualified QOV is eligible for billing, including legitimate repeat visits by the same registered Buyer to the same Offering. No rolling 24-hour billing restriction applies.
- Legitimate qualified repeat Brand Recognition impressions are eligible for billing without a fixed 24-hour exclusion window.
- Analytics measurements and billing eligibility remain separate responsibilities.

---

# Design Principles

### Measure Discovery, Not Just Engagement

Activity is evidence. Buyer value is the objective.

### Preserve the Journey

Individual events gain meaning from the discovery path around them.

### Negative Feedback Is Valuable Data

Rejection helps PinkCurve understand relevance and should not be treated merely as failure.

### AMN Must Be Measurable

Adaptive navigation can only improve if PinkCurve understands which metadata helps buyers.

### Commercial Metrics Are Not Universal

QOV is an important measure of commercial discovery value, but it should not define success across all Discovery Classifications. Real-Time Discovery, Community Service, Public Announcement, and Brand Recognition require measurements appropriate to their respective objectives.

### Avoid Single-Metric Optimization

No single metric should control product behavior without guardrails.

### Protect Metric Integrity

Bots and manipulation can corrupt discovery, learning, seller reporting, and billing.

### Analytics Must Be Explainable

PinkCurve should distinguish raw events, derived metrics, and learned interpretations.

### Privacy Applies to Measurement

The ability to collect information does not automatically justify collecting it.

### Start Simple

The MVP should capture trustworthy events first and add sophisticated metrics as evidence grows.

---

# Related Documents

* [Product Architecture](03-product-architecture.md)
* [Offering Knowledge](04-offering-knowledge.md)
* [Creative Studio](05-creative-studio.md)
* [Discovery Engine](06-discovery-engine.md)
* [Learning Engine](08-learning-engine.md)
* [Seller Intelligence](09-seller-intelligence.md)
* [AI Platform](10-ai-platform.md)
* [Data Architecture](11-data-architecture.md)
* [Security, Privacy, and Trust](12-security-privacy-and-trust.md)
* [Buyer Experience](20-buyer-experience.md)
* [Open Decisions](19-open-decisions.md)
* [Discovery Event Schema](../schemas/discovery-event.schema.json)
* [Discovery Score Schema](../schemas/discovery-score.schema.json)
* [Business Model](13-business-model.md)
