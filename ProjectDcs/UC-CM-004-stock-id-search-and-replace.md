# UC-CM-004 — Stock_ID search and replace

@BABOK Related: (standalone import — no BR ancestor) — imported from Mantis #0000029
Status: Imported (new / open) — needs review
Module: ksf_FA_CodeMaster
Imported as: Use Case (Mantis type: IDEA)

## Primary Actor

_To be determined when promoted (from Mantis #0000029)._

## Flow / Detail (from Mantis)

Inspired by Search and Replace module from Wordpress for site migration.





When creating a stock-id it is possible to have pen-cross-high and pen-cross-highland. Depending on FA sort order, -high always resolves as highland.



Search stock_master for variations of the same stock_id which could have this problem. Will probably need to do a select all and build a binary tree on a letter by letter compare.



Provide a list of items that match where one item code is a substring of another



Provide a way to "replace" in all affected tables. Do we consider only the stock tables, our own modules, or searching for other tables that also use stock_id as either a field, or declared foreign key? Have a warning about unintended consequence of orphaning other tables/add-ons/future stock tables that module doesn't know about...



**WORDPRESS has a DB Search and Replace module



WRITTEN but not TESTED. Issues setting up the module in dev :(

## Relationships

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0000029](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=29) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `UC-CM-004-stock-id-search-and-replace.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived use case is promoted._
