# UAT-CM-001 — Product master data maintenance

@BABOK Related: UAT-CM-001, UC-CM-001, BR-CM-001, BR-CM-003

| | |
|---|---|
| ID | UAT-CM-001 |
| Status | Draft — not executed |
| Module | ksf_FA_CodeMaster |
| Environment | FA 2.4.19 + ksf_FA_CodeMaster, MySQL |

## Use Cases

- `ksf_FA_CodeMaster/ProjectDcs/UC-CM-001-product-master-data.md`

## Test Cases

### UAT-CM-001-001-statuses

**Given** a product,
**When** an additional status is assigned,
**Then** it is saved and filtered correctly.

### UAT-CM-001-002-categories

**Given** secondary categories,
**When** assigned to a product,
**Then** the product is listed under all of them.

## Relationships

**Parent:** `ksf_FA_CodeMaster/ProjectDcs/UC-CM-001-product-master-data.md`
**Requirements covered:** BR-CM-001, BR-CM-003
**Tests:** _none_
