# MANTIS-IMPORT — Imported Mantis items for ksf_FA_CodeMaster

**Repo:** `ksf_FA_CodeMaster`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 7 total (7 active, 0 resolved historical) — Business Requirement 3, Idea 4

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0000191 — [BREQ] Product Status - additional statuses
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000191 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=191
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> We should have a range of statuses outside of the default Active and Inactive.
> 
> Sub-statuses such as Special Order for items that are active but not kept in stock.
> 
> This is more a stock management feature. May be best as an add-on field.


### Mantis #0002163 — [BReq] SQL Query to bulk update Stock_IDs for a product
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002163 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2163
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> WooCommerce does not like SKUs with spaces in them - rejects as duplicates.
> 
> Have the ability to alter _ALL_ tables at once for a given pattern. REPLACE mysql statement - e.x. REPLACE( stock_id, " ", "_" )
> 
> Only downside is if there are plugin/add-ons that use the stock_id field, those products WILL NOT get updated unless we also have code that checks each table for that field (or FKs).


### Mantis #0003213 — [BReq] Allow secondary categories to be assigned to a product.
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003213 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3213
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> FA natively only allows 1 category for a product.
> 
> FA does not recognize sub-categories in a heirarchy.
> 
> Example
> 
> Bagpipes - parts
> 
> Bagpipes - reeds
> 
> Bagpipes - Practice chanter - chanter
> 
> Bagpipes - Practice chanter - reeds
> 
> When we sort items by category (i.e. stock checking sheets) we want the products to be grouped by where we would find them in the store. Since FA does not have sub locations, sub categories would also emulate this.
> 
> Woocommerce (and Square?) handles sub categories. Generating the catalogues would need to take this into account.



## Ideas / Proposals

### Mantis #0000029 — Stock_ID search and replace
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000029 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=29
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Inspired by Search and Replace module from Wordpress for site migration.
> 
> When creating a stock-id it is possible to have pen-cross-high and pen-cross-highland. Depending on FA sort order, -high always resolves as highland.
> 
> Search stock_master for variations of the same stock_id which could have this problem. Will probably need to do a select all and build a binary tree on a letter by letter compare.
> 
> Provide a list of items that match where one item code is a substring of another
> 
> Provide a way to "replace" in all affected tables. Do we consider only the stock tables, our own modules, or searching for other tables that also use stock_id as either a field, or declared foreign key? Have a warning about unintended consequence of orphaning other tables/add-ons/future stock tables that module doesn't know about...
> 
> **WORDPRESS has a DB Search and Replace module
> 
> WRITTEN but not TESTED. Issues setting up the module in dev :(


### Mantis #0000035 — Enhanced CLONE product
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000035 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=35
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Add a module to Clone a product like it does today, but also include picture, Price Books and Manufacturers
> 
> *Have checkboxes to include these in the clone?
> 
> *Need to add a "check supplier sku" note onto it for manufacturer price book. (Purchase price)
> 
> Add a screen to fill in all applicable price books at once (prepopulate with suggested prices by calculation and looking at similar items).
> 
> Would be used more for variable products (ala Woo).
> 
> Enhance to allow a range of attributes (ie size, color) in the cloning.


### Mantis #0000042 — Enhance native Items display - on order
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000042 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=42
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> When an item is showing as being on order for a location, have a hyperlink that will open a list of POs that hold the item.


### Mantis #0002808 — Enhanced CLONE product - Clone secondary details
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002808 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2808
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Add a module to Clone a product like it does today, but also include picture, Price Books and Manufacturers
> 
> *Have checkboxes to include these in the clone?
> 
> *Need to add a "check supplier sku" note onto it for manufacturer price book. (Purchase price)
> 
> Add a screen to fill in all applicable price books at once (prepopulate with suggested prices by calculation and looking at similar items).
> 
> Would be used more for variable products (ala Woo).
> 
> Enhance to allow a range of attributes (ie size, color) in the cloning.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000029](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=29) | UC | [`UC-CM-004-stock-id-search-and-replace.md`](UC-CM-004-stock-id-search-and-replace.md) |
| [#0000035](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=35) | UC | [`UC-CM-005-enhanced-clone-product.md`](UC-CM-005-enhanced-clone-product.md) |
| [#0000042](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=42) | UC | [`UC-CM-006-enhance-native-items-display-on-order.md`](UC-CM-006-enhance-native-items-display-on-order.md) |
| [#0000191](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=191) | BR | [`BR-CM-001-product-status-additional-statuses.md`](BR-CM-001-product-status-additional-statuses.md) |
| [#0002163](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2163) | BR | [`BR-CM-002-sql-query-to-bulk-update-stock-ids-for-a-product.md`](BR-CM-002-sql-query-to-bulk-update-stock-ids-for-a-product.md) |
| [#0002808](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2808) | UC | [`UC-CM-007-enhanced-clone-product-clone-secondary-details.md`](UC-CM-007-enhanced-clone-product-clone-secondary-details.md) |
| [#0003213](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3213) | BR | [`BR-CM-003-allow-secondary-categories-to-be-assigned-to-a-product.md`](BR-CM-003-allow-secondary-categories-to-be-assigned-to-a-product.md) |
