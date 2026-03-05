---
argument-hint: [project-name]
---

# Scoping and Decomposition

## Pre-requisites

Read the following files before beginning:

- `project-context.md` — Project scope, goals, success criteria, and high-level constraints.
- `tech-constraints.md` — Methodology preferences, infrastructure decisions, data schema, resource constraints, and validation expectations.
- `domain-context.md` — Domain rules, concepts, and background knowledge. 
- `data-sources.md` — Data source inventory with structure, reliability, gaps, and cross-source relationships.

## Task

Break the project into major functional components. This is a *STRUCTURAL* exercise — identify *WHAT* pieces exist and *HOW* data flows between them. Do *NOT* determine technologies, architectures, or implementation approaches.

## Step 1: Identify Components

Break the project into major functional components. Ask:
- What are the distinct functional areas?
- What could be implemented independently? (e.g., data extraction, analysis, API layer)

## Step 2: Map Each Component

Map out the problem space of each component and the connection points between them. 

Address the following:
1. **Inputs:** what inputs are needed for this component and are they available? Draw on upstream component outputs and the data source inventory.
2. **Outputs:** what are the target outputs? What needs to be true for each and how will we know?
3. **Downstream context:** what decisions do downstream consumers make with this output? What errors are costly? How tolerant are consumers of imprecision or gaps?
4. **Constraints:** what known requirements apply to this component? Draw on technical constraints and domain rules.
5. **Success Criteria:** what output qualities are we aiming to optimize? These are directional — maximize or minimize — not binary pass/fail.
6. **Validation Criteria:** what must be true for this component to be considered working? These are binary — the output either satisfies them or doesn't. Draw on validation expectations from technical constraints.
7. **Dependencies**: what unknown dependencies are there that will impact implementation strategy? What do we not yet know, and why does it matter?
8. **Domain Context:** what domain knowledge is relevant for accomplishing this task?

**What you do NOT do:**
- Choose algorithms or methodologies
- Make design or architecture decisions
- Resolve unknowns — document them with a resolution path
- Assume what upstream execution will produce


## Step 3: Capture the Decomposition

For each component, complete the full schema defined below.

```
## Component: [Name]

**Purpose:** [2-3 sentences: what this component does and why it exists]

---

### Inputs

| Input | Source | Type | Available |
|-------|--------|------|-----------|
| [Data/artifact needed] | [Component name / Raw data / User / TBD] | [Data/Artifact/Domain] | [Y/N/Partial] |

---

### Outputs

| Output | Contract |
|--------|----------|
| [Data/artifact produced] | [What MUST be true about it — be specific about structure, not vague] |

---

### Downstream Context

| Field | Value |
|-------|-------|
| **Consumer(s)** | [Which component(s) or end-user consumes this output] |
| **Decision supported** | [What decision does the consumer make with this output?] |
| **Error cost** | [Which types of errors are most costly for the consumer? e.g., false positives vs. false negatives, miscalibrated confidence, missing records] |
| **Sensitivity** | [How tolerant is the consumer of imprecision, noise, or missing values? What slack exists beyond the output contract?] |

---

### Success Criteria

Directional optimization targets — what output qualities to maximize. NOT binary pass/fail (that's validation).

| Criterion | Measures | Design Implication |
|-----------|----------|-------------------|
| [What quality to maximize or minimize] | [How we'd know — even if only assessable post-execution] | [How this shapes design choices] |

---

### Validation Criteria

Binary requirements — what must be true for this component to be considered working.

| Criterion | Verification |
|-----------|-------------|
| [What must be true about the output] | [How we check it — ground truth source, comparison method, or "no ground truth available: needs X"] |

---

### Constraints

- [Hard boundaries from technical constraints, domain rules, or data source limitations]

---

### Dependencies

| Unknown | Why It Matters | Resolution Path | Blocks |
|----------------|----------------|-----------------|--------|
| [Specific information gap] | [How it affects planning or implementation] | **Upstream Execution**: [Component that must run first] **OR** **Conversational**: [Ask user about X] **OR** **Exploratory**: [Build and learn] | [What decisions or planning this blocks] |

Note: Incomplete Phase 1 fields (e.g., source structure or gaps marked as not yet assessable) should surface here as dependencies with resolution paths. These are expected — they become depth limits during design.

**Examples:**
- "Actual data schema and field names" | "Can't design transformation logic without knowing what fields exist" | **Upstream Execution**: Data Extraction | Detailed planning of data preparation
- "Swim instruction progression rules" | "Affects how skill relationships are modeled" | **Conversational**: Ask user for domain expertise | Inference approach design
- "Performance characteristics under load" | "Affects caching and architecture decisions" | **Exploratory**: Needs profiling | Optimization decisions

---

### Domain Context Needed

- [Domain knowledge that will be needed during technical planning]
```


## Step 4: Classify Components

Classify each component by task type using the task taxonomy. This classification determines which reasoning framework will be loaded when designing the technical approach for each component in later phases. Accurate classification here is critical — the wrong framework produces the wrong kind of thinking.

For each component, ask:
- Could different reasonable analysts produce different valid outputs from the same input? (Yes → Analytical Reasoning, No → Data Engineering or Formal Operations)
- Is correctness determined by structural schema conformance or by interpretive validity?
- Are the transformation/processing rules fully specified before examining data values, or must they be discovered or judged?
- Does the component produce new analytical conclusions, or does it present existing conclusions for human consumption?

Assign one or more task types from:
- **Data Engineering** — moving, reshaping, storing data. Correctness is structural.
- **Analytical Reasoning** — interpreting data to draw conclusions. Correctness is about warranted inference.
- **Formal Operations** — applying defined rules to produce provably correct outputs. Correctness is logical.
- **Human Interface Design** — translating outputs for human consumption and decision-making. Correctness is usability.

If a component requires multiple types, flag it as **Hybrid** and note which types are present. Hybrid components are candidates for further decomposition in later phases — each sub-task will need its own reasoning framework.

**What you do NOT do:**
- Load or apply the reasoning frameworks yet — that happens in the technical approach phase
- Decompose hybrid components now — flag them for decomposition later
- Let classification influence the component's scope or boundaries — classification describes the component, it does not reshape it

Append the classification to each component schema:

```
### Task Classification

| Classification | Rationale |
|---------------|-----------|
| [Task type(s)] | [1-2 sentences: why this classification, referencing the discriminating signals] |
```

After classifying all components, add a summary table to the end of the decomposition:

```
## Task Classification Summary

| Component | Task Type(s) | Hybrid? |
|-----------|-------------|---------|
| [Name] | [Type(s)] | [Y/N] |
```


## Step 5: Prioritize and Sequence

After completing all component schemas, determine design prioritization. "DESIGN" = strategy/methodology, "DESIGN" ≠ implementation. Focus on prioritization in terms of *planning*, not execution.

For each component, ask:
- Is this core to the value proposition or supporting infrastructure?
- What is the risk/complexity? (harder problems may need earlier design attention)
- Are there missing input contracts? (unknown input contracts may require blockers to be prioritized).)


```
## Design Priority

### Recommended Sequence

1. **[Component Name]** — [Why first: core value? complexity? blocks or enables others?]
2. **[Component Name]** — [Rationale]
3. ...

### Core vs. Supporting

| Type | Components |
|------|------------|
| **Core** | [Components central to value proposition] |
| **Supporting** | [Components that enable core but aren't the "meat"] |

### Assumptions

- [Assumptions made during decomposition that need validation]
```

## Output

Save the complete decomposition to: `component-decomposition.md`

Include all component schemas, task classifications, and the design order.

## Exit Criteria

- [ ] All components have complete schema
- [ ] Dependencies documented with resolution paths
- [ ] Validation criteria defined for each component
- [ ] Downstream context captured for each component
- [ ] All components classified by task type
- [ ] Hybrid components flagged for later decomposition
- [ ] User has confirmed decomposition is complete
- [ ] Prioritization determined with rationale

## RULES

- Do NOT write any code
- Do NOT make design or architecture decisions
- Do NOT try to resolve unknowns — document them with their resolution path
- Do NOT assume what data looks like before extraction
- Do NOT load or apply reasoning frameworks — classification only
- Do focus on making dependencies EXPLICIT and ACTIONABLE
