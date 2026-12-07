# BSI.IT.8 Change and Release Management – 2026 RCSA testing (C2 and C5)

Prepared by IT RCSA following the 2026 RCSA guideline examples (BSI.IT.10.C19 CDA/CPA), the RCSA Testing Procedure (CUSO) 07.17.2026 and the CDA Testing Job Aid. The 2025 workpapers (WP2 BSI.IT.8.C2 / C5 FV) were used as reference.

Population period tested: **10/01/2025 – 03/31/2026** (evidence provided by management).

## Folder structure

```
BSI.IT.8.C2 Change Approvals CAB/
  WP2 BSI.IT.8.C2 Change Approvals CAB 2026.xlsm          <- 2026 WP2 (Metadata, CDA, CPA tabs populated)
  BSI.IT.8.C2 Tracker - Pending Items and Samples Requested 2026.xlsx
  CDA/
    BSI.IT.8.C2 Change Approvals CAB - CDA Questions 2026.docx
    C2_CDA_Evidence/   00 Evidence Index, E01–E08, walkthrough / sample-of-1 document
  CPA/
    BSI.IT.8.C2 Change Approvals CAB - CPA Testing 2026.docx
    C2_CPA_Evidence/   00 Evidence Index, E01 key report, E02 analysis & testing workbook,
                       E03 Test Plan extract, E04–E13 weekly CAB extracts (Apr–Aug 2026), E14 Standard
      Samples/Original sample (10 weeks)/     W01–W10 one file per CAB week (changes, A1–A3, E01 records)
      Samples/Additional sample (8 weeks)/    W11–W18
      Requested evidence (pending from management)/   expected-evidence list; save received files here
BSI.IT.8.C5 Post Implementation Review/
  WP2 BSI.IT.8.C5 Post Implementation Review 2026.xlsm
  BSI.IT.8.C5 Tracker - Pending Items and Samples Requested 2026.xlsx
  CDA/
    BSI.IT.8.C5 Post Implementation Review - CDA Questions 2026.docx
    C5_CDA_Evidence/   00 Evidence Index, E01–E05, walkthrough / sample-of-1 document
  CPA/
    BSI.IT.8.C5 Post Implementation Review - CPA Testing 2026.docx
    C5_CPA_Evidence/   00 Evidence Index, E01 key report, E02 analysis & testing workbook,
                       E03 As-Needed Sampling Calculator, E04 Test Plan extract, E05 Standard
      Samples/        S01–S45 one file per sample (A1–A4 results, E01 record with work notes)
      Requested evidence (pending from management)/   expected-evidence list; save received files here
```

- **WP2 workbooks** are the 2025 FV templates (same macros, buttons, dropdowns and formulas) with the 2026 data: Control Metadata (statement, Hybrid, frequency, test date, year 2026), CDA answers Q1–Q7 with comments and walkthrough, CPA procedure, sampling, rating (Weak, proposed) and every sampled item with attributes A1–A3/A4. Status is *CDA Ready for Review* / *CPA in progress*. Excel recalculates on open. Prepared-by, reviewer and walkthrough details are placeholders to complete.
- **00 Evidence Index** (one per evidence folder): every file, including each sample file, with description, source and where it is used (CDA question / CPA step).
- **Sample files** are referenced row by row in the WP2 CPA tab (Supporting Evidence column), e.g. `CPA/C5_CPA_Evidence/Samples/S08 CHG002789033 - Evidence requested.xlsx`.
- **Tracker** (one per control): Summary, Open items (OI-1…OI-8), Samples requested (C2: 12 exception changes; C5: 12 evidence requests + 23 potential exceptions), Follow-up log. Requested 12/02/2026, due 12/09/2026 (5 business days); the Status column has a dropdown.

## Results summary

| Control | CDA | Population / sample | CPA (proposed) |
|---|---|---|---|
| BSI.IT.8.C2 Change Approvals CAB (Weekly, Hybrid, Key, IRR Moderate) | Satisfactory | 307 in-scope changes in 27 CAB weeks; random 10 weeks (79 changes) + additional 8 weeks (108 changes) | **Weak (proposed)** – updated 12/07/2026: CHG002856105 cleared (release RLSE1326579 shows real go-live 03/27/2026, after CAB approval 03/25/2026). Remaining: 1 exception in original sample (CHG002521860) and 4 in additional sample (CHG002653637, CHG002639980, CHG002716026, CHG002781948) – CAB approval recorded after the Actual start date; 7 of 307 in the population. Any exception in the additional sample fails the control (Procedure 4.4.8.2). |
| BSI.IT.8.C5 Post Implementation Review (In every operation, Hybrid, Key, IRR Moderate) | Satisfactory (significant observation: automatic closure) | 309 in-scope closed changes; random 45 (As-Needed Sampling Calculator) | **Weak (proposed)** – updated 12/07/2026 after management evidence of 12/04/2026: 17 Pass (7 Deployment samples evidenced on RLSE tickets), 5 exceptions after review (S09, S11, S18, S35, S39 – no Change Management PIR before "System – Closed for inactivity"; evidence produced after the fact), 18 potential exceptions and 5 evidence requests without response (due 12/09/2026). Cannot be Satisfactory: >2 exceptions in 45 (Procedure 4.4.8.2). |

Management evidence received 12/04/2026 (C5 only) is saved in `CPA/C5_CPA_Evidence/Requested evidence (pending from management)/Received 12-04-2026/` (one folder per sample, plus the WP2 returned with SME comments); review in the CPA document section *Update 12/07/2026* and E02 tab *Update 12-07-2026*.

C2 evidence for CHG002856105 is saved in `CPA/C2_CPA_Evidence/Requested evidence (pending from management)/Received 12-04-2026/CHG002856105/`.

**Management position (12/07/2026):** the process owner states the exceptions were caused by a ServiceNow system issue (tickets auto-closed for inactivity and incorrect dates). Recorded in both WP2s, CPA documents (section *Update 12/07/2026 – management position*), E02 workbooks and trackers. It is accepted only where evidenced (CHG002856105). No incident/problem record or audit history supports it for the other exceptions, so the ratings remain **Weak (proposed)**. To re-assess: C2 – ServiceNow sys_audit history and go-live proof, or a prior CAB/ECAB approval, for each remaining exception; C5 – a Change Management PIR recorded before closure (a system defect would only explain the root cause, not replace the PIR).

Main open items (full lists in each CPA document and in E02 tab *Open items*):

- Management response and evidence for the C2 exceptions and C5 potential exceptions (5 business days, Procedure 4.8.1.3), and agreement before issue logging (4.4.8.4).
- C5 query screenshot (the file contains the C2 query), re-extract with Close notes / Closed by, RLSE evidence for Deployment changes.
- Coverage of 03/01/2025 – 09/30/2025 (2025 test period ended 02/28/2025).
- Walkthrough date, participants and competency to be completed (placeholders in the CDA documents).
- Current version of the Technology Change & Release Management Standard (v9.0, 12/23/2024 on file).

Random selections are reproducible: C2 weeks use seed 20261202, C5 samples seed 20261207 (shown in the E02 workbooks).
