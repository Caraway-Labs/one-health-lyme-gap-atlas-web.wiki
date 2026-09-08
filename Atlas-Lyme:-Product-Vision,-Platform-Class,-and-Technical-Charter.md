# Atlas Lyme: Product Vision, Platform Class, and Technical Charter

## Purpose

This document defines where **Atlas Lyme** sits in the emerging landscape of AI-enabled infectious disease surveillance platforms, describes a proposed evolution across **V1, V2, and V3**, and records the major product and technical implications for the project.

It is intended to serve as a hybrid of:

- **Product Vision** — what Atlas is becoming and why it exists.
- **Product Brief** — the product class, target users, and expected value.
- **Technical Charter** — the architectural principles and capabilities that should guide implementation.
- **Competitive / Peer-Group Reference** — the class of platforms against which Atlas should be compared.

The framing in this document is informed in particular by the 2026 *npj Digital Medicine* review:

> **Platforms for artificial intelligence-enabled infectious disease surveillance**  
> Marya Getchell, Michael Barber, Thomas Carpino, Carl J. E. Suster, Vitali Sintchenko, Nan Liu, Suci Wulandari, Yoong Khean Khoo, Ashley Tsai, Junxiong Pang, David B. Hipgrave, Shurendar Kumar, Ahmad Watsiq Maula, Philip AbdelMalik, Timothy J. Dallman, and Paul M. Pronyk.  
> DOI: `10.1038/s41746-026-03189-x`

The paper compares 20 AI-enabled infectious-disease surveillance platforms and proposes three functional archetypes:

1. **Early Warning Networks**
2. **Situational Awareness Platforms**
3. **Integrated Surveillance Platforms**

The paper's central message is that infectious-disease surveillance platforms should not be judged only by technical sophistication. Their value depends on whether they provide **timely, trusted, interpretable, and actionable support for public-health decision making**.

---

# 1. Atlas Lyme Product Positioning

## 1.1 What Atlas Lyme is

Atlas Lyme is a **disease-specific public-health decision intelligence platform for Lyme disease and other tick-borne diseases**.

Its purpose is to help epidemiologists and public-health professionals move from fragmented surveillance data to a clearer understanding of:

- what is happening,
- where it is happening,
- whether it is changing,
- how confident the evidence is,
- what signals disagree,
- where surveillance is weak,
- and what may warrant further investigation.

Atlas is not intended to replace epidemiologists, public-health analysts, or domain experts. It is intended to make their work faster, more evidence-aware, and more defensible.

The product should therefore be designed around the workflow:

```text
DATA
  ↓
SIGNALS
  ↓
CONTEXT
  ↓
INTERPRETATION
  ↓
INVESTIGATION
  ↓
PUBLIC-HEALTH ACTION
```

The long-term ambition is to reduce the distance between **surveillance data** and **epidemiological decision making**.

---

# 2. The Product Class Atlas Belongs To

The *npj Digital Medicine* review proposes three major classes of AI-enabled infectious disease surveillance platforms.

## 2.1 Early Warning Networks

Early Warning Networks are optimized for **rapid detection of weak or emerging signals**.

Typical inputs include:

- news media,
- public-health alerts,
- scientific literature,
- social media,
- other open-source text.

Typical AI methods include:

- natural language processing,
- large language models,
- classification,
- summarization,
- signal prioritization.

Examples discussed in the paper include WHO EIOS, HealthMap, EPIWATCH, BlueDot, and BEACON.

Their major strength is **breadth and speed**.

Their major limitation is that open-source signals alone are often not sufficient for highly localized risk interpretation or intervention planning.

---

## 2.2 Situational Awareness Platforms

Situational Awareness Platforms move beyond signal detection by combining:

- epidemiologic data,
- geospatial data,
- climate and environmental data,
- demographic or population data,
- other local contextual information.

Their purpose is to support:

- localized risk assessment,
- disease forecasting,
- hotspot identification,
- operational planning,
- targeted prevention and response.

The review identifies ExplainDengue as a representative example. ExplainDengue integrates epidemiologic, environmental, climate, and geospatial data to identify high-risk areas and support public-health action.

### Atlas today

**Atlas Lyme belongs primarily in this category today.**

Atlas is already being designed around the integration of:

```text
Human disease surveillance
+
Tick / vector surveillance
+
Pathogen prevalence
+
Climate
+
Habitat / land cover
+
Population context
+
Scientific evidence
```

That makes Atlas more than a dashboard, but it is not yet a full Integrated Surveillance Platform.

The most accurate description of Atlas today is:

> **A disease-specific AI-enabled Situational Awareness Platform for tick-borne disease that is evolving toward Integrated Surveillance.**

---

## 2.3 Integrated Surveillance Platforms

Integrated Surveillance Platforms combine multiple high-value surveillance domains, often including:

- pathogen genomics,
- epidemiology,
- geospatial context,
- environmental context,
- population data,
- laboratory data,
- provenance and metadata.

These systems can support higher-resolution functions such as:

- outbreak clustering,
- transmission inference,
- genomic interpretation,
- variant or lineage tracking,
- antimicrobial resistance analysis,
- surveillance-gap detection,
- advanced public-health decision support.

The review notes that these platforms increasingly use:

- predictive modelling,
- deep learning,
- knowledge graphs,
- sequence analytics,
- agentic AI.

Examples discussed in the review include PathGen, Sentinel, GeoSeeq, Ginkgo Horizon, GPAP, and STAgora.

Atlas should view this category as its **long-term architectural direction**, not its immediate implementation target.

---

# 3. Atlas Product Maturity Model

A useful way to describe Atlas is as movement across two dimensions:

1. **Depth of public-health decision support**
2. **Degree of multimodal data integration**

```text
                         PUBLIC-HEALTH DECISION SUPPORT
                                      ↑

                ┌────────────────────────────────────┐
                │                                    │
                │      Integrated Surveillance       │
                │                                    │
                │                            V3 ○     │
                │                                    │
                │      Situational Awareness         │
                │                   V2 ○              │
                │             V1 ●                   │
                │                                    │
                │      Early Warning                 │
                │                                    │
                └────────────────────────────────────┘
                                      →
                           DATA INTEGRATION
```

This should be treated as a **maturity model**, not as a commitment to implement every capability used by other platforms.

---

# 4. V1 — Situational Awareness Foundation

## Product intent

V1 should establish Atlas as a credible, useful **Situational Awareness Platform for tick-borne disease epidemiologists**.

The objective is not to build the most sophisticated AI system possible. The objective is to create a trustworthy operating picture from fragmented surveillance data.

## Primary question

> **What is happening, where is it happening, and what evidence supports that interpretation?**

## Core capabilities

V1 should focus on integrating and presenting:

- human disease surveillance,
- active and passive tick surveillance,
- tick abundance,
- pathogen prevalence,
- climate and environmental data,
- habitat / land-cover data,
- demographic and population context,
- source provenance,
- surveillance recency,
- evidence quality,
- geographic comparisons,
- trend visualization.

V1 should also establish the canonical data structures needed for downstream intelligence.

## Key product capabilities

### Unified surveillance data model

Atlas should normalize heterogeneous surveillance sources into canonical analytical models without erasing source-specific meaning.

### Source provenance

Every metric should be traceable to:

- source agency,
- source dataset,
- collection method,
- testing method,
- date / surveillance period,
- transformation history.

### Evidence-quality indicators

Atlas should distinguish:

- strong evidence,
- weak evidence,
- stale evidence,
- sparse evidence,
- no evidence.

### Geographic context

County- and state-level users should be able to understand local conditions relative to surrounding areas and historical baselines.

### Surveillance-gap visibility

Atlas should distinguish between:

```text
LOW OBSERVED RISK
```

and:

```text
INSUFFICIENT SURVEILLANCE TO KNOW
```

These are not equivalent.

## V1 outcome

A successful V1 allows an epidemiologist to answer:

> **What do we currently know about risk in this geography, what data support that conclusion, and where are the evidence gaps?**

---

# 5. V2 — AI-Enabled Decision Intelligence

## Product intent

V2 should move Atlas from **situational awareness** toward **active decision intelligence**.

The system should begin identifying patterns that deserve attention rather than relying entirely on users to discover them manually.

## Primary question

> **What is unusual, why is it unusual, and should I investigate it?**

## Core capabilities

### Cross-signal anomaly detection

Atlas should detect situations in which surveillance signals materially disagree.

Examples:

```text
High tick abundance
+
High pathogen prevalence
+
Low reported human incidence
```

Possible interpretation:

> Potential underreporting, diagnostic differences, surveillance lag, or another unexplained discrepancy.

Another example:

```text
Rising human incidence
+
Sparse or stale vector surveillance
```

Possible interpretation:

> Epidemiological risk is changing faster than vector surveillance coverage.

### Infected-tick risk metrics

Atlas should combine abundance and pathogen prevalence when scientifically appropriate.

Example:

```text
infected_tick_density
=
tick_abundance
×
pathogen_prevalence
```

The combined metric should never obscure the component evidence.

### Surveillance coverage scoring

Atlas should explicitly score how much evidence exists for a geography, pathogen, life stage, and period.

Potential states:

- High coverage
- Moderate coverage
- Low coverage
- Very low coverage
- No data

### Automated evidence synthesis

Atlas should summarize why a signal matters using underlying observations and citations rather than generating unsupported narrative.

### Scientific-literature monitoring

Scientific publications, health-department reports, advisories, and other relevant sources can become an additional evidence stream.

### Interpretable risk modelling

Machine learning should be added only where it improves decisions.

The emphasis should be:

- calibration,
- interpretability,
- uncertainty,
- reproducibility,
- domain validation.

## V2 outcome

A successful V2 allows Atlas to say:

> **This county is behaving differently from what we would expect based on surrounding evidence. Here are the signals, here are the limitations, and here is why it may warrant investigation.**

That is materially different from a dashboard.

---

# 6. V3 — Integrated One Health Surveillance

## Product intent

V3 should represent the long-term evolution of Atlas toward an **Integrated Surveillance Platform**.

The objective is to connect increasingly detailed biological evidence with epidemiologic, environmental, vector, and population context.

## Primary question

> **What does the complete evidence ecosystem suggest about emerging or changing tick-borne disease risk?**

## Potential data domains

V3 could expand into:

- pathogen genomics,
- sequence metadata,
- animal surveillance,
- reservoir-host surveillance,
- laboratory testing signals,
- expanded environmental surveillance,
- wildlife and host-distribution data,
- mobility or exposure proxies,
- restricted public-health datasets where governance permits.

## Knowledge graph

A mature Atlas may benefit from an evidence graph representing relationships among:

```text
Pathogen
Vector
Host
Human disease
Geography
Climate
Habitat
Surveillance observation
Scientific evidence
Public-health intervention
```

A knowledge graph should not exist merely because graph technology is interesting.

Its value would be to help Atlas:

- preserve relationships,
- traverse evidence,
- represent provenance,
- link observations,
- support multi-hop investigation,
- improve explainability.

## Agentic intelligence

Agentic AI may eventually support:

- evidence retrieval,
- surveillance monitoring,
- automated hypothesis generation,
- literature synthesis,
- data-quality investigation,
- explanation generation,
- analyst workflow assistance.

Agents should be subordinate to the surveillance system.

Atlas should **not** become "an AI agent product."

It should remain:

> **A public-health surveillance and decision-intelligence platform that uses agents where they improve epidemiological work.**

## Privacy and governance

V3 will require stronger attention to:

- restricted datasets,
- data-sharing agreements,
- access controls,
- data sovereignty,
- auditability,
- lineage,
- sensitive health information.

## V3 outcome

A successful V3 would provide an integrated One Health intelligence environment in which epidemiologists can move from molecular, vector, environmental, and human surveillance signals to an evidence-backed understanding of emerging risk.

---

# 7. Ten Product and Technical Implications for Atlas

## Implication 1 — Decision intelligence is the product, not visualization

Atlas should not define success as:

> We collected more datasets.

or:

> We built more dashboards.

The product should be judged by whether it shortens the path from:

```text
DATA
→
INTERPRETATION
→
DECISION
```

The platform should increasingly help users identify what deserves attention rather than requiring them to manually inspect every chart.

---

## Implication 2 — ExplainDengue is a useful peer product pattern

Among the platforms described in the paper, ExplainDengue is especially relevant to Atlas.

It combines:

- epidemiology,
- climate,
- environmental information,
- geospatial information,

to identify high-risk locations and support targeted response.

Atlas follows a similar pattern, but with additional vector-specific evidence:

- tick abundance,
- tick distribution,
- pathogen prevalence,
- tick life stage,
- surveillance quality.

Atlas should study disease-specific Situational Awareness Platforms more closely than generic global outbreak-alert products when evaluating competitive and architectural peers.

---

## Implication 3 — Multimodal evidence should be a first-class architectural principle

The paper's platform framework distinguishes among:

- open-text data,
- biological data,
- epidemiologic data,
- geospatial/contextual data.

Atlas should treat these as complementary evidence domains rather than isolated feature areas.

A strong Atlas architecture should support:

```text
Human epidemiology
+
Vector surveillance
+
Pathogen surveillance
+
Environment
+
Population
+
Scientific evidence
```

No single source should be treated as complete ground truth.

---

## Implication 4 — Atlas can eventually span multiple surveillance archetypes

Atlas does not need to remain entirely inside one category.

A mature system may combine:

### Early Warning

Monitor:

- CDC,
- NIH,
- state health departments,
- local health districts,
- scientific literature,
- public advisories.

### Situational Awareness

Determine whether an external signal matters to a particular:

- county,
- state,
- pathogen,
- season,
- population.

### Integrated Surveillance

Combine detailed biological or genomic evidence with broader epidemiologic context.

The long-term workflow becomes:

```text
DETECT
   ↓
CONTEXTUALIZE
   ↓
ANALYZE
   ↓
EXPLAIN
   ↓
RECOMMEND INVESTIGATION
```

---

## Implication 5 — Knowledge graphs and agents belong inside the architecture, not above the product

Knowledge graphs, LLMs, agentic AI, graph neural networks, and predictive models should be viewed as implementation techniques.

They are not the product category.

A useful architectural hierarchy is:

```text
DATA PLATFORM
    ↓
Canonical surveillance models

RELATIONSHIP / PROVENANCE LAYER
    ↓
Knowledge graph where useful

ANALYTICS
    ↓
Statistical + ML models

AI ASSISTANCE
    ↓
Retrieval + synthesis + explanations + agents

ATLAS EXPERIENCE
    ↓
Epidemiologist decision support
```

This keeps the product anchored in the real user problem.

---

## Implication 6 — Surveillance-gap detection should be a core feature

The review explicitly identifies surveillance-gap detection as a useful function of more advanced surveillance platforms.

This aligns with Atlas' emerging capability to identify:

- missing counties,
- stale surveillance,
- sparse sampling,
- missing life-stage coverage,
- missing pathogen testing,
- low sample sizes.

The system should be able to answer:

> **Where do we lack enough evidence to make a confident interpretation?**

This is itself a decision-support output.

---

## Implication 7 — Data availability must never be mistaken for disease burden

One of the paper's strongest warnings is that surveillance systems can unintentionally reflect **where data are easiest to collect** rather than **where disease burden is highest**.

Atlas should therefore represent:

- coverage,
- recency,
- sample size,
- data quality,
- representativeness,
- methodological differences.

A risk map without an evidence-quality layer can be misleading.

Atlas must make the distinction between:

```text
NO SIGNAL DETECTED
```

and:

```text
NOT ENOUGH EVIDENCE TO KNOW
```

visible to the user.

---

## Implication 8 — Provenance is a product capability, not backend metadata

Atlas should not produce unexplained values such as:

```text
risk_score = 0.76
```

A useful output looks more like:

```text
Risk Assessment: Elevated

Supporting evidence:
✓ Increased tick abundance
✓ Elevated B. burgdorferi prevalence
✓ Human incidence above expected baseline
✓ Environmental conditions favorable

Evidence quality: Moderate

Limitations:
• Tick surveillance last sampled 18 months ago
• Only two collection locations
• Reporting methodology changed recently

Primary sources:
• CDC
• State Department of Health
• NOAA
• State tick surveillance program
```

Traceability should be part of the user experience.

---

## Implication 9 — Human-in-the-loop review should be an explicit design principle

The paper emphasizes that AI-enabled surveillance systems do not replace expert judgment.

Atlas should therefore frame analytical outputs as:

- signals,
- evidence,
- hypotheses,
- anomaly candidates,
- investigation priorities.

Avoid language such as:

> Atlas determined that an outbreak will occur.

Prefer:

> Atlas identified an unusual convergence of signals that may warrant investigation.

The product should help experts reason better, not imply that expert interpretation is unnecessary.

---

## Implication 10 — Atlas needs a public-health evaluation framework, not only ML evals

Technical metrics remain important:

- precision,
- recall,
- AUC,
- calibration,
- false-positive rate,
- hallucination rate.

But they are not sufficient.

Atlas should also evaluate:

### Interpretability

Can an epidemiologist understand why the system surfaced a signal?

### Expert agreement

Do domain experts agree that the signal deserves attention?

### Timeliness

Did Atlas identify the pattern earlier than normal workflows?

### Actionability

Did the output change or accelerate investigation or intervention?

### Workflow value

Did Atlas reduce manual analytical work?

### Trust

Do epidemiologists consider the evidence credible and appropriately qualified?

### Governance performance

Are restricted data, lineage, provenance, and access handled correctly?

### Public-health utility

Does the system improve surveillance, prioritization, or response?

These should eventually become first-class product KPIs.

---

# 8. Product Principles

The following principles should guide the design of Atlas.

## Evidence before prediction

Atlas should prefer strong evidence and transparent reasoning over technically impressive but poorly understood predictions.

## Explain every important output

Users should be able to understand:

- where the number came from,
- what contributed to it,
- what its limitations are,
- how confident Atlas is.

## Preserve uncertainty

Missingness, sparse evidence, and methodological incompatibility should be represented explicitly.

## Design for investigation

Atlas should help epidemiologists discover where to look next.

## Optimize for actionability

A useful output should connect naturally to a public-health question or next step.

## Keep experts in control

Atlas should augment judgment rather than attempt to replace it.

## Integrate progressively

The architecture should support growth from situational awareness toward integrated surveillance without requiring every future capability in V1.

## Prefer modularity

The paper argues that surveillance ecosystems benefit from modular architectures.

Atlas should be able to integrate new:

- data sources,
- analytical models,
- agents,
- evidence types,
- pathogen modules,

without redesigning the entire system.

---

# 9. Competitive and Peer Group

Atlas should not primarily compare itself against ordinary BI dashboards.

Its more useful peer group is:

## AI-enabled infectious-disease Situational Awareness Platforms

Examples:

- ExplainDengue
- AESOP
- PANDEM-2
- MpoxMirror

## Integrated Surveillance Platforms

Longer-term architectural peers include:

- PathGen
- Sentinel
- GeoSeeq
- Ginkgo Horizon
- Global Pathogen Analysis Platform
- STAgora

## Early Warning Networks

These are adjacent rather than direct peers, but relevant for future signal-ingestion capabilities:

- WHO EIOS
- HealthMap
- EPIWATCH
- BlueDot
- BEACON

This framing is important because it establishes the category Atlas is aiming to participate in:

> **AI-enabled infectious-disease surveillance infrastructure designed to support public-health decision making.**

---

# 10. North Star

Atlas should mature from:

> **A place to view Lyme and tick-borne disease data**

to:

> **A system that identifies what matters, explains why it matters, communicates uncertainty, and helps epidemiologists decide what deserves investigation.**

The long-term product vision is:

> **From fragmented surveillance data to timely, interpretable, evidence-backed public-health action.**

That is the standard against which future Atlas capabilities should be evaluated.

---

# 11. Summary of Release Direction

| Release | Platform Class | Primary Goal | Core Question |
|---|---|---|---|
| **V1** | Situational Awareness | Build a trustworthy integrated surveillance picture | What is happening, where, and what evidence supports it? |
| **V2** | Decision Intelligence | Identify unusual patterns and investigation candidates | What is unusual, why, and should I investigate it? |
| **V3** | Integrated One Health Surveillance | Connect biological, vector, epidemiologic, environmental, and contextual intelligence | What does the full evidence ecosystem suggest about emerging risk? |

The evolution is intentionally incremental:

```text
V1
Integrated evidence
      ↓
V2
Interpreted evidence
      ↓
V3
Integrated surveillance intelligence
```

The goal is not to maximize AI complexity.

The goal is to maximize **public-health decision value**.
