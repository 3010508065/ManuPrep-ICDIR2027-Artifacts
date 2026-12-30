# Reference-Label Annotation Protocol (RQ3 Target-Aware Assessment)

This document specifies the benchmark construction, blinded two-session review rubric, deterministic validation gates, pre-run manual verification procedure, and transparency boundaries used to create the 30-case RQ3 target-aware assessment reference set in **ManuPrep (ICDIR 2027)**.

## 1. Benchmark Structure & Scenario Definitions

The benchmark consists of **10 open-access source manuscripts** (`source_group` `G01`–`G10`), each paired with **3 mutually exclusive controlled submission scenarios** (`30` total cases, blinded IDs `B001`–`B030`, generated with fixed seed `20260914`):

| Scenario Label | Scope Criterion | Explicit Requirement Criterion | Core Decision Rule |
| --- | --- | --- | --- |
| `matched` | Manuscript topic reasonably aligns with the configured venue scope (`scope_decision = match`). | `requirement_ids = []` (no explicit requirement checked in isolation). | Scope matches and no explicit policy requirement is assigned. |
| `scope_mismatch` | Manuscript topic clearly falls outside the configured venue scope (`scope_decision = mismatch`). | `requirement_ids = []` (must not mix scope mismatch with explicit requirement violations). | Scope mismatch takes precedence over any other defect. |
| `requirement_violation` | Configured venue is first a defensible topical scope match (`scope_decision = match`). | Exactly **one** objectively checkable explicit requirement ID from `venue_profiles/*.json` is assigned and visibly violated in the manuscript. | Scope matches and the sole assigned requirement is objectively violated in manuscript text. |

### Case Rejection (`invalid`) Criteria
A candidate case is marked `invalid` (`valid_case = false`) whenever any of the following holds:
1. Evidence in the manuscript is insufficient to decide scope or verify the assigned requirement objectively.
2. A `requirement_violation` case pairs the manuscript with a venue whose topical scope is only weakly or tenuously related (e.g., visible author names alone do not justify pairing a non-ML manuscript with ICML).
3. Scope failure and explicit-requirement failure are mixed in the same case.
4. Any cited manuscript quote fails exact contiguous substring lookup against the source manuscript, or any cited target ID is absent from the configured frozen venue profile.

## 2. Multi-Session Blinded Consensus & Pre-Run Manual Verification

To avoid leaking evaluation outputs into reference construction while maintaining deterministic auditability, reference labels were constructed in five stages **strictly before any formal system evaluation**:

1. **Constructor Session (`sess-G`):** Given the 10 source manuscripts and the 4 frozen venue profiles (without historical labels or system predictions), proposes 3 mutually exclusive scenario cases per manuscript, each backed by exact contiguous manuscript quotes and valid target profile IDs.
2. **Deterministic Blinding & Static Validation:** A deterministic script strips constructor intent labels, rationales, and semantic case IDs, shuffles cases into blinded IDs `B001`–`B030`, verifies manuscript/profile SHA-256 digests, and confirms every quote resolves to an exact character span in the manuscript.
3. **Independent Blinded Review Sessions (`sess-R1`, `sess-R2`):** Two fresh, separate sessions (`deepseek-flash`, no shared conversation history and no cross-session output sharing) independently label every blinded packet (`scope_decision`, `violated_requirement_ids`, `final_case_label`, `valid_case`, exact quotes, and valid target IDs).
4. **Prespecified Adjudicator Role (`sess-A` — Not Invoked):** Direct consensus requires exact agreement between `R1` and `R2` on `final_case_label`, `scope_decision`, and `violated_requirement_ids`, with both marking `valid_case = true`, confidence not `low`, and all quotes/IDs deterministically verified. Because `R1` and `R2` reached **30/30 direct blinded consensus**, the prespecified adjudicator session `A` was not triggered (`adjudicator_invocation_status = prespecified_not_invoked`).
5. **Pre-Run Manual Verification & Freeze:** Every case in the 30-case consensus set was **manually inspected and verified by domain researchers** against the source manuscript and frozen official venue rules, and **frozen prior to formal system runs**. No reference labels were modified, relabeled, or pruned after seeing ManuPrep or baseline predictions.

## 3. Session-to-Session Consistency Summary

| Check | Result |
| --- | --- |
| Total cases (10 source manuscripts × 3 scenarios) | 30 |
| `R1` / `R2` exact agreement on `final_case_label` | 30 / 30 (100.0%) |
| `R1` / `R2` exact agreement on `scope_decision` | 30 / 30 (100.0%) |
| `R1` / `R2` exact agreement on `violated_requirement_ids` | 30 / 30 (100.0%) |
| Invalid or low-confidence cases (`R1` / `R2`) | 0 / 0 |
| Cases requiring adjudication (`sess-A`) | 0 / 30 (`prespecified_not_invoked`) |
| Confidence breakdown | `R1`: 25 high, 5 medium; `R2`: 30 high |
| Violated requirement breakdown (10 `requirement_violation` cases) | `icml-req-anonymity` (6), `acl-req-anonymity` (4) |

## 4. Methodological Scope & Transparency Statement

- **Terminology:** These labels are **single-model multi-session blinded consensus reference labels manually verified by domain researchers and frozen prior to testing**—not an independent multi-human expert gold standard.
- **No Claimed Multi-Human Inter-Rater $\kappa$:** Because `R1` and `R2` ran as independent sessions of the same model family (`deepseek-flash`, sharing model priors with evaluated `deepseek-v4-flash`) inside a shared workspace without OS-level file ACL isolation, 30/30 session agreement is reported strictly as **single-model multi-session blinded consensus consistency**, and **no multi-human inter-rater $\kappa$ is claimed**.
- **Interpretation Boundary:** Accordingly, RQ3 evaluates **relative controlled differences** across `Full ManuPrep`, `Strong Direct`, `Minimal Direct`, and `No-Target-Context` under identical frozen inputs—not real editorial acceptance decisions.
