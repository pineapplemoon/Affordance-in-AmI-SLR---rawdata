# Data for "Affordances in Ambient Intelligence Interaction: A Systematic Literature Review"

This repository contains the screening, scoring, and synthesis records supporting the systematic review. Searches were executed on 11–12 November 2026 across seven databases (Scopus, SpringerLink, ACM Digital Library, ScienceDirect, IEEE Xplore, Web of Science, Taylor & Francis), covering publications from January 2000 up to the search date. The searches returned 10,955 records; 1,386 passed the Stage 1 field filter ("affordance" in title, abstract, or keywords); 1,187 unique records were screened on titles and abstracts; 251 proceeded to full-text review; and 61 studies, all published between 2006 and November 2026, were included.

## Contents

| File | Description | Supports |
|---|---|---|
| `screening_and_scoring.xlsx` | The complete selection pipeline in one workbook (four sheets). **`search_queries`**: per-platform query syntax, field scope, date settings, and hit counts for the 11–12 November 2026 searches. **`screening_records_1187`**: the complete title/abstract screening record for all 1,187 unique records — both screening-round decisions, reason codes, verbatim evidence quotes, and the final disposition of every record. **`stage3_scoring_251`**: full-text scoring records for all 251 records assessed at Stage 3 — final score (0–5), decision, rationale, and verbatim evidence quote, including the consensus disposition of every borderline (score-3) study. **`sensitivity_assignments`**: corpus membership of all 251 Stage-3 records under the baseline corpus (N = 61) and the two alternative corpora used in the sensitivity analysis, inclusive (N = 100) and restrictive (N = 23). | Sections 3.2–3.3 (search strategy; two-round screening; scoring and adjudication; sensitivity analysis; Table 4) |
| `data_extraction_61.xlsx` | Complete data extraction for all 61 included studies: metadata, stated motivation, theoretical focus, domain, technology, design strategy, and evaluation. | Section 3.4 (data extraction template) |
| `evaluation_coding_61.xlsx` | Evaluation-type coding of all 61 included studies: `category` (controlled-study / field-deployment / expert-evaluation / simulation-validation / instrument-validation / design-process / secondary-analysis / ux-adoption / none) and a note per study; keyed by `uid`, with `cite_key` for joining to the extraction file. | Section 4.4.3 ("coded all 61 included studies by evaluation type") |
| `theory_position_mapping_36.xlsx` | Mapping of all 36 affordance conceptualizations in the taxonomy onto the four analytical positions of the working definition (generation, expression, uptake, settlement). | Section 5.4 ("a complete mapping of all 36 entries onto the definition") |
| `driver_coding_61.xlsx` | Thematic coding of the 61 included studies for the drivers of the conceptual change: `mapped_force` assigns each study to technology maturation, user demands, or corpus-review motivation only; `evidence_note` records the motivating observation. | Section 5.2, "What drives the shift" |

## Screening records (sheet `screening_records_1187`)

Each of the 1,187 deduplicated records carries both screening rounds side by side. Screening was applied conservatively: doubtful records were flagged rather than discarded, and where the two screening rounds reached different conclusions, the record was resolved by author adjudication at Stage 3 rather than removed by screening alone.

**Decision values.** `round1_decision`: Include / Exclude / Borderline. `round2_decision` (stricter re-screening of the records not excluded in round 1): Include / Exclude. A reason code and a verbatim evidence quote from the title or abstract accompany each exclusion recorded in a screening round. Empty decision fields indicate the record was not assessed in that round (excluded earlier, or resolved by author adjudication).

**Reason codes.**

| Code | Meaning |
|---|---|
| C1 | Non-AmI context: the record does not analyze interaction within an ambient, smart, or ubiquitous computing environment. |
| C2 | Non-HCI affordance focus: affordance is discussed without a direct human–computer interaction connection. |
| C3 | Incidental use of "affordance": the term appears as a synonym for feature or possibility, not as an object of analysis. |
| C4 | Ineligible document type (e.g., secondary study, editorial, workshop report). |
| U | Uncertain: flagged by the reviewer for author adjudication rather than excluded. |

**Final dispositions.** `final_status`: `Excluded-R1` (176, excluded in round 1); `Excluded-R2` (747, excluded in round 2); `Excluded-DocType` (13, ineligible document types identified during screening); `Advance` (251, proceeded to full-text review). In total, 936 records were excluded at screening and 251 proceeded to Stage 3. The 13 document-type exclusions were identified outside the two relevance rounds, so they carry their reason code and evidence in the `exclusion_reason_code` / `exclusion_evidence` columns: C4 with a verbatim marker from the record's own title or abstract (e.g., "A Systematic Review", "This monograph …"), except one record whose abstract describes primary research and whose ineligible type rests on the database-supplied document-type metadata, as noted in the field.

## Scoring records (sheet `stage3_scoring_251`)

Each Stage-3 record was graded 0–5 on contextual relevance and theoretical contribution (Section 3.3). `final_decision` values: `Include` (score ≥ 4; 23 records); `Borderline-retained` (score 3, retained after author consensus; 38 records); `Borderline-excluded` (score 3, excluded after author consensus; 39 records); `Exclude` (score ≤ 2; 151 records). The 61 included studies are the `Include` and `Borderline-retained` records. Twelve `Exclude` records were ruled on abstract-level author assessment because their full texts proved unobtainable (or, in one case, because the record duplicated material retained elsewhere); for these twelve the evidence quote is taken from the abstract, and the rationale states the assessment basis.

## Sensitivity analysis (sheet `sensitivity_assignments`)

The only selection step not fixed by the scoring anchors is the consensus disposition of the 77 borderline (score-3) studies. The sensitivity analysis re-derives every research-question-level conclusion under two alternative corpora:

- **Baseline corpus, N = 61** — `Include` + `Borderline-retained` (the review's corpus).
- **Inclusive corpus, N = 100** — baseline + all 39 consensus-excluded borderline studies.
- **Restrictive corpus, N = 23** — `Include` records only; a hypothetical comparison that also discards the borderline studies retained by consensus.

Across both corpora, every research-question-level conclusion keeps its direction: the inclusive corpus adds density of evidence, the restrictive corpus narrows empirical coverage (Section 3.3, Table 4 of the paper).

## Driver coding (`driver_coding_61.xlsx`)

`mapped_force` values: `technology` (evidence of technology maturation); `user-needs` (evidence of user demands); `technology+user-needs` (both); `review` (corpus-review motivation only — the study motivates the conceptual change through a field-level observation of what the literature collectively shows, rather than through direct evidence of either driver).

## Notes

- `uid` values are stable record identifiers used throughout the screening pipeline.
- Abstracts and keyword strings are reproduced as provided by the source databases; where a database export omitted abstract or keyword metadata, the fields were enriched from OpenAlex records matched by DOI (Section 3.3 of the paper).

## Citation

If you use these data, please cite the associated paper:

```bibtex
@article{li2026affordances,
  author  = {Li, Yue and Dong, Yuji and Yue, Yong},
  title   = {Affordances in Ambient Intelligence Interaction: A Systematic Literature Review},
  journal = {International Journal of Human--Computer Interaction},
  year    = {2026},
  note    = {Under review}
}
```

## Contact

**Corresponding author:** Yuji Dong — yuji.dong02@xjtlu.edu.cn
School of Internet of Things, Xi'an Jiaotong-Liverpool University, Suzhou, China

## License

This dataset is licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC-BY-4.0).
