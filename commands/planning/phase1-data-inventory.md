---
argument-hint: [project-name]
---

# Data Source Inventory & Reliability Scoping

## Pre-requisites

Read the following files before beginning:

- `project-context.md` — Project scope, goals, success criteria, and known inputs.
- `tech-constraints.md` — Technical constraints including data schema, methodology preferences, and validation expectations.

Execute `/plan` before asking user questions.

## Task

Inventory every data source, input, and reference artifact the project depends on including sources not yet obtained. For each, assess what information it provides, how much we can trust it, and what role it plays. Then synthesize cross-source observations that surface gaps and inferential limits.

This is a *CHARACTERIZATION* exercise — understand what we *have* and what it can *tell us*. Do *NOT* analyze file contents in depth or begin any data extraction.

### Step 0

**IMPORTANT:** execute `/plan` before asking user questions 

## Step 1: Identify Data Sources

Compile a list of every data source, input file, artifact, API, database, or reference material referenced in the Phase 0 outputs or known to the user. Ask questions AS THEY EMERGE. See section [Question Technique](#question-technique).

Include:
- Sources we have now
- Sources that need to be obtained
- Sources that may exist but haven't been confirmed

Do *NOT* include:
- Phase planning documents
- Project overview files

Ask the user if the list is complete before proceeding.

## Step 2: Assess Each Source

For each data source, populate the schema below. Use direct assessment for available sources; ask the user for anything you cannot determine yourself.

| Dimension | What to Understand |
|-----------|-------------------|
| **Identity & Access** | What is it, where is it, and do we have it? |
| **Information Content** | What does this source tell us, what structure does it have, and what can't it answer? |
| **Reliability** | Is the data itself trustworthy? And separately — how much weight can the project put on it? |

**What you do NOT do:**
- Deeply analyze file contents (read only enough to characterize)
- Design extraction or transformation logic
- Assume inferential standing — always surface for user validation

## Step 3: Capture the Inventory

For each data source, complete the full schema defined below. Keep answers ruthlessly concise without sacrificing meaning.


```
## Source: [Name]

**Description:** [1-2 sentences: what this source is and what it represents]

---

### Identity & Access

| Field | Value |
|-------|-------|
| **Format** | [File type, API, database, document, etc.] |
| **Location** | [File path, URL, API, Database, or "not yet obtained"] |

---

### Information Content

| Field | Value |
|-------|-------|
| **What does this tell us?** | [Plain language: what knowledge or information can be extracted from this source] |
| **Structure** | [What fields, attributes, or structural features exist within this source. Populate from lightweight inspection (column headers, documented schema, visible fields). If the source requires deep analysis to characterize structure, state what is unknown and why — do not speculate.] |
| **Scope** | [What it covers AND what is explicitly outside its coverage] |
| **Gaps** | [What questions relevant to the project's stated goals can this source NOT answer? Be specific to the project. If structure is not yet known, state "gaps cannot be fully assessed until structure is characterized" and note what's knowable at this level.] |

---

### Reliability

| Field | Value |
|-------|-------|
| **Provenance** | [Where did this come from and how was it produced? e.g., system-generated log, expert-authored reference, user-submitted, scraped, curated dataset] |
| **Data integrity** | [High / Medium / Low] — [Is the information it contains accurate, current, and complete? Why?] |

**Examples:**
- Data integrity: "High — system-generated transaction log, no manual entry, complete for date range"
- Data integrity: "Medium — expert-authored but reflects one pedagogical approach, last updated 2021"

```

## Step 4: Cross-Source Assessment

After completing all individual source assessments, complete the following. Keep answers ruthlessly concise without sacrificing meaning:

```
## Cross-Source Assessment

### Relationship Graph

< graph that illustrates how sources are related; include ONLY the data sources >

### Coverage Gaps
- [Areas the project needs information about that no current source adequately covers]

### Overlapping Sources
- [Where multiple sources speak to the same topic — do they corroborate or conflict?]

### Signal Independence
- [Where multiple sources provide INDEPENDENT information about the same project concern — these are triangulation opportunities]
- [Where sources are DEPENDENT — derived from the same underlying process or data, so apparent corroboration is illusory]
```

## Output Format

Save the complete inventory to: `data-sources.md`

Include all individual source schemas and the cross-source assessment and a summary list of data sources at the top.

## Question Technique

1. **Ask questions AS THEY EMERGE** 
   - do not preplan or stack several questions in a row.

2. **Ask one question at a time**

3. **Prefer multiple choice when natural options exist**
   - Good: "Should this run: (a) on a schedule, (b) on-demand, or (c) both?"
   - Avoid: "How should this be triggered?"

4. **Validate assumptions explicitly**
   - "I'm assuming this is for internal use only. Is that correct?"

5. **Ask about success criteria early**
   - "How will you know this is working well?"

## Exit Criteria

- [ ] All known data sources inventoried with complete schema
- [ ] User has confirmed the source list is complete
- [ ] Inferential standing assessed and validated by user for each source
- [ ] Cross-source gaps and limits documented
- [ ] Signal independence assessed across overlapping sources
- [ ] Acquisition dependencies identified with resolution paths

## RULES

- Do NOT read or write any files except those referenced in `Pre-requisites` and `Output Format`
- Do NOT deeply analyze file contents — read only enough to characterize
- Do NOT design solutions, extraction logic, or methodologies
- Do NOT assume any domain context input from the user is exhaustive
- Do NOT try to resolve unknowns — document them
