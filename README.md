# ManuPrep (ICDIR 2027) — Curated Evaluation Artifacts

This repository releases the non-sensitive evaluation artifacts accompanying the paper:

> **ManuPrep: An LLM-Based Submission Assistant for Evolving Manuscripts**  
> Chuanrui Liu, Yi Liang\* (`yliang@bjut.edu.cn`), Yifan Liu, and Yuning Wang  
> Beijing University of Technology, Beijing, China — *ICDIR 2027*

## Repository Contents

| Path | Description |
| --- | --- |
| `venue_profiles/acl2026.json` | Frozen curated venue profile for **ACL 2026 Main Conference** (2 scope items, 4 explicit policy requirements). |
| `venue_profiles/icml2026.json` | Frozen curated venue profile for **ICML 2026 Main Conference** (2 scope items, 4 explicit policy requirements). |
| `venue_profiles/frontiers_ai.json` | Frozen curated venue profile for **Frontiers in Artificial Intelligence** (2 scope items, 3 explicit policy requirements). |
| `venue_profiles/frontiers_plant_science.json` | Frozen curated venue profile for **Frontiers in Plant Science** (2 scope items, 2 explicit policy requirements). |
| `SHA256_SNAPSHOT_MANIFEST.json` | Machine-readable SHA-256 verification manifest for the 4 curated JSON profiles and the 7 official guideline HTML snapshots retrieved on `2026-09-14`. |
| `ANNOTATION_PROTOCOL.md` | Full reference-label construction, blinded two-session consensus, pre-run manual researcher verification rubric, and session-consistency summary for the 30-case RQ3 target-aware assessment benchmark. |
| `PILOT_STUDY_PROTOCOL.md` | Counterbalanced within-subject formative pilot user study protocol ($N = 8$), seeded checkpoint structure, metric definitions, and aggregate outcomes (Table 5). |

## Curated Venue Inventory (21 Verified Items)

All venue scope items and explicit policy requirements were extracted from official public conference/journal guideline pages retrieved on **2026-09-14** and verified via SHA-256 digests to prevent live web drift during controlled evaluation:

| Venue (`venue_id`) | Scope Items | Policy Reqs | Official Guideline Sources |
| --- | :---: | :---: | --- |
| ACL 2026 Main Conference (`acl-2026-main`) | 2 | 4 | [ACL 2026 CFP](https://2026.aclweb.org/calls/main_conference_papers/), [ARR CFP](https://aclrollingreview.org/cfp) |
| ICML 2026 Main Conference (`icml-2026-main`) | 2 | 4 | [ICML 2026 CFP](https://icml.cc/Conferences/2026/CallForPapers), [Author Instructions](https://icml.cc/Conferences/2026/AuthorInstructions) |
| Frontiers in Artificial Intelligence (`frontiers-artificial-intelligence`) | 2 | 3 | [Journal Scope](https://www.frontiersin.org/journals/artificial-intelligence/about), [Author Guidelines](https://www.frontiersin.org/journals/artificial-intelligence/for-authors/author-guidelines) |
| Frontiers in Plant Science (`frontiers-plant-science`) | 2 | 2 | [Journal Scope](https://www.frontiersin.org/journals/plant-science/about), [Shared Frontiers Guidelines](https://www.frontiersin.org/journals/artificial-intelligence/for-authors/author-guidelines) |

## Verification & Scope Notes

- **Objective Policy Grounding:** The 21 curated items cover venue topical scope, page/format constraints, anonymity rules, and mandatory submission declarations rather than abstract novelty or acceptance prediction.
- **Frozen Snapshot Integrity:** Every requirement record in `venue_profiles/*.json` embeds its `source_url`, `retrieved_at` date (`2026-09-14`), and `source_sha256` digest matching `SHA256_SNAPSHOT_MANIFEST.json`.
- **Contact:** For questions regarding the evaluation artifacts or paper, please contact the corresponding author (`yliang@bjut.edu.cn`).
