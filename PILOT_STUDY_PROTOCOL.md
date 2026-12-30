# Formative Pilot User Study Protocol ($N = 8$)

This document summarizes the counterbalanced within-subject pilot user study reported in Section 4.6 and Table 5 of **ManuPrep (ICDIR 2027)**.

## 1. Study Design & Counterbalancing

- **Participants:** $N = 8$ graduate students and researchers with prior academic manuscript submission experience.
- **Design:** Within-subject, 4-group counterbalanced design (2 participants per group) across two difficulty-matched submission preparation tasks (**Task A** and **Task B**), constructed from our public manuscripts and frozen venue profiles:
  - **Group 1 ($n = 2$):** Baseline (Task A) $\rightarrow$ ManuPrep (Task B)
  - **Group 2 ($n = 2$):** Baseline (Task B) $\rightarrow$ ManuPrep (Task A)
  - **Group 3 ($n = 2$):** ManuPrep (Task A) $\rightarrow$ Baseline (Task B)
  - **Group 4 ($n = 2$):** ManuPrep (Task B) $\rightarrow$ Baseline (Task A)
- **Baseline Condition (`Manual + Direct LLM`):** Participants received the DOCX manuscript, curated venue guideline text, and a standard chat window backed by the same base model (`deepseek-v4-flash`) used in ManuPrep.
- **Experimental Condition (`ManuPrep`):** Participants completed the same preparation workflow inside the ManuPrep prototype (stages S1–S6 with versioned state tracking and explicit confirmation checkpoints).

## 2. Seeded Checkpoints per Task

Each task contained **4 seeded checkpoints** ($8 \times 4 = 32$ total checkpoints per condition):
1. **2 pre-submission compliance / material defects** (e.g., missing supplementary/ethics/funding declarations or explicit venue policy violations).
2. **2 mid-task dynamic-change stale items:** At a fixed midpoint during execution, the facilitator issued an explicit change instruction (deleting a manuscript paragraph or switching the target venue) and verified whether the participant identified and properly resolved the resulting stale assessment report and stale draft/confirmation artifact.

## 3. Procedure & Metric Definitions

1. **Task Completion Time (min):** Measured with a stopwatch (0.1 min precision) from task start until the participant declared all compliance checks and post-change updates complete. Reported as the arithmetic mean across all 8 participants.
2. **Defect & Stale-Artifact Detection (%):** Total checkpoints accurately identified and resolved across all 8 participants divided by 32 ($8 \times 4$).
3. **Perceived Result Trust (1–5 Likert):** Rated immediately after each condition (`1` = very untrustworthy / hard to verify, `5` = very trustworthy / easy to verify); reported as the 8-participant mean.
4. **Perceived Confirmation Burden (1–5 Likert):** Rated immediately after each condition (`1` = negligible burden, `5` = highly tedious); reported as the 8-participant mean.
5. **Preferred Workflow for Formal Submission:** Binary post-study choice between the Baseline and ManuPrep workflows for future formal manuscript submissions.

## 4. Aggregate Outcomes (Table 5)

| Evaluation Metric | Baseline (`Manual + Direct LLM`) | ManuPrep | Change (ManuPrep vs. Baseline) |
| --- | :---: | :---: | :---: |
| Mean task completion time (min) $\downarrow$ | 18.4 | **13.8** | **−4.6 min (−25.0%)** |
| Defect & stale-artifact detection (%) $\uparrow$ | 65.6% (21/32) | **96.9% (31/32)** | **+31.3 pp** |
| Perceived result trust (1–5) $\uparrow$ | 3.1 | **4.6** | **+1.5** |
| Perceived confirmation burden (1–5) $\downarrow$ | 2.6 | 2.9 | +0.3 (slight increase) |
| Preferred workflow for formal submission | 1 / 8 | **7 / 8** | **Majority preferred ManuPrep** |

> **Scope Qualification:** As noted in Section 5 of the paper, this study is a small-scale formative pilot ($N = 8$) designed to provide initial human-interaction evidence alongside our controlled scripted benchmarks; larger-scale longitudinal studies with real authors remain future work.
