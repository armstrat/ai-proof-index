# The Armstrat AI Proof Index: research protocol

Version 1.0, frozen 28 November 2026 after supervisor sign-off at Gate 1. Supervisor: Abdullah Qureshi.
Any later change is a new version with a dated change log (codebook.json, change_log), and no case is scored under two versions.

## 1. Purpose

To build a public, scored record of real AI implementations at work, successes and failures alike, judged on one fixed standard with the evidence attached, and to report what separates the implementations that are proven from those that are not.

## 2. Research questions

1. Of publicly recorded AI implementations, what share show a proven business result, and on what quality of evidence?
2. Which implementation practices are most associated with a proven result and with lasting use?
3. How do these patterns differ by organization size, sector, function and region?
4. What do reversed implementations have in common?
5. How good is the public record: how much is independently verified, and how much rests on interested parties?

## 3. Definitions

**AI implementation.** The use of an AI system (machine learning, generative AI or AI agents) by a named organization to do or support a defined piece of work, with real users or real operations. Official trials on real work count.

**Unit of analysis.** One organization and one piece of work. An organization may appear for up to three distinct pieces of work. A portfolio-wide claim (many use cases reported as one figure) is not a unit; the organization may enter with one specific piece of work.

**Window.** The implementation was running at some point on or after 1 January 2021. The evidence cut-off date for edition one is set at Gate 2.

## 4. Inclusion and exclusion

A case is included only if all of these hold:

1. The organization is named.
2. The piece of work is defined.
3. It was used with real users or in real operations.
4. It has at least one source of grade A, B or C, or two independent sources of grade D.
5. The record contains an outcome statement of some kind: a result, a withdrawal, a sanction, or an explicit finding of no measurable effect.
6. Sources are dated.

Rule-based or scripted automation is included only where the organization, a regulator or a court treats it as AI or automated decision-making; such cases are typed separately and reported separately.

Excluded: research prototypes never used on real work; use by an individual that the organization did not sanction; a vendor's sale of AI to others (the vendor's own internal use is eligible); cases resting only on anonymous sources; any Armstrat client, past or present.

## 5. Sources and evidence grades

Five classes of source are searched: court, regulator, audit and public-register records; company filings, annual reports and earnings calls; academic and official evaluations; vendor and partner case studies; press and incident databases.

Each evidence item is graded A to D as defined in the codebook. A case's evidence grade is the highest grade among the items that support its outcome statement.

## 6. The standard

Twelve factors, two for each of six areas, each scored 0 to 3 or marked ND (not disclosed). Full anchors are in `codebook.json`.

| Area | Factor | Code |
|---|---|---|
| Strategy | A business number named before the work began | S1 |
| Strategy | A named accountable owner | S2 |
| Risk and sign-off | Human approval where errors matter | R1 |
| Risk and sign-off | Rules, testing and incident handling | R2 |
| Data | Data prepared first | D1 |
| Data | A standard of correct output | D2 |
| Tools | Built into the work | T1 |
| Tools | Cost known | T2 |
| People | Training and adoption measured | P1 |
| People | The work redesigned | P2 |
| Real use and value | Lasting use | V1 |
| Real use and value | How well the result was measured | V2 |

Factors S1 to P2 describe how the work was done (practice). V1 and V2 describe what came of it: whether it lasted, and how well its result was measured. The direction of the result (positive, nil or mixed, negative, not measured) is recorded separately. The analysis relates the ten practice factors to the outcome class, so that no factor is used to explain itself.

**Outcome class.**

- **Reversed:** withdrawn, paused, banned or rolled back, or the subject of a court or regulator order or finding. Takes priority.
- **Proven:** a positive result, measured with a baseline and method, on grade A (independent) evidence, in production use.
- **Reported:** a positive result with a figure, in live use, that does not meet the Proven bar, usually because the figures are the organization's own or a vendor's.
- **Unproven:** everything else, including any trial not followed by production use, whatever it found.

## 7. Scores and weights

- Practice Score = 100 x sum of the scored practice factors / (3 x number scored). ND factors are left out of both. This is the headline score for a case, shown with its outcome class and evidence grade.
- Disclosure = factors scored / 12. A case is ranked only with at least five practice factors scored, and V1 and V2 scored.
- Confidence = evidence grade weight (A 1.0, B 0.85, C 0.6, D 0.4) x recency weight (1.0 within 24 months of cut-off, else 0.8) x (0.5 + 0.5 x disclosure).

Confidence never changes a case's own score. It sets how much the case counts in averages and comparisons. Every finding is reported three ways: with protocol weights, with equal weights, and on grade A and B cases only. A finding that does not hold in all three is reported as tentative.

## 8. Sample

Long list of about 900 candidates drawn from the five source classes, screened against section 4, then selected to 300 with these quotas:

- at least 25% Reversed;
- at least 30% organizations with fewer than 1,000 employees;
- at least eight sectors with 15 or more cases each;
- at least four regions with 20 or more cases each;
- no more than three cases per organization;
- no more than 35% of cases whose best evidence is a vendor case study.

Whether each quota can be met from the public record is tested at Gate 2 and reported either way.

## 9. Scoring procedure

1. **Evidence file first.** For each case, sources are retrieved and the passages that bear on the twelve factors and the outcome are copied word for word, each with publisher, date, address and an archived copy. No scoring happens at this step.
2. **Two independent passes.** Two coders score each case separately from the evidence file and the codebook. Neither sees the other's scores.
3. **Reconciliation.** Scores that differ by one point take the lower. Scores that differ by more, or where one coder marked ND, are adjudicated against the evidence and the reason is logged.
4. **Supervisor audit.** The supervisor reviews a random 15% of cases, plus the twenty highest and twenty lowest Proof Scores. Changes are logged.
5. **Reliability.** Exact agreement, agreement within one point and a weighted agreement statistic are reported for the full set.

## 10. Conduct

- Public sources only. No information obtained in confidence is used.
- Organizations are named. Private individuals are not, other than executives speaking on the record.
- Allegations are labelled as allegations. Court and regulator outcomes are stated as decided, with the date.
- Any organization may send a correction with evidence. Corrections are logged and published with the next release.
- Armstrat sells transformation work and offers an AI readiness assessment. No Armstrat client appears in the Index and no payment is accepted for inclusion or exclusion.

## 11. Outputs and preservation

The report; the database (spreadsheet and plain data file); this protocol and the codebook; an evidence index with archived sources; a version number and a citation line. Registration for a permanent citation link is arranged with the supervisor before publication.

## 12. Gates

1. Protocol, codebook and pilot of 25 cases.
2. Long list, screening and the selected 300.
3. Scoring complete and supervisor audit.
4. Findings memo.
5. Publication.

## 13. Method statement and credits

Wording reserved for the supervisor. An exact working record of how each case was collected and scored is kept in the project log (`log.md`) so that the published statement can be checked against it.
