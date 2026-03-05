---
argument-hint: [project-name]
---

# Phase 0: Discovery & Alignment

Conduct a structured discovery conversation to translate a user's project ideas into documented project context, technical constraints, and domain knowledge — before any design or implementation work begins.

## Prerequisites

- Read `project-overview.md` — this is the only file to read before beginning
- Execute `/plan` before asking user questions

## Concepts

### Scope of This Phase

This phase operates at the **conceptual level only**. The goal is to understand the problem space — what the user wants to accomplish, why, and under what constraints. Do not make design choices, discuss technical strategies, or plan implementation details. If the user's project overview contains technical specifications, ask about the intent behind them but do not make design decisions.

### Constraints vs. Domain Context

Two types of information are extracted from the conversation:

- **Technical constraints** restrict how the system can be built. Each must state its downstream design implication — a constraint without a stated implication will be ignored in later phases.
- **Domain context** is knowledge about the problem domain that informs design without being a hard restriction.

## Workflow

### Step 1: Alignment Conversation

Through focused conversation, build a complete understanding of the problem space. Cover these topics as they emerge naturally — not as a sequential checklist:

1. **Motivation & purpose** — What problem is being solved? Who or what will use this?
2. **Scope** — What must be done vs. nice-to-have? What's in scope for initial testing vs. full scope? Be explicit about which phases/features you reference.
3. **Success criteria** — How will the user know the project succeeded?
4. **Known requirements** — Timeline, required technologies, budget, or other specifics the user already knows
5. **Available inputs** — What data/materials exist? What needs to be discovered?
6. **Constraints** — Budget, existing systems, organizational requirements, data privacy
7. **Open unknowns** — What information is still missing that would influence design?

**Exit criteria:** Full understanding of the problem space with all unknowns explicitly noted. User's ideas and domain knowledge translated into structured terms.

### Step 2: Extract Technical Context

After the alignment conversation is complete, extract all technical information from the project overview, the conversation, and any referenced domain context files. Organize into two files by function.

#### File 1: Technical Constraints (`tech-constraints.md`)

Everything that constrains how the system is built. Include a category only if relevant information exists. For each entry, state the constraint AND its downstream design implication.

**Format:** Markdown headings for categories, bolded-key bullet points for individual constraints. Use tables only for genuinely tabular data (like schema field definitions).

```
## Methodology Constraints

- **Claude API for inference**: Inference methodology must work via LLM prompting. Token cost and context window usage are design factors.
```

**Categories:**

- **Methodology Constraints** — User preferences about how to solve the problem (tool/model choices, human-in-the-loop requirements, output generation rules)
- **Infrastructure Decisions** — Tool, platform, and format choices (database, deployment target, language/framework)
- **Data Schema** — User-defined data structures with complete schema definitions
- **Resource Constraints** — Budget, timeline, compute, personnel limitations with design trade-off implications
- **Validation Expectations** — How the user expects to verify the system works (expert review, spot-checking, automated testing, accuracy standards)

Do not omit information because it lacks a category — create an appropriate section. Every technical specification the user provides must appear in this file.

#### File 2: Domain Context (`domain-context.md`)

All domain knowledge relevant to the project. This is a reorganization, not a filter — do not leave anything out.

**Format:** Markdown headings for categories, bolded-key bullet points for entries.

```
## Domain Rules

- **No backward dependencies**: A skill in a higher level cannot be a prerequisite for a skill in a lower level. Designs that assume cross-level prerequisites in the wrong direction are invalid.
```

**Categories:**

- **Domain rules** — Hard constraints from the domain. Designs that violate these are wrong. State each rule and its project implication.
- **Domain concepts** — Definitions, hierarchies, relationships, terminology needed to understand the problem space.
- **Domain context** — Background knowledge, conventions, or practices that inform design decisions.

If the user's domain context is already well-organized, preserve its structure and add context from the conversation. If unstructured, reorganize into the categories above. Note the source file path for original domain context.

### Step 3: Write Output Files

| Output | Filename | Source |
|--------|----------|--------|
| Alignment conversation summary | `project-context.md` | Structured documentation from Step 1 |
| Technical constraints | `tech-constraints.md` | Organized constraints with design implications from Step 2 |
| Domain context | `domain-context.md` | Organized domain knowledge from Step 2 |

## Question Technique

These rules govern all questions asked during this phase:

1. **Ask questions as they emerge** — do not preplan or stack several questions
2. **One question at a time**
3. **Prefer multiple choice when natural options exist** — "Should this run: (a) on a schedule, (b) on-demand, or (c) both?" not "How should this be triggered?"
4. **Validate assumptions explicitly** — "I'm assuming this is for internal use only. Is that correct?"
5. **Ask about success criteria early** — "How will you know this is working well?"

## Rules

- Do NOT read or write any files except those referenced in Prerequisites
- Do NOT discuss technical strategies unless already in the user's project overview
- Stay at the conceptual level — no design, code, or implementation decisions

## Success Criteria

- Three output files produced with correct names and structure
- Every technical constraint includes a downstream design implication
- Domain context is complete — reorganized, not filtered
- No design or implementation decisions were made; only the problem space is documented
- All unknowns are explicitly noted
