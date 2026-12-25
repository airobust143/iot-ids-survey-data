# Supporting material for the review of cross-environment transfer in IoT intrusion detectors

These are the search, screening and grading records behind the paper. The repo contains no full texts or abstracts. Records are identified by title, venue, year and DOI.

| File | Contents |
|---|---|
| `supplement/supplement.md` | The written account of the review, with the full search queries for C1 to C18 (including the IEEE Xplore and Scopus strings), the protocol, record flow, venue tiers, audits, grading rule and grades |
| `c1_c16_search/records_log.csv` | First searches C1 to C14, with one row and one code per record. The 107 on-topic but uncited records also have the audit coding of supplement Section G (columns starting "audit_"). The result list of each query, in rank order, is in `query_outputs/` (some titles are shortened). Codes and notes are only in `records_log.csv`. |
| `c1_c16_search/dropped_sources.csv` | Sources removed at the venue appraisal and the re-audit, with the reason |
| `c1_c16_search/fulltext_check_log.csv` | Checks of the 56 cited sources and of sources cited in earlier versions. For 17 of them, the row points to where the check is recorded |
| `c17_c18_screening/ta_screening_log.csv` | All 1,685 records from IEEE Xplore (C17) and Scopus (C18), with the first author's screening decisions (Reviewer A), the second author's verification (Reviewer B), later decisions, the venue filter and the full-text grades. In the notes, "first-reading" refers to the cells of the table in supplement Section K that were filled at the first reading, and "R1" is the grading rule given there |
| `c17_c18_screening/index_search_screening.csv` | The earlier first pass over the top 50 results of each query |
| `figure/fig2_base_rate.png` | Fig. 2 of the paper, which plots precision against attack prevalence |
| `notebook/fig2_base_rate.ipynb` | Code that draws Fig. 2 and computes the precision values quoted in Section 4.3 |

## Exclusion codes

| Code | Reason |
|---|---|
| E1 | Publication type |
| E2 | Not ML/DL detection on network traffic |
| E3 | No IoT or IIoT dataset, testbed or network |
| E4 | No cross-environment or forward-in-time test |
| E9 | Other |
