# Functional Specification: VT02N Vendor Code Change Restriction via ZLOG_TAA Validation

| Field              | Value                                              |
|--------------------|----------------------------------------------------|
| **Program**        | ZLOG_CHNGE_TRUCK_VEND / VT02N User Exit            |
| **Module**         | Logistics / Transportation Management              |
| **Version**        | 1.0                                                |
| **Date**           | 16-Apr-2026                                        |
| **Status**         | Draft                                              |
| **Reference**      | ZLOG_CHNGE_TRUCK_VEND, ZLOG_TAA                    |

---

## 1. Purpose

This document describes the functional requirement to **restrict vendor (service agent / carrier) code changes on a Shipment** when the change is initiated directly through SAP standard transaction **VT02N** (Change Shipment).

The restriction ensures that a vendor code change on a shipment in VT02N is only permitted when a valid entry for the **combination of the Shipment Number and the new Vendor Code exists in the custom TAA table `ZLOG_TAA`**. If no such entry is found, the system shall block the save and display an error message to the user.

---

## 2. Background and Context

### 2.1 ZLOG_TAA Table

`ZLOG_TAA` (TAA — Truck Assignment and Allocation) is a custom transparent table that records approved truck and vendor assignments for shipments. Key fields relevant to this requirement are:

| Field      | Type   | Description                              |
|------------|--------|------------------------------------------|
| MANDT      | CLNT   | Client (Key)                             |
| SHNUMBER   | CHAR   | Shipment Number (Key)                    |
| CARRIER    | CHAR   | Vendor / Carrier Code assigned           |
| ACK_STAT   | CHAR   | Acknowledgement Status                   |
| VEHICLE    | CHAR   | Truck / Vehicle Number                   |
| TONNAGE    | DEC    | Tonnage value                            |
| VBTYP      | CHAR   | Document Type                            |

An entry in `ZLOG_TAA` for a given shipment and carrier represents that this vendor has been formally allocated and approved through the TAA process for that shipment.

### 2.2 Current Behaviour in ZLOG_CHNGE_TRUCK_VEND

Within the custom program `ZLOG_CHNGE_TRUCK_VEND` (Enhanced path), a similar ZLOG_TAA-based restriction already exists for **indent vendor** assignments (introduced in change RD2K9A5851). When the vendor being assigned is configured as an indent vendor in `ZLOG_EXEC_VAR` (configuration name `ZSCM_INDENT_VENDOR`), the system checks whether a record for the Shipment Number + Carrier combination exists in `ZLOG_TAA` (with `ACK_STAT = 'R'`) before allowing the change.

**Gap**: This protection does not extend to changes made directly in SAP standard transaction **VT02N** (Change Shipment). A logistics user or planner with authorisation to VT02N can bypass the custom program entirely and change the service agent (vendor) on the shipment without any ZLOG_TAA validation.

### 2.3 Business Risk

Allowing unchecked vendor changes through VT02N:
- Assigns a vendor to a shipment that has not been formally allocated through the TAA process.
- Creates a mismatch between the ZLOG_TAA-recorded allocation and the actual shipment vendor, breaking downstream tracking and freight billing processes.
- Circumvents the multiple vendor reassignment validation controls enforced in the custom program.

---

## 3. Scope

### 3.1 In Scope

- Vendor code change restriction on SAP transaction **VT02N** (Change Shipment).
- Validation against the `ZLOG_TAA` table: check for existence of Shipment Number + Vendor Code combination.
- Error message display to block save when validation fails.
- Implementation via SAP Enhancement Framework (User Exit or BAdI for shipment processing).

### 3.2 Out of Scope

- Vendor changes made through the custom program `ZLOG_CHNGE_TRUCK_VEND` (handled separately by existing logic).
- Vendor changes in VT01N (Create Shipment) — restriction applies only to changes, not initial creation.
- Changes to truck number or other shipment fields not related to the vendor code.
- Modifications to the `ZLOG_TAA` table content or the TAA allocation process itself.

---

## 4. Functional Requirements

### FR-01: Vendor Change Detection in VT02N

The system shall detect when a user attempts to change the **Service Agent (Carrier / Vendor)** field (`VTTK-TDLNR`) on a shipment through transaction VT02N. The check shall fire only when:

- The user is operating in VT02N (Change Shipment), and
- The vendor code on the shipment is being **modified** (i.e., the new vendor value differs from the vendor currently saved on the shipment).

If the vendor is unchanged, the validation shall not trigger (no false positives).

### FR-02: ZLOG_TAA Shipment Entry Check

When a vendor change is detected (FR-01), the system shall check whether the current **Shipment Number** exists as an entry in the `ZLOG_TAA` table.

- **If no entry for the Shipment Number is found in `ZLOG_TAA`**: The vendor change shall be **blocked**. The system shall display an error message and prevent the shipment from being saved with the new vendor.
- **If an entry exists for the Shipment Number in `ZLOG_TAA`**: Proceed to FR-03.

### FR-03: ZLOG_TAA Shipment + Vendor Combination Check

When the Shipment Number is found in `ZLOG_TAA` (FR-02 passes), the system shall further check whether the **combination of Shipment Number and the new Vendor Code** exists as an entry in `ZLOG_TAA`.

- **If no entry for the Shipment Number + Vendor Code combination is found in `ZLOG_TAA`**: The vendor change shall be **blocked**. The system shall display an error message and prevent the shipment from being saved with the new vendor.
- **If an entry for the Shipment Number + Vendor Code combination is found in `ZLOG_TAA`**: The vendor change is permitted and processing continues normally.

### FR-04: Error Message — Shipment Not in ZLOG_TAA

When the Shipment Number is not found in `ZLOG_TAA` (FR-02 fails), the system shall display an error message of the following form:

> **Vendor change not allowed: Shipment \<SHIPMENT_NUMBER\> is not registered in TAA allocation table.**

The message shall be of type **Error (E)** to stop the save.

### FR-05: Error Message — Vendor + Shipment Combination Not in ZLOG_TAA

When the Shipment Number + Vendor Code combination is not found in `ZLOG_TAA` (FR-03 fails), the system shall display an error message of the following form:

> **Vendor change not allowed: Vendor \<VENDOR_CODE\> is not allocated for Shipment \<SHIPMENT_NUMBER\> in TAA table.**

The message shall be of type **Error (E)** to stop the save.

### FR-06: No Impact on Other Fields

The validation shall apply exclusively to changes in the **Vendor (Service Agent / TDLNR)** field. Changes to truck number, shipment dates, stages, or other shipment fields shall not be affected by this restriction.

### FR-07: No Impact on Non-Vendor VT02N Operations

All other existing VT02N functionality (status updates, stage management, route changes, etc.) shall remain unaffected.

### FR-08: Authorisation Transparency

The restriction shall apply uniformly to all users with VT02N access, regardless of their authorisation role or organisational unit. The control is data-driven (ZLOG_TAA content), not role-based.

---

## 5. Business Process Flow

### Current State (As-Is)

```
User enters VT02N
    └─► Opens shipment
    └─► Changes Service Agent (Vendor) field
    └─► Saves
         └─► Standard SAP validation only
         └─► No ZLOG_TAA check
         └─► Vendor updated on shipment (bypassing TAA allocation controls)
```

### Target State (To-Be)

```
User enters VT02N
    └─► Opens shipment
    └─► Changes Service Agent (Vendor) field
    └─► Saves
         └─► Standard SAP validations
         └─► [NEW] ZLOG_TAA Check triggered
               ├─► Check 1: Does SHNUMBER exist in ZLOG_TAA?
               │       └─► No  →  Error: "Shipment not registered in TAA table" → SAVE blocked
               │       └─► Yes → proceed to Check 2
               └─► Check 2: Does SHNUMBER + new CARRIER exist in ZLOG_TAA?
                       └─► No  →  Error: "Vendor not allocated for Shipment in TAA table" → SAVE blocked
                       └─► Yes → Vendor change allowed → SAVE proceeds normally
```

---

## 6. Validation Logic Summary

| Condition                                                         | Outcome                        |
|-------------------------------------------------------------------|--------------------------------|
| Vendor code unchanged in VT02N                                    | No check triggered — allowed   |
| Vendor changed AND Shipment Number NOT in ZLOG_TAA               | Blocked — Error FR-04          |
| Vendor changed AND Shipment in ZLOG_TAA BUT Vendor NOT in ZLOG_TAA | Blocked — Error FR-05        |
| Vendor changed AND Shipment + Vendor combination found in ZLOG_TAA | Allowed — save proceeds       |

---

## 7. Implementation Approach

### 7.1 Enhancement Point

The restriction shall be implemented via the **SAP Shipment User Exit or BAdI** applicable to transaction VT02N. Candidate enhancement points:

| Enhancement Type  | Name / Object                       | Trigger Point                              |
|-------------------|-------------------------------------|--------------------------------------------|
| User Exit         | `EXIT_SAPLV56U_001` (Function Group V56U) | During shipment header data SAVE processing |
| BAdI              | `BADI_SHIPMENT_CHANGE`              | On change / save of shipment data           |
| Enhancement Spot  | As per system-specific configuration | To be confirmed during Technical Specification |

> **Note**: The exact exit/BAdI to be used shall be confirmed and documented in the Technical Specification. The implementation must ensure the check fires only when the vendor field (`VTTK-TDLNR`) has changed.

### 7.2 ABAP Logic (Conceptual)

```abap
" Step 1: Detect vendor change
IF lv_new_vendor NE lv_old_vendor.

  " Step 2: Check Shipment exists in ZLOG_TAA
  SELECT SINGLE shnumber
    FROM zlog_taa
    INTO lv_shnumber
    WHERE shnumber = lv_shipment_number.

  IF sy-subrc NE 0.
    " Shipment not registered in TAA — block save
    MESSAGE e000(zlog) WITH 'Vendor change not allowed: Shipment'
                             lv_shipment_number
                             'is not registered in TAA allocation table'.
  ELSE.

    " Step 3: Check Shipment + Vendor combination in ZLOG_TAA
    SELECT SINGLE shnumber carrier
      FROM zlog_taa
      INTO (lv_shnumber, lv_carrier)
      WHERE shnumber = lv_shipment_number
        AND carrier  = lv_new_vendor.

    IF sy-subrc NE 0.
      " Vendor not allocated for this shipment in TAA — block save
      MESSAGE e000(zlog) WITH 'Vendor change not allowed: Vendor'
                               lv_new_vendor
                               'is not allocated for Shipment'
                               lv_shipment_number
                               'in TAA table'.
    ENDIF.

  ENDIF.

ENDIF.
```

---

## 8. Test Scenarios

| # | Scenario                                                                         | Expected Result                                              |
|---|----------------------------------------------------------------------------------|--------------------------------------------------------------|
| 1 | VT02N — vendor unchanged, other fields changed                                  | Save allowed — ZLOG_TAA check not triggered                  |
| 2 | VT02N — vendor changed, shipment NOT in ZLOG_TAA                                | Save blocked — Error per FR-04                               |
| 3 | VT02N — vendor changed, shipment in ZLOG_TAA but new vendor NOT in combination  | Save blocked — Error per FR-05                               |
| 4 | VT02N — vendor changed, shipment + new vendor combination exists in ZLOG_TAA   | Save allowed — vendor updated on shipment                    |
| 5 | VT01N (Create Shipment) — any vendor assigned                                   | No impact — restriction applies to VT02N only                |
| 6 | ZLOG_CHNGE_TRUCK_VEND (custom program) — vendor change                          | Existing custom program logic applies — this FS not in scope |
| 7 | VT02N — truck number changed only (no vendor change)                            | Save allowed — ZLOG_TAA check not triggered                  |
| 8 | VT02N — multiple shipments being processed, one has ZLOG_TAA entry, one does not | Each shipment processed independently per above logic        |

---

## 9. Assumptions and Constraints

1. The `ZLOG_TAA` table is the authoritative source for approved vendor-shipment allocations. Its content is maintained upstream through the TAA allocation process.
2. The restriction applies only when the vendor code (`VTTK-TDLNR` / Service Agent) is explicitly changed by the user. Shipments where the vendor is blank or where no change is detected shall not be subject to this check.
3. The check uses `SHNUMBER` (Shipment Number) and `CARRIER` (Vendor Code) as the lookup key combination in `ZLOG_TAA`. No additional filtering by `ACK_STAT`, `VBTYP`, or other fields is assumed unless specified during Technical Specification elaboration.
4. The enhancement shall not modify `ZLOG_TAA` data; it performs read-only lookups.
5. Error messages shall use the existing message class `ZLOG`, message number `000`, unless a dedicated message number is created during development.
6. The SAP standard shipment change BAPI (`BAPI_SHIPMENT_CHANGE`), if used by external systems, is out of scope for this restriction unless explicitly confirmed otherwise.

---

## 10. Related Artefacts

| Artefact                                          | Description                                                             |
|---------------------------------------------------|-------------------------------------------------------------------------|
| `ZLOG_CHNGE_TRUCK_VEND`                           | Custom program — contains existing ZLOG_TAA-based vendor restriction for indent vendors (RD2K9A5851) |
| `ZLOG_TAA`                                        | TAA Truck Assignment and Allocation table — source of truth for this validation |
| `ZLOG_EXEC_VAR`                                   | Feature flag configuration table — used in ZLOG_CHNGE_TRUCK_VEND for ZSCM_INDENT_VENDOR config |
| `FS_Reassignment_Restriction_Post_TPN.md`         | Related FS for TPN-based vendor change restriction in Enhanced path     |
| `FS_Same_Rate_Vendor_Change.md`                   | Related FS for same-rate (R13/R16) vendor reassignment                  |

---

## 11. Open Items

| # | Item                                                                                         | Owner    | Status |
|---|----------------------------------------------------------------------------------------------|----------|--------|
| 1 | Confirm exact User Exit / BAdI to be used for VT02N — to be resolved in Technical Specification | Developer | Open   |
| 2 | Confirm whether `ACK_STAT` or `VBTYP` filter is needed in the ZLOG_TAA lookup               | Business | Open   |
| 3 | Confirm if restriction should extend to BAPI-based shipment changes (`BAPI_SHIPMENT_CHANGE`) | Business | Open   |
| 4 | Confirm dedicated message numbers or use of generic message 000(ZLOG)                        | Developer | Open   |

---

*End of Functional Specification v1.0*
