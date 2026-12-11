# UC-CM-001 — Maintain product master data (statuses, secondary categories)

@BABOK Related: UC-CM-001, BR-CM-001, BR-CM-003

Status: Draft — design only
Module: ksf_FA_CodeMaster

## Summary
Product master data is extended beyond Active/Inactive statuses and a single
category: additional statuses and secondary categories can be assigned to a
product.

## Actors
- Product administrator

## Preconditions
- Items configured.

## Main flow
1. Admin defines additional product statuses (BR-CM-001).
2. Admin assigns one or more secondary categories to a product (BR-CM-003).

## Alternate flows
- **2a. No secondary category defined:** product uses the primary category only.

## Postconditions
- Products carry status and secondary-category data.

## Acceptance
- Statuses and secondary categories per UAT-CM-001.

## Relationships

**Parent:** _multiple (BR-CM-001, BR-CM-003)_
**Children:** _none_
**Requirements covered:** BR-CM-001, BR-CM-003
**Tests:** UAT-CM-001
