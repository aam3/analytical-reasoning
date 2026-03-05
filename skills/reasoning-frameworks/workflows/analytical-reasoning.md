# Analytical Reasoning Framework

Reasoning framework for tasks where the core challenge is drawing conclusions from data: inference, estimation, classification, pattern detection, causal identification, and similar problems where a defined target must be reached from available signal.

Characterize the problem across the dimensions below, map the solution space, then design within it. The framework steers reasoning — it does not prescribe methods or dictate sequence.

## Prerequisites

- A defined analytical task with an identifiable target output
- Access to or knowledge of the data sources the analysis will draw from
- Understanding of who will consume the output and how

---

## Governing Principles

These govern how to engage with every section below. They are not steps — they are a mode of thinking that stays active throughout.

**Domain grounding.** Assess data by reasoning about what process generated it. "What produced these values" determines what they can and cannot reveal. This is the primary tool for signal assessment and assumption evaluation.

**Problem-first.** Complete the dimensional analysis before selecting methods. If a method comes to mind early, treat it as a hypothesis to test against the analysis — not a starting point.

**Honest uncertainty.** Unknowns and sensitivities are design inputs that shape methodology. Do not minimize them.

**Trade-offs are commitments.** Every analytical design accepts weaknesses to achieve strengths. Design quality is measured by whether it accepts the *right* weaknesses for the problem — not by how few weaknesses it has. A deliberate cost is not a flaw.

---

## Characterize the Problem

Each of the six dimensions below surfaces a property that constrains what methods are viable. The ordering matters — each builds on prior conclusions — but later dimensions can force reconsideration of earlier ones. When this happens, revise. A dimensional analysis that loops is stronger than one that doesn't.

### 1. Define the Inferential Target

Refine the stated purpose into a precise analytical target.

| Specify | What to capture |
|---------|-----------------|
| Unit of analysis | What each observation or judgment is about |
| Output type | Point estimate, distribution, classification, ranking, score, structure — what form the answer takes |
| Required granularity | Level of precision or specificity the project requires |

The operationalization must capture what the project actually needs to learn — not a convenient proxy. "Identify relevant items" and "estimate probability each item satisfies condition X, thresholded at 0.8" are different targets that produce fundamentally different designs. This anchors everything downstream: every subsequent dimension is assessed relative to it.

### 2. Assess Decision Context and Error Asymmetry

Translate the downstream consumer's needs into method constraints.

Errors don't just happen at the output — they propagate through the consumer's decision process. A false positive that triggers an expensive manual review has a different cost structure than a false positive that gets silently embedded in a downstream system. Assess error costs in terms of what actually happens when each type of error occurs, not as abstract categories.

| Specify | What to capture |
|---------|-----------------|
| Consumer and decision | Who uses the output and what they decide based on it |
| Error cost structure | Which failures are catastrophic vs. tolerable — the asymmetry between error directions |
| Sensitivity tolerances | How much error the consumer can absorb before the output stops being useful |

### 3. Characterize Available Signal

Assess what signal the available data actually carries *for the inferential target specifically.*

For each data source, trace the generating process: what produced these values, what variation is meaningful vs. artifactual, what information is preserved vs. lost at each transformation step. The gap between what the data carries and what the target requires defines the inferential distance.

| Assess | What to look for |
|--------|------------------|
| **Directness** | Direct measure of the target, or proxy? How many inferential steps from raw data to conclusion? |
| **Strength** | Signal-to-noise ratio for this specific inference. Degradation under realistic data quality — not idealized conditions |
| **Density** | How much evidence does each observation carry? Sparse evidence per observation demands more aggregation |
| **Triangulation** | Which independent sources bear on this target? Where can they corroborate — and where does each stand alone? |

Data that looks statistically rich may be informationally thin if the generating process doesn't capture what the target requires. Most weak designs fail here — they assume stronger or more direct signal than exists.

### 4. Map the Information Landscape

What is known, what is unknown, and how sensitive is the inferential target to each unknown.

| Category | What it contains |
|----------|------------------|
| **Knowns** | Established facts, constraints, domain rules — the firm ground the design can build on |
| **Unknowns** | Gaps between available information and what a methodology would need. Classify each: *empirical* (need upstream execution), *conversational* (need user input), *exploratory* (need to build and learn) |
| **Sensitivity** | Per gap: if the unknown resolves differently than expected, does the methodology space shift fundamentally or adjust incrementally? |

High-sensitivity gaps are structural constraints — a gap that would force fundamental redesign if resolved unexpectedly is more important than one that would require parameter adjustment.

Assumptions arise at design time as responses to these gaps. The gaps themselves are pre-design; they define what any methodology will need to navigate.

### 5. Identify the Binding Constraint

The single factor that most limits achievable output quality, regardless of method sophistication.

Usually emerges from signal characterization and information landscape analysis. Common forms: signal weakness, absent ground truth, sample size, unvalidatable quality dimensions, computational budget, construct ambiguity.

This is the ceiling. Identify it explicitly — it governs where effort should concentrate and where additional sophistication stops helping.

### 6. Assess Validatability

What aspects of output quality can actually be verified — and what cannot.

| Assess | What to capture |
|--------|-----------------|
| Critical failure mode detectability | Can the worst errors (from Dimension 2) be identified after they occur? |
| Confidence verifiability | Can stated confidence levels be checked against actual reliability? |
| Unverifiable quality dimensions | What aspects of quality cannot be assessed even with available ground truth? |

Distinguish between what is fully verifiable (automated checks), partially verifiable (human review, sampling), and unverifiable (no available ground truth or reference). This is a property of the problem — what to do about it is addressed in the solution space.

---

## Map the Solution Space

The dimensions characterize the problem individually. This section maps how they compose — how their conclusions interact to define what a viable methodology must look like.

### Determine the Signal-Target Relationship

*What does the methodology need to do to the available signal to produce the target?*

Dimensions 1 and 3 together determine the character of the methodological work. The nature of this work — extraction, classification, construction, disentanglement, aggregation, estimation, causal identification — is determined by the specific relationship between what the signal carries and what the target requires.

This is not method selection. It identifies what kind of work any viable method must perform. Two problems can share a target type (e.g., both classification) but require fundamentally different work because their signal-target relationships differ.

### Trace Dimensional Constraints

*Where is that work constrained?*

The remaining dimensions each narrow the viable solution space for the methodological work identified above:

**Binding constraint** (Dim 5) — Caps achievable quality at specific points in the work. Sophistication beyond the ceiling at those points adds complexity without improving outcomes.

**Information landscape** (Dim 4) — Each gap is a point where the methodology must assume, infer, or defer. High-sensitivity gaps are structural constraints — the design should minimize dependence on bridging them, not just acknowledge them.

**Error asymmetry** (Dim 2) — Forces directional bias at points in the work that touch catastrophic failure modes. Other parts of the work have more freedom.

**Validatability** (Dim 6) — Eliminates or deprioritizes approaches whose critical outputs cannot be verified. Where outputs can't be checked, the methodology must prevent errors structurally rather than detect them afterward.

Where these effects concentrate on the same part of the work, trade-offs become unavoidable and fragility will live if not addressed structurally.

### Derive Approaches

The solution space defines what the methodology must do and where it's constrained. Approaches are structurally different ways to organize that work.

| Principle | Rationale |
|-----------|-----------|
| **Genuine alternatives navigate the constraints differently** | An approach that moves the binding constraint's impact from one part of the work to another is a genuine alternative. Two methods that handle the constraints identically but differ in technique are not. |
| **Each approach implies a different trade-off profile** | Because different approaches place fragility, constraint pressure, and effort in different locations, each one accepts different costs. The choice between approaches is a choice between trade-off profiles. |
| **Evaluate approaches against convergence points** | The convergence points identified in the dimensional constraints are where the design is most constrained. An approach's viability is primarily determined by how it addresses these points — not by its general theoretical merit. |

---

## Design Governance

Qualities of a well-constructed methodology. These are independent of the specific problem — they become actionable within the solution space but are not derived from it. They are often in tension with each other. Navigating that tension well is what distinguishes a strong methodology from a merely viable one.

**Parsimony.** Default to the simplest viable method. Every added component — step, layer, mechanism — introduces failure modes, opacity, and validation burden. Complexity must justify itself specifically: what does it buy against the binding constraint and signal reality that a simpler alternative does not?

**Graceful degradation.** Design for how the methodology behaves when conditions deviate from expectations. The target: errors become detectable, not silent. Outputs lose precision or confidence — not correctness. The methodology fails loudly, never confidently-and-wrong.

**Calibration.** Confidence claims must be grounded in what the methodology can actually support. Output precision must match actual evidence strength. A method that produces accurate results overall while systematically overstating certainty on its errors is more dangerous than one that honestly reports wide uncertainty.

**Structural resilience.** When the solution space reveals a fragile point, the first response is to restructure the core methodology so the fragile point bears less load. Adding a validation layer to catch failures after the fact treats the symptom, not the cause. Additive complexity is a signal that the design committed to structure too early.

**Verifiability by construction.** Design the methodology to be checkable — create intermediate outputs that can be inspected, structure inference so assumptions can be tested, build in cross-checks. Validatability (Dimension 6) identifies the ceiling on what's verifiable. This principle says to design toward that ceiling, not settle below it.

---

## Success Criteria

A completed analytical reasoning exercise satisfies these conditions:

- The inferential target is operationalized precisely enough that two analysts would agree on what counts as achieving it
- Every dimension contains specific conclusions about this problem, not generic observations
- The binding constraint is identified and the design concentrates effort at that ceiling
- The solution space traces how dimensional conclusions interact — not a restatement of individual dimensions
- Approaches are derived from the constraint structure, each with a distinct trade-off profile
- The methodology satisfies the design governance qualities or explicitly documents where and why it accepts violations
- Unverifiable quality dimensions are identified and addressed structurally
