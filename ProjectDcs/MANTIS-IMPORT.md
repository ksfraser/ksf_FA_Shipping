# MANTIS-IMPORT — Imported Mantis items for ksf_FA_Shipping

**Repo:** `ksf_FA_Shipping`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 5 total (5 active, 0 resolved historical) — Business Requirement 1, Idea 3, HOWTO / Note 1

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0002308 — [BReq] Print Shipping Label
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002308 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2308
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Print the Ship TO address, as well as return address in various sizes.
> 
> Print for envelopes (0000010, small brown 6x9, large brown 11x14)
> 
> Print for Boxes - Probably use envelopes.
> 
> Could modify report 117 which prints Delivery Notes, Packing Slips.
> 
> --Retain Business address info, re-use Ship To.



## Ideas / Proposals

### Mantis #0000027 — Shipping Tracker
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000027 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=27
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Generic shipping tracker module that can be used for customers, and for suppliers
> 
> **Wordpress has a number of these...
> 
> See Aftership enhancement
> 
> -index (order/PO reference number)
> 
> -tracking number
> 
> -latest eta
> 
> -last update in FA
> 
> -last update on shipping site (include clickable link)
> 
> -last reported location
> 
> If on sales order, allow to appear on FA screens, and in future Customer Portal. Also push to WOO if there is a spot.
> 
> send email when tracking number added to Sales Order
> 
> Print Shipping label for Sales Order
> 
> default carrier
> 
> To build a purely shipment tracker in SuiteCRM would be simple. To associate a shipment to an order likewise easy. Bringing back to FA? (custom modules). Is there a freebie Woo add-on?


### Mantis #0000048 — Purchase Order enhancement - Shipping Tracker
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000048 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=48
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Display ksf_shipping data
> 
> Shipping ETA departure supplier
> 
> Typical transit and Customs days
> 
> ETA Arrival at Location (calculated)
> 
> integrate into shipping tracking?
> 
> -tracking number
> 
> -latest eta
> 
> -last update in FA
> 
> -last update on shipping site
> 
> -last reported location
> 
> Is there anywhere in Suite that this would fit?


### Mantis #0003203 — Shipping Tracker - Link in Invoice
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003203 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3203
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Add the shipping tracker link in the invoice so that if/when we email PDF to customer they can track the item.
> 
> Make the link a QR code so they can scan it too...



## HOWTOs / Developer Notes

### Mantis #0001518 — HOWTO: Weight on Packing Slip
- **Type:** HOWTO / Note (HOWTO)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0001518 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1518
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> https://frontaccounting.com/punbb/viewtopic.php?id=8692
> 
> See post - modifications to some core modules.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000027](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=27) | UC | [`UC-SHP-002-shipping-tracker.md`](UC-SHP-002-shipping-tracker.md) |
| [#0000048](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=48) | UC | [`UC-SHP-003-purchase-order-enhancement-shipping-tracker.md`](UC-SHP-003-purchase-order-enhancement-shipping-tracker.md) |
| [#0001518](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1518) | UC | [`UC-SHP-004-howto-weight-on-packing-slip.md`](UC-SHP-004-howto-weight-on-packing-slip.md) |
| [#0002308](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2308) | BR | [`BR-SHP-001-print-shipping-label.md`](BR-SHP-001-print-shipping-label.md) |
| [#0003203](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3203) | UC | [`UC-SHP-005-shipping-tracker-link-in-invoice.md`](UC-SHP-005-shipping-tracker-link-in-invoice.md) |
