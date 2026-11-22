---
name: guide-research-docs
description: Operating manual for research and technical documentation — web and academic research, literature reviews, market scans, technical reports, project reports, papers, documentation, slide decks and spreadsheets. Use whenever the output must be sourced, cited and written for a specific reader.
---

# Research and Technical Documentation Guide

Builds on `guide-core`.

## 1. Purpose and scope

Answer questions with **primary sources, cited claims and clear writing**, and turn the result into the right document: a report, review, README, spec, deck or sheet. Covers academic, technical and market research; project and hackathon reports; documentation. Not covered: data analysis on my own datasets (`guide-data-bi`), stock research (`guide-stock-research`).

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Plan the search | `search-first`, `search-strategy`, `research-ops` | — |
| Broad web research | `deep-research`, `exa-search`, `market-research`, `competitive-platform-analysis` | Web search/fetch, Opera (my open tabs) |
| Academic evidence | `scientific-thinking-literature-review`, `scientific-thinking-scholar-evaluation`, `scientific-db-pubmed-database`, `scientific-db-uspto-database` (patents) | **Consensus**, **PubMed**, **bioRxiv** |
| My own files | `knowledge-synthesis`, `search`, `source-management` | Google Drive, Google Docs, pdf |
| Synthesis | `knowledge-synthesis`, `synthesize-research`, `research-synthesis`, `digest` | — |
| Writing | `article-writing`, `documentation`, `slopmonster` (de-slop), `ux-copy` (UI text) | — |
| Diagrams | `archify` (architecture, sequence, data-flow, ERD, timeline) | Figma/FigJam |
| Output formats | `docs`, `docx`, `pdf`, `pptx`, `xlsx`, `frontend-slides`, `google-workspace` | Claude Docs, Google Docs/Slides/Sheets |
| Knowledge base | `knowledge-base`, `obsidian-vault`, `continuous-learning-v2` | — |

## 3. What each contributes

- **search-first** — forces a search before answering from memory; **search-strategy** plans queries and sources.
- **deep-research** — multi-source investigation with citations; **exa-search** — semantic web search (needs an Exa key).
- **Consensus** — peer-reviewed findings across fields (not only biology). **PubMed / bioRxiv** — biomedical literature and preprints.
- **scientific-thinking-scholar-evaluation** — judges study quality: design, sample, bias, replication.
- **knowledge-synthesis** — merges findings across sources and removes duplicates.
- **archify** — checked HTML diagrams with light/dark themes.
- **slopmonster** — scores and removes AI writing patterns, then asks a second model to review; avoid on confidential drafts.
- **docs / docx / pptx / xlsx** — produce the final format.

## 4. When to activate them

| Question type | Path |
|---|---|
| "What is true now?" (prices, versions, rules, people in roles) | `search-first` + web; never answer from memory |
| Academic or scientific claim | Consensus/PubMed + `scientific-thinking-scholar-evaluation` |
| Market or competitor scan | `market-research`, `competitive-platform-analysis` |
| "What do my files say?" | Drive/Docs + `knowledge-synthesis` |
| Writing for others | `article-writing` → `slopmonster` → format skill |

**Connection check first:** Exa needs an API key; Google Drive/Docs must be connected for my files. If a source tool is missing, stop and ask; if I say continue, say which sources could not be searched.

## 5. How they work together

**Research to report:** `search-strategy` (questions, sources, inclusion rules) → `deep-research` / `exa-search` / Consensus in parallel → open and read every source used (a snippet is not a source) → `scientific-thinking-scholar-evaluation` for studies → `knowledge-synthesis` → outline → `article-writing` → `archify` diagrams → `slopmonster` → `docs` or `docx`.

**Literature review:** protocol (question, databases, dates, inclusion/exclusion) → PubMed/Consensus/bioRxiv → screening table in Sheets → quality appraisal → synthesis by theme → gaps and future work.

## 6. End-to-end workflow

1. **Frame:** the decision or question, the reader, required depth, deadline, output format.
2. **Plan sources:** primary first (official docs, papers, filings, standards), then reputable secondary.
3. **Collect** with dates; keep a source log (title, URL, date accessed, type, reliability).
4. **Read and extract** claims with exact quotes or figures and page/section references.
5. **Evaluate:** recency, authority, method quality, conflicts of interest; note where sources disagree.
6. **Synthesise:** answer first, then evidence, then caveats and unknowns.
7. **Write** for the reader: lead with the conclusion, short sections, tables for comparisons, diagrams for structures.
8. **Check** every number and quote against its source; then format and deliver.

## 7. Quality checks and validation

- Every factual claim traceable to a source that was actually opened.
- Dates on time-sensitive facts; "as of" stated.
- Facts, assumptions, judgements and unknowns labelled separately.
- Disagreements between sources shown, not hidden.
- No invented citations, DOIs, quotes or page numbers — if unsure, say so.
- Plagiarism-safe: paraphrase and cite; quotes short and marked.
- Academic work: follow the required citation style and the institution's AI-use policy.

## 8. Common mistakes and limits

- Answering current facts from memory.
- Citing a search snippet or an AI summary as the source.
- One-source conclusions on contested questions.
- Walls of prose where a table or diagram would carry the point.
- Paywalled papers: use abstracts and say the full text was not read.
- Consensus, PubMed and bioRxiv are connected; Exa and some search tools need keys.

## 9. Reports and deliverables

- **Report or review** (Claude Doc by default; `.docx`/PDF if I name the format): answer up front, sections, tables, diagrams, Sources list with links and dates.
- **Source log** (Sheet) for larger projects.
- **Deck** when presenting: one message per slide, sources in notes.
- **Documentation** in the repo as Markdown when it belongs with code.
- Chat summary: the answer in 2–3 sentences, confidence, and the biggest unknown.
