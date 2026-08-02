# Module E — Coordinated Design Review

> **SUPERSEDED:** Owner confirmed Module E is non-load-bearing. Use `Module_E_Design_Review_E1_5.md`; E.1.4 structural-hold conclusions no longer govern.

## Review E.1.4 · 2026-08-01

**Reviewed:** Module E shop specification, coordinated cut list, closet build specification, Module A/B/D/F interfaces, Module E drawings, and installation sequence.
**Outcome:** Architectural concept retained; structural fabrication placed on hold pending defined loads, framing survey, connection schedule, and proof-test criteria.

This review is woodworking/design coordination, not a stamped structural design.

## Corrected findings

| ID | Severity | Finding | E.1.4 resolution |
|---|---|---|---|
| E-01 | Critical | E-D01 was called a shear diaphragm without structural panel grade, boundary schedule, frame-joint capacities, or anchor reactions. | Removed unconditional shear-diaphragm claim. Added structural hold and nonstructural fallback with independent Module B support. |
| E-02 | Critical | Post, shoe, head, and rear anchorage used generic hardware descriptions without identified substrate or capacities. | Added mandatory framing/substrate survey and connection schedule with hardware, spacing, embedment, edge distance, pilot, access, and utility fields. |
| E-03 | Critical | “Display load” and “no meaningful bow” were not testable criteria. | Added load/reaction schedule and numerical proof-test requirements; Module B landing remains on hold. |
| E-04 | Critical | Stated top-rail/frame sequence could trap fixed projecting tenons between anchored uprights. | Corrected preferred sequence: shoe/post → panel/front-bottom capture → top rail → rear stile closes last; selected installable connectors required. |
| E-05 | High | DE was incorrectly used as E-F02/E-F03 cut length. | DE retained as site datum only. Added LTR/LBS derived from dry-positioned shoulder spans and selected joint projections. |
| E-06 | High | Rear-stile rabbet, panel screws, landing, anchors, and frame joints competed for an undefined narrow section. | Required full-size rear-stile fastener map and allowed stile upsizing if lands/edge distances do not fit. |
| E-07 | High | Rear screws allowed incompatible “countersunk washer-head” terminology and no defined geometry. | Required one approved flat-head/countersink or washer/pan-head/counterbore condition in the connection schedule. |
| E-08 | High | Four frame-corner connections remained a menu of alternatives. | Required one selected, documented, installable connection at each corner before milling. |
| E-09 | High | Panel fit used “about” and “snug,” risking paint-bound assembly. | Added finished-coupon method, practical starting clearances, minimum retained engagement, and recorded acceptance. |
| E-10 | Medium | In-plane racking and out-of-plane bending/overturning were conflated. | Separated load-path terminology and made all structural language conditional on approval. |
| E-11 | Medium | Prefinishing conflicted with later glue/bearing/joinery surfaces. | Added finish map, masking requirements, finished coupons, and field-cut edge sealing. |
| E-12 | Medium | Tokobashira lamination orientation was not fabricable from “glue line toward corner.” | Required a labeled end-section, matched rift stock, recorded glue plane, and groove/fastener clearance. |
| E-13 | Medium | “Removable retainers” implied panel replaceability despite later concealment. | Explicitly labeled panel non-field-replaceable without partial A/B/D disassembly unless a reverse service plan is approved. |
| E-14 | Medium | Module F could conceal structural access before E inspection. | Required framing photographs/coordinates and Module E anchor inspection before final F closure/nosing. |
| E-15 | Medium | Module B landing drawing incorrectly said to install an upper rear cleat. | Corrected to complete the rear-stile connection; no upper rear cleat. |
| E-16 | Medium | Parts IDs conflicted between E spec and coordinated cut list. | Standardized E-PB01/E-P01, E-F01–F06, E-A01–A05, and E-C01. |
| E-17 | Medium | New drawings were absent from the hierarchy; old combined sheet had an incorrect end view. | Adopt corrected GA as primary orientation sheet, keep isometric nondimensional, and retire the old combined sheet/support overview from governing use. |
| E-18 | Low | Closet build spec claimed the room-level design document was absent even though it exists. | Corrected document-status language in coordinated update. |

## Required professional-verification gates

Obtain qualified structural review for:

- Existing header/head capacity where unknown or load-bearing.
- Any framing cut/alteration or nonstandard substrate anchorage.
- Post base/top, shoe, rear/head anchor reactions and capacities.
- Module B upper-shelf design loads and landing reactions.
- Whether E-D01 may be credited as structural panel/shear action.
- Frame-corner and landing connections carrying those reactions.

A competent contractor may expose/map framing, install approved blocking, locate utilities, and install specified hardware, but should not infer structural capacity from drywall position or subfloor appearance.

## Corrected document hierarchy

1. Completed `Module_E_Field_Verification_and_Release_E1_4.md`, approved connection/load schedules, photographs, and test records.
2. `Closet_Build_Spec_v1_22.md` v1.29.
3. `Module_E_Divider_Tokobashira_Shop_Spec_E1.md` E.1.4.
4. `Closet_Cut_List_v1_26.md` v1.33.
5. `Module_E_General_Arrangement_E1_RevB.svg` — governing orientation and datums; do not scale.
6. Corrected E.1.4 connection/fastener-map details once issued.
7. `Module_A_E_Cabinet_Divider_Interface.svg` and corrected `Module_B_South_Landing_Attachment.svg` for interfaces.
8. `Module_E_Isometric_Assembly_E1_RevB.svg` — nondimensional assembly aid only.

Superseded for governing use:

- `Module_E_Full_Three_View_Isometric_E1.svg` and `Module_E_Full_Three_View_Isometric_E1.png`.
- `Module_E_Divider_Support_Overview.svg`.
- E.1.3 structural/load-path notes in `Module_E_Divider_Frame_Joints.svg`; its geometry remains concept reference until revised connection details are approved.
