# Functional Specification: Multiple Vendor Re-Assignment Validation

| Field              | Value                                                           |
|--------------------|-----------------------------------------------------------------|
| **Program**        | ZLOG_CHNGE_TRUCK_VEND / VT02N User Enhancement                 |
| **Module**         | Logistics / Transportation Management                           |
| **Version**        | 1.1                                                             |
| **Date**           | 17-Apr-2026                                                     |
| **Status**         | Draft — Blocked (2 Critical Open Items; see Section 15)         |
| **Reference**      | DOI: Multiple Vendor Re-Assignment Validation                   |
| **Related FS**     | FS_Same_Rate_Vendor_Change v1.2, FS_Reassignment_Restriction_Post_TPN |

---

> **CHANGE HISTORY**
>
> | Version | Date | Author | Summary of Changes |
> |---------|------|--------|--------------------|
> | 1.0 | 17-Apr-2026 | — | Initial draft |
> | 1.1 | 17-Apr-2026 | — | Review comments RC-A through RC-G applied: Open Items #1 and #2 escalated to BLOCKING; Assumption 3 converted to Pending Decision; FR-V09 (ALPHA conversion) added; ACK_STAT/VBTYP filter note added to FR-V02/FR-V03; Open Item #5 added |

---

> **BLOCKING — This document cannot move to "Approved" status until the following are resolved:**
>
> 1. **Open Item #1** — Exact SAP enhancement object for VT02N restriction (User Exit vs BAdI) must be confirmed. CH-05 implementation cannot begin without this. *(Owner: Developer)*
> 2. **Open Item #2** — ACK_STAT / VBTYP filter requirement for ZLOG_TAA lookup must be confirmed with business. FR-V02 and FR-V03 WHERE clauses depend on this decision. *(Owner: Business)*
>
> Both items are tracked in Section 15.

---

## 1. Purpose

This document describes the functional requirements for the **Multiple Vendor Re-Assignment Validation** enhancement, which addresses three related requirements in the logistics vendor change process:

1. **Vendor F4 Search Help on Enhanced Path** — Provide a fully functional vendor search capability on the Enhanced radio-button path of the Truck Vendor Change program so users can select a new vendor from the screen.
2. **VT02N Vendor Change Restriction via ZLOG_TAA** — Prevent unauthorised vendor changes made directly through the standard SAP transaction VT02N (Change Shipment) by validating the requested change against the TAA (Truck Assignment and Allocation) table.
3. **Rate-Check Logic Modularisation (Enhanced Path)** — Restructure the rate-validation logic within the Enhanced path of the Truck Vendor Change program into discrete, named functional blocks as specified in the referenced Rate Check FS.

---

## 2. Background and Context

### 2.1 Custom Program: ZLOG_CHNGE_TRUCK_VEND

`ZLOG_CHNGE_TRUCK_VEND` is the custom Truck Vendor Change program. It operates in two execution modes selectable via radio buttons:

- **Enhanced Path (p_rb1)** — Used by logistics planners to change the vendor (carrier) and/or truck assigned to a shipment. It provides an editable grid (ALV) on Screen 9000, where the user can modify the Vendor and Truck fields, select a vendor-change reason, and commit the update.
- **Standard Path (p_rb2)** — Used for delivery-level reassignment; out of scope for this document.

### 2.2 TAA Allocation Table: ZLOG_TAA

`ZLOG_TAA` (Truck Assignment and Allocation) is a custom table that records approved vendor (carrier) assignments for shipments processed through the TAA (Tender and Allocation Approval) process. Each entry represents that a specific vendor has been formally allocated to a specific shipment. Key fields include:

| Field     | Description                                      |
|-----------|--------------------------------------------------|
| SHNUMBER  | Shipment Number (Key)                            |
| CARRIER   | Vendor / Carrier Code                            |
| ACK_STAT  | Acknowledgement Status                           |
| VEHICLE   | Truck / Vehicle Number                           |
| TONNAGE   | Tonnage value                                    |
| VBTYP     | Document Type                                    |

An entry in `ZLOG_TAA` for a given Shipment Number and Carrier combination means the vendor has been formally approved for that shipment via the TAA process.

> **Note on ACK_STAT and VBTYP**: Whether the lookup must be filtered by `ACK_STAT` (e.g., only entries with status `'R'` — Released/Acknowledged) or `VBTYP` is a pending business decision (Open Item #2). The filter applied will directly determine which vendor-shipment combinations are treated as valid. Incorrect filter choice can block valid vendor changes or permit invalid ones. See Section 15 and FR-V02/FR-V03.

### 2.3 Gap — Vendor Search Help on Enhanced Path

When the rate-rectification configuration is not active for a shipment type, the Vendor (Carrier) field on Screen 9000 is editable as a free-text field. However, it has no search help (F4 capability), requiring users to know and type the exact vendor code. This increases the risk of data-entry errors and restricts usability.

### 2.4 Gap — VT02N Bypasses TAA Validation

Users with authorisation to VT02N (Change Shipment) can change the Service Agent (vendor) on a shipment directly without any ZLOG_TAA validation. This bypasses the controls enforced by `ZLOG_CHNGE_TRUCK_VEND`, assigns a vendor that may not have been formally allocated through the TAA process, and can cause downstream mismatches in freight billing and tracking.

### 2.5 Gap — Rate-Check Logic is Inline

The rate-validation logic within the Enhanced path of `ZLOG_CHNGE_TRUCK_VEND` is currently written inline within a single processing block. This makes it difficult to maintain, debug, and extend. Modularising it into named functional blocks will improve readability, isolate R13/R16 logic from R15/R18, and reduce risk during future changes.

---

## 3. Scope

### 3.1 In Scope

- Enhancement of the **Enhanced path (p_rb1)** of `ZLOG_CHNGE_TRUCK_VEND`:
  - Vendor field search help in both rate-rectification active (Mode A) and inactive (Mode B) scenarios.
  - Robust vendor-change detection at save time.
  - Per-save-cycle reset of global working variables.
  - Modularisation of the rate-check flow for R13 / R16 reason codes.

- New restriction on **VT02N (Change Shipment)**:
  - Validation of vendor change against ZLOG_TAA (Shipment Number + Carrier combination).
  - ALPHA-format normalisation of the vendor code before comparison and lookup.
  - Error message display and save blockage when validation fails.

### 3.2 Out of Scope

- Vendor changes via `ZLOG_CHNGE_TRUCK_VEND` Standard path (p_rb2).
- Vendor assignment at shipment creation (VT01N).
- Changes to ZLOG_TAA table content or the TAA allocation process itself.
- Premium-rate / spot-rate vendor change flows (R15 / R18) — existing functionality, unchanged.
- BAPI-based shipment changes from external interfaces unless explicitly confirmed.

---

## 4. Business Process Overview

### 4.1 Current State (As-Is)

**Enhanced Path — Vendor Search Help:**
A user on the Enhanced path who wishes to change the Vendor field must know the vendor code exactly. When rate-rectification is not configured, there is no F4 search help to assist the user.

**VT02N — No ZLOG_TAA Check:**
A logistics planner can open VT02N, change the Service Agent (vendor) on a shipment, and save the change without any check against ZLOG_TAA. The change is applied even if the vendor was never formally allocated to that shipment through the TAA process.

**Rate-Check Logic — Inline:**
The logic for validating freight rates during vendor change (R13/R16 path) is embedded directly in the main processing block of the Enhanced path, making it difficult to trace or maintain.

### 4.2 Target State (To-Be)

**Enhanced Path — Vendor Search Help:**
The Vendor field on Screen 9000 will provide appropriate search help in all scenarios:
- When rate-rectification is active for the shipment type (**Mode A**): the field shows a dropdown list of carriers with active freight contracts.
- When rate-rectification is not active (**Mode B**): the field provides a standard F4 search help linked to the vendor master, allowing users to search by vendor code or name.

**VT02N — ZLOG_TAA Validation:**
When a user changes the vendor (Service Agent) on a shipment in VT02N and attempts to save:
1. The vendor code entered by the user is normalised to internal ALPHA format before any comparison or lookup.
2. The system checks whether the shipment number has any entry in ZLOG_TAA *(with ACK_STAT/VBTYP filter per Open Item #2 decision)*.
3. If the shipment is found, the system further checks whether the combination of Shipment Number and the normalised new Vendor Code exists in ZLOG_TAA.
4. If either check fails, the save is blocked and an informative error message is displayed.
5. If both checks pass, the vendor change is permitted.

**Rate-Check Logic — Modularised:**
The rate-validation flow is broken into distinct named modules within the Enhanced path, each with a clear, single responsibility. The R13/R16 same-rate logic is cleanly separated from R15/R18 premium-rate logic.

---

## 5. Business Process Flows

### 5.1 Enhanced Path — Vendor Change (To-Be)

```
User selects Enhanced radio button
    └─► Enters Shipment Number and executes
    └─► ALV grid (Screen 9000) displayed
    └─► User modifies Vendor field
         ├─► Mode A (rate rectification active):
         │       Dropdown list of carriers from rate contracts
         └─► Mode B (rate rectification not active):
                 F4 search help against vendor master

    └─► User saves
         └─► System detects vendor change (snapshot comparison)
         └─► Vendor change reason popup displayed (Screen 9004)
         └─► User selects reason (e.g., R13, R16)
         └─► System resets per-save working variables
         └─► Rate validation executed (Mode A only)
              ├─► Rate found or interchange vendor active → Proceed
              └─► Rate not found and interchange not active → Error, email to PNC
         └─► Shipment updated via BAPI
         └─► Post-save updates (YTTS, ZLOG_TAA, audit, TRF sync, flag log)
```

### 5.2 VT02N Restriction — ZLOG_TAA Validation (To-Be)

```
User opens VT02N (Change Shipment)
    └─► Opens shipment
    └─► Changes Service Agent (Vendor) field
    └─► Saves

         └─► Standard SAP validations
         └─► [NEW] ZLOG_TAA Validation triggered
              ├─► ALPHA-normalise new vendor code (FR-V09)
              ├─► Read current saved vendor from VTTK database
              ├─► Compare: is vendor actually changed?
              │       └─► No → No validation, save proceeds
              │       └─► Yes → Proceed to Check 1
              ├─► Check 1: Does Shipment Number exist in ZLOG_TAA?
              │       [Filter: ACK_STAT / VBTYP per Open Item #2]
              │       └─► No  →  Error: Shipment not registered in TAA allocation table
              │                  → SAVE BLOCKED
              │       └─► Yes → Proceed to Check 2
              └─► Check 2: Does Shipment Number + Normalised New Vendor Code exist in ZLOG_TAA?
                      [Filter: ACK_STAT / VBTYP per Open Item #2]
                      └─► No  →  Error: Vendor not allocated for Shipment in TAA table
                                 → SAVE BLOCKED
                      └─► Yes → Vendor change ALLOWED → Save proceeds
```

---

## 6. Functional Requirements

### 6.1 Enhanced Path — Vendor Field Search Help

#### FR-E01: Vendor Field Always Editable
The Vendor (Carrier) field on Screen 9000 (Enhanced path ALV grid) shall be editable for all shipment types and all rate-rectification configuration states.

#### FR-E02: Mode A — Dropdown Search Help (Rate Rectification Active)
When the rate-rectification configuration (`ZSCM_RATE_RECTIFICATION`) is active for the processed shipment type, the Vendor field shall present a **dropdown list** of available carriers. The list shall be derived from the active carrier rate contracts, filtered by the shipment's belt-route and material group, with a valid date range covering the current date. Only carriers with an active status shall be included. This is the existing behaviour and shall be retained.

#### FR-E03: Mode B — F4 Search Help (Rate Rectification Not Active)
When the rate-rectification configuration is **not** active for the processed shipment type, the Vendor field shall provide a **standard F4 (search help)** linked to the vendor master. Users shall be able to search for and select a vendor by code, name, or other standard vendor master attributes.

#### FR-E04: Vendor Change Detection at Save
At save time, the system shall determine whether the vendor has changed by comparing the current Vendor value in the ALV against an original snapshot captured before the user began editing. This detection shall be reliable regardless of whether the user subsequently edited other fields (e.g., Truck Number) before saving.

#### FR-E05: Vendor Change Reason Popup
When a vendor change is detected at save (FR-E04), the system shall present a popup (Screen 9004) for the user to select a vendor change reason. If the user cancels the popup, the vendor change shall be reverted and processing shall stop.

#### FR-E06: Per-Save-Cycle Variable Initialisation
At the start of each save cycle, the system shall reset all global working variables and flags used in the rate-check flow to their default (initial) values. This prevents values from a prior save cycle contaminating the current one.

### 6.2 Enhanced Path — Rate-Check Modularisation

#### FR-M01: Reason Code Extraction
The system shall extract the first three characters of the vendor-change reason description to determine the reason code (e.g., R13, R16, R15, R18).

#### FR-M02: Original Vendor Retention (R13 / R16)
When the reason code is R13 or R16, the system shall use the **original vendor** (before the user's change) for freight-rate calculation. The original vendor is retained so the freight rate contract of the assigned vendor is used, preserving the commercial rate.

#### FR-M03: Premium Rate Flag Exclusion (R13 / R16)
When the reason code is R13 or R16, the system shall not set the premium or global rate flag. This flag is reserved for R15 / R18 reason codes only.

#### FR-M04: Single Rate Validation per Save
Rate validation shall be executed exactly once per save cycle, regardless of the number of line items in the ALV grid.

#### FR-M05: Interchange Vendor Detection
After rate calculation, the system shall check whether an interchange-vendor scenario applies. An interchange-vendor scenario is identified when all three conditions are met simultaneously:
1. The shipment header already carries a non-blank condition record reference.
2. The stored vendor-change reason on the shipment is R13 or R16.
3. The interchange-order configuration entry is active and matches the current vendor-change context.

#### FR-M06: Rate Error Suppression — Interchange Vendor
When the interchange-vendor flag is active, the system shall suppress the "Rate is not maintained" error even if the freight-rate calculation returns no amount.

#### FR-M07: Condition Record Preservation — Interchange Vendor
When the interchange-vendor flag is active, the system shall retain the existing condition record reference and reason code on the shipment header, rather than overwriting them with new values from the current calculation.

#### FR-M08: Special Procedure Exclusion (R13 / R16)
The system shall not assign a special procedure (PTPK or PREM) to the shipment header when the reason code is R13 or R16. Special procedures are set only for R15 / R18.

#### FR-M09: Shipment Flag Log — R13
For reason code R13, the system shall update the shipment flag change log with status **TFN** (Transport Failure Notification).

#### FR-M10: Shipment Flag Log — R16
For reason code R16, the system shall **not** update the shipment flag change log with status TFN. R16 is explicitly excluded from this status update.

#### FR-M11: Rate Not Found — Email Notification
When the freight rate is not found and the interchange-vendor scenario does not apply, the system shall send a notification email to the PNC (Pricing and Contracts) team with shipment, truck, route, material group, and vendor details, and shall display an error message halting further processing.

### 6.3 VT02N — ZLOG_TAA Vendor Change Restriction

#### FR-V01: Trigger Condition — Vendor Change Only
The ZLOG_TAA validation shall trigger in VT02N exclusively when the **Service Agent (vendor)** field is being changed (i.e., the normalised new vendor value differs from the vendor currently saved on the shipment). If the vendor is unchanged, no validation shall occur.

#### FR-V02: Shipment Number Existence Check
When a vendor change is detected (FR-V01), the system shall verify that the shipment number being processed has at least one entry in the ZLOG_TAA table.

> **Pending Decision (Open Item #2)**: The WHERE clause for this check shall be finalised once business confirms whether entries must be filtered by `ACK_STAT` (e.g., only status `'R'`) and/or `VBTYP`. Until confirmed, the check uses Shipment Number only. The Technical Specification WHERE clause must be updated when this decision is made.

If no qualifying entry is found, the save shall be blocked and an error message displayed per FR-V04.

#### FR-V03: Shipment + Vendor Combination Check
When the shipment number is confirmed to exist in ZLOG_TAA (FR-V02 passes), the system shall further verify that the specific combination of the **Shipment Number and the normalised new Vendor Code** exists in ZLOG_TAA.

> **Pending Decision (Open Item #2)**: Same ACK_STAT/VBTYP filter applies to this check. The WHERE clause will be updated in the TS once decided.

If no matching combination is found, the save shall be blocked and an error message displayed per FR-V05. If the combination is found, the vendor change is permitted.

#### FR-V04: Error — Shipment Not in ZLOG_TAA
When the shipment number is not found in ZLOG_TAA (FR-V02 fails), the system shall display an error message of the form:

> **Vendor change not allowed: Shipment \<SHIPMENT_NUMBER\> is not registered in TAA allocation table.**

The error shall prevent the shipment from being saved with the new vendor.

#### FR-V05: Error — Vendor + Shipment Combination Not in ZLOG_TAA
When the Shipment + Vendor combination is not found in ZLOG_TAA (FR-V03 fails), the system shall display an error message of the form:

> **Vendor change not allowed: Vendor \<VENDOR_CODE\> is not allocated for Shipment \<SHIPMENT_NUMBER\> in TAA table.**

The error shall prevent the shipment from being saved with the new vendor.

#### FR-V06: No Impact on Other Fields
The ZLOG_TAA validation shall apply exclusively to the Vendor (Service Agent) field change. Changes to truck number, shipment dates, stages, routes, or any other shipment field shall not be affected.

#### FR-V07: No Impact on Other VT02N Operations
All other existing VT02N functionality (status management, stage management, route changes, etc.) shall remain unaffected by this restriction.

#### FR-V08: Uniform Application
The restriction shall apply to all users with VT02N access regardless of their role, position, or organisational unit. The control is data-driven (based on ZLOG_TAA content) and not role-based.

#### FR-V09: Vendor Code ALPHA Normalisation *(New — Review Comment RC-D)*
Before any comparison or ZLOG_TAA lookup, the system shall apply ALPHA-format internal conversion to the vendor code supplied by the user in VT02N (i.e., `CONVERSION_EXIT_ALPHA_INPUT`). This ensures leading-zero padding is consistent with the stored format in VTTK and ZLOG_TAA, preventing silent lookup failures on vendor codes that differ only in leading-zero representation.

---

## 7. Validation Logic Summary

### 7.1 Enhanced Path — Vendor Mode Decision

| Condition                                     | Vendor Field Behaviour                                              |
|-----------------------------------------------|---------------------------------------------------------------------|
| Rate rectification config ACTIVE (Mode A)     | Dropdown list from carrier rate contracts (ZSCMLTCLANEVEN)          |
| Rate rectification config NOT ACTIVE (Mode B) | Standard F4 search help against vendor master (LFA1)               |

### 7.2 Enhanced Path — Rate Check Decision (per Save)

| Condition                                                                     | Outcome                                                     |
|-------------------------------------------------------------------------------|-------------------------------------------------------------|
| Vendor unchanged                                                              | No reason popup, no rate check, standard save               |
| Vendor changed → Reason R13 or R16, Mode A (rate rectification active)        | Rate validated using original vendor; no premium flag       |
| Vendor changed → Reason R13 or R16, Mode B (rate rectification not active)    | Rate validation skipped; vendor updated via BAPI            |
| Rate not found AND interchange vendor not active (Mode A)                     | Error displayed; email to PNC; save blocked                 |
| Rate not found AND interchange vendor active (Mode A)                         | Old condition record preserved; save allowed                |
| Rate found (Mode A)                                                           | New condition record applied; save allowed                  |
| Reason R13 → Post-save                                                        | Shipment flag log updated with TFN status                   |
| Reason R16 → Post-save                                                        | Shipment flag log NOT updated with TFN status               |

### 7.3 VT02N — ZLOG_TAA Validation Decision

| Condition                                                                        | Outcome                                        |
|----------------------------------------------------------------------------------|------------------------------------------------|
| Vendor unchanged in VT02N                                                        | No validation triggered — save allowed         |
| Vendor changed AND Shipment Number NOT in ZLOG_TAA *(per confirmed filter)*      | Save blocked — Error per FR-V04                |
| Vendor changed AND Shipment in ZLOG_TAA but new Vendor NOT in ZLOG_TAA           | Save blocked — Error per FR-V05                |
| Vendor changed AND Shipment + new Vendor combination found in ZLOG_TAA           | Vendor change allowed — save proceeds          |

> **Note**: The phrase "per confirmed filter" above refers to the ACK_STAT/VBTYP decision pending under Open Item #2. The table will be updated once the filter condition is confirmed.

---

## 8. User Interface

### 8.1 Selection Screen (ZLOG_CHNGE_TRUCK_VEND)

| Parameter         | Description                              | Mandatory | Notes                             |
|-------------------|------------------------------------------|-----------|-----------------------------------|
| Enhanced (RB1)    | Radio button — Enhanced execution path  | Default   | Triggers the vendor change flow   |
| Standard (RB2)    | Radio button — Standard execution path  | —         | Out of scope for this document    |
| Shipment Number   | Single value, mandatory, no intervals   | Yes       | Shipment to be reassigned         |

### 8.2 ALV Grid — Screen 9000 (Enhanced Path)

Displays shipment line items. The following fields are relevant to this enhancement:

| Field              | Edit Mode          | Value Help                                                                                          |
|--------------------|--------------------|-----------------------------------------------------------------------------------------------------|
| Vendor (TDLNR)     | Always editable    | **Mode A**: Dropdown from carrier rate contracts, filtered by belt-route and material group. **Mode B**: Standard F4 search help against vendor master. |
| Truck Number       | Always editable    | Standard search help against truck master                                                           |
| Delivery Quantity  | Editable (unless FTL) | Numeric entry, no search help                                                                    |
| Checkbox           | Selectable         | Row selection for save processing                                                                   |

### 8.3 Vendor Change Reason Popup — Screen 9004

Presented automatically when a vendor change is detected at save. The user selects from available reason codes. The "Same Rate" reasons R13 and R16 trigger the modularised rate-check flow. If the user cancels, the vendor is reverted to its original value.

### 8.4 VT02N — Error Display

Error messages appear inline within VT02N when ZLOG_TAA validation fails (FR-V04 and FR-V05). The shipment cannot be saved until the error is resolved (either the correct vendor is used, or the TAA allocation is updated upstream to reflect the intended vendor).

---

## 9. Behaviour Comparison — Enhanced Path Reason Codes

| Behaviour                                               | R13 (Transport Failure, Same Rate) | R16 (Business Exigency, Same Rate) | R15 / R18 (Premium Rate)  |
|---------------------------------------------------------|------------------------------------|-------------------------------------|---------------------------|
| Original vendor used for rate lookup                    | Yes                                | Yes                                 | No                        |
| Premium/Global rate flag set                            | No                                 | No                                  | Yes                       |
| Rate validation triggered (Mode A)                      | Yes                                | Yes                                 | Yes                       |
| Interchange vendor detection                            | Yes                                | Yes                                 | No                        |
| Rate-not-found error suppressed (interchange active)    | Yes                                | Yes                                 | No                        |
| Old condition record preserved (interchange active)     | Yes                                | Yes                                 | No                        |
| Special procedure (PTPK / PREM) assigned                | No                                 | No                                  | Yes                       |
| TFN status update in shipment flag log                  | Yes                                | No                                  | Yes (R15 only)            |

---

## 10. Configuration Dependencies

The following configuration entries in the feature-flag table `ZLOG_EXEC_VAR` govern the behaviour described in this specification:

| Configuration Entry              | Purpose                                                                     |
|----------------------------------|-----------------------------------------------------------------------------|
| ZSCM_RATE_RECTIFICATION          | Enables rate-rectification mode (Mode A) for the shipment type              |
| ZSCE_QWIK_RATE_VALIDATE          | Defines material groups requiring rate validation                           |
| ZSCE_QWIK_RATE_VALIDATE_SHTYP    | Defines shipment types requiring rate validation                            |
| ZSCM_INTCHNG_ORD                 | Enables interchange-vendor detection logic                                  |
| ZSHIP_FLAG_UPDATE                | Enables shipment flag log updates (including TFN for R13)                   |
| ZSCM_SHP_VEND_TRF_UPD           | Enables TRF synchronisation API call after vendor change                    |
| ZSCE_QWIK_RESTRICT_EXEC_MAILID  | Email recipients for rate-not-found notifications                           |

---

## 11. Error Messages

| Message                                                                                        | Type    | Trigger                                                             |
|------------------------------------------------------------------------------------------------|---------|---------------------------------------------------------------------|
| Vendor change not allowed: Shipment \<X\> is not registered in TAA allocation table            | Error   | Shipment number not in ZLOG_TAA (VT02N, FR-V04)                   |
| Vendor change not allowed: Vendor \<X\> is not allocated for Shipment \<Y\> in TAA table       | Error   | Shipment + Vendor combination not in ZLOG_TAA (VT02N, FR-V05)     |
| Rate is not maintained, contact PNC team                                                       | Error   | Freight rate not found and interchange vendor not applicable        |
| (Vendor eligibility failure message)                                                           | Error   | New vendor fails eligibility check during Enhanced path save        |
| (GSTN validation failure message)                                                              | Error   | GST registration mismatch                                           |
| Data saved                                                                                     | Success | All updates committed successfully                                  |

---

## 12. Acceptance Criteria

### 12.1 Enhanced Path — Vendor Search Help

| AC# | Scenario                                                                                                | Expected Result                                                                                         |
|-----|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| AC-E01 | Execute Enhanced path for a shipment type with rate-rectification configuration active (Mode A)       | Vendor field shows a dropdown list; dropdown is populated with carriers having active, date-valid contracts for the belt-route and material group |
| AC-E02 | Execute Enhanced path for a shipment type with rate-rectification configuration NOT active (Mode B)   | Vendor field is editable; pressing F4 opens the standard vendor master search help                      |
| AC-E03 | Mode B: User searches for a vendor by name and selects a result using F4                              | Selected vendor code appears in the Vendor field; the change is captured for save-time comparison       |
| AC-E04 | User changes the vendor, then edits the Truck Number field, then saves                                | Vendor-change reason popup appears; cancelling reverts the vendor to its original value                  |
| AC-E05 | User re-selects the same vendor (no actual change) and saves                                          | No reason popup appears; save proceeds without rate validation                                          |

### 12.2 Enhanced Path — Rate Check (R13 / R16)

| AC# | Scenario                                                                                                | Expected Result                                                                                         |
|-----|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| AC-M01 | R13 save — rate exists for original vendor (Mode A)                                                  | Shipment updated successfully; condition record number written to header description; TFN status logged  |
| AC-M02 | R16 save — rate exists for original vendor (Mode A)                                                  | Shipment updated successfully; condition record number written to header description; TFN status NOT logged |
| AC-M03 | R13 save — no rate found, existing condition record on shipment (interchange vendor active, Mode A)   | Interchange vendor flag active; old condition record and reason retained on header; save allowed; no error |
| AC-M04 | R13 save — no rate found, no existing condition record (Mode A)                                       | Error "Rate is not maintained, contact PNC team" displayed; PNC email triggered; save blocked           |
| AC-M05 | R13 save — Mode B (rate rectification not active)                                                     | Rate validation skipped; vendor updated via BAPI; no condition record description update                |
| AC-M06 | Two consecutive save cycles with different reason codes                                               | No stale values from the first save affect the second; globals reset correctly at the start of each save |
| AC-M07 | R15 / R18 save — verify R13/R16 changes have no impact on existing premium-rate flow                 | Premium rate flag set, special procedure assigned; no regression from modularisation                     |

### 12.3 VT02N — ZLOG_TAA Restriction

| AC# | Scenario                                                                                                | Expected Result                                                                                         |
|-----|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| AC-V01 | VT02N — vendor unchanged; other fields modified and saved                                             | Save allowed; no ZLOG_TAA validation triggered                                                          |
| AC-V02 | VT02N — vendor changed; Shipment Number NOT found in ZLOG_TAA                                        | Save blocked; error message per FR-V04 displayed                                                        |
| AC-V03 | VT02N — vendor changed; Shipment in ZLOG_TAA but new Vendor NOT in ZLOG_TAA for that Shipment        | Save blocked; error message per FR-V05 displayed                                                        |
| AC-V04 | VT02N — vendor changed; Shipment + new Vendor combination found in ZLOG_TAA                           | Save allowed; vendor updated on shipment normally                                                        |
| AC-V05 | VT01N (Create Shipment) — any vendor assigned                                                        | No ZLOG_TAA check triggered; restriction applies to changes only (VT02N)                               |
| AC-V06 | VT02N — Truck Number changed only (no vendor change)                                                 | Save allowed; ZLOG_TAA check not triggered                                                              |
| AC-V07 | ZLOG_CHNGE_TRUCK_VEND vendor change — existing program logic applies                                  | Existing validations within ZLOG_CHNGE_TRUCK_VEND are unaffected by VT02N restriction                  |
| AC-V08 | VT02N — vendor code entered without leading zeros (e.g., '1234' instead of '0000001234')              | ALPHA conversion applied; lookup succeeds using internal format; no false-negative validation error     |

---

## 13. Assumptions and Constraints

1. The `ZLOG_TAA` table is the authoritative source for approved vendor-shipment allocations; its content is maintained through the upstream TAA allocation process and is not modified by this enhancement.
2. The VT02N restriction applies to all users with VT02N access; there are no role-based exceptions.
3. ~~The ZLOG_TAA lookup uses Shipment Number (`SHNUMBER`) and Carrier (`CARRIER`) as the key combination. No filtering by `ACK_STAT`, `VBTYP`, or other fields is assumed unless further confirmed during Technical Specification elaboration.~~ **[Removed — converted to Pending Decision under Open Item #2. The filter condition must be confirmed before the TS WHERE clause is finalised. See FR-V02, FR-V03, and Section 15.]**
3. *(Renumbered)* The vendor code from VT02N must be ALPHA-converted before comparison with VTTK and before ZLOG_TAA lookup to ensure internal-format consistency. See FR-V09.
4. The vendor search help in Mode B (F4 against vendor master) does not pre-filter vendors by rate-contract eligibility; rate validation at save time handles eligibility.
5. The freight-rate calculation service must be configured with valid condition records for the relevant belt-route and material group combinations for the rate-check flow to return a rate.
6. Quantities are presented to the freight-rate calculation in Metric Tons; KG-to-MT conversion occurs automatically before the calculation.
7. Reason codes are identified by the first three characters of the reason description field and must match the configured values exactly.
8. The SAP standard BAPI for shipment change (`BAPI_SHIPMENT_CHANGE`), when invoked by external interfaces, is out of scope for the VT02N restriction unless explicitly confirmed.

---

## 14. Related Artefacts

| Artefact                                          | Description                                                                  |
|---------------------------------------------------|------------------------------------------------------------------------------|
| `ZLOG_CHNGE_TRUCK_VEND`                           | Custom Truck Vendor Change program — primary object for Enhanced path changes |
| `ZLOG_TAA`                                        | TAA Truck Assignment and Allocation table — source of truth for VT02N restriction |
| `ZLOG_EXEC_VAR`                                   | Feature-flag configuration table                                             |
| `FS_Same_Rate_Vendor_Change v1.2`                 | Related FS covering R13/R16 rate modularisation in detail                    |
| `FS_Reassignment_Restriction_Post_TPN`            | Related FS covering TPN-based vendor change restriction                      |
| `TS_Multiple_Vendor_Reassignment_Validation v1.1` | Technical Specification (updated in parallel with this document)             |

---

## 15. Open Items

| # | Item                                                                                               | Owner      | Status | Priority |
|---|----------------------------------------------------------------------------------------------------|------------|--------|----------|
| 1 | **[BLOCKING — CH-05 cannot start]** Confirm exact SAP User Exit or BAdI to be used for VT02N restriction. Run SE18 / SMOD in target system. Document the confirmed object in the TS before any build activity. | Developer  | **Open** | **Critical** |
| 2 | **[BLOCKING — FR-V02/FR-V03 WHERE clause incomplete]** Confirm whether `ACK_STAT` or `VBTYP` filter is needed in the ZLOG_TAA lookup for VT02N. Wrong filter choice can silently block valid changes or permit invalid ones. Decision must be encoded in FR-V02, FR-V03, and TS §3.3 before build. | Business   | **Open** | **Critical** |
| 3 | Confirm whether VT02N restriction should also apply to BAPI-based shipment changes from interfaces | Business   | Open   | Medium |
| 4 | Confirm dedicated message numbers or use of generic message 000 (ZLOG) for VT02N error messages   | Developer  | Open   | Low |
| 5 | **[New — RC-D]** Confirm CONVERSION_EXIT_ALPHA_INPUT is the correct conversion exit for vendor code normalisation in the target system. Validate against at least one vendor code with leading zeros in QA before build sign-off. | Developer  | Open   | High |

---

*End of Functional Specification v1.1*
