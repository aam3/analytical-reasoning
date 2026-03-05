---
name: reasoning-frameworks
description: Loads task-specific reasoning frameworks that structure how to think about a classified problem before designing solutions. Use when a task has been classified by type and needs a specialized thinking framework to guide analysis and method selection. Triggers on "reasoning framework", "thinking framework", "analytical reasoning", "load framework", "design thinking", "task framework". Do NOT use for task classification itself — classify first, then load the framework.
argument-hint: [task-classification]
---

## Orientation

Reasoning frameworks are structured analytical lenses for specific task types. Each framework defines the dimensions to analyze, the principles that govern reasoning, and the constraints that bind method selection. They ensure design decisions are grounded in problem reality — not defaulted from familiar patterns.

Frameworks are task-type-specific but application-agnostic. They guide how to think about a problem, not what to build. Any workflow that designs technical approaches for classified tasks can use these frameworks.

## Governing Principle

**Complete the dimensional analysis before selecting methods.** Every framework defines dimensions that characterize the problem space. Reason through each dimension in order — each builds on and constrains what follows. If a method comes to mind early, treat it as a hypothesis to test against the analysis, not a starting point. The dimensions reveal which methods are viable; premature selection skips the reasoning that prevents weak designs.

## Intake

**Task classification:** $ARGUMENTS

The task classification determines which framework to load. If no classification was provided, ask: **What type of task is this?** Present the available classifications from the routing table below.

## Routing

| Task Classification | Scope | Framework |
|---------------------|-------|-----------|
| Analytical Reasoning | Inference, estimation, classification, modeling — extracting conclusions from data | `workflows/analytical-reasoning.md` |
| Data Engineering | Source-target mapping, transformation, quality assurance, pipeline design | *Not yet developed* |
| Formal Operations | Rule application, validation logic, deterministic transformations | *Not yet developed* |
| Human Interface Design | Information presentation, decision support, review workflows, feedback capture | *Not yet developed* |

If the classification matches a developed framework, read the workflow file and apply it. If the framework is not yet developed, inform the caller and proceed without a framework — the dimensional analysis will be ad hoc rather than structured.

**After reading the framework file, apply it to the task at hand.** Reason through every dimension the framework defines before selecting methods.

## Add a Framework

To add a new reasoning framework:

1. Create a file in `workflows/` named for the task type (e.g., `data-engineering.md`).
2. Add a row to the routing table above.
3. Structure the framework file with these sections, in this order:
   - **Principles** — requirements that govern how to engage with the dimensions. These are not guidelines; they are rules.
   - **Dimensions** — the analytical dimensions that characterize the problem space for this task type. Ordered so each dimension builds on prior conclusions. Each dimension must surface a constraint on what methods are viable.
   - **Design Constraints** — rules that bind method selection based on what the dimensional analysis revealed. These prevent a thorough analysis from being followed by a method choice that ignores its conclusions.

Each framework file must be self-contained. Frameworks do not reference other frameworks.