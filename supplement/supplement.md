# Supplement: search, screening and grading records

**Table of contents**

| Topic | Sections |
|---|---|
| Venue tier of every cited source, and exceptions to the venue rule | Venue table, A |
| Sources chosen or added after drafting | B, D, E, F, I, J |
| Checks for bias in what was removed or left uncited | C, G |
| Search queries C1 to C18, and the record flow of C17 and C18 | Search queries and record flow |
| First search (C1 to C16): sources found by hand, queries that could not be re-run, coding of the re-run | D, Search queries and record flow |
| IEEE Xplore and Scopus searches (C17, C18): first pass over the top 50 results of each | H |
| IEEE Xplore and Scopus searches: complete screening, full-text grades of all 205 studies read in full, alternative counts | K |
| Grading rule applied to Table 3, and sensitivity checks | J |

Sections A and B, and the four known-item lookups made after drafting in Section D, list the sources that were chosen, or kept, after the claims they support had been drafted. In Tables 2 and 3 of the paper these sources are Garba et al. [22], Lo et al. [12], Elangovan et al. [44], Jin [39], Chizari et al. [45], de Oliveira et al. [46] and Cerasuolo et al. [42]. Gutiérrez-Portela et al. [40] and Hora et al. [41] did not support a claim already drafted, and the text was rewritten around them. D'hooge et al. [37] had already been found by C4 and cited in an earlier draft. The venue appraisal, the re-audit and the final pre-submission checks all came after the drafts, so the choice may favour confirming evidence.

Kateb et al. [47] (R01396), Patil and Deore [48] (R01514), Manuel M L et al. [49] (R01124) and Kumar et al. [50] (R01443) were also chosen after drafting, as examples from the 205 graded studies. Their grades are unchanged (R01124 not poor, the other three poor).

## Search queries and record flow

| ID | Results taken | Query |
|---|---|---|
| C1 | First 10 | machine learning anomaly detection IoT network intrusion detection |
| C2 | First 20 | adversarial attacks against machine learning network intrusion detection systems |
| C3 | First 20 | federated learning intrusion detection Internet of Things |
| C4 | First 20 | IoT intrusion detection datasets quality generalization cross-dataset evaluation machine learning |
| C5 | First 20 | concept drift zero-day unknown attack detection IoT intrusion detection continual learning |
| C6 | First 15 | explainable AI intrusion detection IoT SHAP LIME interpretability |
| C7 | First 15 | lightweight intrusion detection resource-constrained IoT devices model compression knowledge distillation edge deployment |
| C8 | First 15 | large language models transformers network intrusion detection IoT |
| C9 | First 12 | class imbalance rare attacks IoT intrusion detection oversampling GAN evaluation metrics |
| C10 | First 12 | poisoning attacks robust aggregation federated intrusion detection IoT non-IID |
| C11 | First 10 | graph neural network intrusion detection IoT network flows |
| C12 | First 10 | software-defined networking edge fog hybrid signature anomaly intrusion detection framework IoT |
| C13 | First 10 | data leakage evaluation pitfalls overestimated performance machine learning network intrusion detection benchmarks |
| C14 | First 20 | real-world deployment field evaluation of machine learning intrusion detection in IoT networks |
| C15 | First 20 | transfer learning domain adaptation improves cross-dataset generalization of network intrusion detection |
| C16 | First 10 | alert correlation and aggregation reduce false positive alert volume for security analysts intrusion detection |
| C17 | All | IEEE Xplore, transfer query, given in full below the table |
| C18 | All | Scopus, transfer query, given in full below the table |

**C17, IEEE Xplore** (Advanced Search, Command Search, field All Metadata, publication years 2020 to 2026):

```
("intrusion detection" OR "anomaly detection") AND ("IoT" OR "Internet of Things" OR "IIoT") AND ("cross-dataset" OR "cross dataset" OR "inter-dataset" OR "domain adaptation" OR "transfer learning" OR "generalization")
```

**C18, Scopus** (Advanced document search):

```
TITLE-ABS-KEY(("intrusion detection" OR "anomaly detection") AND (iot OR "internet of things" OR iiot) AND ("cross-dataset" OR "cross dataset" OR "inter-dataset" OR "domain adaptation" OR "transfer learning" OR generali?ation)) AND PUBYEAR > 2019 AND (LIMIT-TO(DOCTYPE,"ar") OR LIMIT-TO(DOCTYPE,"cp"))
```

C1 to C16 were run on Consensus, a search engine that draws on Semantic Scholar, OpenAlex and PubMed. Its record identifier is `consensus_id` in `records_log.csv`.

### Web lookups W1 to W24

Web searches for foundational works, venues and key figures. The queries marked * were logged in shortened form.

| ID | Query |
|---|---|
| W1 | survey machine learning deep learning intrusion detection IoT anomaly detection review |
| W2 | federated learning intrusion detection IoT survey non-IID poisoning |
| W3 | CICIoT2023 TON_IoT Bot-IoT dataset IoT intrusion detection benchmark evaluation |
| W4 | adversarial attacks machine learning network intrusion detection realistic problem-space evasion |
| W5 | explainable artificial intelligence intrusion detection IoT SHAP LIME |
| W6 | concept drift zero-day attack detection network intrusion detection machine learning |
| W7 | lightweight intrusion detection resource-constrained IoT edge devices TinyML quantization |
| W8 | graph neural network E-GraphSAGE network intrusion detection IoT flows |
| W9 | large language model transformer network intrusion detection IoT SecurityBERT |
| W10 | Dos and Don'ts of machine learning in computer security pitfalls Arp |
| W11 | cross-dataset generalization NetFlow standard feature set network intrusion detection Sarhan |
| W12 | Kitsune ensemble of autoencoders online network intrusion detection N-BaIoT botnet detection deep autoencoders |
| W13 | class imbalance intrusion detection IoT GAN SMOTE minority attack classes |
| W14 | DIoT federated self-learning anomaly detection IoT devices Nguyen |
| W15 | Troubleshooting an intrusion detection dataset CICIDS2017 labelling errors Engelen |
| W16* | TON_IoT telemetry dataset ... Alsaedi Moustafa IEEE Access |
| W17* | Bot-IoT dataset Koroniotis network forensic analytics ...; Edge-IIoTset Ferrag |
| W18 | Outside the closed world machine learning network intrusion detection Sommer Paxson |
| W19 | continual learning catastrophic forgetting network intrusion detection class-incremental |
| W20 | self-supervised contrastive learning few-shot unknown attack detection IoT intrusion |
| W21 | SoK pragmatic assessment machine learning network intrusion detection Apruzzese |
| W22* | survey intrusion detection Internet of Things Zarpelão ...; Khraisat survey ... |
| W23 | poisoning attacks federated learning IoT malware intrusion detection N-BaIoT Rey Computer Networks |
| W24 | software-defined networking SDN-based intrusion detection IoT deep learning MQTT RPL attacks dataset |

C14 to C16 looked for counter-evidence on field deployments, successful transfer and alert aggregation. No filters were used for C1 to C16, and only the first results page was taken. Screening of C1 to C16 was not logged at the time, so C1 to C14 were re-run and every record coded (`c1_c16_search/records_log.csv`). We do not know whether the re-run returned the original records. C15 and C16 could not be re-run (see the section after D).

For C1 to C16, 'graded' in §2 refers to the eligibility decision and venue tier. The transfer grades (poor, not poor, indeterminate) apply only to the transfer studies.

The re-run of C1 to C14 was made after the drafts were written. The first author coded each record against the eligibility criteria (network-based ML or DL detection in IoT or IIoT, or general NIDS work that IoT studies build on). The codes in `c1_c16_search/records_log.csv` are listed below.

| Code | Meaning |
|---|---|
| INC | Eligible, passed the venue appraisal and cited in the final paper or in an earlier version. Of these 45 records, 21 are in the final reference list of 57 and 24 are not, as `code_meaning` shows |
| QA | Selected but removed at the venue appraisal or the re-audit, with the reason in `c1_c16_search/dropped_sources.csv` |
| DUP | Duplicate of a record from an earlier query |
| X1 | Not network traffic of IoT, IIoT or IoMT systems and not general NIDS work |
| X3 | Not peer-reviewed, an unlabelled preprint, or no evaluation |
| X4 | Only near-perfect results on KDD99 or NSL-KDD, with no specific limitation illustrated |
| NS-R | On topic but not cited, because a cited source already supports the point |
| NS-W | On topic but not cited, because the evidence is weaker |

**Record flow of C17 (1,078 results) and C18 (1,022 results).** Details are in Section K, and every record is in `c17_c18_screening/ta_screening_log.csv`.

| Stage | Records |
|---|---|
| Rows exported (the IEEE Xplore files overlap) | 2,203 |
| Duplicates removed | 518 |
| Titles and abstracts screened | 1,685 |
| Excluded | 1,178 |
| Advanced | 507 |
| Removed by the venue filter | 291 |
| Kept | 216 |
| Already cited | 11 |
| Read in full | 205 |
| of these: no cross-environment test | 96 |
| of these: target labels or fine-tuning only | 25 |
| of these: later period or capture of the same dataset only | 14 |
| of these: graded for transfer without target labels | 70 (45 poor, 16 not poor, 9 indeterminate) |

The transfer search used one query each in IEEE Xplore and Scopus, yielding 2,203 records. After removing 518 duplicates, 1,685 records remained. The first author screened each title and abstract. The second author then verified every record with the first author's decisions and notes visible, so the two decisions are not independent. Agreement was 96.6% (Cohen's κ = 0.92), which describes this verification and is likely higher than independent screening would give. Both authors then settled the 57 disagreements and re-screened 899 excluded records (864 excluded by both and 35 excluded after a disagreement), restoring 31 (21 and 10). This resulted in 507 retained and 1,178 excluded records. The venue criteria then removed 291 records. Of the remaining 216, 11 had already been cited, which left 205 papers for full-text assessment.

## Venue tier of every cited source

'Venue appraisal' in these records means the check of venue rank only. It was not a formal quality appraisal of the studies.


| Ref | Source | Venue | Recorded tier | Exception |
|---|---|---|---|---|
| [1] | Khraisat and Alazab 2021 | Cybersecurity | Q1 |  |
| [2] | Rafique et al. 2024 | Sensors | Q1 (SCImago 2025 best quartile); recorded as Q2 at appraisal | No (see A) |
| [3] | Sommer and Paxson 2010 | IEEE S&P | CORE A* |  |
| [4] | Arp et al. 2022 | USENIX Security | CORE A* |  |
| [5] | Apruzzese et al. 2023 (SoK) | IEEE EuroS&P | Flagship IEEE security symposium |  |
| [6] | Axelsson 2000 | ACM TISSEC | Q1; seminal (before 2020) |  |
| [7] | Reddy and Kumar 2026 | Front. Big Data | Q2 | Yes (A) |
| [8] | Goldschmidt and Chudá 2025 | Comput. Secur. | Q1 |  |
| [9] | Kenyon et al. 2020 | Comput. Secur. | Q1 |  |
| [10] | Chhetry et al. 2026 | Discov. Comput. | Q2 (SCImago 2025 best quartile) | Yes (B) |
| [11] | Sarhan et al. 2022 | Mobile Netw. Appl. | Q1/Q2 | Yes (A) |
| [12] | Lo et al. 2022 (E-GraphSAGE) | IEEE/IFIP NOMS | CORE B | Yes (A) |
| [13] | Engelen et al. 2021 | IEEE S&P Workshops | Workshop | Yes (A) |
| [14] | D'hooge et al. 2022 | DIMVA | CORE B | Yes (B) |
| [15] | Liu et al. 2022 | IEEE CNS | Not ranked A* or A by CORE | Yes (B) |
| [16] | Apruzzese et al. 2023 (real attackers) | IEEE SaTML | New conference, not ranked by CORE | Yes (B) |
| [17] | Saheed et al. 2022 | Alexandria Eng. J. | Q1 |  |
| [18] | Ullah and Mahmoud 2021 | IEEE Access | Q1 (SJR) |  |
| [19] | Mehavilla et al. 2026 | Artif. Intell. Rev. | Q1 |  |
| [20] | Meidan et al. 2018 (N-BaIoT) | IEEE Pervasive Comput. | Q1 (SJR); original dataset paper |  |
| [21] | Mirsky et al. 2018 (Kitsune) | NDSS | CORE A*; seminal |  |
| [22] | Garba et al. 2024 | Comput. Commun. | Q1 |  |
| [23] | Nguyen et al. 2019 (DIoT) | IEEE ICDCS | CORE A |  |
| [24] | Ferrag et al. 2024 (SecurityBERT) | IEEE Access | Q1 (SJR) |  |
| [25] | Koroniotis et al. 2019 (Bot-IoT) | Future Gener. Comput. Syst. | Q1; original dataset paper |  |
| [26] | Ferrag et al. 2022 (Edge-IIoTset) | IEEE Access | Q1 (SJR); original dataset paper |  |
| [27] | Neto et al. 2023 (CICIoT2023) | Sensors | Q1 (SCImago 2025 best quartile); recorded as Q2 at appraisal | No (see A) |
| [28] | Flood et al. 2024 | IEEE EuroS&P | Flagship IEEE security symposium |  |
| [29] | Jacobs et al. 2022 | ACM CCS | CORE A* |  |
| [30] | Dhaou 2026 | IEEE Access | Q1 (SJR) |  |
| [31] | Kim et al. 2022 | AAAI | CORE A* |  |
| [32] | Pendlebury et al. 2019 (TESSERACT) | USENIX Security | CORE A* |  |
| [33] | Rodríguez et al. 2026 | Internet of Things | Q1 |  |
| [34] | Bilal et al. 2026 | Sci. Rep. | Q1 |  |
| [35] | Cantone et al. 2024 | IEEE Access | Q1 (SJR) |  |
| [36] | Layeghy and Portmann 2023 | Comput. Electr. Eng. | Q1 |  |
| [37] | D'hooge et al. 2020 | J. Inf. Secur. Appl. | Q1 (SJR) |  |
| [38] | Ha Thanh 2026 | PLOS ONE | Q1 (SJR); JCR Q2 |  |
| [39] | Jin 2026 | Sensors | Q1 (SCImago 2025 best quartile); recorded as Q2 at appraisal | No (see A) |
| [40] | Gutiérrez-Portela et al. 2023 | IEEE Access | Q1 (SJR) |  |
| [41] | Hora et al. 2026 | IEEE Access | Q1 (SJR) |  |
| [42] | Cerasuolo et al. 2025 | Eng. Appl. Artif. Intell. | Q1 |  |
| [43] | Ismail et al. 2025 | IEEE Access | Q1 (SJR) |  |
| [44] | Elangovan et al. 2026 | Future Internet | Q1 (SCImago 2025 best quartile); recorded as Q2 at appraisal | No (see A) |
| [45] | Chizari et al. 2026 | Sensors | Q1 (SCImago 2025 best quartile); recorded as Q2 at appraisal | No (see B) |
| [46] | de Oliveira et al. 2025 | IEEE Access | Q1 (SJR) |  |
| [47] | Kateb et al. 2026 | Computers | Q1 (SCImago 2025) |  |
| [48] | Patil and Deore 2027 | Comput. Electr. Eng. | Q1 (SCImago 2025) |  |
| [49] | Manuel M L et al. 2026 | Comput. Electr. Eng. | Q1 (SCImago 2025) |  |
| [50] | Kumar et al. 2026 | Future Internet | Q1 (SCImago 2025) |  |
| [51] | Landauer et al. 2022 | ACM TOPS | Q1 (SJR) |  |
| [52] | Zhang et al. 2022 | IEEE/ACM Trans. Netw. | Q1 |  |
| [53] | Vitorino et al. 2023 | Comput. Secur. | Q1 |  |
| [54] | Rey et al. 2022 | Comput. Netw. | Q1 |  |
| [55] | Warnecke et al. 2020 | IEEE EuroS&P | Flagship IEEE security symposium |  |
| [56] | Umar et al. 2025 | J. Cloud Comput. | Q1 (SJR) |  |
| [57] | Erol and Demirci 2027 (SentineLLM) | Expert Syst. Appl. | Q1 |  |

The eight exceptions are Reddy and Kumar [7], Chhetry et al. [10], Sarhan et al. [11], Lo et al. [12], Engelen et al. [13], D'hooge et al. [14], Liu et al. [15] and Apruzzese et al. [16]. Five more sources in Sensors and Future Internet ([2], [44], [39], [45], [27]) were recorded as Q2 at the appraisal and treated as exceptions then. By the best SCImago 2025 quartile they are Q1, so they now meet the rule. Front. Big Data and Mobile Netw. Appl. were not re-checked against SCImago 2025, so Reddy and Kumar and Sarhan et al. stay listed as exceptions. Sources chosen or kept after drafting stay listed as such, whatever their tier.

## A. Sources kept under a recorded exception to the venue rule (8)

Each source was below the venue rule at the time, and was kept at the venue appraisal for the reason given. The tiers below are those recorded then. Four of the sources ([2], [44], [39], [27]) now meet the rule (see the venue table). All eight were found by the documented search, not chosen to fit a claim, but the decision to keep each was taken with its claims already written.

| Ref | Source | Venue | Recorded reason | Claims it supports in the paper |
|---|---|---|---|---|
| [2] | Rafique et al. 2024 | Sensors (Q2) | Prior review the paper must position itself against | Abstract and §1: the share of tabulated IoT detectors that report accuracy above 99% |
| [7] | Reddy and Kumar 2026 | Front. Big Data (Q2) | Closest prior review | §1: positioning against the nearest dataset-centric review |
| [12] | Lo et al. 2022, E-GraphSAGE | IEEE/IFIP NOMS (CORE B) | Seminal, representative GNN detector | §3 and Table 2, GNN row |
| [11] | Sarhan et al. 2022 | Mobile Netw. Appl. (Q1/Q2) | Defines the NetFlow feature set used by the NF-* datasets | §4.2: benchmarks built with different flow exporters; Table 4: exporter naming |
| [27] | Neto et al. 2023 | Sensors (Q2) | Original paper of the CICIoT2023 benchmark | §3: CICIoT2023 description and baseline F1 |
| [13] | Engelen et al. 2021 | IEEE S&P Workshops | Seminal audit of CICIDS2017, and no Q1 source reports the same correction | §4.1: over 25% of CICIDS2017 flows were artefacts; §5: dataset audits |
| [44] | Elangovan et al. 2026 | Future Internet (Q2) | Only peer-reviewed forward-in-time IoT evaluation in the corpus | §4.2 and Table 3: a 0.20 to 0.27 macro-F1 drop from 2017 enterprise traffic to 2023 and 2024 IoT traffic |
| [39] | Jin 2026 | Sensors (Q2) | Counter-evidence kept so that the review stays balanced | §4.2 and Table 3: adaptation from IP to BLE traffic near chance under leave-one-capture-out testing |

## B. Studies added after drafting, outside the documented search (10)

The first nine were suggested by a supervisor, who is not an author of the paper, during pre-submission review, and were checked before being cited. The last five of the nine were added in the final pre-submission checks. The tenth, Chhetry et al. [10], was found by a web search during a pre-submission check.

| Ref | Source | Venue | Claim it supports in the paper | Check |
|---|---|---|---|---|
| [32] | Pendlebury et al. 2019, TESSERACT | Proc. 28th USENIX Security Symp. (CORE A*) | §4.2, first sentence: time-consistent splits and realistic class ratios cut reported Android malware performance by up to 50% | Full text |
| [14] | D'hooge et al. 2022 | Proc. DIMVA, LNCS 13358 (CORE B; below the rule) | §4.1: the destination port alone classified flows in ten general NIDS datasets with 70% to 100% accuracy on class-balanced test sets | Full text |
| [31] | Kim et al. 2022 | Proc. AAAI 36(7), pp. 7194–7201 (CORE A*) | §4.1, last sentence (marked as outside scope): on SWaT and WADI, point-adjusted scoring can make a random anomaly score look state of the art | Publisher abstract and the arXiv full text (datasets SWaT, WADI, SMD, MSL, SMAP) |
| [45] | Chizari et al. 2026 | Sensors 26(11), 3610 (recorded as Q2; Q1 by best SCImago 2025 quartile) | §4.2 and Table 3: from CIC-IDS2017, UNSW-NB15 or source pairs to Edge-IIoTset, source-only macro-F1 was 0.50 to 0.56. With 1:10 labelled target flows, adaptation closed 63% to 93% of the gap to a target-trained model, but did not always beat training on the same target labels alone. Kept as evidence that runs against the paper's transfer conclusion | Full text (MDPI). Removal of identifier fields is not stated in the text consulted, so the split cell in Table 3 gives "–" for identifiers |
| [29] | Jacobs et al. 2022 | ACM CCS (CORE A*) | §4.1: a CICIDS2017 detector with F1 of 0.999 relied on IP time-to-live values, and on campus traffic it found no denial-of-service flows | Full text |
| [16] | Apruzzese et al. 2023 | IEEE SaTML (not ranked by CORE; below the rule) | §4.4: real attackers mostly use cheap tactics rather than gradient computations. Kept as the only peer-reviewed source in the corpus with evidence from practitioners on attacker behaviour | Full text |
| [8] | Goldschmidt and Chudá 2025 | Comput. Secur. (Q1) | §1: a survey of 89 network intrusion datasets lists mislabelling, class imbalance, missing train-test splits and inconsistent feature sets among their limitations | Full text |
| [15] | Liu et al. 2022 | IEEE CNS, pp. 254–262 (not ranked A* or A by CORE; below the rule) | §4.1: an audit found errors in attack orchestration, feature generation and labelling in CIC-IDS-2017 and CSE-CIC-IDS-2018. Kept because the pre-submission review named it and it is the only peer-reviewed audit of CSE-CIC-IDS-2018 labelling in the corpus | Full text, obtained by us |
| [9] | Kenyon et al. 2020 | Comput. Secur. 99, 102022 (Q1) | §1: an earlier dataset survey, cited for positioning. It finds that public datasets age quickly and that older ones are often heavily filtered and anonymised, with unrealistic event distributions | Full text, obtained by us |
| [10] | Chhetry et al. 2026 | Discov. Comput. 29, 1025 (Q2, SCImago 2025 best quartile; below the rule) | §1 and Table 1: the closest prior survey. It covers 168 studies and 13 datasets, runs its own cross-dataset transfer and metadata-leakage tests, and recommends chronological splits, leave-one-domain-out tests and leakage audits. It does not grade the reviewed studies by transfer or re-weight results to a stated attack prevalence. Kept because the paper must position itself against it | Publisher's web page, consulted for these points |

## C. Check of the 37 sources removed by the venue or date rule

**Question.** Does any removed source claim successful cross-dataset transfer or a field deployment?

**Basis of the check.**
- 19 abstracts were read in full through the database.
- 9 sources had been read in full text for the long review, so their recorded findings were used.
- 9 were judged on the title and the claim recorded for them in earlier drafts. Each is a review, an adversarial-attack study or an explanation study.
- The two sources removed for other reasons (atif2026, a preprint of unrecorded origin, and valeur2004, from C16) are not in the 37.

**Result.**

| Category | Count | Sources |
|---|---|---|
| Abstract claims cross-dataset generalization, but the full text trains and tests within each dataset | 1 | ioannou2026 (not cited) |
| Claims a field deployment | 0 | none |
| Reports failed transfer or leakage under disjoint splits | 5 | hossain2026, galal2026, ghausi2026, roy2026 and one other |
| Reports strong results under a chronological split within one dataset | 2 | alhalangy2026, obaidat2026 |
| Explicitly disclaims cross-dataset generalization | 1 | abbasi2026 |
| Hardware, edge or fog feasibility only, no field traffic | 4 | adjewa2026, alhafi2026, lawal2020 and one other |
| Within-dataset evaluation only | 14 | abdullah2026, altulaihan2024, dinh2026, houssel2024, lazzarini2023, menssouri2025, mohale2025, munilla2026, nayak2026, olanrewaju2025, rashid2023, sanchez2026, sun2024, tseng2024 |
| Review or survey, no primary transfer or deployment result | 6 | bakiri2026, mishra2025, sallam2026, termanini2026 and two others |
| Adversarial-attack study | 4 | apruzzese2022dtrap, catillo2024, sharma2024, sheatsley2022 |
| **Total** | **37** | |

Nine of these sources were removed as Q2 under an earlier version of the venue rule. Eight are in Sensors (adjewa2026, alhafi2026, altulaihan2024, gyamfi2022, ioannou2026, munilla2026, obaidat2026 and termanini2026) and one is in Future Internet (tseng2024). Both journals are Q1 under the final rule (best SCImago 2025 quartile). They were not restored, because none reports a cross-environment or field result and no statement in the paper depends on them.

**Notes on the sources that bear on the question.**

| Source | Basis | What it reports |
|---|---|---|
| ioannou2026 (Sensors, Q2) | Full text| The abstract reports a "cross-dataset validation across five benchmarks (BoT-IoT, CICIoT2023, ToN-IoT, UNSW-NB15, CIC-IDS2017)" with 98.40% minority-class accuracy on 250 pooled test attacks (246 of 250). The full text shows that each dataset was split 60:20:20 and the model was trained and tested within it. The 250 attacks are the test attacks of the five within-dataset runs, pooled to narrow the confidence interval. No model is tested on a dataset it was not trained on, so this is not a transfer result. The full text reports overall accuracy on benign and attack traffic. |
| abbasi2026 (IoT, Q2) | Abstract | Presents its framework "as a reproducible, bounded evaluation framework rather than evidence of cross-dataset generalization or robust portability". The official UNSW-NB15 split gave a 25.70% FPR. |
| alhalangy2026 (Information) | Abstract | Chronological splits within each of CICIDS2017, UNSW-NB15 and NSL-KDD (non-IoT), not across datasets. Reports better robustness than its baselines under drift and on held-out attack families. |
| obaidat2026 (Sensors, Q2) | Abstract | A chronological 80/20 split of CICIoT2023 gives 99.73% accuracy at 4.77% FPR. Detection of one held-out attack family is 85.26%, which the authors say "should not be interpreted as proof of broad zero-day detection capability". |
| adjewa2026, alhafi2026 | Abstract | Inference cost on a CPU, or a model designed for on-device use. Neither is deployed on a live network. |
| lawal2020 | Abstract | Fog framework evaluated on one IoT dataset. |
| hossain2026, galal2026, ghausi2026, roy2026 | Full text (long review) | Cross-dataset or disjoint-split results well below within-dataset results (in galal2026, for example, leave-one-device-out drops to 0.51). |

**Consequence for the paper.** This count and the full-text finding are recorded only here. ioannou2026 is not cited. The limitations paragraph says the venue filter may omit relevant work.

## D. Cited sources from the documented stream found by hand (14)

Of the 37 cited sources from the documented stream, 23 came from the logged queries (20 from C1 to C14, 3 from C15 and C16). Ismail et al. [43] was returned by both searches (C4 and C17). It is listed in Section I and is not counted in the 37. The other 14 were found by hand, 10 by known-item web lookups (W1 to W24) and 4 by known-item lookups made after the claims were drafted.

| Ref | Source | How found | Claims in the paper |
|---|---|---|---|
| [3] | Sommer and Paxson 2010 | Web, W18 | §1 critique; §4.3: a very small FPR can make a NIDS unusable |
| [4] | Arp et al. 2022 | Web, W10 | §1 and §4.1: pitfall rates; §4.3: per-class reporting |
| [13] | Engelen et al. 2021 | Web, W15 | §4.1: CICIDS2017 artefacts; §5 |
| [11] | Sarhan et al. 2022 | Web, W11 | §4.2 and Table 4: benchmarks use different flow exporters |
| [36] | Layeghy and Portmann 2023 | Web, W11 group | §4.2 and Table 3 |
| [21] | Mirsky et al. 2018 (Kitsune) | Web, W12 | §3 and Table 2, unsupervised row |
| [20] | Meidan et al. 2018 (N-BaIoT) | Web, W12 | §3 and Table 2, unsupervised row |
| [23] | Nguyen et al. 2019 (DIoT) | Web, W14 | Table 2, federated row; §4.2: the clearest field test |
| [24] | Ferrag et al. 2024 (SecurityBERT) | Web, W9 | §3 and Table 2, transformer row |
| [27] | Neto et al. 2023 (CICIoT2023) | Web, W3 | §3: CICIoT2023 description |
| [6] | Axelsson 2000 | Known-item lookup after drafting | §1 and §4.3: base-rate fallacy; Fig. 2 |
| [55] | Warnecke et al. 2020 | Known-item lookup after drafting | §3 and §4.4: explanation methods differ in accuracy and stability |
| [22] | Garba et al. 2024 | Known-item lookup after drafting | §3 and Table 2, hybrid and SDN row |
| [1] | Khraisat and Alazab 2021 | Known-item lookup after drafting | §1, first sentence |

**Main claims that rest only on hand-found sources.**
1. The base-rate argument as a citation (§1, §4.3) rests on Axelsson [6] and Sommer and Paxson [3]. The arithmetic in §4.3 and Fig. 2 holds independently of any source, and the inverted class ratio of Bot-IoT comes from its original paper [25].
2. The claim that IoT benchmarks were built with different flow exporters, and the Table 4 practice of naming the exporter (§4.2), rest on Sarhan et al. [11].
3. The only field evidence (§4.2) is DIoT [23], which raised no false alarms in one home over a week, with detection measured in the lab.
4. The claim that explanation methods differ widely in accuracy and stability (§3, §4.4) and the Table 4 practice of testing explanation fidelity, rest on Warnecke et al. [55].

All other main claims also rest on at least one source from the logged queries.

## E. Transfer study from the documented stream added to Table 3

| Ref | Source | How found | Change |
|---|---|---|---|
| [37] | D'hooge et al. 2020, J. Inf. Secur. Appl. 54, 102564 (Q1) | C4, rank 20. It is coded INC (eligible, passed the venue appraisal) in `records_log.csv`, so it was already one of the 64 sources | Added to Table 3 (general NIDS group) and §4.2. Models were trained on CIC-IDS2017 or CSE-CIC-IDS2018 (DoS and botnet classes) and tested on the other without retraining, after source and destination IP addresses were removed. Results were near-perfect within each dataset, but balanced accuracy across them was mostly 50% to 80%, with a best of 90% (linear SVM). It had been left out of the paper because Cantone et al. [35] covered the same dataset pair. |

## F. Studies found after drafting and excluded

| Source | Venue | Why excluded |
|---|---|---|
| Kus et al. 2022 (doi 10.1145/3494107.3522773) | ACM CPSS workshop at AsiaCCS 2022 (below the rule) | Evaluates one gas-pipeline Modbus dataset, so no model is trained on one dataset and tested on another. Industrial-control process data, outside the network-flow scope of §2 |
| Wolsing et al. 2022 (IPAL) | RAID 2022, pp. 510–525 | Re-applies published industrial detectors to several datasets, training and testing within each, so no model is tested on a dataset it was not trained on. Protocol and process-state detectors, outside the network-flow scope of §2 |

A suggested preprint (arXiv 2608.15761) was not added, because the paper cites only peer-reviewed sources.

## G. Audit of the 107 on-topic but uncited records

**Question.** Did leaving these records uncited hide counter-evidence on transfer, leakage or field results?

**First coding.** Each record already had a reason in `records_log.csv` and a one-line note. For 97 records (coded NS-R) the reason was that a cited source already supports the point, and for 10 (coded NS-W) that the evidence is weaker. All 107 were coded by evidence type and direction from the title and that note, and the abstract was read for the 6 records that touch cross-dataset transfer. Only 30 of the 97 NS-R notes name a source that is still in the final reference list of 57, so the notes record the reason at the time.

**Transfer check.** All 107 were then checked against the question used for C17 and C18, which asks whether the study trains on one environment and tests on another, and with what result (§4.2).

| Basis of the transfer check | Records |
|---|---|
| Also in C17 and C18, with the outcome taken from `ta_screening_log.csv` | 10 |
| Full text (nos. 36 and 48, obtained by us, and no. 103, Section 5.4 only) | 3 |
| Abstract | 93 |
| Title only (no. 33, no abstract found) | 1 |
| **Total** | **107** |

**The 10 records also in C17 and C18.**

| No. | C17/C18 ID | Source | Outcome |
|---|---|---|---|
| 28 | R00153 | Gutiérrez-Portela et al. 2023, IEEE Access | Include. Read in full and added to Table 3 as [40] (Section I). Contradicts in part, because IDSAI-trained models kept 89.7% to over 94% accuracy on Bot-IoT |
| 31 | R00016 | Hora et al. 2026, IEEE Access | Include. Read in full and added to Table 3 as [41] (Section I). Results only after fine-tuning on labelled target flows |
| 29 | R01523 | Alghamdi et al. 2026, Computers | Passed the venue filter, read in full and graded poor. It is one of the 45 poor of 61 (Section K). The first coding wrongly recorded its venue as below the rule |
| 34 | R01581 | Hossain et al. 2026, ICT Express | Read in full, but not a cross-environment test. The study merges CICIoT2023 and CIC-BCCC-NRC-TabularIoT-2024 and withholds attack classes for testing, so its 99.07% on unseen attacks is for held-out classes within merged data. The arXiv preprint (2609.26115) has no journal header and calls itself a thesis. The published version is in ICT Express (doi 10.1016/j.icte.2026.05.001), and Section K gives the table numbers in both |
| 71 | R00049 | Fares et al. 2025, IEEE Open J. Commun. Soc. | Read in full. Results come only after fine-tuning on each target (n/a) |
| 30 | R01538 | Eren et al. 2026, Electronics | Include, but removed by the venue filter, so not read in full. The abstract reports degradation across BoT-IoT, ToN-IoT and UNSW-NB15, which agrees with §4.2 |
| 42 | R00774 | Nayak et al. 2026, AICCONF | Include, but removed by the venue filter. The abstract reports a chronological split within ToN_IoT (AUC-ROC 0.994) and held-out attack families. This is a later-period result, which §4.2 reports separately |
| 43, 56, 64 | R01139, R00169, R01456 | Junar et al. 2026; Benaddi et al. 2025; Almadhor et al. 2025 | Excluded at title and abstract (E4) |

**Other records with a relevant finding.**

| No. | Source | Basis | Finding |
|---|---|---|---|
| 36 | Bharath et al. 2026, Discover Applied Sciences | Full text | A later-period split within one dataset, where the earliest 70% trains and the latest 15% tests (Sec. 8.6, 8.15, Table 9). Accuracy is 97.68% and F1 97.07%. There is no test on another dataset. It is outside C17 and C18, so it is not added to the later-period counts of Section K |
| 48 | Sharma et al. 2025, Scientific Reports | Full text | Each dataset is run on its own with a random 70/15/15 split. The UNSW-NB15 result is a separate experiment, not a test of the IoT-trained model |
| 103 | Boulkhiout et al. 2026, Stat. Optim. Inf. Comput. | Full text, Section 5.4 only | Section 5.4 re-runs the comparison on NSL-KDD, pooled and re-split. There is no transfer test |
| 94 | Khan et al. 2026, IEEE IAICT | Abstract | Cross-dataset test between CIC-IDS2017 and UNSW-NB15, neither of them IoT, so outside the question. Performance dropped sharply, in line with the general NIDS studies in Table 3 |
| 32 | Hameed et al. 2026, Kashf J. Multidiscip. Res. | Abstract | A review that discusses cross-domain generalizability but has no experiment of its own |
| 33 | Sharafaldin et al. 2018, ICISSP | Title only | The paper that introduced CICIDS2017, which is not an IoT dataset |

Of the 93 records checked from the abstract, 79 describe no test on another dataset, network or later period, 13 are reviews or surveys with no experiment of their own, and one (no. 94) tests across two non-IoT datasets.

**Evidence types after the check.** Two first codings were corrected. No. 36 moved from drift to a later-period split, and no. 71 from a within-dataset result to transfer learning with target labels.

| Evidence type | Count |
|---|---|
| Within-dataset detection result | 33 |
| Review or survey | 12 |
| Federated learning robustness or heterogeneity | 10 |
| Explanation method | 10 |
| Compression or lightweight model | 10 |
| Adversarial attack or defence | 7 |
| Drift or continual learning within one dataset | 5 |
| Hardware or edge resource test, no field traffic | 4 |
| Held-out attack family within one dataset | 3 |
| SDN or hybrid framework | 3 |
| Cross-dataset results (nos. 28 to 31, 34, 94) | 6 |
| Later-period split within one dataset | 1 |
| Transfer learning, target labels or fine-tuning only | 1 |
| Review reporting deployment evidence | 1 |
| Benchmark origin paper (CICIDS2017) | 1 |
| **Total** | **107** |

**Other records that bear on the question.**
- Five test drift or continual learning within one dataset (nos. 35 and 37 to 40). Each reports that drift lowers performance and that adaptation restores it. None trains on one environment and tests on another.
- Three claim success on held-out attack families within one dataset (nos. 41 to 43).
- One systematic review (no. 105, Fernández-Morales et al. 2026, IEEE Internet of Things Journal) finds one real-environment test among the 22 studies it reviews. This agrees with §4.2.

**Limits.** An abstract can leave out a test that the full text describes. No. 36 is an example, since its abstract mentions drift and only the full text shows a later-period split. The five drift records may hold similar splits. §4.2 would report such a split separately, so the main count would not change.

**Result.** None of the 107 is an uncounted transfer test that would change the main count of 45 poor among 61 decidable studies. The one IoT cross-dataset study left ungraded (no. 30) was removed by the venue rule, and its abstract reports degradation. None reports a field deployment.

**Consequence for the paper.** The result is recorded only here. Table 3 gains [40] and [41]. §4.2 reports two IoT-to-IoT studies ([40] and [43]) as indeterminate, because both report only accuracy.

## H. IEEE Xplore and Scopus searches, C17 and C18

**Queries.** Both were run by the first author and are given verbatim in "Search queries and record flow" above.
- C17, IEEE Xplore, All Metadata, 2020 to 2026. 1,078 results. The first export held 1,000 rows, the most IEEE Xplore exports at a time. The rest were exported later and screened too (Section K).
- C18, Scopus, title, abstract and keywords, articles and conference papers from 2020. 1,022 results.

| Code | Meaning | Count |
|---|---|---|
| WITHIN | Train and test within one dataset | 35 |
| TL-within | Transfer learning used as a training method, tested within one dataset | 17 |
| ADAPT | Adapts a model to an IoT target with target data and reports gains | 15 |
| XD-degraded | Tests on another dataset or environment and reports lower scores | 7 |
| XD-claims-transfer | Tests on another dataset and claims high accuracy without retraining | 2 |
| XD-finetuned-only | Reports results on another environment only after fine-tuning | 1 |
| XD-unclear | Tests on another dataset, with the direction unclear from the abstract | 3 |
| HELDOUT | Held-out attack families within one dataset | 5 |
| REVIEW | Review or survey | 6 |
| OFFTOPIC | Not network intrusion detection for IoT | 5 |
| NO-DETECTION-RESULT | No detection result reported | 1 |
| **Total** | | **97** |

**The 13 records that test on another dataset or environment.**

| ID | Year | Source (first words of title) | Venue | Code | Outcome |
|---|---|---|---|---|---|
| S8 | 2025 | A big data framework for scalable and cross-dataset capable ML in NIDS (de Oliveira et al.) | IEEE Access | XD-degraded | Read in full and added to Table 3 as [46] (Section I) |
| I16 | 2026 | From emulated IoT device to real-IoT device traffic (Hora et al.) | IEEE Access | XD-finetuned-only | Read in full and added to Table 3 as [41] (Section I) |
| I2 | 2025 | Intrusion detection in IoT and IIoT: comparing lightweight ML techniques (Ismail et al.) | IEEE Access | XD-claims-transfer | Read in full and added to Table 3 as [43] (Section I) |
| S45 | 2026 | A lightweight depthwise CNN with efficient attention optimized by Chinese Pangolin algorithm | Int. J. Intell. Eng. Syst. | XD-claims-transfer | Not cited, because the full text was not read and the venue is below the rule. The abstract reports 98.87% on ToN-IoT for a model trained on CICIoMT2024 with frozen weights |
| S1 | 2025 | Adaptable, incremental, and explainable NIDS for IoT (Cerasuolo et al.) | Eng. Appl. Artif. Intell. | XD-degraded | Read in full and added to Table 3 as [42] (Section I) |
| I26 | 2026 | Time-aware multi-entity graphs for IoT anomaly detection | APCT 2026 | XD-degraded | Not cited, venue below the rule. The abstract claims that graph models reduce the cross-dataset drop between CICIoT2023 and Edge-IIoTset. §4.2 mentions it as an index record |
| I8 | 2025 | Cross-dataset evaluation of lightweight one-class anomaly detectors for IoT networks | ICCIT 2025 | XD-degraded | Not cited, venue below the rule |
| I13 | 2026 | Cross-dataset evaluation of 1D-CNN and LSTM architectures | IEEE TENSYMP 2026 | XD-degraded | Not cited, venue below the rule |
| I17 | 2026 | Addressing cross-dataset data-drift in IoT intrusion detection via replay-guided adaptation | IEEE SmartIoT 2026 | XD-degraded | Not cited, venue below the rule |
| I37 | 2025 | Generalization performance of IoT IDS built on imp... | ICoDSA 2025 | XD-degraded | Not cited, venue below the rule |
| S23 | 2026 | CatBoost-based IDS with NearMiss resampling and Optuna optimization | Int. J. Comput. Netw. Appl. | XD-unclear | Not cited |
| S43 | 2024 | Encrypted malicious traffic detection based on NLP and deep learning | Comput. Netw. | XD-unclear | Not cited, direction unclear from the abstract |
| S46 | 2026 | Scalable and generalizable AI-based intrusion detection in AIoT: a review and lightweight ... | Int. J. Data Sci. Anal. | XD-unclear | Not cited |

**The 15 ADAPT records.** I4, I7, I10, I12, I14, I29 (= S6), I30, I36, I43, I45, I46, I47, S13, S35 and S36. Each adapts a model to an IoT target using target data and reports a gain. None of their abstracts says how the target data were split between adaptation and testing, so the gains cannot be compared with the zero-shot results in Table 3. They are recorded only here.

## I. Transfer studies read in full and added to Table 3

| Ref | Source | Found by | What the full text shows | Appraisal notes |
|---|---|---|---|---|
| [40] | Gutiérrez-Portela et al. 2023, IEEE Access 11, 70542–70559 | Section G, record 28 | The study builds a new testbed dataset, IDSAI, with 1 million samples (500,000 benign, 10 intrusion types with 50,000 each) and 19 features. IP addresses and ports are deleted. Within IDSAI, an 80:20 hold-out gave about 94% binary accuracy (92% multiclass). In scenario 3, models trained on IDSAI and tested on Bot-IoT traffic re-extracted to the same 19 features kept 89.74% (extra trees) to over 94% (XGBoost) binary accuracy | Contradicts the paper's transfer conclusion in part, so it was added. Only accuracy is reported. The attack classes of the two datasets differ, so labels were reduced to binary. The benign count given for the re-extracted Bot-IoT data could not be reconciled with the released Bot-IoT data [25], and the paper does not explain it. Not counted as chosen after drafting, because it was added for what the check found, and the §4.2 and §8 sentences were rewritten around it |
| [41] | Hora et al. 2026, IEEE Access 14, 47355–47365 | Section G, record 31, and C17 (I16) | The source is traffic from emulated IoT devices (EmuIoT-VT, 28,000 flows, 82 features). The target is CICIoT2023 pcaps re-extracted with the same workflow. Labels are binary, and identifiers that do not transfer were removed (not named). The model is fully fine-tuned on a target sample of 20% of the source size, split 70:15:15 at random. After fine-tuning, F1 was 0.967 (six-layer DNN), 0.962 (four-layer DNN), 0.956 (TabNet) and 0.801 (CNN) | No zero-shot result and no target-only baseline, so the study does not show how much the source data helped. Reported in Table 3 as "after fine-tuning only" and in §4.2 with that limit. Not counted as chosen after drafting, for the same reason as [40] |
| [46] | de Oliveira et al. 2025, IEEE Access 13, 129419–129431 | C18 (S8) | Binary labels, 44 flow features over 60-second intervals and a random 40:30:30 split. F-measure was 0.92 to 1.00 within each of UNSW-NB15, a CIC-IDS dataset and Bot-IoT. When models were trained on one and tested on another, it was 0.02 to 0.68, mostly below 0.35 | The flow extractor is not named, and removal of IP addresses and ports is not stated. The dataset named "CS-CIC-IDS" is cited to the CIC-IDS2017 paper. The paper's own ensemble combines classifiers trained on all three datasets, so it is not a cross-dataset test. Table 3 uses only the single-dataset results. Model selection used the test split. Counted as chosen after drafting, because it supports a claim that was already drafted |
| [43] | Ismail et al. 2025, IEEE Access 13, 73468–73485 | Both searches, C4 (rank 2, also C14, rank 2, coded INC in `records_log.csv`) and C17 (I2). Full text obtained by us | Each dataset has a random 70:30 split after resampling that keeps class proportions, with IP addresses and ports removed. Within TON_IoT, micro-F1 was 0.876 (decision tree) to 0.978 (LightGBM). For transfer, models were trained on TON_IoT with 7 shared features and the classes Normal, DoS and Backdoor, and tested on WUSTL-IIoT-2021. Accuracy was 96.25% (decision tree), 96.02% (bagging), about 93.3% (random forest, stacking) and 80.26% (LightGBM) | Runs against the paper's conclusion, so it was added. Only accuracy is reported for transfer. By the authors' account WUSTL-IIoT-2021 has fewer than 8% attack samples, so a detector that labels every flow normal would score above 92%. The random forest and stacking results are close to that. The text does not say whether the resampled or the original WUSTL data were used for testing. Not counted as chosen after drafting |
| [42] | Cerasuolo et al. 2025, Eng. Appl. Artif. Intell. 144, 110143 | C18 (S1), full text obtained by us (author version) | Edge-IIoT, TON_IoT and IoT-NID were re-extracted from raw traffic into biflows. The input is the first 10 packets of each biflow with 4 fields (packet length, inter-arrival time, direction, TCP window), so it has no addresses or ports. Labels were mapped to one shared set of classes. The split is a random 70:30 hold-out with 10 seeds. Binary F1 was 98.0% to 99.98% within each dataset. Across the six source-target pairs, binary F1 was 32.5% to 70.6% and AUC 46.0% to 80.3% | Supports the paper's conclusion, with one extractor and matched labels, so it is among the cleaner tests. Counted as chosen after drafting, because it supports a claim already drafted |

**Effect on the counts.** Table 3 grows from 9 to 14 studies. Thirteen test transfer without retraining, and Hora et al. [41] does not. Of the thirteen, eleven report poor transfer. The other two, Gutiérrez-Portela et al. [40] and Ismail et al. [43], report little loss but only in accuracy, and in Ismail et al. on test data that are over 92% benign. Seven of the fourteen transfer between IoT datasets, six of them without retraining. The five added studies are [40], [41], [42], [43] and [46], the same five that §2 describes as identified through later checks or the transfer search. Ismail et al. [43] had also been returned by C4. Chizari et al. [45], named during pre-submission review, is recorded in Section B and is not one of the five.


## J. Grading rule and sensitivity checks for Table 3

**Rule for "transferred poorly".** A study counts as transferring poorly if any reported cross-environment F1, macro-F1, AUC, balanced accuracy or attack recall falls below 0.80, or at least 0.15 below its within-environment value, so a study with mixed pairs counts as poor. Accuracy without a class-balanced baseline is indeterminate. Results reported only after fine-tuning are not counted.

Both cut-offs are working choices, not published standards. At an F1 of 0.80 a detector already makes one error for every two attacks it catches. A drop of 0.15 marks a detector that stays above 0.80 but has lost much of a near-perfect score. Studies that test more models or dataset pairs have more chances to fail the rule, and a detector that is weak in its own environment fails without any drop (see Section K, "Drop from the within-environment score").

| Ref | Study | Score used | Verdict |
|---|---|---|---|
| [33] | Rodríguez et al. 2026 | Average F1 above 0.99 within; below 0.50 across for every model except a multilayer perceptron | Poor |
| [34] | Bilal et al. 2026 | Macro-F1 up to 0.98 within; up to 0.30 lower across | Poor (drop of 0.15 or more) |
| [39] | Jin 2026 | Mean AUC by method 0.56 to 0.76 across (random windows) and 0.49 to 0.67 (LOCO) | Poor |
| [40] | Gutiérrez-Portela et al. 2023 | Accuracy 89.7% to over 94% across; no class-balanced metric | Indeterminate |
| [41] | Hora et al. 2026 | F1 0.80 to 0.97 after fine-tuning only; no zero-shot result | Not counted |
| [42] | Cerasuolo et al. 2025 | Binary F1 0.33 to 0.71; AUC 0.46 to 0.80 | Poor |
| [43] | Ismail et al. 2025 | Accuracy 80% to 96%, with under 8% attacks in the test data | Indeterminate |
| [44] | Elangovan et al. 2026 | Macro-F1 0.63 to 0.75 (0.84 to 0.96 within) | Poor |
| [45] | Chizari et al. 2026 | Source-only macro-F1 0.50 to 0.56 | Poor |
| [36] | Layeghy and Portmann 2023 | F1 0.00 to 0.95 across; supervised decay 56% | Poor (mixed pairs) |
| [46] | de Oliveira et al. 2025 | F-measure 0.02 to 0.68 across | Poor |
| [35] | Cantone et al. 2024 | Near chance for most pairs | Poor |
| [37] | D'hooge et al. 2020 | Balanced accuracy mostly 50% to 80% | Poor |
| [38] | Ha Thanh 2026 | Random forest attack recall 0 zero-shot | Poor |

Of the 13 studies tested without retraining, 11 are poor and 2 indeterminate.

**Sensitivity without sources chosen after drafting.** Removing the five rows of Table 3 for these sources ([46], [42], [44], [39], [45]) leaves nine studies. Hora et al. [41] reports results only after fine-tuning, so eight tested without retraining. Six of the eight transferred poorly ([33], [34], [35], [36], [37], [38]) and two are indeterminate ([40], [43]). Without these sources, some claims lose their only support or part of it.
- The forward-in-time result rests on [44].
- The evidence on adaptation without target labels rests on [39], with the CORAL result in [45].
- One of the two studies of labelled adaptation is [45]. Ha Thanh [38] remains.
- One of the three same-extractor studies with matched classes is [42]. Rodríguez [33] and D'hooge [37] remain.

**Claims resting on a single source.** These are the forward-in-time result (Elangovan et al. [44]), the flow-exporter cause (Sarhan et al. [11]), the unreliability of explanation methods (Warnecke et al. [55]) and language-model transfer (Erol and Demirci [57]).

**Adaptation without target labels.** Both studies below were read in full.

Chizari et al. [45] benchmark GGA (single source) and JSTN (multiple sources) as semi-supervised heterogeneous domain adaptation, with labelled target flows at ratios of 1:50, 1:10 and 1:5. They state that unsupervised heterogeneous domain adaptation is not evaluated. Their CORAL baseline uses no target labels. In setting C1 (CIC-IDS2017 to Edge-IIoTset), macro-F1 was 0.558 source-only, 0.669 with CORAL and 0.940 target-only. The paper reports this CORAL gain.

In Jin [39], under random splits, DANN gave modest gains that were not significant over 20 seeds. Domain-aware checkpointing gave about +0.053 target ROC-AUC over 3 seeds, also not significant, although the AP gains were. Under leave-one-capture-out testing, adaptation fell to near-chance ranking and could underperform simple baselines. The authors conclude that adaptation does not reliably close the gap.

The GGA and JSTN papers by Wu et al. (IEEE Internet of Things Journal; R00045 and R00010, records I45 and I10 of C17) were read in full in the complete screening (Section K). Both use labelled target samples, so they are not among the 61 decidable studies, and they are not cited.

**Deployment premise.** No source in the corpus reports how often IoT detectors are deployed without local tuning. The paper states the premise as an assumption (§1, §4.2) and says that, if vendors tune each deployment, the labelled-adaptation results matter more.

**Practices of Table 4 visible in the Table 3 coding.** This scoring uses only what Table 3 records. The other practices of Table 4 (prevalence re-weighting, alerts per host, evasion, explanations, device cost) were not coded for these studies. Every study reports a result on a dataset held out from training, by inclusion.

| Ref | Disjoint split (session, device, capture or time) | Extractor or feature set named | Identifier removal stated |
|---|---|---|---|
| [33] | No (partitions within, whole dataset across) | Yes (Zeek) | Yes |
| [34] | Yes (clients by device type) | No (40 shared features) | Yes |
| [39] | Yes (leave-one-capture-out) | Partly (same window statistics, but packet length comes from an HTTP field for IP and from the frame for BLE) | No |
| [40] | No (random) | Partly (19 Bot-IoT features) | Yes |
| [41] | No (random) | Partly (same workflow) | Yes, fields not named |
| [42] | No (random) | Yes (first 10 packets) | Yes (packet fields only) |
| [43] | No (random) | No (7 shared features) | Yes |
| [44] | Yes (forward in time) | No (shared released features) | Yes |
| [45] | Not stated (fixed target test set) | No | No |
| [36] | Not stated | Yes (NetFlow v2) | No |
| [46] | No (random) | No | No |
| [35] | No (random) | Partly (CIC and LycoS pairs) | Yes |
| [37] | No (cross-validated) | Yes (CICFlowMeter) | Yes (IPs) |
| [38] | No (random) | No (8 shared features) | Partly (IPs; ports kept) |

Three of the fourteen use a disjoint split, and four name one extractor for all datasets.

Kostas, Just and Lones (R01091, Computer Networks) was read in full in the complete screening and graded poor (Section K). It is counted among the 45 poor studies but is not cited.

## K. Complete screening of C17 and C18 and full-text grades 

Rule (§4.2 of the paper; "R1" in some notes): a study transfers poorly if any reported cross-environment F1, macro-F1, AUC, balanced accuracy or attack recall is below 0.80, or at least 0.15 below its within-environment value. Mixed results count as poor, including results of baselines and ablated models. Accuracy without a class-balanced baseline is indeterminate. Results after fine-tuning or with target labels are not counted. Unsupervised adaptation with an unlabelled target is graded.

Both authors took the following decisions.
- Later-period or capture splits of the same dataset are reported separately and not counted.
- Baselines stay under "mixed counts as poor", with a sensitivity count for the proposed model only.
- Values may be read from figures and image tables, but accuracy-only results stay indeterminate.
- The venue rule for journals is the best SCImago 2025 quartile.


**Screening.** One query each in IEEE Xplore (C17) and Scopus (C18) gave 2,203 records, and 1,685 remained after 518 duplicates were removed. Every title and abstract has a screening decision by the first author (column "Reviewer A") and a verification decision by the second author (column "Reviewer B (verification)") in `ta_screening_log.csv`. Screening reasons were recorded as short phrases naming the main ground for the decision. On exclude versus keep (include or unclear), the two agreed on 96.6% of records (Cohen's κ = 0.92), and the 57 disagreements were resolved. Reviewer B verified the records with Reviewer A's notes visible, so the decisions are not independent and many reasons in the log (columns "A reason" and "B verification reason") are identical. Then 899 excluded records were re-screened (864 excluded in both decisions and 35 excluded after a disagreement), and 31 were restored (21 and 10). This left 507 retained and 1,178 excluded records. The venue filter removed 291 of the 507. Of the other 216, 11 were already cited, which left 205 for full-text assessment (87 judged include and 118 judged unclear from the abstract). Both authors took part in the re-screen of the 899 records, and the log holds one decision per record for it (column "QC").

**The two batches.** The records were screened in two batches, with the same protocol. The table gives the counts of each.

| | First batch | Remaining IEEE Xplore records | Total |
|---|---|---|---|
| Rows exported | 2,022 (IEEE Xplore 1,000, Scopus 1,022) | 181 (IEEE Xplore) | 2,203 |
| Duplicate rows | 411 | 107 (matched records in the first batch) | 518 |
| Records screened | 1,611 | 74 | 1,685 |
| Include / unclear | 209 / 295 | 0 / 3 | 209 / 298 |
| Excluded | 1,107 | 71 | 1,178 |
| Disagreements | 57 | 0 | 57 |
| Excluded records re-screened | 828 (793 excluded by both, 35 after a disagreement; 100 random, 728 matching keyword signals) | 71 (all; excluded by both) | 899 |
| Advanced by the re-screen | 31 | 0 | 31 |
| Decision log | `ta_screening_log.csv`, R00001 to R01611 | `ta_screening_log.csv`, R01612 to R01685 | |

**Venue filter.** Of the 507 advanced records, 216 passed the venue rule (97 include, 119 unclear) and 291 were removed. Of the 3 records advanced from the second batch, one passed (IEEE Transactions on Industrial Informatics, unclear). The other two appeared at GLOBECOM (CORE B) and the Conference on Advanced Cloud and Big Data (unranked). The result for each record is in column "Venue filter" of `ta_screening_log.csv`. Eleven of the 216 are already cited. We obtained the full texts of the other 205, and all were read. The first author assessed the 118 judged unclear first, and the second author then re-checked them. The log records only the grade after the re-check.

Four conference papers passed the filter before their CORE ranks were confirmed and fall below the rule: R00274 (IFIP Networking, B), R00023 (TrustCom, B), R00803 (IJCNN, B) and R01529 (HICSS, not ranked since 2020). They were read in full and stay in the 205, but none is among the 61 decidable studies. Their full-text grades are joined to their records in the screening log and do not add screening rows or reviewer checks.

Five of the 205 are cited in the paper. One is Erol and Demirci [57] (R01198, poor). The other four, listed at the start of this supplement, were chosen after drafting as examples: Kateb et al. [47] (R01396), Patil and Deore [48] (R01514), Manuel M L et al. [49] (R01124) and Kumar et al. [50] (R01443).

One further study, IoTEnsemble (R01486, ESORICS 2022, CORE A), met the venue rule but was removed in error because its record names only the series (LNCS). We were unable to obtain the full text at the time, so it was not graded and is not in any count.

### Counts

| Group | 87 judged include | 118 judged unclear | All 205 |
|---|---|---|---|
| Poor | 39 | 6 | 45 |
| Not poor | 11 | 5 | 16 |
| Indeterminate (accuracy only or no gradable value) | 3 | 6 | 9 |
| Later period or held-out capture of the same dataset only | 10 | 4 | 14 |
| Target labels or fine-tuning only (n/a) | 11 | 14 | 25 |
| No cross-environment test at full text | 13 | 83 | 96 |
| Total | 87 | 118 | 205 |

In total, 70 studies were graded without target labels. Of these, 61 are decidable, and 45 of the 61 are poor (74%).

Of the studies whose own method adapts without target labels, 7 of 13 meet the rule. Of the 14 later-period or capture studies, the main model meets the rule in 5 (R00983, R01095, R01223, R01331, R01409), falls short in 8 (R00325, R00617, R01074, R01097, R01287, R01295, R01482, R01579), and one reports accuracy only (R00200).

### Alternative counts

| Reading | Poor / decidable | Indeterminate |
|---|---|---|
| As in the paper, all 205 (baselines count, figures read, accuracy-only indeterminate, later-period separate) | 45 / 61 | 9 |
| Only each study's own proposed model graded (all 205) | 34 / 61 (56%, 95% Wilson interval 43% to 67%) | 9 |
| Cut-off of 0.70 on the cross-environment score, no drop criterion (all 205) | at least 32 / 61 | 9 |
| Without the four studies on sensor, process or URL data (all 205) | 44 / 57 | 9 |
| Table 3 of the paper (14 studies, separate set) | 11 / 11 decidable of 13 tested without retraining | 2 |

**Size of the shortfall.** Among the 45 poor studies, at least one counted cross-environment score (F1, macro-F1, AUC, balanced accuracy or attack recall, for any tested model, baselines included) was below 0.70 in at least 32 and below 0.50 in at least 25. Values read from figures are included. Below 0.50 (25): R00043, R00054, R00143, R00165, R00240, R00334, R00382, R00429, R00570, R01024, R01080, R01091, R01131, R01145, R01157, R01284, R01396, R01405, R01414, R01445, R01468, R01497, R01514, R01523, R01584. From 0.50 to below 0.70 (7): R00106, R01047, R01152, R01164, R01316, R01337, R01512. The other 13 are not counted here. In 11 (R00029, R00487, R00515, R00584, R01031, R01039, R01209, R01443, R01473, R01528, R01565) the lowest recorded score is 0.70 or higher. In R01055 the lowest score is not recorded, and in R01198 it is uncertain whether the lowest score (0.66, a baseline) comes from a cross-dataset test.

**Drop from the within-environment score.** For 19 of the 45 poor studies, the screening log or the tables below record a cross-environment score at least 0.15 below a within-environment score on the same metric. This coding uses the recorded values and was not repeated from the full texts.

| Recorded evidence | Count | Studies |
|---|---|---|
| Drop of at least 0.15 on the same metric | 19 | R00143, R00240, R00334, R00382, R00570, R00584, R01031, R01039, R01047, R01080, R01091, R01157, R01284, R01316, R01396, R01414, R01443, R01514, R01565 |
| Drop smaller than 0.15 | 2 | R00515, R01209 |
| Own model drops by less than 0.15, and the failing baselines have no within-environment score of their own recorded | 4 | R01152, R01337, R01445, R01473 |
| Within-environment result recorded only as accuracy or in words | 8 | R00106, R00165, R00487, R01198, R01405, R01468, R01523, R01528 |
| No within-environment score recorded | 10 | R00029, R00043, R00054, R00429, R01024, R01131, R01164, R01497, R01512, R01584 |
| Other: failing baseline scores not recorded (R01055); score already below 0.80 when trained on site, pairing unclear (R01145) | 2 | R01055, R01145 |
| **Total** | **45** | |

For R00143, the log notes that the paper does not say whether the trained model or only the selected features were moved to the target.

**Studies set aside for target labels or fine-tuning.** For 8 of the 25, the log or the tables below record an F1, macro-F1 or recall after adaptation. All recorded scores are 0.86 or above in six (R00250, R00329, R01341, R01452, R01507, R01594), and some fall below 0.70 in two (R01469, R01597). None of the 25 has such a score recorded before adaptation, so the gain from the labels is unknown.

### Studies first graded Unclear and re-graded

| ID | New grade | Source of the value | Evidence |
|---|---|---|---|
| R00334 | Poor | image table | CZ-ResViT has F1 0.82 (CICIoT2023) and 0.81 (IoTID20) vs within F1 0.97-0.98, a drop >=0.15. CNN, ResNet and ViT have F1 0.32-0.77 (Tables 13-14, image tables). |
| R01024 | Poor | figure | In open-set UDA, OSDN has F1 0.627-0.90 and the baselines 0.26-0.48 (Fig. 6, F1 printed on the plot). |
| R01423 | Not poor | figure | Leave-one-domain-out multi-source F1 is 0.909-0.937 for pooled, CORAL-P and MMD-WE, against a within macro-F1 of 0.928 (Fig. 7(b), values printed on bars). Single-source transfers have accuracy only. |
| R01427 | Not poor | text | Averaged over all transfers, the six UDA methods have macro-F1 0.88-0.96 and minority recall 0.86-0.95 (Table 5, text). The no-adaptation baseline has accuracy only, at 0.75-0.78 (indeterminate). F1 per pair is not reported. |
| R01468 | Poor | text | DDoS Botnet IoT -> UNSW-NB15 has F1 0.39 and precision 0.32, and the reverse has F1 0.99 (abstract and Table 11, text). |
| R01497 | Poor (baselines only) | text | The proposed model has F1 89.73% and 84.10%, the best baseline (GGA) 79.00% and 75.70%, and the ablated DANN 55-59% (text and Table 5). |
| R01523 | Poor | text | Cross-dataset F1 is 0.41-0.92 and ROC-AUC 0.52-0.95, with F1 0.41 for N-BaIoT -> BoT-IoT (Table 9, text). |
| R01537 | Not poor | text | WUSTL-EHMS-2020 is fully held out, with no samples used for training or model selection. TPR and TNR are both 0.996, so balanced accuracy is 0.996 (Results text and Fig. 3 confusion matrices). |
| R00043 | Poor | image table | In unsupervised HDA, ABRSI has F1 0.51-0.88 (avg 0.70) and the nine baselines 0.34-0.67 (Table III, image table). AUC is 0.42-0.86 (Table IV). |
| R00054 | Poor (baselines only) | figure | With an unlabeled target, the proposed model has F1 0.905 and 0.89, and the baselines 0.33-0.79 (GGA 0.757, 0.79). The values are printed in the tables of Figs. 4-5. |
| R00429 | Poor | figure | In unsupervised DA, IADA has CMRI recall of about 0.73 on G->W. DANN has about 0.10 on NMRI and 0.01 on CMRI (per-attack recall read off Fig. 5). |
| R01047 | Poor | figure | Cross-dataset macro-F1 is about 0.58-0.76 for all nine models, including CITRON-Lite at 0.76 (read off Fig. 10(a)). The drop is 0.18-0.32 (Fig. 10(b)). |
| R01164 | Poor | text | In unsupervised DA on TriHID, ADAR has F1 0.706-0.782 and ABRSI 0.926-0.964 (Table 19, text). This is a benchmark paper, and ADAR is treated as the baseline. |
| R01357 | Exclude (not a cross-environment test) | text | The pipeline is retrained on each external dataset with an 80/20 split (Sec. 6.5.1). No model is trained on one dataset and tested on another. |
| R01501 | n/a (target labels used) | text | The first reading took the target samples as labelled, which the re-check corrected. Training uses labelled source data and unlabelled target data with predicted labels (pp. 10-11, 14), and 10 or 20 target samples per category are selected. Own F-score 0.957-0.961 on Dataset IV. Changed to not poor by the re-check. |

The check found that two studies graded Unclear give their cross-dataset F1 in the text (R01468, R01523), one retrains on each external dataset (R01357), and one was first read as using labelled target shots (R01501), which the re-check corrected. The other first-pass grades were re-checked later (next section).


### Grade check

This check covered the quoted values of all 34 first-pass decided grades and of the 7 still indeterminate studies. It also searched the 31 studies already graded as later-period only, fine-tuned or target labels only, or without a cross-environment test for any cross-environment result without fine-tuning, using terms such as zero-shot, without fine-tuning, cross-dataset, and trained on ... tested on. Wherever one was found, the passage was read. The 15 re-grades in the section above were made from the PDFs earlier and were not repeated. Seven grades changed. 

| ID | Grade before | Grade now | Source | Evidence |
|---|---|---|---|---|
| R01443 | Not poor | Poor | text | Cross-dataset recall is 81.25% and 82.67%, against within-dataset recall of 99.66% (CICIoT2023) and 99.39% (DIAD), a drop of at least 0.15. F1 is 89.46% and 90.38% (Table 14, text). |
| R01445 | Not poor | Poor (baselines/ablations only) | text | From BoT-IoT to IoT-23 and ToN-IoT without recalibration, the PCA(20) and variance baselines have F1 0.05-0.07 and AUC 0.58-0.64. The all-features ablation has F1 0.764 on ToN-IoT. The proposed TCN-Pred passes, with F1 0.878 vs 0.991 within (drop 0.11). Values are from the text of the section on feature selection. |
| R01473 | Not poor | Poor (baselines only) | text | In the zero-shot cross-dataset test, RF has F1 0.782 on 5G DDoS (XGBoost 0.801). The proposed ULTIMATE has recall 82.32% vs 94.55% within (drop 0.12), so it passes (Table 25, text). |
| R00325 | Poor | Temporal/capture only (poor) | image table | The isolated tests train and test on different sessions of IoT-NID only, with F1 0.031 for UDP S2 vs S3 and 1.000 for S2 vs S4 (Table II, image table). With no second dataset, this is a same-dataset capture split, reported separately. |
| R00505 | Exclude (not a cross-environment test) | Not poor | image table | Trained on SWaT and tested on WADI, the model has F1 0.8723 vs 0.9456 within (drop 0.07) and AUROC 0.912 vs 0.981 (Table XIV, image table). |
| R01198 | Poor (baselines only) | Poor | text | The proposed BART has class recall 0.7511 for OS fingerprinting (DoS 0.8337), which is below 0.80, so the proposed model also falls short (Table 20, text). |
| R01284 | n/a (fine-tuned only) | Poor | text | The zero-shot CIC-IDS2017 model has macro-F1 7.9% on TON-IoT and 5.1% on UNSW-NB15, against 95.4% within. Binary zero-shot attack recall on TON-IoT is 43.5% (Table 2 Part B and Sec. 4.6, text). |

The counts changed as follows. When only the proposed model is graded, the count goes from 30 of 47 to 32 of 48. The adaptation counts do not change (own method met the rule in 6 of 10, baselines fell short in 8 of 12).

| Group | Before | After |
|---|---|---|
| Poor | 36 | 39 |
| Not poor | 11 | 9 |
| Decidable | 47 | 48 |
| Later period or capture only | 5 | 6 |
| Fine-tuned or target labels | 15 | 14 |
| No cross-environment test | 13 | 12 |

### Second author's check of 65 studies

The second author checked 65 of the 87 studies judged include against the full texts. The grades are in column "Full text grade (second/re-check)" of `ta_screening_log.csv`. Compared with the preceding column ("Full text grade (first)"), 15 grades changed. Of these, 11 changed the outcome and 4 changed only whether the poor result comes from baselines or ablations alone.

| ID | Grade before | Grade after |
|---|---|---|
| R00124 | Unclear | No cross-environment test |
| R00133 | No cross-environment test | Target labels or fine-tuned only |
| R00167 | Unclear | Not poor |
| R00487 | Unclear | Poor |
| R01055 | Target labels used (n/a) | Poor (baselines only) |
| R01097 | Poor | Later period or capture only |
| R01207 | Poor | No cross-environment test |
| R01287 | No cross-environment test | Later period or capture only |
| R01528 | Unclear | Poor (baselines only) |
| R01553 | Unclear | No cross-environment test |
| R01581 | Poor | No cross-environment test |
| R00029 | Poor (baselines/ablations only) | Poor |
| R00584 | Poor | Poor (baselines only) |
| R01080 | Poor | Poor (baselines only) |
| R01164 | Poor (baselines only) | Poor |

### Re-check of the 22 studies

The first author re-read the 22 studies of the 87 that the second author had not checked. Five outcomes changed. Three later-period studies kept their outcome but had their label revised (R01223, R01295, R01482). The other grades were confirmed.

| ID | Grade before | Grade now | Evidence |
|---|---|---|---|
| R01501 | Target labels used (n/a) | Not poor | F-score is 0.957 to 0.961 (Tables 11-14). Algorithm 1 lists target labels as an input, but the training losses use only source labels and predicted target labels, so the grade stands. |
| R01090 | Fine-tuned only (n/a) | Indeterminate | Accuracy only, at 86.77% for the source-only model (Table 12) |
| R01409 | No cross-environment test | Later period only | Split by time inside CICIoT2023 (Section 4.2) |
| R01074 | No cross-environment test | Later period only | Split by time inside ToN-IoT |
| R00036 | Target labels used (n/a) | No cross-environment test | Source and target are random parts of the same IoT-23 data |

With R01501 included, 13 graded studies adapt to an unlabelled target. Their own method meets the rule in 7 (R00054, R00584, R01055, R01423, R01427, R01497, R01501) and falls short in 6 (R00029, R00043, R00382, R00429, R00487, R01024). The evidence for each grade is in columns "Notes" and "Full-text check note" of `ta_screening_log.csv`. For the 87 studies judged include, "Notes" often keeps the first-reading note, which can differ from the final grade (for example, "indeterminate" for a study later graded poor). Where they differ, the full-text check note and the table below hold.

### All 87 studies judged include

The grades of all 205 studies are in `ta_screening_log.csv` (columns starting "Full-text"). The "Test", "Mode", "Within" and "Cross" cells of the table below were filled at the first reading. Many of the notes come from the later checks described above and compare those cells with the paper. "Grade confirmed" means the check left the grade unchanged, and "first-reading" refers to those four cells. Where a note corrects a cell, the note holds.

| Group | ID | First author, year, venue | Test | Mode | Within | Cross | Verdict | Note |
|---|---|---|---|---|---|---|---|---|
| Poor | R00106 | A. Alssaiari, 2026, IEEE Access | UNSW-NB15 <-> CICIoT2023, 8 aligned features, 4 models, 5 seeds | zero-shot | accuracy 93.9% (UNSW), 91.5% (CICIoT2023), XGBoost | forward: no model beat 86.9% always-attack baseline; RF/XGB balanced accuracy 0.500; reverse: only SVM above 63.9% baseline (69.6%); best AUC 0.764 only after inverting XGBoost scores | Poor | Grade confirmed. The first-reading entry 'forward RF/XGB balanced accuracy 0.500' belongs to the reverse direction (Table 9/p.16). Forward BA is 0.501 (XGB) and 0.563 (RF). All cross F1/AUC values are far below 0.80. |
| Poor | R00240 | M. Z. Hussain, 2025, IEEE Access | UNSW-NB15 <-> CICIDS2017 (also Wormhole) | zero-shot (naive transfer); also DANN/MMD/DeepCORAL UDA | F1 ~0.99 (CIC) | naive CIC->UNSW F1 ~0.00, UNSW->CIC low; DANN CIC->UNSW F1 ~0.74 | Poor | Grade confirmed. Naive cross-dataset F1 is 0.00 and 0.67, and DANN reaches 0.74 (p.16-17), so all are <0.80. The first-reading values match. |
| Poor | R00334 | K. Nitrat, 2025, IEEE Open Journal of the Communications Society | IoT-23 -> CIC IoT 2023 and IoTID20 (zero-shot, unseen malware classes) | zero-shot | acc/P/R/F1 0.97-0.98 (Table 12) | accuracy 82% (CICIoT2023), 81% (IoTID20); F1 only in image tables 13-14 | Poor | Grade confirmed. The paper's own model stays above 0.80, but its F1 drops from 0.98 to 0.82/0.81, which is >=0.15 (Tables 10 & 13-14 p.15-16). The baselines are also <0.80. The first-reading values are correct, but the Cross cell gives accuracy only, not the F1 values. |
| Poor | R00570 | L. Almomani, 2026, IEEE Access | own MQTT payload corpus -> SecLists command-exec payloads and MQTTset benign | zero-shot (no retraining, no threshold recalibration) | malicious-class F1 0.887 (group-disjoint hold-out) | SecLists recall 0.296, F1 0.456; MQTTset benign FPR 0% | Poor | Grade confirmed. On the external SecLists attacks, recall is 0.296 and F1 0.456 (p.18). Both are far below 0.80, and F1 is >0.15 below the within value of 0.887. The first-reading values match. |
| Poor | R00584 | S. Krishnapriya, 2026, IEEE Access | 3x3 train-by-test matrix (UNSW-NB15, Edge-IIoTset, third corpus) | zero-shot (alignment off) and UDA with unlabeled target (alignment on) | macro-F1 ~0.97 | mean off-diagonal drop 0.183 without alignment (UNSW<->Edge -0.22); 0.101 with alignment (UNSW<->Edge -0.13) | Poor (baselines only) | The paper's own full model passes, with a minimum cross macro-F1 of 0.823 and a maximum drop of 0.134, which is <0.15 (Table 10 p.17). Only the ablation without alignment fails (0.734, drops up to 0.221), so the grade is Poor (baselines only). The first-reading values match. |
| Poor | R01024 | Wu J., Dai H., Kent K.B., Yen J., Xu C., Wang Y., 2024, ACM Transactions on Internet Technology | network-intrusion source (KDD/NSL/CIC) -> IoT target (e.g. K->G, N->W, C->B) | open-set UDA, unlabeled target | not reported | ACC 53.8-76.2%, IND 63.1-90.1% (Table 1) | Poor | Grade confirmed. The first-reading Cross cell gives accuracy, which does not count, and the IND minimum is wrong. Table 1 (p.15) has IND 62.31 for C->W at O=0.66, not 63.1. The OSDN F1 in ACC-mode is 0.531. |
| Poor | R01039 | Yadav A.S., Pawar V., Yadav R., 2026, Cluster Computing | leave-one-dataset-out over NetFlow UNSW-NB15, BoT-IoT, CICIDS2018, ToN-IoT; blind NF-UQ-NIDS-v2 | zero-shot (no retraining) | F1 98.53%, AUROC 98.57% | held-out accuracy 0.77-0.94; F1 0.74-0.86 (UNSW 0.75, CIC2018 0.77, ToN 0.74); NF-UQ macro-F1 0.82 | Poor | Grade confirmed. Three held-out macro-F1 values are below 0.80 (Table 7 p.16). The first-reading values match. |
| Poor | R01055 | Wang Q., Shang J., Huang W., Cheng Y., Zhang B., 2026, Cluster Computing | NetFlow v2 public datasets -> other NetFlow dataset (two cross-domain groups) | semi-supervised DA with labeled target samples | accuracy up to 97.82% single-domain | accuracy 92.84% and 94.16% (Tables 4-5) | Poor (baselines only) | The target is unlabelled, and pseudo-labels are used on it (Sec 3.3 p.9). The first reading calls the values accuracy, but Tables 3-5 (p.11) report F1. The numbers 92.84/94.16/97.82 match. |
| Poor | R01080 | Mahbub M., Riasat M.T., Hamid T., Sutradhar S.C., Khan M.S.A., 2026, Discover Internet of Things | IoT intrusion dataset (source) -> IoMT dataset (target) | zero-shot ("Normal" column) and feature-driven DA | not reported in text | no-DA F1: LR 0.79, RF 0.87, DT 0.92, MLP 0.78; with DA 0.09-0.94 depending on method | Poor (baselines only) | The proposed CWD model uses target class labels (classwise alignment and training on S-hat U T), so its results are excluded. The failing results that count are the classifiers without DA and the unsupervised DA baselines. The first reading says the within value is 'not reported', but Table 4 (p.19) gives a target 10-fold F1 of 0.958-0.975. |
| Poor | R01131 | Oladejo O., Ahmed A.A., 2026, Computers | CICIoMT2024 -> CICIoT2023 and IoT-23 (aligned features) | zero-shot | not stated in text | CICIoT accuracy 11.8-89.1%, FNR 35.7-73.5%; IoT-23 accuracy 33.3%, F1 0.167 for every model (all predicted as one class) | Poor | Grade confirmed. The first-reading values match Tables 1 and 10 (Table 10 is on PDF p.13). |
| Poor | R01145 | Tien C.-W., Huang T.-Y., Chen P.-C., Wang J.-H., 2021, Computers | public Modbus reference dataset -> factory Sites A and B | zero-shot (autoencoder trained on reference) | site-trained F1 A 0.37-0.57, B 0.78-0.98 (Tables 9-10) | F1 A 0.57 / 0.15, B 0.78 / 0.98 (Table 11) | Poor | Grade confirmed. Cross F1 is below 0.80 for Site A with both feature sets and for Site B with FS3 (Table 11 p.11). The first-reading within and cross values match. |
| Poor | R01152 | Nouman M., Ujjan R., Hassanu M., 2026, Future Internet | BoT-IoT (benign) -> IoT-23 and ToN-IoT | zero-shot (no retraining or threshold recalibration) | BoT-IoT AUC 0.9996, F1 0.992 | beta-VAE AUC 0.988 / 0.947, F1 0.942 / 0.873; baselines AUC 0.58-0.81 (AE, RF, SVM, IF) | Poor (mixed: proposed model not poor) | Grade confirmed. The paper's own beta-VAE passes (lowest cross F1 0.8732, drop 0.12). The baselines (Table 2 p.18) and the ablation without feature selection (Table 4 p.20) fail. The first-reading values match. |
| Poor | R01157 | Prazeres N., Costa R.L.D.C., Santos L., Rabadão C., 2023, Intelligent Systems with Applications | IoT-23 <-> MQTT-IoT-IDS2020 (shared features, IPFIX flows) | zero-shot | F1 0.967-0.979 (IoT-23), 0.815 (MQTT) | F1 0.185-0.189 (IoT-23 -> MQTT), 0.355 (MQTT -> IoT-23) | Poor | Grade confirmed (Table 7 p.11). The first-reading values match, but the 0.189 cross and 0.967 within figures come from the federated model trained on both datasets (Table 10), not from training on one and testing on the other. |
| Poor | R01209 | Sengan S., Shieh C.-S., Horng M.-F., 2026, Scientific Reports | IoT-Flock <-> CICIoT2023 (healthcare IoT) | zero-shot (authors note transfer learning would be needed) | MiTM F1 80.72% (IoT-Flock) | MiTM F1 67.85% on CICIoT2023; overall drops 11.5-13.6 points | Poor | Grade confirmed as Poor, but on a different value. Cross recall in Table 6 (p.22) is 0.7893, which is < 0.80, while F1 0.8017 passes (drops 12.6/3.3 pts). The first-reading MiTM F1 values (80.72% -> 67.85%) are per-attack results within one dataset, from Table 5 (p.21), not cross-dataset results. |
| Poor | R01396 | Kateb F., Khan O., Khan F.Q., 2026, Computers | six transfer scenarios among WUSTL-EHMS, UNSW-NB15 and Edge-IIoTset (IoMT) | zero-shot | F1 up to 1.000 (Edge-IIoTset), 0.968 | F1 0.238 (WUSTL->UNSW), best 0.603 (UNSW->WUSTL); 0.919 WUSTL->Edge with MCC 0.000 | Poor | Grade confirmed as Poor. The cross values match Table 8. |
| Poor | R01405 | Ren Z., Bao Y., 2026, Cluster Computing | ToN-IoT -> X-IIoTID (whole dataset, aligned common features) | zero-shot | closed-world >99% accuracy | AUROC 0.456-0.639 across methods; catch @5% FPR 0.1-69.7% | Poor | Grade confirmed as Poor. The values match Tables 11-13. |
| Poor | R01443 | Kumar S., Khare S., Chopra I., Gupta J.K., Kumar D., Khoh W.H., Khan F., Sharma V.K., 2026, Future Internet | CICIoT2023 <-> CIC IoT-DIAD 2024 (common features, source-fitted preprocessing) | zero-shot (no target data for development or thresholds) | higher than cross (Sec. 3) | F1 0.895 / 0.904, recall 0.813 / 0.827, AUC 0.884 / 0.897, FPR 10.8-12.4% | Poor | Grade confirmed as Poor. Recall drops by 0.184 and 0.167 from the within value, both >=0.15. The F1 and AUC drops are <0.15. |
| Poor | R01445 | Nouman M., Hassanu M., Ujjan R., 2026, Future Internet | benign BoT-IoT -> IoT-23 and ToN-IoT, fixed threshold | zero-shot (no recalibration) | BoT-IoT F1 ~0.96-0.98 | TCN-Pred F1 ~0.88-0.97, AUC >0.93; beta-VAE FPR 22-65% | Poor (baselines/ablations only) | Grade confirmed as Poor (baselines only). TCN-Pred passes (ToN F1 drop 0.11), and the baselines and ablations fail. The first-reading within 'F1 ~0.96-0.98' and the upper cross value of '0.97' do not match the paper (0.991 and 0.879-0.940). The 22-65% FPR belongs to the window-calibrated TCN-VAE, not the beta-VAE. |
| Poor | R01468 | Mazroa A.A., 2026, Scientific Reports | DDoS Botnet IoT <-> UNSW-NB15 | zero-shot (train on one, test on the other) | near-perfect in-domain | values shown only in Fig. 4a | Poor | Grade confirmed as Poor, with F1 0.39 for DDoS->UNSW. The first reading says the values appear only in Fig. 4a, but Table 11 lists them. The UNSW->DDoS F1 of 0.99 in Table 11 conflicts with Fig. 4a (~0.50). |
| Poor | R01473 | Saidane S., Telch F., Shahin K., Gkonis P., Granelli F., 2026, Array | three datasets (incl. CICIDS2017, IoTID20, 5G) without fine-tuning | zero-shot | F1 0.910 +/- 0.005 (attack-scenario tests) | F1 0.8975-0.9628; IoTID20 recall 0.9455 | Poor (baselines only) | Grade confirmed as Poor (baselines only). ULTIMATE passes (recall drop 0.12), but RF fails with F1 0.782 on 5G. The first-reading within 'F1 0.910 +/- 0.005 (attack-scenario tests)' is really the IoTID20 test value, since the attack-scenario F1 range is 0.808-0.920. The cross values match. |
| Poor | R01497 | Wang Q., Liu X., Cheng Y., Cheng Y., Zhang B., 2026, Cluster Computing | UNSW-NB15 -> ToN-IoT; NSL-KDD -> BoT-IoT | UDA with pseudo-labels (unlabeled target) | not stated | accuracy: proposed 89.73% (UNSW->ToN); baselines 37-79% | Poor (baselines only) | Grade confirmed. The Cross cell calls the metric 'accuracy', but Tables 3-5 (p.8-10) report F1 (Sec 4.4). It also omits NSL-KDD->BoT-IoT 84.10%. |
| Poor | R01523 | Alghamdi A., Dardouri S., 2026, Computers | CIC-IoT2023, BoT-IoT, N-BaIoT pairwise (10 harmonised features) | zero-shot | high intra-dataset accuracy | values only in heatmap (Fig. 8); text: N-BaIoT -> BoT-IoT drops significantly, lower AUC/F1 than accuracy | Poor | Grade confirmed. The first-reading Cross cell says the values appear only in heatmap Fig. 8, but Table 9 (p.23) gives F1 0.41-0.92 and ROC-AUC 0.52-0.95. The Within cell gives accuracy only. |
| Poor | R01528 | Li S., Alserhani F.M., Petwal H., Alotaibi A.M., 2026, Scientific Reports | CIC-IDS2017 <-> BoT-IoT (and others) | zero-shot | accuracy ~99% | accuracy: proposed 95.4%, SVM 84.5%, RF 87.3%, CNN 89.6%, LSTM 90.8%, Transformer 92.1% | Poor (baselines only) | Table 10 (p.20) also reports recall and F1. The SVM baseline has recall 79.2%, which is < 0.80, while the proposed model passes (F1 94.0). |
| Poor | R01584 | Haiba B., Rafalia N., 2026, Computers | Cassavia-like <-> Guarascio-like SIM-tagged flows (SIM-grouped) | zero-shot (benign-only autoencoder) | in-domain PR-AUC high | Cassavia -> Guarascio PR-AUC 0.93; reverse PR-AUC ~0.5 | Poor | Grade confirmed as Poor, but on counted metrics and not on PR-AUC. In Table 5 (p.10), TDAE recall is 0.712 (FAR 5%) and 0.000 (FAR 1%), both < 0.80. The first-reading Within entry 'in-domain PR-AUC high' is not reported in the paper. The cross PR-AUC values match. |
| Poor | R00029 | Q. Wang, 2026, IEEE Transactions on Industrial Informatics | K->B, N->T, C->B (KDD/NSL-KDD/CICIDS -> BoT-IoT/ToN-IoT) | adversarial DA, unlabeled target (class-level discriminators) | not reported | C->B precision 0.898, F1 0.891 (GGA baseline F1 0.790); ablations accuracy 70.8-77.1% | Poor | In Table VII (p.9) the paper's own model has F1 0.796 on K->W (NSL-KDD -> water tank), which is <0.80, so the grade is Poor and not baselines only. The first-reading entry 'C->B F1 0.891, prec 0.898, GGA 0.790' in fact gives the N->T values (Table III p.7). The model's own F1 on C->B is 0.821 (Table IV p.8). |
| Poor | R00043 | J. Wu, 2023, IEEE Internet of Things Journal | network-intrusion domains -> IoT intrusion domains (heterogeneous features) | unsupervised heterogeneous DA | not reported |  | Poor | The first-reading Cross value (accuracy) is wrong. Image Tables III/IV (p.10) give F1 and AUC, and on three of four tasks the paper's own model has F1 0.51-0.70 and AUC 0.59-0.70, well below 0.80. |
| Poor | R00054 | Q. Wang, 2024, IEEE Internet of Things Journal | NSL-KDD -> UNSW-BoT-IoT; UNSW-NB15 -> UNSW-ToN-IoT | conditional adversarial UDA, unlabeled target | not reported | accuracy 0.902 (GGA 0.927); other metrics higher than GGA per text | Poor (baselines only) | Grade confirmed. The Cross value (accuracy 0.902, GGA 0.927) is correct, but it leaves out the counted F1 values printed in the data tables of Fig.4-5 (0.905/0.89 for the proposed model, and as low as 0.33 for baselines). |
| Poor | R00165 | T. Timucin, 2026, IEEE Internet of Things Journal | NetFlow source dataset -> NF-ToN-IoT-V2 | zero-shot; also frozen encoder + new head on ~2% target | high weighted F1 in-domain | zero-shot weighted F1 0.436; 0.958 after training a head on 2% of target | Poor | Grade confirmed. Zero-shot weighted F1 0.436 and macro F1 0.391 (Table VI p.7) are far below 0.80. The first-reading values match, though the Within cell is only qualitative. |
| Poor | R00382 | D. Di Monda, 2026, IEEE Transactions on Cognitive Communications and Networking | pairs among EdgeIIoT, InSDN and other NIDS datasets | UDA, unlabeled target; NoAdapt source-only baseline | source F1 high (worst-case source drop 1.12 pp) | Sec-CDAN target F1 66-98% across pairs; NoAdapt 23 pp lower on average | Poor | Grade confirmed. The paper's own model has target macro F1 0.66/0.78/0.79 (Fig.5 p.10), and the source-only NoAdapt falls as low as 0.17. All are <0.80 and >=0.15 below the source F1 of ~0.99. The first-reading values match. |
| Poor | R00429 | Y. Chen, 2023, IEEE Internet of Things Journal | ICS gas pipeline <-> water storage networks (G->W, W->G) | adversarial UDA, unlabeled target | not reported in text | accuracy 93.7% and 91.3% | Poor | Grade confirmed. Fig.5(b) (p.7) does show per-attack recall. IADA's CMRI recall on G->W is ~0.73 (<0.80), and the baselines are far lower. The first-reading Cross cell gives accuracy only. |
| Poor | R00487 | X. Yu, 2025, IEEE Transactions on Network and Service Management | single- and cross-domain scenarios (e.g. UN-C2: UNSW-NB15 -> CIC data) | heterogeneous UDA, unlabeled target | single-domain accuracy higher | NAEF accuracy above 85% on UN-C2; baselines unsatisfactory | Poor | Recall and F1 in image Table II (p.7) had been missed. The proposed NAEF has recall 0.783 on UN-C2, which is < 0.80. The first-reading entry 'accuracy above 85% on UN-C2' comes from the text and contradicts the accuracy of 0.821 in Table II. |
| Poor | R01047 | Yan L., 2027, Engineering Applications of Artificial Intelligence | ToN-IoT, Edge-IIoTset and an own IIoT testbed dataset ("domain shift" analysis) | unclear | high per-dataset accuracy | text claims smaller domain-shift effect; values only in figures | Poor | Grade confirmed. The first-reading cells hold no numbers. The Within cell says 'accuracy', but Fig. 10 gives macro-F1 of ~0.94 intra-dataset and ~0.76 cross-dataset for CITRON-Lite. Fig. 10 is on PDF p.15. |
| Poor | R01091 | Kostas K., Just M., Lones M.A., 2025, Computer Networks | isolated sessions and different datasets (e.g. Kitsune, IoT-NID, CIC-IoT) per attack type | zero-shot | CV F1 ~1.00 | final models F1 0.94-0.99 for ACK/HTTP/SYN/MHD/PS/UDP; Table 2 different-dataset F1 0.21-0.99 across models, OS attack best 0.69 | Poor | Grade confirmed. The paper's own best models fail for ARPS, BF and OSD on different datasets (Table 2 p.7). The first-reading values match, except that the dataset-test maximum is 1.000 rather than 0.99, which does not matter. |
| Poor | R01164 | Wu J., Wang Y., 2026, Expert Systems with Applications | TriHID benchmark: C/K/N network-intrusion sources -> heterogeneous IoT targets (HA-HE) | multi-source, semi-supervised, unsupervised and open-set DA | n/a | unsupervised DA accuracy 41.9-96.1% across methods and tasks (Table 18); open-set best average 82.4% | Poor | In Fig. 3 (p.10) even the best open-set method, OSDN (the authors' own prior method), has F1 0.638-0.789. The paper proposes no model of its own, so the failing results are not just baselines. The first-reading values match Tables 18/22-23. |
| Poor | R01198 | Erol A.G., Demirci S., 2027, Expert Systems with Applications | two cross-dataset scenarios with aligned feature space (SD-IoT datasets) | zero-shot after LoRA fine-tuning on source | high (standard scenario) | BART F1 0.963 and 0.876; RoBERTa 0.853; FT-Transformer 0.732; DNN 0.687; 1D-CNN FPR 0.546 | Poor | Grade confirmed as Poor. The 0.7511 is a zero-shot result of the proposed BART, but Scenario II tests two topology variants (5-IoT/10-IoT) of one SDN-dataset (Sarica & Angin), which is arguably the same dataset. The value that decides the grade is the cross-dataset BART F1 of 0.7364 on CICIoT2023 (Table 23). The first-reading entry 'DNN 0.687' follows the text, but Table 17 gives 0.6599 for DNN (0.6869 is 1D-CNN). |
| Poor | R01284 | Chao A., 2026, Journal of Network and Computer Applications | CIC-IDS-2017 -> TON-IoT and CICIoT2023 (serialized headers, no schema re-engineering) | lightweight fine-tuning on target | accuracy 97.7% | accuracy 90.7% (TON-IoT), 89.3% (CICIoT2023) after fine-tuning | Poor | Grade confirmed as Poor. The zero-shot tests that count are on TON-IoT and UNSW-NB15 (macro-F1 0.079/0.051, binary TON recall 0.435). Zero-shot on CICIoT2023 has accuracy only. The first-reading value of 90.7% (TON-IoT) is after fine-tuning and the 89.3% (CICIoT2023) is from a model retrained on CICIoT2023, so both are excluded. |
| Poor | R01414 | Martínez González B.A., Bermejo A.D., Pérez Sevilla M., Rincón Arango J.A., Urda D., 2026, Internet of Things (The Netherlands) | ToN-IoT <-> UBU-LAB testbed | zero-shot (direct cross-domain); also TL and FL | F1 97.5-97.9% (ToN-IoT), >=99.95% (UBU-LAB) | M1 on UBU-LAB accuracy 28.4-33.9%, F1 < 4.1% for all architectures | Poor | Grade confirmed as Poor. The values match Table 4. The fine-tuned M3/M4 results are excluded. |
| Poor | R01514 | Patil V.T., Deore S.S., 2027, Computers and Electrical Engineering | CICIoT2023, CICDDoS2019, TON-IoT pairwise (semantic feature alignment) | zero-shot | high within-dataset F1 | TON->CICIoT LR F1 0.994; RF/XGB/LGBM F1 0.67-0.69 (AUC 0.97-0.996); reverse LR F1 0.667, AUC 0.829 | Poor | Grade confirmed. A benchmark of standard models. Most cross F1 values are below 0.80 and >0.15 below the within F1. The first-reading values match Table 6, though the CIC-DDoS2019->CICIoT2023 F1 of 0.0010-0.7066 is not listed. |
| Poor | R01565 | Zhang H., Wen X., Ye J., Sun X., Huang W., 2026, Computer Networks | Leave-one-domain-out over four sub-datasets as federated clients; unseen domain tested zero-shot | zero-shot domain generalization | seen-domain recall ~0.94-0.97 | unseen-domain recall 0.844, 0.844, 0.778, 0.940 (Table 5); precision 0.85-0.96 | Poor | Grade confirmed. The held-out domains are different datasets, not partitions of one dataset, so the test counts as cross-environment. The unseen values match. Seen recall ranges over 0.918-0.968 (Group 4 is 0.918), not 0.94-0.97. |
| Not poor | R00103 | J. G. Almaraz-Rivera, 2022, IEEE Access | Trained on LATAM-DDoS-IoT + Bot-IoT (concatenated); deployed on authors SDN testbed (ONOS/Mininet) with new DoS/DDoS runs | zero-shot to new testbed; Bot-IoT transfer used last-layer retraining (fine-tuned, not counted) | accuracy 99.99% (DT, binary DoS, concatenated) | SDN testbed: accuracy 94.6%, precision 100%, recall 91.4%, F1 0.955 (Sec. IV-C) | Not poor | Grade confirmed. The SDN testbed is a separate environment (Mininet victims, new traffic) with no fine-tuning. The first-reading Within cell cites 99.99% accuracy for the DoS-concatenated model, but the deployed model is LATAM-Bot-DDoS-IoT, with within F1 98.888% (Table 7 p.9). |
| Not poor | R00378 | M. C. Ghanem, 2026, IEEE Open Journal of the Communications Society | CIC-DDoS2019 training day (12 Jan) -> testing day (11 Mar); live testbed (unseen captures, generators, gateway) | zero-shot (day-separated); testbed scenario transfer | accuracy 99.45% (Edge-IIoT), FNR 0.6% source random split | day-separated FNR 7.3% (recall ~0.93), accuracy -4 to -6 pp; testbed macro-F1 0.985 | Not poor | Grade confirmed. The live testbed is a separate capture environment tested without retraining, and all per-class F1/recall values are >= 0.948. The day-separated CIC-DDoS2019 split is a later period of the same dataset and is not graded. |
| Not poor | R01348 | Kanawade S., Deshpande N., Gite S., Dongre N., 2026, Discover Internet of Things | BoT-IoT + ToN-IoT -> CIC-IDS2018 infiltration/botnet flows | zero-shot | F1 0.942, AUROC 0.974 (zero-day subset) | F1 0.889, AUROC 0.931 | Not poor | Grade confirmed. The clean cross-dataset result passes with F1 0.889 (Table 7 p.19), and the first-reading values match. The 'within' value of 0.942 is the synthetic zero-day test, not a true within-environment test, but the drop is small either way. |
| Not poor | R01423 | Liu C., Yi T., Jing X., Ling Y., 2026, Scientific Reports | six IoT domains of the CDIS benchmark, single-source and leave-one-domain-out | zero-shot single-source; multi-source UDA (unlabeled target) | accuracy 92.86%, AUC 0.9825 | off-diagonal accuracy 89.6-93.7%; LODO 92.80% | Not poor | Grade confirmed. All counted cross F1 values are >=0.909, with a maximum drop of ~0.02 from the within value of 0.929. The first-reading accuracy values match the text. Fig. 7 is on PDF p.12 (Fig. 6 on p.11). |
| Not poor | R01427 | Ahmed M., Chen J., Latif A., Akpaku E., 2026, ACM Transactions on Internet Technology | CICIDS2018, CIC-DDoS2019, BoT-IoT, MAWIFlow (single-source to target) | UDA, unlabeled target; no-adaptation baseline | not reported in text | no-adaptation accuracy 0.75-0.78; UDA accuracy 0.97, macro-F1 0.96 (average) | Not poor | Grade confirmed. The paper gives no UDA F1 or recall per pair, only averages and per-dataset figures. The first-reading entry 'Within: not reported' overlooks the 'Trained on Target' accuracy of 0.97 in Table 4 (accuracy only). |
| Not poor | R01537 | Jodayree M., Ghafi A.K., Amiri S., Shaykholeslami P., 2026, Scientific Reports | CICIoMT2024 -> WUSTL-EHMS-2020 | unclear (WUSTL adds vital-sign features via adapters) | accuracy and macro-F1 98.40% (19-class) | accuracy ~99.6%, TPR/TNR ~99.6% | Not poor | The values pass. The first-reading within 'accuracy and macro-F1 98.40%' is wrong, because 19-class accuracy is 98.90% and macro-F1 98.40% (99.62%/99.30% for binary). Fig. 3 is on p.17. |
| Not poor | R01551 | Tanvir M.I.M., Nadia N.Y., Rabby H.R., Arif M.H., Nur K., Ghose D., 2026, Scientific Reports | healthcare IoT dataset -> TON-IoT | zero-shot (external benchmark) | in-domain (healthcare IoT) high | accuracy 95.1%, F1 0.942, AUC 0.959 | Not poor | Grade confirmed. All cross F1 values are >=0.869, and the largest drop is 0.061 (RF 0.936->0.875). The first-reading within entry 'high' is not a value (Table 3 gives F1 0.983). The tables are on p.13. |
| Not poor | R00167 | H. Ibrahim, 2026, IEEE Internet of Things Journal | pairwise among IoTForge, ToN-IoT, IoT-CAD, WUSTL-IIoT-2021 | zero-shot (no fine-tuning) | accuracy 96-98.6% | accuracy 86.78-92.45%, average drop 7.25 pp | Not poor | The F1 and recall values in image Table XXIX (p.16) had been missed. All counted cross values are >=0.80 with drops <0.15. The first-reading accuracy values match. |
| Not poor | R00505 | L. A. C. Ahakonye, 2026, IEEE Internet of Things Journal |  |  |  |  | Not poor | Grade confirmed as Not poor from Table XIV (p.15). Cross F1 is 0.8723, which is >= 0.80 and 0.073 below the within value of 0.9456. The first-reading cells are empty, so the values in this note apply. |
| Not poor | R01124 | M L A.E.M., S P., Thirumalaisamy M., Kaliyaperumal P., Balusamy B., Benedetto F., 2026, Computers and Electrical Engineering | CIC IoT 2023 <-> CIC IoT-DIAD 2024 | zero-shot | accuracy 99.18%, F1 99.58% | accuracy 92-95%, F1 ~0.93, recall 0.928 | Not poor | Grade confirmed. All cross F1/recall values are >= 0.92 with drops < 0.07 (Table 15 p.28). The first-reading values match. The cross recall of 0.928 is for the 2023->DIAD direction, and the reverse is 0.920. |
| Not poor | R01501 | Li K., Ma W., Duan H., Xie H., 2024, Expert Systems with Applications | multiple network-intrusion source domains -> IoT target (limited samples) | multi-source adversarial DA with pseudo-label refinement | not reported | Normal/Attack accuracy ~90-94% for all methods (proposed vs UMDA 93.9/94.2) | Not poor | Training uses labelled source data and unlabelled target data with predicted labels (pp. 10-11, 14), and 10 or 20 target samples per category are selected. The method's own F-score is 0.957-0.961 on Dataset IV. |
| Indeterminate (accuracy only or no gradable value) | R01239 | Khalil H.M., Elrefaiy A., Elbaz M., Loey M., 2026, Scientific Reports | seven benchmark datasets, cross-dataset transfer without retraining | zero-shot | accuracy ~99% (reported per dataset) | accuracy 87.45-94.23% | Indeterminate (accuracy only) | Grade confirmed. Cross-dataset results are reported only as accuracy. |
| Indeterminate (accuracy only or no gradable value) | R01531 | Wang C., Xiong Z., He X., Niu Q., Liu Z., Zhou Y., Chen Z., 2027, Journal of Network and Computer Applications | six cross-domain scenarios among IoT datasets (aligned features) | zero-shot with feature alignment | accuracy > 95% | image variant accuracy 74-99.77%; CSV variant up to 92.8% in three of six scenarios | Indeterminate (accuracy only) | Grade confirmed. The main PDF gives accuracy only. Class-balanced metrics exist only in the supplement, which was not available. |
| Indeterminate (accuracy only or no gradable value) | R01090 | Mohammed I., Mahgoub I., 2026, Sensors |  |  |  |  | Indeterminate (accuracy only) | The source-only model reaches 86.77% accuracy, against 87.67% for target-only and 93.90% for the full method (Table 12, p. 24). Only accuracy is reported. |
| Later period or held-out capture of the same dataset only | R01095 | Aburomman A.A., Alakhras M., Reaz M.B.I., 2026, Array | CIC IoT-DIAD 2024, chronological partition (later period, same dataset) | zero-shot, temporal | no random-split comparison | F1 0.968 +/- 0.013 | Later period or capture only (main model meets the rule) | A single dataset. The authors list cross-dataset validation as future work. It counts only if later-period splits are admitted to Table 3. |
| Later period or held-out capture of the same dataset only | R01097 | Alhalangy A., Alkhamis S.A., Abouelkheir E., 2026, Future Internet | IoT-23 development scenarios -> unseen capture CTU-IoT-Malware-Capture-3-1 (Muhstik) | zero-shot (no retraining or recalibration) | internal F1 up to 0.9994 | macro-F1 0.50-0.52, balanced accuracy 0.64-0.65, specificity 0.43-0.49 | Temporal/capture only | The development data and the Muhstik test are both IoT-23 captures (Table 2 and text p.6), so the main test is another capture of the same dataset. The first-reading values match Table 4 p.9. |
| Later period or held-out capture of the same dataset only | R01223 | El Azhar K., El Fazazy K., Mahraz M.A., Tairi H., Riffi J., 2026, Array | chronological split within Edge-IIoTset, ToN-IoT, UNSW-NB15 (each separately) | temporal only | n/a | F1 99.27-99.80% | Later period or capture only (main model meets the rule) | The paper reports F1, not only accuracy, at 99.80% (ToN-IoT, Edge-IIoTset) and 99.27% (UNSW-NB15). |
| Later period or held-out capture of the same dataset only | R01295 | Phan A.-M., Le K.T.D., Vu T.-H., Vo Q.-S., 2027, Ad Hoc Networks | random vs chronological retained-prefix splits on ROUT-04 and RPL-Beh (RPL routing attacks, emulated) | temporal only; UDA across temporal phases | random-full split | chronological macro-F1 lower; ATA up to +8.5 points over CDAN | Later period or capture only (main model falls short) | Macro-F1 is 0.66-0.90 on ROUT-04 and 0.49-0.69 on RPL-Beh (Tables 4 and 5). |
| Later period or held-out capture of the same dataset only | R01482 | Alshdaifat N., Alsarhan A., Mashagba H.A., Alazaidah R., Aziz A.B.A., Abuowaida S., 2026, Computers | DNP3 flows and MSU/ORNL PMU: chronological and capture-held-out protocols | held-out capture within dataset | macro-F1 0.986 (DNP3), 0.908 (PMU) | macro-F1 0.60-0.63 (MSU/ORNL) | Later period or capture only (main model falls short) | Macro-F1 is 0.85 on DNP3 (split by time) and 0.60-0.63 on MSU/ORNL (Table 12). |
| Later period or held-out capture of the same dataset only | R00325 | K. Kostas, 2025, IEEE Networking Letters | IPF models trained on one IoT dataset/session -> other datasets and sessions | zero-shot | detection rates up to 100% | performance drops by more than 90% in cross-session/cross-dataset tests | Temporal/capture only (poor) | Grade confirmed. The first-reading Cross value mentions 'cross-session/cross-dataset' drops, but the paper only tests across IoT-NID sessions (the abstract says 'cross-session tests'). |
| Later period or held-out capture of the same dataset only | R01287 | Afrifah W., Epiphaniou G., Singh Lallie H., Maple C., 2026, Internet of Things (The Netherlands) |  |  |  |  | Temporal/capture only | There is a held-out-capture test within IoT-23 (capture-disjoint protocol, p.15-16), which is a capture split of the same dataset. |
| Later period or held-out capture of the same dataset only | R01579 | Al-Batah M.S., Alourani A., 2027, Computer Networks | Leave-one-acquisition-loop-out within MQTTEEB-D | held-out capture within one dataset | - | held-out-loop macro-F1 ~0.87-0.93; balanced accuracy 0.876-0.926 | Temporal/capture only poor: loop 4 macro-F1 0.79 | Grade confirmed. The cross range '0.87-0.93 macro-F1, BA 0.876-0.926' omits loop 4 (macro-F1 0.7908, BA 0.7565, Table 8 p.7). |
| Later period or held-out capture of the same dataset only | R01074 | Rushendra, Ramli K., Purnamasari P.D., Gunawan T.S., Salman M., 2026, Big Data and Cognitive Computing |  |  |  |  | Later period or capture only (main model falls short) | A held-out XSS family with a temporal split within ToN-IoT. The CSE-CIC-IDS2018 run re-trains the method because the input layer cannot be shared. The authors call it a within-dataset cross-attack-family study. |
| Later period or held-out capture of the same dataset only | R01409 | Obaidat M.A., Abouali M., Shakeel A., 2026, Sensors |  |  |  |  | Later period or capture only (main model meets the rule) | CICIoT2023 only, with a chronological 80/20 split and a leave-one-attack-family-out test (MITM-ArpSpoofing). There is no second dataset or environment. |
| Fine-tuned or target labels only (n/a) | R00467 | F. Natvig, 2025, IEEE Access | IEC 61850 substation A/B/C -> other substation | pretrain on source, fine-tune on target data | n/a | only after fine-tuning (Tables 6-7, AUC/FPR) | n/a (fine-tuned only) | XSTL pretrains on one substation and trains on the target (Sec. III, Alg. 1). There is no zero-shot result across substations. |
| Fine-tuned or target labels only (n/a) | R01212 | Bovenzi G., Guarino I., Pescapè A., 2026, Results in Engineering |  |  |  |  | n/a (fine-tuned only) | Grade confirmed. Every cross-dataset result uses target labels, through frozen-backbone head training or fine-tuning. |
| Fine-tuned or target labels only (n/a) | R01290 | Alsaleh S., Menai M.E.B., Al-Ahmadi S., 2025, Sensors |  |  |  |  | n/a (fine-tuned only) | A pre-trained FL model is fine-tuned (input and output layers) on BoT-IoT, WUSTL-IIoT-2021 and Edge-IIoTset (Sec. 4.5). |
| Fine-tuned or target labels only (n/a) | R00004 | W. Ma, 2025, IEEE Internet of Things Journal | IIoT cross-dataset scenarios (incl. PLC testbed data) | semi-supervised DA with labeled target samples (active transfer) | n/a | average accuracy ~90% (Tables VI-VIII) | n/a (target labels used) | DADA-LP was evaluated with varying numbers of labeled target samples. Only accuracy is reported. |
| Fine-tuned or target labels only (n/a) | R00010 | J. Wu, 2023, IEEE Internet of Things Journal | network-intrusion and small IoT domains -> large scarcely labeled IoT domain | multi-source heterogeneous DA with few target labels plus pseudo-labels | n/a | see Tables (accuracy) | n/a (target labels used) | JSTN targets an IoT domain with few labels (abstract, Sec. III). |
| Fine-tuned or target labels only (n/a) | R00045 | J. Wu, 2023, IEEE Internet of Things Journal | network-intrusion domain -> IoT intrusion domains | DA with labeled target samples at 1:50 and 1:100 scarcity | n/a | accuracy (Table II) | n/a (target labels used) | GGA uses labeled target samples plus pseudo-labeled ones (Sec. IV). |
| Fine-tuned or target labels only (n/a) | R00133 | J. Boone, 2025, IEEE Internet of Things Journal |  |  |  |  | n/a (target labels or fine-tuned only) | A cross-dataset test did exist (Tables IX-X p.10), but only after fine-tuning on the target dataset. |
| Fine-tuned or target labels only (n/a) | R00250 | C. Xu, 2026, IEEE Internet of Things Journal | CICIoT2023 <-> Bot-IoT, cross-domain few-shot | few-shot with labeled target support set | in-domain DR/F1 ~0.99 | overall F1 0.9735 after target-support adaptation | n/a (target labels used) | Grade confirmed. Every cross result uses labelled target support samples. The first-reading values match Bot-IoT K=10. |
| Fine-tuned or target labels only (n/a) | R00274 | A. A. Abualhassan, 2026, 2026 IFIP Networking Conference (IFIP Networking) | Edge-IIoTset -> CICIoT2023 (images), N-way few-shot | no fine-tuning, but few-shot episodes use labeled target support samples | 5-way accuracy 93.45-96.56% (Edge-IIoTset) | accuracy 69.76% on CICIoT2023 | n/a (target support labels used) | Grade confirmed. The only cross result relies on a labelled target support set and gives accuracy only, so there is no truly zero-shot result. |
| Fine-tuned or target labels only (n/a) | R01267 | Kunang Y.N., Nurmaini S., Stiawan D., Suprapto B.Y., 2024, International Journal of Information Security |  |  |  |  | n/a (fine-tuned only) | Feature extractors are pre-trained, then fine-tuned on BoT-IoT and on CSE-CIC-IDS2018 with the last layer replaced. There is no zero-shot transfer result. |
| Fine-tuned or target labels only (n/a) | R01577 | Bellmunt A., Otero B., Rodríguez E., Masip-Bruin X., 2026, Expert Systems with Applications | Federated transfer learning, Bot-IoT source to UNSW-NB15 target | fine-tuned on target | - | only after target fine-tuning | n/a (target labels) | The target domain is used in fine-tuning, and no zero-shot result is reported. |
| No cross-environment test at full text | R00036 | Y. Ge, 2024, IEEE Internet of Things Journal | source 20% / target 80% splits of NSL-KDD and IoT-23 (ten sampled scenarios) | semi-supervised TL with target labels; direct application baseline | n/a | accuracy; direct application without fine-tuning below 81.2% baseline | Exclude (not a cross-environment test) | The source and target are partitions of one dataset, and results come after target fine-tuning (Sec. IV-C). |
| No cross-environment test at full text | R00205 | A. Salman Azez, 2026, IEEE Access |  |  |  |  | Exclude (E4 at full text) | The cross-dataset benchmarking retrains and tests within UNSW-NB15 and within CICIDS2017 (Sec. III-B). No model is trained on one dataset and tested on another. |
| No cross-environment test at full text | R00263 | S. Rekik, 2025, IEEE Access |  |  |  |  | Exclude (not a cross-environment test) | Grade confirmed. The model is retrained on ToN-IoT. |
| No cross-environment test at full text | R00298 | G. T. Francis, 2026, IEEE Open Journal of the Communications Society |  |  |  |  | Exclude (not a cross-environment test) | Each corpus (CICIDS2017, MQTT-IDS, ToN-IoT) is trained and tested on its own split, with some merged scenarios. Source-on-target transfer is named only as future work (Sec. VII). |
| No cross-environment test at full text | R01050 | Bamashmoos F., Khairullah E., 2026, Sensors |  |  |  |  | Exclude (method re-fitted on target) | The Isolation Forest and scaler are re-fitted on CICIoT2023 benign data with 3 aligned features (Sec. 3.8/4.10, Table 15), so no trained model is transferred. For information, F1 was 0.0007 for IF and 0.82 for Max-Z. |
| No cross-environment test at full text | R01116 | Ajayan A., Alotaibi S., Guizani S., G K., Alalwan A.I., Hamam H., 2026, Array |  |  |  |  | Exclude (not a cross-environment test) | Grade confirmed. The pipeline is retrained per dataset. |
| No cross-environment test at full text | R01464 | Abdelhady G., Hussein K.W., Gad I.A.A., 2026, Scientific Reports |  |  |  |  | Exclude (not a cross-environment test) | The same pipeline is re-trained on Edge-IIoTset (Table 17). No model trained on CICIoT2023 is applied to it. |
| No cross-environment test at full text | R01581 | Hossain M.M., Turja S.D., Tasnim S., Juboraj M.F.-U.-A., Hossain M.I., 2026, ICT Express | CIC IoT 2023 <-> CIC-BCCC-NRC-Tabular IoT Attacks-2024 (harmonised features, parity test sets) | zero-shot (unsupervised, Siamese) | unsupervised detectors on CICIoT2023 (Table: accuracy/F1/recall) | Siamese cross-dataset AUC 0.5048 (best, Euclidean); AUC ~0.5 (Fig. 7) | Exclude (not a cross-environment test) | The grade is not 'Poor'. The AUC of 0.5048 (journal Table 2 p.3; Table III and Fig. 7 in the arXiv preprint, 2609.26115) rates a filter that matches anomalies across datasets, not a model transferred to another environment. The detectors are fitted per dataset, and PPO's 'unseen' test covers unseen attack classes from merged data. |
| No cross-environment test at full text | R00124 | T. V. Khoa, 2023, IEEE Internet of Things Journal | labeled source network -> unlabeled target network (NSL-KDD, UNSW, N-BaIoT-type data) | federated transfer, unlabeled target | n/a | accuracy up to 99%, +40% over unsupervised learning | Exclude (not a cross-environment test) | No model is trained on one dataset and tested on another, because A and B come from the same dataset in each run (Fig. 3, Table II p.7). The reported metric is AUC (significance number), not accuracy. The first-reading entry 'up to 99%' matches the KDD values of 99.3-99.4. |
| No cross-environment test at full text | R01207 | Jiang H., Peng L., Tian J., Jia Z., 2026, Internet of Things (The Netherlands) | Edge-IIoTset-calibrated controller -> CIC dataset (frozen thresholds); temporal splits | zero-shot (frozen gates) and target recalibration | in-domain calibrated reference | frozen Edge gates fail to trigger on CIC (Strict AtkMit 0.050); recovery only after target retuning | Exclude (not a cross-environment test) | The earlier Poor grade is not supported. The only cross values are attack-mitigation rates, which do not count. The detector is re-fitted on each target dataset with its labels, and only the controller thresholds transfer. Not graded as poor. |
| No cross-environment test at full text | R01357 | Allaga H., Farchane A., Hakimi S., Biniz M., 2026, Internet of Things (The Netherlands) | MQTT model -> Ton_IoT, CICIoMT2024, IoT_CICIoMT (TLS-encrypted DDoS vs benign, 50k each) | zero-shot (external sets not used in development) | accuracy ~0.99, macro-F1 ~0.98 | accuracy 0.9902-0.9952 | Exclude (not a cross-environment test) | The pipeline is retrained on each external dataset with an 80/20 split (Sec. 6.5.1). No model is trained on one dataset and tested on another. |
| No cross-environment test at full text | R01553 | Amer E., Al-rimy B.A.S., El-Sappagh S., 2025, Journal of Information Security and Applications | Modbus/TCP ICS datasets, cross-dataset testing | zero-shot (NFA behaviour model) | high | | Exclude (not a cross-environment test) | The abstract claims cross-dataset testing, but Tables 9-10 (p.13-14) train and test per dataset, and no cross-dataset result was found. The first-reading cross value is close to empty. |
| No cross-environment test at full text | R01558 | Eid A.M., Soudan B., Nassif A.B., Injadat M., 2024, Neural Computing and Applications | WUSTL-IIoT-2021 model; method re-applied to UNSW-NB15 (different feature space, compared with a default baseline on UNSW) | retrained per dataset | >0.999 all metrics (WUSTL) | n/a (no train-WUSTL/test-UNSW result) | Exclude | "Generalization" here means the same pipeline retrained on UNSW-NB15, which is not a cross-environment transfer test. |
