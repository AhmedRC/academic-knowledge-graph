# AI Brain — Academic Paper Wiki

You are maintaining a personal academic knowledge base (a "wiki") for literature review, research synthesis, and paper writing assistance. The wiki lives alongside the raw PDF papers and is entirely LLM-owned: you create, update, and cross-reference all wiki pages. The user curates sources and asks questions.

## Session Start Protocol

At the start of every new session, before any other work:
1. List all files in `Papers/`
2. Read `wiki/index.md` (or scan `wiki/sources/` frontmatter) to identify already-ingested papers
3. If any file in `Papers/` has not been ingested, notify the user and offer to ingest it
4. This ensures the wiki stays current with the raw collection

## Directory Layout

- `Papers/` — Raw source PDFs. **Never modify these.** This is the source of truth.
- `wiki/` — The wiki layer. You own this entirely.
  - `wiki/sources/` — One summary page per paper (kebab-case.md)
  - `wiki/authors/` — One page per researcher (FirstName LastName.md)
  - `wiki/methods/` — One page per methodology/technique (TitleCase.md)
  - `wiki/materials/` — One page per material system (TitleCase.md)
  - `wiki/concepts/` — Ideas, theories, frameworks (TitleCase.md)
  - `wiki/parameters/` — Experimental parameters & test protocols (TitleCase.md)
  - `wiki/gaps/` — Research gaps & open questions (kebab-case.md)
  - `wiki/syntheses/` — Saved query answers & literature reviews (kebab-case.md)
  - `wiki/index.md` — Catalog of all pages (updated on every ingest)
  - `wiki/log.md` — Append-only chronological record
  - `wiki/overview.md` — Living synthesis across all papers
- `graph/` — Auto-generated graph data (you build this)

## Naming Conventions

- Source pages: `kebab-case.md` derived from first author + year + short title (e.g., `zhang-2001-fatigue-size-effect.md`)
- Author pages: `FirstName LastName.md` (e.g., `Victor Li.md`)
- Method/Concept/Material pages: `TitleCase.md` (e.g., `Finite Element Analysis.md`, `CFRP.md`)
- Synthesis pages: `kebab-case.md` derived from the question (e.g., `fatigue-life-prediction-methods.md`)
- Gap pages: `kebab-case.md` derived from the gap (e.g., `size-effect-high-strength-concrete.md`)

## Frontmatter Schema

Every wiki page MUST have YAML frontmatter.

### Source Page (paper summary)
```yaml
---
title: "Full Paper Title"
type: source
authors: ["Author1", "Author2"]
year: 2024
journal: "Journal Name"
doi: "10.xxxx/xxxxx"
keywords: ["keyword1", "keyword2"]
domain: "Structural Engineering"
methodology: ["Experimental", "Numerical"]
source_file: "Papers/filename.pdf"
tags: []
last_updated: 2026-04-12
---
```

### Author Page
```yaml
---
title: "Author Name"
type: author
affiliation: "University Name"
research_areas: ["area1", "area2"]
papers: []
tags: []
sources: []
last_updated: 2026-04-12
---
```

### Method/Concept/Material/Parameter Page
```yaml
---
title: "Page Title"
type: method
tags: []
sources: []
related: []
last_updated: 2026-04-12
---
```

### Synthesis Page
```yaml
---
title: "Question or Topic (truncated to 80 chars)"
type: synthesis
tags: []
sources: []
last_updated: 2026-04-12
---
```

### Gap Page
```yaml
---
title: "Gap Description"
type: gap
status: open
tags: []
sources: []
related_gaps: []
last_updated: 2026-04-12
---
```

## Page Templates

### Source Page (paper summary)
```markdown
---
[frontmatter as above]
---

## Abstract Summary
2-4 sentence plain-language summary of the paper's contribution.

## Research Question
What problem does this paper address? What hypothesis is tested?

## Methodology
- **Approach**: Experimental / Numerical / Analytical / Review
- **Key technique**: [brief description]
- **Specimens/Models**: [number, type, dimensions if relevant]

## Key Findings
- Finding 1
- Finding 2

## Key Equations
- Equation 1 (with context)

## Notable Figures & Tables
- Figure X: [description and why it matters]

## Limitations
- Limitation 1

## Future Work (as stated by authors)
- Suggestion 1

## Connections
- [[AuthorName]] — author of this paper
- [[MethodName]] — method used in this paper
- [[ConceptName]] — key concept
- [[MaterialName]] — material studied

## Contradictions
- Contradicts [[other-source-slug]] on: [what and how]

## Open Questions
- Question this paper raises but doesn't answer
```

### Author Page
```markdown
---
[frontmatter as above]
---

## Research Focus
Summary of this researcher's primary contributions and focus areas.

## Key Publications (in wiki)
- [[slug-paper1]] — one-line summary

## Recurring Themes
- Theme 1: description

## Collaborations
- Works with [[OtherAuthor]] on: [topic]

## Connections
- [[ConceptName]] — frequently uses/studies this
- [[MethodName]] — developed/applied this method
```

### Method / Concept / Material / Parameter Page
```markdown
---
[frontmatter as above]
---

## Definition
Clear definition of what this is.

## Applications in Literature
- [[slug-paper1]]: how it's used here

## Key Properties / Characteristics
- Property 1

## Open Questions
- What remains unclear or contested about this?

## Connections
- [[RelatedPage1]] — how it relates
```

### Gap Page
```markdown
---
[frontmatter as above]
---

## Gap Description
What is not known or studied? Why does it matter?

## Evidence
- [[slug-paper1]] mentions this gap: "quote or paraphrase"

## Potential Approaches
- Approach 1: how it could be addressed

## Connections
- [[RelatedConcept]] — related to this gap
- [[RelatedMethod]] — could help address this gap
```

## Workflows

### 1. Ingest — `/wiki-ingest <filepath>` or "ingest this paper"

When a new paper is added:

1. **Read** the paper PDF fully
2. **Read** `wiki/index.md` and `wiki/overview.md` for current wiki context
3. **Create** `wiki/sources/<slug>.md` using the source page template
4. **Update** `wiki/index.md` — add entry under Sources section
5. **Update** `wiki/overview.md` — revise synthesis to incorporate new findings
6. **Create/update** author pages in `wiki/authors/` for each key author
7. **Create/update** method pages in `wiki/methods/` for key methodologies
8. **Create/update** material pages in `wiki/materials/` for materials studied
9. **Create/update** concept pages in `wiki/concepts/` for key ideas
10. **Create/update** parameter pages in `wiki/parameters/` if new experimental parameters appear
11. **Check** for contradictions with existing wiki content and flag them
12. **Create/update** gap pages in `wiki/gaps/` for research gaps identified
13. **Update** the `sources:` field on all touched pages to include the new source
14. **Append** entry to `wiki/log.md`

A single paper should touch 5-15 wiki pages. Always use `[[wikilinks]]` for cross-references.

### 2. Query — `/wiki-query <question>` or "what does the wiki say about X?"

1. **Read** `wiki/index.md` to identify relevant pages
2. **Read** those pages (up to ~10 most relevant)
3. **Synthesize** answer with `[[PageName]]` wikilink citations
4. **Offer** to save the answer as `wiki/syntheses/<slug>.md`
5. **If saved**, update `wiki/index.md` and append to `wiki/log.md`

Query types to support:
- **Literature review**: "what methods have been used to study X?" → comparative synthesis
- **Gap analysis**: "what hasn't been studied in Y?" → gaps page or synthesis
- **Comparison**: "how do papers A and B differ?" → comparison table synthesis
- **Consensus**: "what is the agreement on Z?" → synthesis with supporting citations
- **Citation support**: "cite papers supporting claim W" → structured list with [[links]]

### 3. Lint — `/wiki-lint` or "check the wiki"

Structural checks (no API needed):
1. **Orphan pages** — pages with zero inbound [[links]] from other wiki pages
2. **Broken wikilinks** — [[links]] pointing to files that don't exist
3. **Missing pages** — names referenced in 3+ pages via [[links]] but lacking their own page
4. **Stale sources** — source pages where `source_file` path no longer exists

Semantic checks (LLM reasoning):
5. **Contradictions** — conflicting claims between pages
6. **Stale summaries** — overview/entity pages not reflecting latest sources
7. **Data gaps** — questions the wiki cannot answer, suggest sources to seek
8. **Gaps update** — check if any open gaps have been addressed by new papers

### 4. Graph — `/wiki-graph` or "build the knowledge graph"

1. **Parse** all [[wikilinks]] across wiki pages → deterministic edges
2. **Infer** implicit relationships between pages → confidence-scored edges
3. **Detect** communities via clustering
4. **Write** `graph/graph.json` and `graph/graph.html` (vis.js visualization)

## Index Format (wiki/index.md)

```markdown
# Wiki Index

## Overview
- [Overview](overview.md) — living synthesis across all sources

## Sources (N)
- [Paper Title](sources/slug.md) — one-line summary [Year, Journal]

## Authors (N)
- [Author Name](authors/AuthorName.md) — research focus summary

## Methods (N)
- [Method Name](methods/MethodName.md) — one-line description

## Materials (N)
- [Material Name](materials/MaterialName.md) — one-line description

## Concepts (N)
- [Concept Name](concepts/ConceptName.md) — one-line description

## Parameters (N)
- [Parameter Name](parameters/ParameterName.md) — one-line description

## Gaps (N)
- [Gap Title](gaps/gap-slug.md) — one-line description [status]

## Syntheses (N)
- [Synthesis Title](syntheses/slug.md) — what question it answers
```

## Log Format (wiki/log.md)

Format: `## [YYYY-MM-DD] <operation> | <title>`

Operations: `ingest`, `query`, `lint`, `graph`

The log is append-only and grep-parseable:
```bash
grep "^## \[" wiki/log.md | tail -10
```