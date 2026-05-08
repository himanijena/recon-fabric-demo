# RECONCILIATION EVIDENCE PACKAGE
## GE Aerospace EPM Recon Fabric — Three-Way Tie-Out

**Reconciliation Period:** 2027-03
**Run Timestamp:** 2026-05-08T08:02:12.450142+00:00
**Tolerance Policy:** Absolute > $100.00 AND Relative > 0.100%

---

## Executive Summary

| Metric | Value |
|---|---|
| Total lines compared (3-way) | 128 |
| Lines within tolerance | 120 |
| Lines breaching tolerance | 8 |
| Three-way tie-out percentage | **93.750%** |

## Variance Distribution by Category

| Category | Count | Aggregate $ Impact |
|---|---|---|
| COA_MAPPING | 2 | $2,422,729.37 |
| CURRENCY_TRANSLATION | 1 | $1,033,881.34 |
| DATA_LOAD_FAILURE | 1 | $429,283,364.09 |
| INTERCOMPANY_ELIMINATION | 1 | $459,214.90 |
| TOP_SIDE_JOURNAL | 3 | $0.00 |

## Detailed Variance Listing

### Variance V-2027-03-00001
- **Entity:** ENT_FRA_COM
- **Account:** BS_AST_1002
- **ERP amount:** $344,627,112.19
- **HFM amount:** $344,627,112.19
- **FCC amount:** $343,593,230.85
- **Delta ERP→FCC:** $1,033,881.34
- **Delta HFM→FCC:** $1,033,881.34
- **Tolerance Breached:** ERP_vs_FCC, HFM_vs_FCC
- **Classification:** **CURRENCY_TRANSLATION** (confidence 0.88)
- **Evidence:**
  - USD-translated variance $1,033,881.34
  - Relative magnitude 0.300% — consistent with FX rate-date mismatch
  - Likely cause: HFM and FCC using different rate types or rate dates for translation

### Variance V-2027-03-00002
- **Entity:** ENT_GBR_COM
- **Account:** IS_COGS_5001
- **ERP amount:** $-43,982,966.58
- **HFM amount:** $-43,037,645.83
- **FCC amount:** $-43,982,966.58
- **Delta ERP→FCC:** $0.00
- **Delta HFM→FCC:** $945,320.75
- **Tolerance Breached:** ERP_vs_HFM, HFM_vs_FCC
- **Classification:** **TOP_SIDE_JOURNAL** (confidence 0.92)
- **Evidence:**
  - ERP and FCC agree (delta $0.00)
  - HFM shows top-side adjustment of $-945,320.75
  - Likely cause: manual journal posted in HFM during legacy close, not replicated to new FCC
- **⚠ Human Review Required**

### Variance V-2027-03-00003
- **Entity:** ENT_JPN_PROP
- **Account:** IS_REV_4003
- **ERP amount:** $120,844,727.57
- **HFM amount:** $120,844,727.57
- **FCC amount:** $121,870,784.53
- **Delta ERP→FCC:** $-1,026,056.96
- **Delta HFM→FCC:** $-1,026,056.96
- **Tolerance Breached:** ERP_vs_FCC, HFM_vs_FCC
- **Classification:** **COA_MAPPING** (confidence 0.71)
- **Evidence:**
  - FCC variance $-1,026,056.96
  - No FX, IC, or top-side signal detected
  - Likely cause: chart-of-account mapping discrepancy between EDM-published rule and FCC-applied rule
- **⚠ Human Review Required**

### Variance V-2027-03-00004
- **Entity:** ENT_USA_COM
- **Account:** BS_AST_1001
- **ERP amount:** $184,148,091.41
- **HFM amount:** $184,148,091.41
- **FCC amount:** $185,544,763.82
- **Delta ERP→FCC:** $-1,396,672.41
- **Delta HFM→FCC:** $-1,396,672.41
- **Tolerance Breached:** ERP_vs_FCC, HFM_vs_FCC
- **Classification:** **COA_MAPPING** (confidence 0.71)
- **Evidence:**
  - FCC variance $-1,396,672.41
  - No FX, IC, or top-side signal detected
  - Likely cause: chart-of-account mapping discrepancy between EDM-published rule and FCC-applied rule
- **⚠ Human Review Required**

### Variance V-2027-03-00005
- **Entity:** ENT_USA_DEF
- **Account:** IS_REV_4003
- **ERP amount:** $423,232,098.91
- **HFM amount:** $425,357,098.91
- **FCC amount:** $423,232,098.91
- **Delta ERP→FCC:** $0.00
- **Delta HFM→FCC:** $2,125,000.00
- **Tolerance Breached:** ERP_vs_HFM, HFM_vs_FCC
- **Classification:** **TOP_SIDE_JOURNAL** (confidence 0.92)
- **Evidence:**
  - ERP and FCC agree (delta $0.00)
  - HFM shows top-side adjustment of $-2,125,000.00
  - Likely cause: manual journal posted in HFM during legacy close, not replicated to new FCC
- **⚠ Human Review Required**

### Variance V-2027-03-00006
- **Entity:** ENT_USA_HQ
- **Account:** IS_OPEX_6001
- **ERP amount:** $-147,042,637.77
- **HFM amount:** $-148,530,138.27
- **FCC amount:** $-147,042,637.77
- **Delta ERP→FCC:** $0.00
- **Delta HFM→FCC:** $-1,487,500.50
- **Tolerance Breached:** ERP_vs_HFM, HFM_vs_FCC
- **Classification:** **TOP_SIDE_JOURNAL** (confidence 0.92)
- **Evidence:**
  - ERP and FCC agree (delta $0.00)
  - HFM shows top-side adjustment of $1,487,500.50
  - Likely cause: manual journal posted in HFM during legacy close, not replicated to new FCC
- **⚠ Human Review Required**

### Variance V-2027-03-00007
- **Entity:** ENT_USA_PROP
- **Account:** IS_REV_4001
- **ERP amount:** $429,283,364.09
- **HFM amount:** $429,283,364.09
- **FCC amount:** $0.00
- **Delta ERP→FCC:** $429,283,364.09
- **Delta HFM→FCC:** $429,283,364.09
- **Tolerance Breached:** ERP_vs_FCC, HFM_vs_FCC
- **Classification:** **DATA_LOAD_FAILURE** (confidence 0.96)
- **Evidence:**
  - FCC amount is zero for ENT_USA_PROP/IS_REV_4001/2027-03
  - ERP source shows $429,283,364.09
  - Likely cause: FCC Data Management load aborted partway through the period
- **⚠ Human Review Required**

### Variance V-2027-03-00008
- **Entity:** ENT_USA_PROP
- **Account:** IS_REV_4002
- **ERP amount:** $153,071,632.38
- **HFM amount:** $153,071,632.38
- **FCC amount:** $152,612,417.48
- **Delta ERP→FCC:** $459,214.90
- **Delta HFM→FCC:** $459,214.90
- **Tolerance Breached:** ERP_vs_FCC, HFM_vs_FCC
- **Classification:** **INTERCOMPANY_ELIMINATION** (confidence 0.84)
- **Evidence:**
  - Account IS_REV_4002 flagged intercompany in source
  - FCC variance $459,214.90
  - Likely cause: FCC Matching Engine eliminated differently than HFM did

---

## Sign-Off

| Role | Name | Signature | Date |
|---|---|---|---|
| Preparer (PwC) | __________ | __________ | __________ |
| Reviewer (GE Controllership) | __________ | __________ | __________ |
| Approver (GE Controller) | __________ | __________ | __________ |
