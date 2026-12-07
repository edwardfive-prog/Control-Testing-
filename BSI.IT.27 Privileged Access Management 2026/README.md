# BSI.IT.27 Privileged Access Management – 2026 RCSA testing (C16)

Prepared by IT RCSA following the 2026 RCSA guideline examples (BSI.IT.10.C19 CDA/CPA), the RCSA Testing Procedure (CUSO) 07.17.2026 and the CDA Testing Job Aid. Assessed as a **new control** (full design and operating assessment).

```
BSI.IT.27.C16 Privileged Authentication/
  WP2 BSI.IT.27.C16 Privileged Authentication 2026.xlsm      <- WP2 (Metadata, CDA, CPA tabs populated)
  BSI.IT.27.C16 Tracker - Pending Items and Samples Requested 2026.xlsx   (Summary, Path to pass, Open items, Samples requested, Follow-up log)
  CDA/
    BSI.IT.27.C16 Privileged Authentication - CDA Questions 2026.docx
    C16_CDA_Evidence/   00 Evidence Index, E01–E04, walkthrough / sample-of-1 document with screenshots
  CPA/
    BSI.IT.27.C16 Privileged Authentication - CPA Testing 2026.docx
    C16_CPA_Evidence/   00 Evidence Index, E01 key report, E02 analysis & testing workbook, E03 sampling calculator, E04–E05
      Samples/                                         one file per sample (S01–S60)
      Requested evidence (pending from management)/    expected-evidence list; save received files here
```

| Control | Proposed result | Population / sample | Main points |
|---|---|---|---|
| BSI.IT.27.C16 Privileged Authentication (In every operation, Hybrid, Key, IRR High) | **CDA: Satisfactory (provisional)**. **CPA: Pending** | 4,269 vaulted accounts; 421 OS/DB accounts used through CyberArk 10/01/2025–10/25/2026; random sample 60 (As-Needed calculator, High assurance) | MFA observed for the SAML Entra ID logon (walkthrough 10/25/2026). The logon page also offers CYBERARK and LDAP methods (possible MFA bypass, OI-2). Only 2 of 2,549 vaulted DB accounts used via CyberArk (OI-3). The inventory has no "last accessed by", so MFA for the 60 samples needs the CyberArk logon audit and Entra ID / DUO logs (OI-1). |

Evidence received: `Auth_Process_CyberArk.docx` and `InventoryReports.InventoryReportUI_2026-10-25_145655.830.xls` (BSI_IT.27.C16.zip), kept unchanged as CDA E01/E02 and CPA E01.

New-control note: the 2026 Test Plan / Heracles export shows Valid From 09/13/2021 and prior Effective assessments (Jul 2024, Dec 2024, Oct 2025). Management must confirm the implementation or change date; if within the period, the population is limited to activity after it, with at least 90 days of operation (Procedure 4.1.3, 4.4.2) – OI-7.

Requested 12/07/2026, due 12/14/2026 (5 business days, Procedure 4.8.1.3). Random selection seed 20261207 (E02).
