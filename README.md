# The AI Proof Index 2027

333 real AI implementations. What they delivered, and what they can prove.

Half report a positive result. One in fourteen measured it properly. Independent proof of a lasting result is still missing.

By Abdullah Qureshi and Hashir I. Qureshi. Armstrat Research. Edition one, evidence to 30 November 2026. Online: https://armstrat.com/ai-proof-index/

**Cite as:** Qureshi, A. and Qureshi, H. I. (2026). The AI Proof Index 2027: 333 real AI implementations. What they delivered, and what they can prove. Edition one. Armstrat. https://armstrat.com/ai-proof-index/. DOI: 10.5281/zenodo.25257469

**The data is published under the Creative Commons Attribution 4.0 licence (CC BY 4.0): anyone may reuse it, commercially too, with credit to the AI Proof Index.**

## Links

- The Index online, one page per case: https://armstrat.com/ai-proof-index/
- The full report: https://armstrat.com/ai-proof-index/report/
- Method and sources: https://armstrat.com/ai-proof-index/method/
- Data files and the data dictionary: https://armstrat.com/ai-proof-index/data/
- DOI (Zenodo archive): https://doi.org/10.5281/zenodo.25257469
- Armstrat: https://armstrat.com/

## What is in this repository

The `data/` folder holds the replication pack. The report, the executive summary and the method booklet are PDFs at https://armstrat.com/ai-proof-index/data/ and in the Zenodo record (https://doi.org/10.5281/zenodo.25257469).

| File | What it holds |
|---|---|
| data/ai-proof-index-2027-cases.csv | The 333 cases and their scores, one row each. |
| data/ai-proof-index-2027-evidence.csv | Every quoted passage with its source, date, address and grade. |
| data/coder-worksheets.csv | Both coders' scores, the final score and how each difference was settled. |
| data/quote-verification.csv | The result of checking each quoted passage against the page it cites. |
| data/exclusions-and-skips.csv | Every candidate left out of the sample, with the reason. |
| data/cases.json, data/evidence.json, data/worksheets.json | The same data as JSON, as used by the website. |
| data/codebook.json | Codebook 1.0 in machine-readable form: factors, anchors, classes, grades, weights, fixed lists, change log. |
| data/protocol.md | Research protocol 1.0. |
| data/scoring-rulings.md | Scoring rulings 1 to 19. |
| data/analysis.md, data/statistics.md | The analysis tables (three ways) and the statistical checks behind every finding. |

## The standard in brief

Each case is one named organization and one defined piece of AI work, used with real users or in real operations on or after 1 January 2021. Two coders scored each case apart on twelve factors, two for each of six areas (strategy, risk and sign-off, data, tools, people, and real use and value), from passages quoted word for word. A third reader settled differences, and every quote was checked against its source by script.

| Code | Factor |
|---|---|
| S1 | A business number named before the work began |
| S2 | A named accountable owner |
| R1 | Human approval where errors matter |
| R2 | Rules, testing and incident handling |
| D1 | Data prepared first |
| D2 | A standard of correct output |
| T1 | Built into the work |
| T2 | Cost known |
| P1 | Training and adoption measured |
| P2 | The work redesigned |
| V1 | Lasting use |
| V2 | How well the result was measured |

Scores are 0 to 3, or ND when the record is silent. Silence is never scored 0.

**Outcome classes.** Proven: A positive result, measured with a baseline and a method, on independent evidence, in lasting production use. No case meets it yet. Reported: A positive result with a figure, in live use, short of the Proven bar. Unproven: No positive result with a figure in live use, including any trial not followed by production use. Reversed: Withdrawn, paused, banned or rolled back, or the subject of an adverse court, regulator or audit finding.

**Evidence grades.** A (Independent): Courts, regulators, public audit, official evaluations, and independent researchers with a published method. B (Organization): The organization’s own statements on the record. A study by its own staff is grade B, however good the journal. C (Vendor): An interested third party, such as a vendor or partner. D (Press): Press reports and incident databases.

## Rerunning the headline numbers

- Practice Score, disclosure, ranking and confidence follow the formulas in `codebook.json` (`scoring`).
- The four tests of proof: `result_direction` is Positive; `V2` is 3 (a baseline and a stated method); `evidence_grade` is A; `V1` is 2 or 3 (lasting use). In edition one: 163, then 24, then 5, then 0.
- Every finding is reported three ways: with confidence weights, with equal weights, and on grade A and B cases only (`analysis.md`). Intervals and tests are in `statistics.md`.

## Data dictionary

### ai-proof-index-2027-cases.csv

| Column | Meaning |
|---|---|
| `id` | Case id. The letter is the collection batch. |
| `organization` | The organization, as named in the sources. |
| `work` | The piece of work the AI was used for. |
| `country` | Country of the implementation. |
| `region` | Region (fixed list). |
| `sector` | Sector (fixed list). |
| `function` | Business function (fixed list). |
| `size_band` | Employees (fixed list). |
| `org_type` | Company, public body or non-profit. |
| `ai_type` | Type of AI (fixed list). |
| `build` | Bought, configured, built or unknown. |
| `status` | Status at the evidence cut-off (fixed list). |
| `outcome_class` | Proven, Reported, Unproven or Reversed (codebook rules). |
| `result_direction` | Positive, Nil or mixed, Negative, or Not measured. |
| `evidence_grade` | The highest grade among the evidence items that support the outcome statement: A independent, B organization, C vendor, D press. |
| `practice_score` | 100 x (sum of the scored practice factors S1 to P2) / (3 x number scored). Empty when no practice factor is scored. |
| `practice_scored` | Number of the ten practice factors scored. |
| `disclosure` | Factors scored, of twelve, as a share. |
| `ranked` | True when at least five practice factors and both V1 and V2 are scored. |
| `confidence` | Evidence grade weight x recency weight x (0.5 + 0.5 x disclosure). Sets how much a case counts in averages; never changes its scores. |
| `S1` | A business number named before the work began. 0 to 3, or ND when the record is silent. |
| `S2` | A named accountable owner. 0 to 3, or ND when the record is silent. |
| `R1` | Human approval where errors matter. 0 to 3, or ND when the record is silent. |
| `R2` | Rules, testing and incident handling. 0 to 3, or ND when the record is silent. |
| `D1` | Data prepared first. 0 to 3, or ND when the record is silent. |
| `D2` | A standard of correct output. 0 to 3, or ND when the record is silent. |
| `T1` | Built into the work. 0 to 3, or ND when the record is silent. |
| `T2` | Cost known. 0 to 3, or ND when the record is silent. |
| `P1` | Training and adoption measured. 0 to 3, or ND when the record is silent. |
| `P2` | The work redesigned. 0 to 3, or ND when the record is silent. |
| `V1` | Lasting use. 0 to 3, or ND when the record is silent. |
| `V2` | How well the result was measured. 0 to 3, or ND when the record is silent. |
| `last_evidence_date` | Date of the latest evidence item. |
| `outcome_statement` | The published outcome statement, written from the quoted passages. |

### ai-proof-index-2027-evidence.csv

| Column | Meaning |
|---|---|
| `case_id` | Case id. |
| `organization` | The organization. |
| `evidence_id` | Evidence item id within the case (E1, E2, ...). |
| `grade` | A to D, by who is speaking. |
| `source_type` | The kind of source. |
| `publisher` | Publisher. |
| `title` | Title of the source. |
| `date` | Date of the source. |
| `url` | Address of the source, or of its archived copy. |
| `bears_on` | The factors and the outcome this passage bears on. |
| `quote` | The passage, quoted word for word. |

### coder-worksheets.csv

| Column | Meaning |
|---|---|
| `case_id` | Case id. |
| `organization` | The organization. |
| `item` | A factor (S1 to V2), the outcome class or the direction of the result. |
| `coder_a` | Score of the first coder. |
| `coder_b` | Score of the second coder, scoring apart. |
| `final` | The final score. |
| `evidence_cited` | Evidence items cited for the final score. |
| `how_settled` | How a difference between the coders was settled. |

## Corrections

Any organization named in the Index may send a correction with evidence. Corrections are logged at https://armstrat.com/ai-proof-index/data/ and published with the next release.

## About

Armstrat Research, armstrat.com. Armstrat is a Business Transformation Office (BTO™). No Armstrat client is in the Index, and no organization paid or was paid to be included.
