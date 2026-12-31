# BR-CM-002 — SQL Query to bulk update Stock_IDs for a product

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002163
Status: Imported (new / open) — needs review
Module: ksf_FA_CodeMaster

## Business Requirement

SQL Query to bulk update Stock_IDs for a product

## Detail (from Mantis)

WooCommerce does not like SKUs with spaces in them - rejects as duplicates.



Have the ability to alter _ALL_ tables at once for a given pattern. REPLACE mysql statement - e.x. REPLACE( stock_id, " ", "_" )



Only downside is if there are plugin/add-ons that use the stock_id field, those products WILL NOT get updated unless we also have code that checks each table for that field (or FKs).

## Relationships

**Tests:** UAT-CM-002

**Use Cases:** `ksf_FA_CodeMaster/ProjectDcs/UC-CM-004-stock-id-search-and-replace.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** `ksf_FA_PriceBook/ProjectDcs/BR-PB-004-sql-query-to-bulk-update-pricebooks-for-a-series-of-items.md` ([#0002158](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2158))

## Source & traceability

- **Mantis:** [#0002163](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2163) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-CM-002-sql-query-to-bulk-update-stock-ids-for-a-product.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived requirement is promoted._
