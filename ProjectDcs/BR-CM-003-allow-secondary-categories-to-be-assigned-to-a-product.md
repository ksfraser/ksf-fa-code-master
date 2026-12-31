# BR-CM-003 — Allow secondary categories to be assigned to a product.

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0003213
Status: Imported (new / open) — needs review
Module: ksf_FA_CodeMaster

## Business Requirement

Allow secondary categories to be assigned to a product.

## Detail (from Mantis)

FA natively only allows 1 category for a product.



FA does not recognize sub-categories in a heirarchy.

Example

Bagpipes - parts

Bagpipes - reeds

Bagpipes - Practice chanter - chanter

Bagpipes - Practice chanter - reeds



When we sort items by category (i.e. stock checking sheets) we want the products to be grouped by where we would find them in the store. Since FA does not have sub locations, sub categories would also emulate this.



Woocommerce (and Square?) handles sub categories. Generating the catalogues would need to take this into account.

## Relationships

**Tests:** UAT-CM-001

**Use Cases:** `ksf_FA_CodeMaster/ProjectDcs/UC-CM-001-product-master-data.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** `ksf_generate_catalogue/ProjectDcs/BR-GC-005-generate-catalogue-woocommerce.md` ([#0002573](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2573))

## Source & traceability

- **Mantis:** [#0003213](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3213) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-CM-003-allow-secondary-categories-to-be-assigned-to-a-product.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived requirement is promoted._
