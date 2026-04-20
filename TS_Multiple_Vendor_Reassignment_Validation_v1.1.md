# Technical Specification: Multiple Vendor Re-Assignment Validation

| Field               | Value                                                           |
|---------------------|-----------------------------------------------------------------|
| **Program**         | ZLOG_CHNGE_TRUCK_VEND / VT02N User Enhancement                 |
| **Module**          | Logistics / Transportation Management                           |
| **Version**         | 1.1                                                             |
| **Date**            | 17-Apr-2026                                                     |
| **Status**          | Draft — Blocked (2 Critical Open Items; see §13 and §16)        |
| **Reference FS**    | FS_Multiple_Vendor_Reassignment_Validation v1.1                 |

---

> **CHANGE HISTORY**
>
> | Version | Date | Author | Summary of Changes |
> |---------|------|--------|--------------------|
> | 1.0 | 17-Apr-2026 | — | Initial draft |
> | 1.1 | 17-Apr-2026 | — | RC-A: Enhancement point escalated to BLOCKING with explicit action; RC-B: Status updated; RC-C: VT02N Part-B refactored into 3 modular methods (§3.2); RC-D: ALPHA conversion added to §3.3 ABAP logic; RC-E: ACK_STAT/VBTYP note promoted to BLOCKING in §3.4; RC-F: 9 CH-04 methods added to class definition (§1.2); RC-G: SAP object and transport list added (§3.6); Review traceability table updated (§16) |

---

> **BLOCKING — The following must be resolved before implementation of CH-05 can begin:**
>
> 1. **Enhancement Object (RC-A)** — Confirm the exact SAP User Exit or BAdI for VT02N save-time validation via SE18/SMOD in the target system. The confirmed object must replace the candidate list in §3.1 before build.
> 2. **ACK_STAT/VBTYP Filter (RC-E)** — Business must confirm whether ZLOG_TAA lookups (§3.4) must filter by `ACK_STAT` or `VBTYP`. The WHERE clause template in §3.3 is marked with a placeholder until this is decided.

---

## 1. System Architecture

### 1.1 Program Structure — ZLOG_CHNGE_TRUCK_VEND

The program `ZLOG_CHNGE_TRUCK_VEND` is an ABAP report structured with five includes:

```
ZLOG_CHNGE_TRUCK_VEND          (Main Report)
 ├── ZLOG_CHNGE_TRUCK_VEND_TOP       (Global types, data declarations, constants)
 ├── ZLOG_CHNGE_TRUCK_VEND_SEL       (Selection screen definitions)
 ├── ZLOG_CHNGE_TRUCK_VEND_CLS       (Local class definitions and implementations)
 ├── ZLOG_CHNGE_TRUCK_VEND_MOD       (Screen modules and lcl_main class)
 └── ZLOG_CHNGE_TRUCK_VEND_STATUO01  (Screen 9005/9006 status modules)
```

### 1.2 Class Hierarchy

Three local classes are defined inline (not in SE24):

- **`lcl_change_truck_vend`** (defined in `_CLS`) — core business logic
  - **Existing instance methods**: `select_data`, `refresh`, `exclude_delivery_uc`, `include_delv`, `exclude_delivery_display`, `exclude_delivery_process`, `fill_vendor_reason`, `validate_rate`
  - **Existing static/event-handler methods**: `create_button`, `handle_button`, `handle_hc`, `data_changed`
  - **New instance methods added by CH-04** *(RC-F — previously missing from class interface)*:
    - `get_reason_code` — Extracts 3-character reason code from vendor-change reason description (FR-M01)
    - `handle_same_rate_logic` — Sets original vendor for R13/R16; sets premium flag for R15/R18 (FR-M02, FR-M03)
    - `perform_rate_validation` — Guards single rate-check execution per save cycle; skips in Mode B (FR-M04)
    - `calculate_freight_rate` — Calls `Z_SCE_SHIP_FREIGHT_CAL_QWIK` with correct parameters for R13/R16 vs R15/R18 (FR-M02)
    - `determine_interchange_vendor` — Evaluates all three interchange conditions and sets `gw_intr_cng_vend` (FR-M05)
    - `handle_rate_error` — Sends PNC email and raises error when rate absent and interchange not active (FR-M06, FR-M11)
    - `update_shipment_header` — Writes condition record or preserves old values for interchange scenario (FR-M07)
    - `apply_special_procedure` — Assigns PTPK/PREM for R15/R18 only; skipped for R13/R16 (FR-M08)
    - `update_ship_flag_log` — Writes TFN status for R13; excluded for R16 (FR-M09, FR-M10)

- **`lcl_event_reciever`** (defined in `_CLS`) — ALV event handler
  - Static methods: `data_changed`, `data_changed_finished`

- **`lcl_main`** (defined in `_MOD`) — Standard path and screen logic
  - Out of scope for this change

### 1.3 Execution Paths

```
INITIALIZATION
  └── CREATE OBJECT obj  (lcl_main)

AT SELECTION-SCREEN
  └── AUTHORITY-CHECK OBJECT 'ZLOG_AVAPS' ID 'ZACTN' FIELD '01'

START-OF-SELECTION
  ├── p_rb1 = 'X' (Enhanced Path)  ◄── All changes for this TS are here
  │     ├── SELECT from ZLOG_EXEC_VAR (ZSCM_RATE_RECTIFICATION) → gw_exec_var
  │     ├── go_assign->select_data()
  │     └── CALL SCREEN 9000
  │           └── MODULE user_command_9000 (SAVE command)
  │                 ├── Per-save global reset           ◄── CH-03 (New)
  │                 ├── Vendor change detection (snapshot)
  │                 ├── CALL SCREEN 9004 (vendor reason popup)
  │                 ├── Vendor eligibility checks
  │                 ├── Rate validation (modularised)   ◄── CH-04 (New)
  │                 ├── BAPI_SHIPMENT_CHANGE
  │                 └── Post-save updates
  │
  └── p_rb2 = 'X' (Standard Path) — Out of scope
```

---

## 2. Part A — Enhanced Path Changes

### 2.1 Change CH-01: Vendor Field Search Help — FORM fill_fldcat

**Location**: Main program (ZLOG_CHNGE_TRUCK_VEND), `FORM fill_fldcat`

**Current code** (Lines 181–191):

```abap
IF lp_fieldname = 'TDLNR'.
  gw_fcat-f4availabl = 'X'.
  IF gw_exec_var-active = abap_true.
    gw_fcat-drdn_hndl = 1.
    CLEAR: gw_fcat-ref_field,
           gw_fcat-ref_table.
  ELSE.
    CLEAR gw_fcat-drdn_hndl.
    gw_fcat-ref_field = 'LIFNR'.
    gw_fcat-ref_table = 'LFA1'.
  ENDIF.
ENDIF.
```

**Assessment**: This code already implements the Mode A / Mode B vendor search help split correctly. The ELSE branch (Mode B) sets `ref_field = 'LIFNR'` and `ref_table = 'LFA1'`, providing the standard vendor master F4. No structural change is required to this FORM.

**Verification required**: Confirm at runtime that when `gw_exec_var-active` is initial (Mode B), the F4 key on the TDLNR cell invokes the LFA1/LIFNR search help. If `FORM create_fcat` (Lines 3020–3022) registers TDLNR with blank `ref_field` and `ref_table`, this overrides `fill_fldcat`. Confirm call sequence: `create_fcat` is called first, then `fill_fldcat` — which means `fill_fldcat` sets the final values. The current FORM call sequence in `PERFORM create_fcat` → `PERFORM display_output` → ALV display is confirmed as correct.

**Mode A dropdown population** (`select_data` method, CLS Lines 386–437):

```abap
" Collect belt from ZLOG_BELT_ROUTE per route
SELECT SINGLE belt INTO lw_belt FROM zlog_belt_route WHERE route = gw_final-route.

" Query active carriers from rate contract table
SELECT belt mfrgr carrier counter date_from date_to status
  FROM zscmltclaneven INTO TABLE gt_rate
  WHERE belt  = lw_belt
  AND mfrgr   = lw_mfrgr
  AND date_from <= sy-datum
  AND date_to   >= sy-datum.

DELETE gt_rate WHERE status NE 'R'.   " Only rank-R carriers
SORT gt_rate BY carrier.
DELETE ADJACENT DUPLICATES FROM gt_rate COMPARING carrier.

" Populate dropdown handle 1
LOOP AT gt_rate INTO lw_rate.
  lw_dropdown-handle = 1.
  lw_dropdown-value  = lw_rate-carrier.
  APPEND lw_dropdown TO gt_dropdown.
ENDLOOP.
CALL METHOD go_grid->set_drop_down_table EXPORTING it_drop_down = gt_dropdown.
```

When `gw_exec_var-active = abap_true`: TDLNR field catalog sets `drdn_hndl = 1` (handle 1 maps to `gt_dropdown`). F4 shows the dropdown, not the LFA1 search help.

When `gw_exec_var-active` is initial: `set_drop_down_table` is not called (guarded in `MODULE display_data OUTPUT` by `IF gw_exec_var-active = abap_true`). TDLNR field catalog sets `ref_field = 'LIFNR'`, `ref_table = 'LFA1'`. F4 fires standard SAP vendor master search help.

---

### 2.2 Change CH-02: Vendor Change Detection and Snapshot Stability

**Location**: `lcl_event_reciever=>data_changed` (CLS include) and `MODULE user_command_9000` (Main program)

#### 2.2.1 ALV data_changed Event — Snapshot and Flag Capture

The `data_changed` event fires whenever the user edits a cell and moves focus. The snapshot of the original vendor (`gt_final_o`) must be captured once and remain stable across subsequent non-TDLNR edits within the same ALV session.

**Implementation pattern**:

```abap
CLASS lcl_event_reciever IMPLEMENTATION.
  METHOD data_changed.

    DATA: lw_mod_cell TYPE lvc_s_modi.
    FIELD-SYMBOLS: <gfs_final> TYPE gty_final.

    " Snapshot original state before any change (only on first edit)
    IF gt_final_o IS INITIAL.
      gt_final_o = gt_final.
    ENDIF.

    " Detect TDLNR change in the modified cells
    READ TABLE er_data_changed->mt_mod_cells INTO lw_mod_cell
      WITH KEY fieldname = 'TDLNR'.
    IF sy-subrc EQ 0.
      " Apply new vendor to ALL rows in gt_final
      LOOP AT gt_final ASSIGNING <gfs_final>.
        <gfs_final>-tdlnr = lw_mod_cell-value.
      ENDLOOP.
      UNASSIGN <gfs_final>.

      " Register TDLNR in the field change flag table
      gw_field_flag = lw_mod_cell-fieldname.   " = 'TDLNR'
      APPEND gw_field_flag TO gt_field_flag.
      CLEAR gw_field_flag.
    ENDIF.

    " Handle TRUCK_NO change (existing logic — no change to this block)
    READ TABLE er_data_changed->mt_mod_cells INTO lw_mod_cell
      WITH KEY fieldname = 'TRUCK_NO'.
    IF sy-subrc EQ 0.
      " ... existing truck change logic ...
    ENDIF.

  ENDMETHOD.
ENDCLASS.
```

**Key data objects**:

| Object         | Type               | Declared In | Purpose                                                |
|----------------|--------------------|-------------|--------------------------------------------------------|
| `gt_final_o`   | TABLE OF gty_final | TOP include | Stable pre-change snapshot of `gt_final`               |
| `gt_final`     | TABLE OF gty_final | TOP include | ALV working buffer; updated by `data_changed`          |
| `gt_field_flag`| TABLE OF char20    | TOP include | Accumulates names of changed fields ('TDLNR', etc.)    |
| `gt_final_copy`| TABLE OF gty_final | TOP include | Snapshot for old/new comparison in `data_changed_finished` |

**Design constraint**: `gt_final_o` must **not** be refreshed by subsequent non-TDLNR edit events. Once captured, it holds the vendor values as they were before the user began editing. This makes the save-time comparison reliable regardless of what other fields the user edits afterwards.

#### 2.2.2 Save-Time Vendor Change Detection — MODULE user_command_9000

At save time, the vendor change is detected by comparing `gt_final_o` (original snapshot) against `gt_final` (current ALV state).

**Implementation pattern** (within save loop):

```abap
" Local snapshot of original state for this save cycle
DATA: lt_final_o TYPE TABLE OF gty_final,
      lw_final   TYPE gty_final.

lt_final_o = gt_final_o.   " Copy of stable snapshot

LOOP AT gt_final ASSIGNING <gfs_final> WHERE chkbx = abap_true.

  READ TABLE lt_final_o INTO lw_final INDEX 1.
  IF sy-subrc EQ 0.
    IF lw_final-tdlnr NE <gfs_final>-tdlnr.   " Vendor has changed
      CALL SCREEN 9004 STARTING AT 10 3.       " Vendor reason popup
      IF gw_vend_can EQ abap_true.             " User cancelled popup
        LOOP AT gt_final ASSIGNING <lfs_final>.
          <lfs_final>-tdlnr = lw_final-tdlnr.  " Revert vendor in all rows
        ENDLOOP.
        go_grid->refresh_table_display( ... ).
        RETURN.
      ELSE.
        IF gw_reason IS NOT INITIAL.
          gw_header-zzres_des = gw_reason.      " Apply reason code
        ENDIF.
      ENDIF.
    ENDIF.
  ENDIF.
  ...
ENDLOOP.
```

**Critical design**: The primary trigger for Screen 9004 is `lw_final-tdlnr NE <gfs_final>-tdlnr` (snapshot comparison), not `gt_field_flag` state. Transient flag state (`gt_field_flag`) must not suppress the popup when the snapshot diff confirms a change.

---

### 2.3 Change CH-03: Per-Save-Cycle Global State Reset

**Location**: `MODULE user_command_9000` (Main program), immediately before the save processing loop.

**Implementation** (insertion point — after `CLEAR: lw_flag_dy, lw_vres_c, lw_rate_chk_done`):

```abap
" Per-save-cycle reset of R13/R16 working globals (FR-E06 / FR-M, mandatory)
CLEAR: gw_global_flag,
       gw_rate_app,
       gw_knumh,
       gw_add03.

LOOP AT gt_final ASSIGNING <gfs_final> WHERE chkbx = abap_true.
  " ... save processing ...
ENDLOOP.
```

**Purpose**: Prevents stale values of these globals from a prior save cycle contaminating the current one. Modules 7 and 8 (Section 2.4 below) depend on these being in their initial state at the start of each save.

**Globals reset and their roles**:

| Global          | Type       | Declared In | Role                                                       |
|-----------------|------------|-------------|------------------------------------------------------------|
| `gw_global_flag`| CHAR1      | TOP         | Premium rate flag (true for R15/R18 only; must be false for R13/R16) |
| `gw_rate_app`   | CHAR1      | TOP         | Rate applicability flag (set in `validate_rate`)           |
| `gw_knumh`      | KNUMH      | TOP         | Condition record number returned by freight FM             |
| `gw_add03`      | VTTK_ADD03 | TOP         | Add03 field (PTPK/PREM indicator for special procedure)    |

---

### 2.4 Change CH-04: Rate-Check Modularisation (9 Modules)

The inline R13/R16 rate-check logic within `MODULE user_command_9000` and `METHOD validate_rate` is to be refactored into nine discrete method calls. The save-loop main flow becomes:

```abap
LOOP AT gt_final ASSIGNING <gfs_final> WHERE chkbx = abap_true.
  CALL METHOD go_assign->get_reason_code.
  CALL METHOD go_assign->handle_same_rate_logic.
  CALL METHOD go_assign->perform_rate_validation.
  CALL METHOD go_assign->calculate_freight_rate.
  CALL METHOD go_assign->determine_interchange_vendor.
  CALL METHOD go_assign->handle_rate_error.
  CALL METHOD go_assign->update_shipment_header.
  CALL METHOD go_assign->apply_special_procedure.
  CALL METHOD go_assign->update_ship_flag_log.
ENDLOOP.
```

New methods must be added to the `lcl_change_truck_vend` class definition in `ZLOG_CHNGE_TRUCK_VEND_CLS` (see updated class interface in §1.2).

---

#### Module 1 — GET_REASON_CODE

**FR reference**: FR-M01  
**Location**: Main program, Lines 2191–2193 (current inline)

```abap
METHOD get_reason_code.
  lw_vendres = gw_header-zzres_des.
  lv_reason  = lw_vendres(3).           " First 3 chars: 'R13', 'R16', 'R15', 'R18'
  EXPORT lw_vendres TO MEMORY ID 'ZZRES_DES'.  " For user exit ZXV56U11
ENDMETHOD.
```

**Key variables**:

| Variable    | Type    | Description                                    |
|-------------|---------|------------------------------------------------|
| `lw_vendres`| CHAR80  | Full vendor-change reason description          |
| `lv_reason` | CHAR3   | Extracted 3-character reason code              |

---

#### Module 2 — HANDLE_SAME_RATE_LOGIC

**FR reference**: FR-M02, FR-M03  
**Location**: Main program, Lines 2197–2205 (current inline)

```abap
METHOD handle_same_rate_logic.
  IF iv_reason = 'R13' OR iv_reason = 'R16'.
    ev_same_rate        = abap_true.
    gw_final-tdlnr      = lw_final-tdlnr.  " Reset to original vendor for rate lookup
    " gw_global_flag is NOT set for R13/R16
  ENDIF.

  " R15/R18 contrast (existing logic, unchanged)
  IF lw_vendres(3) = 'R15' OR lw_vendres(3) = 'R18'.
    gw_global_flag   = abap_true.
    gw_gbl_old_tdlnr = lw_final-tdlnr.
  ENDIF.
ENDMETHOD.
```

**Design note**: `gw_global_flag` is intentionally **not set** for R13/R16. The per-save reset (CH-03) ensures it starts as initial, and this method leaves it initial for the same-rate path.

---

#### Module 3 — PERFORM_RATE_VALIDATION

**FR reference**: FR-M04  
**Location**: Main program, Lines 2207–2212 (current inline)

```abap
METHOD perform_rate_validation.
  " Guard: only execute if rate rectification is active for shipment type
  CHECK gw_exec_var-active = abap_true.

  IF lw_rate_chk_done IS INITIAL.
    IF gw_final-tdlnr   IS NOT INITIAL
    OR gw_final-truck_no IS NOT INITIAL.
      go_assign->validate_rate( ).
      lw_rate_chk_done = abap_true.     " Prevent re-execution in same save cycle
    ENDIF.
  ENDIF.
ENDMETHOD.
```

**Mode B behaviour**: When `gw_exec_var-active` is initial (rate rectification not active), `CHECK` causes the method to exit immediately. `gw_knumh` remains initial — no condition-record description update occurs for R13/R16 in Mode B.

---

#### Module 4 — CALCULATE_FREIGHT_RATE

**FR reference**: FR-M02, FR-M03  
**Location**: CLS include, `validate_rate` method, Lines 1016–1032 (current inline)

```abap
METHOD calculate_freight_rate.
  CALL FUNCTION 'Z_SCE_SHIP_FREIGHT_CAL_QWIK'
    EXPORTING
      i_tknum         = gw_final-tknum
      i_contract_type = lw_contract_type
      i_tdlnr         = gw_final-tdlnr       " Original vendor (R13/R16) or new vendor
      i_truck_no      = gw_final-truck_no
      i_quan          = lw_lfimg              " Quantity in MT
      i_confirm       = abap_true
      i_global_flag   = gw_global_flag        " abap_false for R13/R16; true for R15/R18
      i_sub_format    = lw_sub_format1
      i_old_tdlnr     = gw_gbl_old_tdlnr     " blank for R13/R16; old vendor for R15/R18
    IMPORTING
      e_freight_amt   = lw_freight_amt
      et_return       = lt_ret
      e_catype        = lw_catype
      e_add03         = lw_add03
      e_knumh         = gw_knumh.
ENDMETHOD.
```

**FM interface — Z_SCE_SHIP_FREIGHT_CAL_QWIK** (key parameters):

| Parameter       | Direction | R13/R16 Value             | R15/R18 Value                  |
|-----------------|-----------|---------------------------|--------------------------------|
| `i_tdlnr`       | Import    | **Original** vendor       | New vendor                     |
| `i_global_flag` | Import    | `abap_false`              | `abap_true`                    |
| `i_old_tdlnr`   | Import    | blank                     | Original vendor (for premium)  |
| `e_knumh`       | Export    | Condition record number   | Condition record number        |
| `e_add03`       | Export    | PTPK/PREM indicator       | PTPK/PREM indicator            |

**Pre-processing**: Quantity (`lw_lfimg`) is converted from KG to MT before the call if `gw_final-meins = 'KG'` using standard FM `UNIT_CONVERSION_SIMPLE`.

**Contract type derivation** (called before freight FM):

```abap
CALL FUNCTION 'Z_SCE_CONTRACT_TYPE'
  EXPORTING
    i_business        = lw_business
    i_sub_business    = lw_sub_business
    i_sub_format      = lw_sub_format
    i_prod_category   = lw_prod_category
    i_service_product = lw_ser_prod
  IMPORTING
    e_contract_type   = lw_contract_type.
```

---

#### Module 5 — DETERMINE_INTERCHANGE_VENDOR

**FR reference**: FR-M05  
**Location**: CLS include, `validate_rate` method, Lines 1060–1076 (current inline)

```abap
METHOD determine_interchange_vendor.
  CLEAR: gw_intr_cng_vend, gw_vttk_cond.

  SELECT SINGLE tknum tpbez tdlnr zzres_des
    FROM vttk INTO gw_vttk_cond
    WHERE tknum = s_tknum-low.

  IF sy-subrc = 0.
    READ TABLE lt_zlog_exec_var INTO lw_zlog_exec_var1
      WITH KEY name = gc_zscm_intchng_ord.
    IF lw_zlog_exec_var1-remarks = gw_vend_res.
      IF gw_vttk_cond-tpbez IS NOT INITIAL AND
         ( gw_vttk_cond-zzres_des = gc_r13 OR
           gw_vttk_cond-zzres_des = gc_r16 ).
        gw_intr_cng_vend = 'X'.
      ENDIF.
    ENDIF.
  ENDIF.
ENDMETHOD.
```

**Constants** (CLS include):

```abap
CONSTANTS:
  gc_r13          TYPE rvari_vnam VALUE 'TRANSPORT FAILURE (SAME RATE)',
  gc_r16          TYPE rvari_vnam VALUE 'BUSINESS EXIGENCY (SAME RATE)',
  gc_zscm_intchng_ord TYPE rvari_vnam VALUE 'ZSCM_INTCHNG_ORD'.
```

**Key globals set by this method**:

| Global           | Type           | Purpose                                          |
|------------------|----------------|--------------------------------------------------|
| `gw_intr_cng_vend`| CHAR1         | Interchange vendor flag ('X' = active)           |
| `gw_vttk_cond`   | gty_vttk_cond  | Shipment header condition data from VTTK          |

---

#### Module 6 — HANDLE_RATE_ERROR

**FR reference**: FR-M06, FR-M11  
**Location**: CLS include, `validate_rate` method, Lines 1078–1095 (current inline)

```abap
METHOD handle_rate_error.
  IF lw_freight_amt IS INITIAL AND gw_intr_cng_vend = ''.
    " Send email to PNC team
    IF lt_mail_id IS NOT INITIAL.
      CALL FUNCTION 'Z_SCE_SEND_MAIL'
        EXPORTING
          im_tknum  = gw_final-tknum
          im_signi  = lw_signi
          im_route  = lw_vttk-route
          im_mfrgr  = lw_lips-mfrgr
          it_mailid = lt_mail_id
          im_tdlnr  = gw_final-tdlnr
        IMPORTING
          et_return = lt_ret.
    ENDIF.
    MESSAGE 'Rate is not maintained,contact PNC team'(077) TYPE 'E'.
  ELSE.
    gw_add03 = lw_add03.
  ENDIF.
ENDMETHOD.
```

**Error suppression logic**:
- Error is raised when: `lw_freight_amt IS INITIAL` **AND** `gw_intr_cng_vend = ''`
- Error is suppressed when: `gw_intr_cng_vend = 'X'` (R13/R16 interchange active)

**FM Z_SCE_SEND_MAIL interface**:

| Parameter   | Direction | Type                      | Description                   |
|-------------|-----------|---------------------------|-------------------------------|
| `im_tknum`  | Import    | TKNUM                     | Shipment number               |
| `im_signi`  | Import    | SIGNI                     | Truck number (vehicle ID)     |
| `im_route`  | Import    | ROUTR                     | Route                         |
| `im_mfrgr`  | Import    | MFRGR                     | Material freight group        |
| `it_mailid` | Import    | ZEHS_EMAIL_RECIPIENTS_TT  | Email recipient list          |
| `im_tdlnr`  | Import    | TDLNR                     | Vendor (carrier)              |
| `et_return` | Export    | BAPIRET2_T                | Return messages               |

Mail recipients are configured in `ZLOG_EXEC_VAR` with name `ZSCE_QWIK_RESTRICT_EXEC_MAILID`.

---

#### Module 7 — UPDATE_SHIPMENT_HEADER

**FR reference**: FR-M07, FR-M08 (exclusion)  
**Location**: Main program, Lines 2232–2256 (current inline)

```abap
METHOD update_shipment_header.
  " Standard: apply condition record number to shipment header description
  IF gw_knumh IS NOT INITIAL.
    gw_header-description  = gw_knumh.
    gw_headerx-description = 'C'.
  ENDIF.

  " Interchange vendor override: retain old condition record and reason code
  IF gw_intr_cng_vend = 'X'.
    gw_header-service_agent_id = gw_final-tdlnr.          " New vendor (user's choice)
    gw_header-description      = gw_vttk_cond-tpbez.     " Old condition record preserved
    gw_header-zzres_des        = gw_vttk_cond-zzres_des. " Old reason code preserved
  ENDIF.
ENDMETHOD.
```

**BAPI_SHIPMENT_CHANGE field mapping for R13/R16**:

| BAPI Header Field     | Action Field        | R13/R16 Value                              |
|-----------------------|---------------------|--------------------------------------------|
| `service_agent_id`    | = 'C'               | New vendor (user-selected)                 |
| `description`         | = 'C'               | KNUMH (condition record) or old TPBEZ     |
| `zzres_des`           | (set directly)      | Selected reason or old reason code         |
| `special_procedure_id`| **Not set**         | Intentionally skipped for R13/R16          |
| `container_id`        | = 'C' (if truck changed) | Truck number                          |

**Mode B note**: In Mode B, `gw_knumh` remains initial after CH-03 reset and Module 3 skips rate validation. Therefore `gw_header-description` is not updated by the R13/R16 flow in Mode B.

---

#### Module 8 — APPLY_SPECIAL_PROCEDURE

**FR reference**: FR-M08  
**Location**: Main program, Lines 2241–2249 (current inline)

```abap
METHOD apply_special_procedure.
  IF gw_global_flag = abap_true AND gw_rate_app = abap_true.
    IF gw_add03 = 'PTPK'.
      gw_header-special_procedure_id  = 'PTPK'.
      gw_headerx-special_procedure_id = 'C'.
    ELSE.
      gw_header-special_procedure_id  = 'PREM'.
      gw_headerx-special_procedure_id = 'C'.
    ENDIF.
  ENDIF.
ENDMETHOD.
```

**R13/R16 behaviour**: `gw_global_flag` remains `abap_false` after CH-03 reset (Module 2 does not set it for R13/R16). Therefore the entire IF block is bypassed — no special procedure is assigned for the same-rate path.

---

#### Module 9 — UPDATE_SHIP_FLAG_LOG

**FR reference**: FR-M09, FR-M10  
**Location**: Main program, Lines 2883–2888 (current inline)

```abap
METHOD update_ship_flag_log.
  IF lw_vendres(3) = 'R01' OR lw_vendres(3) = 'R13' OR
     lw_vendres(3) = 'R14' OR lw_vendres(3) = 'R15'.
    CALL FUNCTION 'Z_LOG_SHIPFLLOG_UPDATE'
      EXPORTING
        i_shnumber = gw_final-tknum
        i_status   = 'TFN'.
  ENDIF.
ENDMETHOD.
```

**R13**: Included in condition → TFN status written to `ZLOG_SHIPFLLOG`.  
**R16**: **Not** in condition → TFN status NOT written.

**FM Z_LOG_SHIPFLLOG_UPDATE interface**:

| Parameter    | Direction | Type      | Description                       |
|--------------|-----------|-----------|-----------------------------------|
| `i_shnumber` | Import    | OIG_SHNUM | Shipment number                   |
| `i_status`   | Import    | CHAR7     | New status code (e.g., 'TFN')     |

---

### 2.5 BAPI Call and Post-Save Processing

**BAPI_SHIPMENT_CHANGE** (Main program, Lines 2259–2264):

```abap
CALL FUNCTION 'BAPI_SHIPMENT_CHANGE'
  EXPORTING
    headerdata       = gw_header
    headerdataaction = gw_headerx
  TABLES
    return           = lt_return.
```

**Post-BAPI commit and verification** (Lines 2270–2282):

```abap
READ TABLE lt_return TRANSPORTING NO FIELDS WITH KEY type = 'E'.
IF sy-subrc NE 0.
  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT' EXPORTING wait = 'X'.
  " Wait loop: verify vendor update in VTTK (up to 60 seconds)
  DO 60 TIMES.
    SELECT SINGLE tdlnr FROM vttk INTO gw_tdlnr WHERE tknum = <gfs_final>-tknum.
    IF sy-subrc = 0 AND ( <gfs_final>-tdlnr = gw_tdlnr ).
      WAIT UP TO 1 SECONDS.
      EXIT.
    ELSE.
      WAIT UP TO 1 SECONDS.
    ENDIF.
  ENDDO.
ELSE.
  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
  MESSAGE e040(zlog) WITH text-052.
  RETURN.
ENDIF.
```

**Post-save update sequence** (after successful commit):

1. `Z_UPDATE_VEHICLE_NO` — Update vehicle master if truck number changed
2. `Z_YTTS_UPDATE_T` — Update YTTS truck assignment header (YTTSTX0001)
3. `Z_UPDATE_YTTS2` — Update YTTS truck assignment item (YTTSTX0002)
4. MODIFY `ZLOG_TAA` — Update carrier and vehicle in TAA table
5. `Z_SCM_SHP_VEND_SYNCTRF_API` — TRF synchronisation API
6. `Z_LOG_SHIPFLLOG_UPDATE` — Ship flag log update (Module 9)
7. `Z_PTC_EWM_BOE_DETAIL` — BOE check

---

### 2.6 Rate Applicability Check — validate_rate Method

Before `Z_SCE_SHIP_FREIGHT_CAL_QWIK` is called, `validate_rate` performs a chain of checks:

```
1. SELECT SINGLE from VTTK for the shipment → get shtyp, route
2. Check ZLOG_EXEC_VAR for ZSCE_QWIK_RATE_VALIDATE_SHTYP matching shtyp
3. SELECT from TVRAB for route → get destination zone (knend)
4. SELECT from TZONE for zone → get country (land1)
5. Check: land1 = 'IN' (India)
6. SELECT from VTTP → get first delivery
7. SELECT from LIPS → get material freight group (mfrgr)
8. Check ZLOG_EXEC_VAR for ZSCE_QWIK_RATE_VALIDATE matching mfrgr
9. If all pass → SET gw_rate_app = abap_true
```

Only when `gw_rate_app = abap_true` does the system proceed to determine business parameters (via `Z_EFR_PROD_CAT`, `Z_SCM_GET_BUSINESS`, `Z_SCM_EFR_CHECK`, `Z_SCE_CONTRACT_TYPE`) and invoke the freight calculation.

---

## 3. Part B — VT02N ZLOG_TAA Restriction (New Enhancement)

### 3.1 Enhancement Identification *(BLOCKING — must be confirmed before CH-05 build)*

The VT02N restriction must be implemented via a SAP enhancement point that fires during shipment save processing in the Change Shipment transaction. Candidate objects pending confirmation:

| Enhancement Type | Object Name                          | Trigger Point                                      |
|------------------|--------------------------------------|----------------------------------------------------|
| User Exit        | `EXIT_SAPLV56U_001` (Function Group V56U) | During shipment header data SAVE processing   |
| BAdI             | `BADI_SHIPMENT_CHANGE`               | On change / save of shipment data                  |
| Enhancement Spot | (system-specific — to be confirmed)  | Available enhancement spot in shipment save flow   |

> **ACTION REQUIRED (BLOCKING)**: Run transaction **SE18** (BAdI Explorer) and **SMOD/CMOD** (User Exit) in the target system to confirm which object is available and appropriate. The confirmed object must be documented here and in §3.6 (Object List) before any build activity on CH-05 begins. Until confirmed, CH-05 status remains Planned and cannot move to In Progress.

The enhancement must have access to:
- The shipment number being processed (`vttk-tknum`)
- The old vendor value (before change) — read from VTTK database
- The new vendor value (after user input) — from the enhancement changing parameter

---

### 3.2 VT02N Modular Design *(New — RC-C)*

To be consistent with the modular approach of Part A (CH-04), the VT02N validation logic is decomposed into three named methods. These are implemented as static methods within the confirmed enhancement include or as a dedicated local helper class defined in the exit include.

#### Method Structure

```
[Enhancement Include / Helper Class]
 ├── detect_vendor_change( )     → returns ev_changed TYPE abap_bool
 ├── check_shipment_in_taa( )    → raises MESSAGE if not found
 └── check_vendor_in_taa( )      → raises MESSAGE if not found
```

#### Method 1 — DETECT_VENDOR_CHANGE

**Purpose**: Read the vendor currently stored in VTTK, apply ALPHA normalisation to both values, and determine whether the vendor is actually being changed.

```abap
METHOD detect_vendor_change.
  " Read current saved vendor from VTTK database
  SELECT SINGLE tdlnr INTO lv_old_vendor
    FROM vttk
    WHERE tknum = iv_tknum.

  " Normalise new vendor to internal format (FR-V09 / RC-D)
  CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
    EXPORTING input  = iv_new_vendor_raw
    IMPORTING output = lv_new_vendor.

  " Normalise old vendor to be safe (should already be internal, but defensive)
  CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
    EXPORTING input  = lv_old_vendor
    IMPORTING output = lv_old_vendor.

  IF lv_new_vendor NE lv_old_vendor.
    ev_changed    = abap_true.
    ev_new_vendor = lv_new_vendor.   " Pass normalised value to subsequent methods
  ELSE.
    ev_changed = abap_false.
  ENDIF.
ENDMETHOD.
```

#### Method 2 — CHECK_SHIPMENT_IN_TAA

**Purpose**: Verify the shipment number has at least one qualifying entry in ZLOG_TAA.

```abap
METHOD check_shipment_in_taa.
  DATA: lv_shnumber TYPE zsce_shnumber.

  SELECT SINGLE shnumber INTO lv_shnumber
    FROM zlog_taa
    WHERE shnumber = iv_tknum
    " ── PENDING: add ACK_STAT / VBTYP filter here once Open Item #2 is resolved ──
    " AND ack_stat = 'R'   " Example — confirm exact condition with business
    .

  IF sy-subrc NE 0.
    MESSAGE e000(zlog) WITH 'Vendor change not allowed: Shipment'
                             iv_tknum
                             'is not registered in TAA allocation table'.
  ENDIF.
ENDMETHOD.
```

#### Method 3 — CHECK_VENDOR_IN_TAA

**Purpose**: Verify the normalised new vendor exists in ZLOG_TAA for this shipment.

```abap
METHOD check_vendor_in_taa.
  DATA: lv_shnumber TYPE zsce_shnumber,
        lv_carrier  TYPE zscm_carrier.

  SELECT SINGLE shnumber carrier INTO (lv_shnumber, lv_carrier)
    FROM zlog_taa
    WHERE shnumber = iv_tknum
      AND carrier  = iv_new_vendor
    " ── PENDING: add ACK_STAT / VBTYP filter here once Open Item #2 is resolved ──
    .

  IF sy-subrc NE 0.
    MESSAGE e000(zlog) WITH 'Vendor change not allowed: Vendor'
                             iv_new_vendor
                             'is not allocated for Shipment'
                             iv_tknum
                             'in TAA table'.
  ENDIF.
ENDMETHOD.
```

---

### 3.3 ABAP Logic — VT02N ZLOG_TAA Validation (Orchestration)

The following orchestration logic calls the three modular methods above within the confirmed enhancement point:

```abap
" ── Orchestration: called from confirmed enhancement exit / BAdI ──

DATA: lv_new_vendor_raw TYPE tdlnr,   " Raw value from enhancement parameter
      lv_new_vendor     TYPE tdlnr,   " Normalised (ALPHA) value
      lv_changed        TYPE abap_bool.

" lv_new_vendor_raw: populate from the enhancement importing parameter
" (exact field name depends on confirmed exit/BAdI — update after §3.1 resolved)
lv_new_vendor_raw = <enhancement_new_vendor_field>.

" Step 1: Detect whether vendor is actually changing + ALPHA normalise (FR-V01, FR-V09)
CALL METHOD lcl_vt02n_taa_check=>detect_vendor_change
  EXPORTING
    iv_tknum           = <shipment_number>
    iv_new_vendor_raw  = lv_new_vendor_raw
  IMPORTING
    ev_changed         = lv_changed
    ev_new_vendor      = lv_new_vendor.

IF lv_changed = abap_true.

  " Step 2: Check Shipment Number exists in ZLOG_TAA (FR-V02)
  CALL METHOD lcl_vt02n_taa_check=>check_shipment_in_taa
    EXPORTING
      iv_tknum = <shipment_number>.

  " Step 3: Check Shipment + normalised new Vendor in ZLOG_TAA (FR-V03)
  CALL METHOD lcl_vt02n_taa_check=>check_vendor_in_taa
    EXPORTING
      iv_tknum      = <shipment_number>
      iv_new_vendor = lv_new_vendor.

ENDIF.
```

**Message type**: `E` (Error) — causes the save to be halted and the error message displayed in the status bar. The shipment is not updated.

---

### 3.4 ZLOG_TAA Table Access Pattern

| Step | Method                  | SELECT Type   | Table    | WHERE Condition                                                   | Outcome Field       |
|------|-------------------------|---------------|----------|-------------------------------------------------------------------|---------------------|
| 1    | detect_vendor_change    | SELECT SINGLE | VTTK     | `tknum = <shipment_number>`                                       | `tdlnr` (old vendor)|
| 2    | check_shipment_in_taa   | SELECT SINGLE | ZLOG_TAA | `shnumber = <shipment_number>` *(+ pending ACK_STAT/VBTYP)*      | `shnumber`          |
| 3    | check_vendor_in_taa     | SELECT SINGLE | ZLOG_TAA | `shnumber = <shipment_number> AND carrier = <normalised_vendor>` *(+ pending ACK_STAT/VBTYP)* | `shnumber, carrier` |

> **BLOCKING — ACK_STAT / VBTYP Filter (RC-E)**: The WHERE clauses for Steps 2 and 3 contain a `PENDING` placeholder comment. Business must confirm whether:
> - Only entries with a specific `ACK_STAT` value (e.g., `'R'` = Released) should qualify; and/or
> - Only entries with a specific `VBTYP` (document type) should qualify.
>
> The WHERE clause must be updated in both methods (`check_shipment_in_taa`, `check_vendor_in_taa`) before build sign-off. Choosing the wrong filter can silently block valid vendor changes (over-restrictive) or allow invalid ones (under-restrictive).

---

### 3.5 Error Messages for VT02N

The existing message class `ZLOG` message number `000` (generic with message variables) is used as placeholder. If dedicated message numbers are created during development, replace `e000(zlog)` with the specific message ID.

| Error Code     | Text Template                                                                                   | Type |
|----------------|-------------------------------------------------------------------------------------------------|------|
| `e000(zlog)`   | `Vendor change not allowed: Shipment <SHNUMBER> is not registered in TAA allocation table`      | E    |
| `e000(zlog)`   | `Vendor change not allowed: Vendor <CARRIER> is not allocated for Shipment <SHNUMBER> in TAA table` | E    |

---

### 3.6 SAP Object and Transport List — CH-05 *(New — RC-G)*

> **Note**: This section contains placeholders for fields that depend on the confirmed enhancement object (Open Item #1). Update all entries marked `[TBC]` once §3.1 is resolved.

| Object Category      | Object Name / Description                                          | Status  |
|----------------------|--------------------------------------------------------------------|---------|
| **Enhancement**      | Confirmed exit: `[TBC — EXIT_SAPLV56U_001 or BAdI confirmed name]`| PENDING |
| **CMOD Project**     | Project name: `[TBC — e.g., ZLOG_VT02N_TAA]`                     | PENDING |
| **Exit Include**     | Include: `[TBC — e.g., ZXV56U01 for EXIT_SAPLV56U_001]`          | PENDING |
| **Helper Class**     | `lcl_vt02n_taa_check` — defined within exit include; contains `detect_vendor_change`, `check_shipment_in_taa`, `check_vendor_in_taa` | Ready to code once exit confirmed |
| **Message Class**    | `ZLOG` — existing; dedicated message numbers to be assigned for FR-V04 and FR-V05 (Open Item #4) | Open Item #4 |
| **Package**          | `[TBC — align with existing ZLOG_CHNGE_TRUCK_VEND package]`       | PENDING |
| **Transport Request**| `[TBC — to be created at build start]`                            | PENDING |
| **Test Program**     | Unit test program: `[TBC — e.g., ZTEST_VT02N_TAA_VALIDATION]`    | PENDING |
| **ZLOG_TAA**         | Read access only in VT02N path (no table changes for CH-05)        | Confirmed |
| **VTTK**             | Read access — `SELECT SINGLE tdlnr` in `detect_vendor_change`      | Confirmed |

**Steps to complete this section**:
1. Run SE18 / SMOD in target system → confirm enhancement object → update row 1 and row 2.
2. Create CMOD project (if User Exit) or BAdI implementation (if BAdI) → update row 2.
3. Identify the exit include name → update row 3.
4. Agree on message numbers with basis → update row 5 and close Open Item #4.
5. Confirm package → update row 6.
6. Raise transport request at build start → update row 7.

---

## 4. Key Global Variables

| Variable             | Type              | Declared In   | Purpose                                                        |
|----------------------|-------------------|---------------|----------------------------------------------------------------|
| `gw_global_flag`     | CHAR1             | TOP           | Premium rate flag (true for R15/R18 only; false for R13/R16)  |
| `gw_gbl_old_tdlnr`  | TDLNR             | TOP           | Old vendor for premium rate lookup (R15/R18 only)             |
| `gw_rate_app`        | CHAR1             | TOP           | Rate applicability flag (set in `validate_rate`)              |
| `gw_knumh`           | KNUMH             | TOP           | Condition record number from freight calculation FM            |
| `gw_add03`           | VTTK_ADD03        | TOP           | Add03 field (PTPK/PREM indicator)                             |
| `gw_intr_cng_vend`   | CHAR1             | TOP           | Interchange vendor flag ('X' = active)                        |
| `gw_vttk_cond`       | gty_vttk_cond     | TOP           | Shipment header condition data (for interchange detection)    |
| `gw_vend_res`        | CHAR80            | TOP           | Current vendor-change reason context                          |
| `gw_exec_var`        | gty_exec_var      | TOP           | Rate rectification config (name, shtyp, active flag)          |
| `gw_final`           | gty_final         | TOP           | Current working row in the save loop                          |
| `gt_final`           | TABLE OF gty_final| TOP           | ALV output table (shipment line items)                        |
| `gt_final_o`         | TABLE OF gty_final| TOP           | Pre-change snapshot of `gt_final` for save-time comparison    |
| `gt_field_flag`      | TABLE OF char20   | TOP           | Accumulates names of changed fields during ALV session        |
| `lw_vendres`         | CHAR80            | Main (local)  | Full vendor-change reason description                         |
| `lw_rate_chk_done`   | CHAR1             | Main (local)  | Prevents multiple rate-check calls within a save cycle        |

---

## 5. Data Model

### 5.1 Custom Tables

| Table             | Description                                   | Access  | Key Fields                          |
|-------------------|-----------------------------------------------|---------|-------------------------------------|
| `ZLOG_TAA`        | Truck Assignment and Allocation               | Read (VT02N restriction); R/W (post-save update in Enhanced path) | MANDT, SHNUMBER, VBTYP |
| `ZLOG_EXEC_VAR`   | Configuration / Feature-flag table            | Read    | MANDT, NAME, NUMB, SHTYP            |
| `ZLOG_SHIPFLLOG`  | Shipment flag change log                      | R/W     | MANDT, TKNUM, SEQNO                 |
| `ZLOG_SHIP_FLAG`  | Shipment executable flag                      | R/W     | MANDT, TKNUM, CARRIER               |
| `ZLOG_BELT_ROUTE` | Belt-Route mapping                            | Read    | MANDT, BELT, ROUTE                  |
| `ZSCMLTCLANEVEN`  | Rate contract table for carriers              | Read    | BELT, MFRGR, CARRIER, COUNTER       |
| `YTTSTX0001`      | YTTS truck assignment header                  | R/W     | MANDT, AREA, REPORT_NO              |
| `YTTSTX0002`      | YTTS truck assignment item                    | R/W     | MANDT, AREA, REPORT_NO, ITEM_NO     |
| `YTTSTM0001`      | YTTS truck master data                        | Read    | MANDT, TRUCK_NO                     |
| `YTTSA`           | YTTS audit log                                | Write   | MANDT, (keys vary)                  |
| `ZYTTSPARA`       | YTTS parameter table                          | Read    | MANDT, (keys vary)                  |

### 5.2 SAP Standard Tables

| Table  | Description              | Access |
|--------|--------------------------|--------|
| `VTTK` | Shipment Header          | Read   |
| `VTTP` | Shipment Item            | Read   |
| `LIKP` | Delivery Header          | Read   |
| `LIPS` | Delivery Item            | Read   |
| `LFA1` | Vendor Master (General)  | Read (F4 search help) |
| `MARC` | Plant Data for Material  | Read   |
| `TVRAB`| Route-Zone Mapping       | Read   |
| `TZONE`| Zone-Country Mapping     | Read   |

### 5.3 Key Custom Structures and Types (TOP include)

```abap
" Shipment header condition data (for interchange vendor detection — Module 5)
TYPES: BEGIN OF gty_vttk_cond,
         tknum     TYPE vttk-tknum,
         tpbez     TYPE vttk-tpbez,       " Condition record reference (freight)
         tdlnr     TYPE tdlnr,
         zzres_des TYPE vttk-zzres_des,   " Vendor change reason stored on shipment
       END OF gty_vttk_cond.

" ALV output structure (core working table gt_final)
TYPES: BEGIN OF gty_final,
         chkbx    TYPE char1,
         tknum    TYPE tknum,
         tpnum    TYPE pnum,
         area     TYPE yarea,
         report_no TYPE yreport_no,
         item_no  TYPE posnr_vl,
         vbeln    TYPE vbeln_vl,
         tdlnr    TYPE zscm_carrier,      " Vendor / Carrier
         truck_no TYPE ytruck_no,
         truck_no_t TYPE ytruck_no,
         function TYPE ystats,
         posnr    TYPE posnr_vl,
         matnr    TYPE matnr,
         name1_k  TYPE name1,
         lfimg    TYPE lfimg,
         meins    TYPE meins,
         vgbel    TYPE vgbel,
         vgpos    TYPE vgpos,
         werks    TYPE werks_d,
         route    TYPE route,
         vtweg    TYPE vtweg,
         mfrgr    TYPE mfrgr,
         shtyp    TYPE shtyp,
         row_edit TYPE lvc_t_styl,
         mna_flg  TYPE char1,
       END OF gty_final.

" Rate rectification configuration (read from ZLOG_EXEC_VAR)
TYPES: BEGIN OF gty_exec_var,
         name   TYPE rvari_vnam,
         shtyp  TYPE shtyp,
         active TYPE zactive_flag,
       END OF gty_exec_var.
```

---

## 6. Full Call Graph — Enhanced Path (To-Be)

```
ZLOG_CHNGE_TRUCK_VEND  [PROGRAM - main entry]
 ├── ZLOG_CHNGE_TRUCK_VEND_TOP         [INCLUDE - Global data, types, constants]
 ├── ZLOG_CHNGE_TRUCK_VEND_SEL         [INCLUDE - Selection screen]
 ├── ZLOG_CHNGE_TRUCK_VEND_CLS         [INCLUDE - Local classes]
 │     ├── lcl_change_truck_vend=>select_data
 │     │     ├── YTTSTX0001            [TABLE - truck assignment data]
 │     │     ├── VTTK, VTTP            [TABLE - shipment header/item]
 │     │     ├── LIKP, LIPS            [TABLE - delivery header/item]
 │     │     ├── ZLOG_BELT_ROUTE       [TABLE - belt-route mapping]
 │     │     └── ZSCMLTCLANEVEN        [TABLE - carrier rate contracts (Mode A dropdown)]
 │     ├── lcl_event_reciever=>data_changed    [CH-02: ALV event - captures vendor edits]
 │     │     ├── gt_final_o            [SNAPSHOT - stable original vendor state]
 │     │     └── gt_field_flag         [FLAG TABLE - marks changed fields]
 │     ├── lcl_event_reciever=>data_changed_finished [ALV event - old/new comparison]
 │     └── lcl_change_truck_vend=>validate_rate  [Called by Module 3]
 │           ├── Z_EFR_PROD_CAT        [FM - product category]
 │           ├── Z_SCM_GET_BUSINESS    [FM - business ID]
 │           ├── Z_SCM_EFR_CHECK       [FM - EFR contract check]
 │           ├── Z_SCE_CONTRACT_TYPE   [FM - contract type]
 │           ├── Z_SCE_SHIP_FREIGHT_CAL_QWIK  [FM - freight rate calculation (Module 4)]
 │           ├── Z_APPLICATION_LOG_CREATE     [FM - application log]
 │           └── Z_SCE_SEND_MAIL       [FM - PNC email (Module 6)]
 ├── ZLOG_CHNGE_TRUCK_VEND_MOD         [INCLUDE - Screen modules]
 │     └── MODULE user_command_9000 [SAVE]
 │           ├── [CH-03] CLEAR: gw_global_flag, gw_rate_app, gw_knumh, gw_add03
 │           ├── Vendor snapshot comparison (lt_final_o vs gt_final)  [CH-02]
 │           ├── CALL SCREEN 9004    [Vendor reason popup]
 │           │     └── go_assign->fill_vendor_reason
 │           ├── Z_SCM_FCM_VEND_ELGBTY_CHK   [FM - vendor eligibility]
 │           ├── Z_SCM_VENDOR_COMPANY_VALIDATE [FM - company code validation]
 │           ├── Z_SCE_SO_GSTN_VALIDATION     [FM - GSTN check]
 │           ├── Z_SCE_GET_PLANT_MFRGR_SHP    [FM - plant/mfrgr]
 │           ├── Z_SCE_TRUCK_WEIGHT_VALIDATION [FM - weight check]
 │           ├── [CH-04] Module 1: get_reason_code
 │           ├── [CH-04] Module 2: handle_same_rate_logic
 │           ├── [CH-04] Module 3: perform_rate_validation
 │           │     └── go_assign->validate_rate (Modules 4, 5, 6)
 │           ├── [CH-04] Module 7: update_shipment_header
 │           ├── [CH-04] Module 8: apply_special_procedure
 │           ├── BAPI_SHIPMENT_CHANGE
 │           ├── BAPI_TRANSACTION_COMMIT / ROLLBACK
 │           ├── Z_UPDATE_VEHICLE_NO  [FM - vehicle master]
 │           ├── Z_YTTS_UPDATE_T      [FM - YTTS header]
 │           ├── Z_UPDATE_YTTS2       [FM - YTTS item]
 │           ├── MODIFY ZLOG_TAA      [TABLE - TAA update]
 │           ├── Z_SCM_SHP_VEND_SYNCTRF_API  [FM - TRF sync]
 │           ├── [CH-04] Module 9: update_ship_flag_log
 │           └── Z_PTC_EWM_BOE_DETAIL [FM - BOE check]
 └── [VT02N Enhancement - Part B — CH-05]
       └── [TBC: EXIT_SAPLV56U_001 or BADI_SHIPMENT_CHANGE]
             └── lcl_vt02n_taa_check (helper class in exit include)
                   ├── detect_vendor_change( )
                   │     ├── SELECT SINGLE FROM VTTK (old vendor)
                   │     └── CONVERSION_EXIT_ALPHA_INPUT (normalise new vendor)
                   ├── check_shipment_in_taa( )
                   │     └── SELECT SINGLE FROM ZLOG_TAA (shipment check + pending filter)
                   │           └── MESSAGE e000(zlog) if not found
                   └── check_vendor_in_taa( )
                         └── SELECT SINGLE FROM ZLOG_TAA (shipment+vendor check + pending filter)
                               └── MESSAGE e000(zlog) if not found
```

---

## 7. Configuration Table Entries Required

All in `ZLOG_EXEC_VAR`:

| NAME                             | SHTYP             | PURPOSE                                                        |
|----------------------------------|-------------------|----------------------------------------------------------------|
| `ZSCM_RATE_RECTIFICATION`        | Per shipment type | Master switch for rate rectification (Mode A vs Mode B)        |
| `ZSCE_QWIK_RATE_VALIDATE`        | —                 | Material freight groups requiring rate validation              |
| `ZSCE_QWIK_RATE_VALIDATE_SHTYP`  | Per shipment type | Shipment types requiring rate validation                       |
| `ZSCM_INTCHNG_ORD`               | —                 | Interchange vendor detection                                   |
| `ZSHIP_FLAG_UPDATE`              | —                 | Enable ship-flag table updates                                 |
| `ZSCM_SHP_VEND_TRF_UPD`         | —                 | Enable TRF synchronisation API                                 |
| `ZSCE_QWIK_RESTRICT_EXEC_MAILID` | —                 | Email recipients for rate-not-found alerts                     |

---

## 8. Locking Strategy (Enhanced Path Post-Save)

| Table          | Lock Object            | Mode | When                               |
|----------------|------------------------|------|------------------------------------|
| `YTTSTX0001`   | `E_TABLE` (generic)    | 'E'  | Before `MODIFY yttstx0001`         |
| `YTTSTX0002`   | `EZ_YTTSTX0002`        | 'E'  | Per-row before `MODIFY yttstx0002` |
| `ZLOG_TAA`     | `E_TABLE` (generic)    | 'E'  | Before `MODIFY zlog_taa`           |
| `YTTSA`        | `E_TABLE` (generic)    | 'E'  | Before `MODIFY yttsa`              |

**Locking pattern** (example for YTTSTX0001):

```abap
CALL FUNCTION 'ENQUEUE_E_TABLE'
  EXPORTING mode_rstable = 'E'  tabname = 'YTTSTX0001'
  EXCEPTIONS foreign_lock = 1  system_failure = 2  OTHERS = 3.

IF sy-subrc EQ 0.
  MODIFY yttstx0001 FROM TABLE gt_yttstx0001.
  IF sy-subrc = 0.
    lw_commit = abap_true.
  ENDIF.
  CALL FUNCTION 'DEQUEUE_E_TABLE'
    EXPORTING mode_rstable = 'E'  tabname = 'YTTSTX0001'.
ENDIF.
```

Final commit:

```abap
IF lw_commit = abap_true.
  COMMIT WORK AND WAIT.
ENDIF.
```

---

## 9. Application Logging

Rate-check results are logged via `Z_APPLICATION_LOG_CREATE`:

```abap
CONCATENATE gw_final-tknum lw_sub_format1 lw_contract_type
            gw_global_flag lv_freight_amt
  INTO lw_objectkey SEPARATED BY '/'.

CALL FUNCTION 'Z_APPLICATION_LOG_CREATE'
  EXPORTING
    i_objectkey = lw_objectkey    " e.g. '0000054272/POYY/FTL/ /125.50'
    i_object    = 'ZSCE'
    i_subobject = 'SHP_REASSIGN'
    it_return   = lt_return_log.
```

Log key format: `<TKNUM>/<SUB_FORMAT>/<CONTRACT_TYPE>/<GLOBAL_FLAG>/<FREIGHT_AMT>`

---

## 10. Message Classes

| Class  | Number | Text                                              | Type | Usage                                    |
|--------|--------|---------------------------------------------------|------|------------------------------------------|
| `ZLOG` | 077    | Rate is not maintained, contact PNC team          | E    | Rate validation failure (Module 6)       |
| `ZLOG` | 040    | (Generic with text parameter)                     | S/E  | Various messages                         |
| `ZLOG` | 995    | (Success message after BAPI commit)               | S    | Shipment changed successfully            |
| `ZLOG` | 000    | (Generic with message variables)                  | E    | VT02N ZLOG_TAA error messages (placeholder — see Open Item #4) |

---

## 11. User Exit / Enhancement

| Exit / BAdI      | Type      | Usage                                                                                            |
|------------------|-----------|--------------------------------------------------------------------------------------------------|
| `ZXV56U11`       | User Exit | Receives vendor-change reason via `IMPORT lw_vendres FROM MEMORY ID 'ZZRES_DES'`. Not directly called; data exported from Module 1. |
| **To be confirmed — BLOCKING** | User Exit or BAdI | VT02N ZLOG_TAA restriction — confirm via SE18/SMOD in target system. See §3.1 and §3.6. |

---

## 12. Authorisation

```abap
AUTHORITY-CHECK OBJECT 'ZLOG_AVAPS'
  ID 'ZACTN' FIELD '01'.
```

Checked at `AT SELECTION-SCREEN` of `ZLOG_CHNGE_TRUCK_VEND`. Failure raises `e000(zlog)`. The VT02N restriction does not introduce additional authorisation objects; it applies uniformly to all users with VT02N access.

---

## 13. Implementation Change Ledger

| Change ID | Scope                                                      | Primary Location                                          | Status  | Exit Criteria                                                                                    |
|-----------|------------------------------------------------------------|-----------------------------------------------------------|---------|--------------------------------------------------------------------------------------------------|
| CH-01     | Vendor F4 search help — Mode A (dropdown) and Mode B (LFA1) | `FORM fill_fldcat` (Main), `MODULE display_data` (Main)   | Planned | F4 in Mode B resolves to LFA1/LIFNR search help; Mode A dropdown populated from ZSCMLTCLANEVEN  |
| CH-02     | Robust vendor-change snapshot and popup trigger             | `lcl_event_reciever=>data_changed`, `MODULE user_command_9000` | Planned | Popup triggers on snapshot diff even after non-TDLNR edits; cancel reverts vendor correctly     |
| CH-03     | Per-save-cycle global variable reset                        | `MODULE user_command_9000` — before save loop             | Planned | Confirmed reset of `gw_global_flag`, `gw_rate_app`, `gw_knumh`, `gw_add03` at start of each save|
| CH-04     | 9-module rate-check modularisation                          | `MODULE user_command_9000` + `validate_rate` decomposition | Planned | Inline blocks replaced by named method calls; new methods added to class definition in CLS; no regression |
| CH-05     | VT02N ZLOG_TAA restriction — **BLOCKED**                   | Confirmed User Exit or BAdI for VT02N save processing (§3.1 — not yet confirmed) | **Planned — BLOCKED** | Enhancement object confirmed + ACK_STAT/VBTYP filter confirmed + object list completed (§3.6) + ALPHA conversion tested + error messages shown correctly |
| CH-06     | Test evidence sign-off                                      | Section 15 test pack and evidence artefacts               | Planned | Every FR has executed test and artefact link                                                     |

---

## 14. Execution Sequence

| Order | Change ID | Dependency                                                         |
|-------|-----------|--------------------------------------------------------------------|
| 1     | CH-03     | None — must be first to prevent false positives from stale globals |
| 2     | CH-01     | Independent; enables Mode B usability                              |
| 3     | CH-02     | Depends on stable snapshot behavior; implement after CH-01/CH-03   |
| 4     | CH-04     | Implement after CH-01/CH-02/CH-03 are behavior-stable              |
| 5     | CH-05     | **Blocked on Open Items #1 and #2** — can be developed in parallel once unblocked |
| 6     | CH-06     | Final validation and sign-off step                                 |

---

## 15. Testing Scenarios

### 15.1 Enhanced Path — Vendor Search Help

| # | Scenario                                                                             | Expected Result                                                                                             |
|---|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1 | Execute Enhanced path with ZSCM_RATE_RECTIFICATION active for shipment type          | TDLNR cell shows dropdown button; list populated from ZSCMLTCLANEVEN (status='R', date-valid, correct belt/mfrgr) |
| 2 | Execute Enhanced path with ZSCM_RATE_RECTIFICATION NOT active for shipment type      | TDLNR cell is editable; F4 opens standard LFA1/LIFNR vendor master search help                              |
| 3 | Mode B: User presses F4, searches by vendor name, selects a result                   | Selected LIFNR appears in TDLNR cell; `data_changed` event fires; change captured in `gt_final_o` comparison |
| 4 | Mode A: Dropdown list empty (no carriers in ZSCMLTCLANEVEN for belt/mfrgr)           | Empty dropdown displayed; user cannot select; no crash or dump                                              |
| 5 | F4 key in Mode A on TDLNR cell                                                       | Dropdown appears (drdn_hndl=1 overrides ref_table); LFA1 search help does NOT fire in Mode A              |

### 15.2 Enhanced Path — Vendor Change Detection and Popup

| # | Scenario                                                                             | Expected Result                                                                                             |
|---|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1 | Change TDLNR, then edit TRUCK_NO, then SAVE                                          | Screen 9004 (reason popup) appears; cancel reverts vendor to original snapshot in ALL rows                  |
| 2 | Re-select same vendor (no change) and SAVE                                           | No reason popup; standard save; no rate check triggered                                                     |
| 3 | User cancels on Screen 9004                                                          | Vendor reverted in all rows; ALV grid refreshed; save does not proceed                                      |
| 4 | Multiple line items: TDLNR changed on one row                                        | New vendor applied to ALL rows in `gt_final` by `data_changed` logic                                       |

### 15.3 Enhanced Path — Per-Save Global Reset

| # | Scenario                                                                             | Expected Result                                                                                             |
|---|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1 | Two consecutive SAVE cycles (first R15, second R13) in same session                  | `gw_global_flag` is `abap_false` at start of second save; R13 path does not inherit R15 flag state         |
| 2 | First save fails (rate not found); second save with correct vendor                   | `gw_knumh` and `gw_add03` are initial at start of second save; no stale condition record applied            |

### 15.4 Enhanced Path — Rate Check (R13 / R16)

| # | Scenario                                                                             | Expected Result                                                                                             |
|---|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1 | R13 save, rate exists for original vendor (Mode A)                                   | BAPI success; `gw_knumh` written to `gw_header-description`; TFN logged in ZLOG_SHIPFLLOG                  |
| 2 | R16 save, rate exists for original vendor (Mode A)                                   | BAPI success; `gw_knumh` written to description; TFN NOT logged                                             |
| 3 | R13 save, no rate, existing condition record (interchange active, Mode A)             | `gw_intr_cng_vend = 'X'`; old TPBEZ and old zzres_des preserved; no error; save allowed                   |
| 4 | R13 save, no rate, no existing condition record (Mode A)                             | Error "Rate is not maintained, contact PNC team"; PNC email sent; save blocked                              |
| 5 | R13 save, Mode B (rate rectification not active)                                     | Rate validation skipped; `gw_knumh` remains initial; vendor updated via BAPI without condition record update |
| 6 | R15 save — verify no regression from modularisation                                  | `gw_global_flag = abap_true`; premium rate FM called with `i_global_flag = abap_true`; special procedure set |

### 15.5 VT02N — ZLOG_TAA Restriction

| # | Scenario                                                                             | Expected Result                                                                                             |
|---|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1 | VT02N — vendor unchanged; other fields changed and saved                             | No ZLOG_TAA check triggered; save proceeds normally                                                          |
| 2 | VT02N — vendor changed; Shipment Number NOT found in ZLOG_TAA                       | Save blocked; error: "Shipment \<X\> is not registered in TAA allocation table"                              |
| 3 | VT02N — vendor changed; Shipment in ZLOG_TAA; new Vendor NOT in ZLOG_TAA for that Shipment | Save blocked; error: "Vendor \<X\> is not allocated for Shipment \<Y\> in TAA table"               |
| 4 | VT02N — vendor changed; Shipment + new Vendor combination exists in ZLOG_TAA         | Save allowed; vendor updated on shipment; no error                                                           |
| 5 | VT01N (Create Shipment) — any vendor assigned                                        | No ZLOG_TAA check; restriction applies to VT02N (change) only                                               |
| 6 | VT02N — Truck Number changed only; vendor unchanged                                  | No ZLOG_TAA check; save allowed                                                                              |
| 7 | ZLOG_CHNGE_TRUCK_VEND — vendor change through custom program                         | Existing program-level validations apply; VT02N enhancement not triggered                                    |
| 8 | VT02N — vendor code entered without leading zeros (e.g., '1234' vs stored '0000001234') | `CONVERSION_EXIT_ALPHA_INPUT` pads correctly; VTTK comparison and ZLOG_TAA lookup succeed; no false-negative |

---

## 16. Review Comment Traceability

| Review ID | Severity | Review Comment Summary                                                      | TS Section(s) Affected                                | Status v1.1     |
|-----------|----------|-----------------------------------------------------------------------------|-------------------------------------------------------|-----------------|
| RC-A      | Critical | VT02N enhancement point unresolved — CH-05 not execution-ready              | §3.1, §11, §13 CH-05 row                              | **Escalated to BLOCKING** — action documented in §3.1; §13 CH-05 updated to "Planned — BLOCKED" |
| RC-B      | Critical | All changes still "Draft/Planned" — not a committed implementation plan      | Header, §13 CH-01..CH-06                              | **Acknowledged** — status updated to "Draft — Blocked"; CH-01..CH-05 remain Planned until blocking items cleared |
| RC-C      | High     | VT02N Part-B uses inline pseudo-flow; no modular controller design           | §3 (all Part B)                                       | **Addressed** — Part B restructured into 3 named methods (`detect_vendor_change`, `check_shipment_in_taa`, `check_vendor_in_taa`) in §3.2; orchestration in §3.3 |
| RC-D      | High     | ALPHA conversion for vendor code missing before ZLOG_TAA compare/lookup     | §3.2 `detect_vendor_change`, §3.3, §3.4              | **Addressed** — `CONVERSION_EXIT_ALPHA_INPUT` added to `detect_vendor_change` method; FR-V09 added to FS; test scenario 15.5.8 added |
| RC-E      | High     | ACK_STAT/VBTYP filter decision still open — WHERE clause incomplete          | §3.4, §3.2 methods 2 and 3                            | **Escalated to BLOCKING** — PENDING placeholder comment added to both WHERE clauses; blocking note added to §3.4 header |
| RC-F      | Medium   | CH-04 new methods not reflected in class definition / class interface        | §1.2                                                  | **Addressed** — all 9 new methods listed in §1.2 with FR reference and purpose |
| RC-G      | Medium   | No transport/object list for VT02N enhancement                               | §3.6 (new section)                                    | **Addressed** — §3.6 added with object table, placeholder values, and completion steps |

---

*End of Technical Specification v1.1*
