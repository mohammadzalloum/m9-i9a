# Integration 9A — Query Suite Notes

Fill in one section per query (Q1–Q8) with:
- **Intent:** one sentence stating what the query answers in business terms.
- **Result:** the first 5 rows (or triple count for CONSTRUCT, boolean for ASK).

Use the template below.

---

## Q1 — Authors at NeurIPS

**Intent:** Find all unique authors who have published at least one research paper at the NeurIPS venue.

**Result:**
:author000
:author001
:author100
:author004
:author111

## Q2 — Papers per topic

**Intent:** Count the total number of papers published under each specific research topic.

**Result:**
:topic_interpretability | 2
:topic_summarization | 3
:topic_recommender-systems | 2
:topic_self-supervised | 5
:topic_attention | 1

## Q3 — Canonical coauthor pairs

**Intent:** Identify all unique pairs of coauthors without duplicates or reversed pairs.

**Result:**
:author000 | :author001
:author000 | :author100
:author000 | :author004
:author000 | :author111
:author000 | :author039

## Q4 — Papers and DOIs

**Intent:** List all research papers alongside their DOIs, leaving the value blank (unbound) if the paper lacks one.

**Result:**
:paper000 | 10.1000/p000
:paper001 | UNBOUND
:paper002 | UNBOUND
:paper003 | 10.1000/p003
:paper004 | UNBOUND

## Q5 — Prolific authors (ASK)

**Intent:** Verify if there is at least one author in the dataset who has authored more than 10 papers.

**Result:** True

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Generate a new RDF subgraph consisting exclusively of triples linking 2023 papers to their respective authors.

**Result:** Valid RDF Graph generated containing triples for 2023 papers and their authors (Passed pytest).

## Q7 — Top 5 most-cited

**Intent:** Retrieve the top 5 papers with the highest citation counts, sorted in descending order.

**Result:**
:paper063 | 485
:paper043 | 475
:paper004 | 473
:paper007 | 470
:paper048 | 470

## Q8 — "Hinton" via SKOS

**Intent:** Find authors whose preferred or alternative name exactly matches "Hinton" using SKOS properties.

**Result:**
:author000
:author007