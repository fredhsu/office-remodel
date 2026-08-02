# Module A Jibukuro — Coordinated Design Review

## Revision A.7 · 2026-08-01

**Reviewed:** governing Module A shop document, parent build specification, coordinated cut list, Module A drawing set, A/E interface, and current Module E E.1.5 basis.

## Outcome

The basic jibukuro concept remains workable, but Revision A.6 was not ready for fabrication. Revision A.7 corrects the plinth geometry, storage-pocket opening, floating-panel sizing, printer access opening, furniture-level wall-attachment basis, full-extension stability gate, floor interface, field record, and drawing defects.

Module A is built-in furniture/cabinetry. Its plywood back controls cabinet racking; it is not a building shear wall. Module E is an independent non-load-bearing divider and carries no Module A reaction.

## Corrected issues

| ID | Severity | Finding | A.7 correction |
|---|---|---|---|
| A-15 | High | The plinth rails were cut to `Wd = W - 1 1/2 in`, omitting support below the south frame, even though the narrative and elevation showed a full-width plinth. | Plinth rails now use the full recorded cabinet envelope `W`, less only the later-added north insertion allowance `NS`. |
| A-16 | High | Plinth crossmembers had an unexplained 21 3/4 in default that did not follow the 1 in front setback and two 3/4 in rails. | Added `PF` and `LPC = C - PF - 1 1/2 in`; planning `LPC = 19 1/2 in` at `C = 22`, `PF = 1`. |
| A-17 | High | Governing views depicted future floating flooring continuously beneath or directly supporting the fixed plinth. | Redrawn so the fixed plinth/crossmembers/shims bear on current subfloor and future flooring stops clear on both sides. |
| A-18 | High | The north-pocket detail dimensioned open depth as `C - 2 1/4 in` while the rear boundary stile occupies another 1 1/2 in. | Added `NO = C - 3 3/4 in`; corrected curb and access geometry to `NO`. |
| A-19 | High | Door and south-side panel blanks were the no-clearance shoulder opening plus two tongues, leaving no explicit seasonal float. | Added tongue `T`, across-grain allowance `MW`, and fit allowance `MF`; old dimensions are maximum no-clearance envelopes only. Added finished-coupon and RH/MC record. |
| A-20 | High | The package checked the 44 1/2 in portal but not the much smaller opening remaining when one 23 in bypass door is stacked. | Added `BO = B - Dw`, about 21 1/2 in planning, and required the actual printer/tray/service envelope to pass through it. |
| A-21 | High | Printer slides create an overturning demand at full extension, but no operational anti-tip acceptance test was stated. | Added verified framing, solid RA bearing, and a full-extension test for rocking, separation, plinth lift, loosening, and joint opening. |
| A-22 | Medium | “Shear back,” “structural anchor,” and repeated screw-dot graphics implied building-structural work or a released screw schedule. | Reclassified as a furniture racking back and anti-tip/anti-separation cabinet attachment. Drawings show one representative screw and identify the 4/6 in pattern as a mockup starting point only. |
| A-23 | Medium | The package named a recorded field sheet in its hierarchy but none existed. | Added `Module_A_Field_Verification_and_Installation_Record_A7.md`. |
| A-24 | Medium | Existing SVGs contained clipped notes, crowded labels, undefined styles, misleading floor geometry, and an outdated E base concept. | Rebuilt all five current Module A SVGs at A.7 and referenced the governing E.1.5 bottom-shoe detail. |
| A-25 | Medium | Thermal acceptance did not state an end-condition trend and service/access checks were scattered. | Consolidated manufacturer-limit measurements, stable/declining end temperature, accessible disconnect, cord routing, and service-board requirements. |
| A-26 | Medium | The 20 lb pocket test used “no objectionable deflection,” which was subjective. | Replaced it with observable no-progressive-sag, no-permanent-set, no movement/loosening/racking/interference criteria. |
| A-27 | High | Full rectangular `C × Wd` decks overlapped the kamoi/shikii volume at the front portal. | Changed A-C01/A-C02 to one-piece L-shaped decks; remove the front `B × TD` track zone and use `DB = C - TD` behind it. |
| A-28 | High | Four-edge back fastening lacked a defined north perimeter screw land. | Added A-BK03, a continuous 3/4 × 2 1/2 in north perimeter cleat/stile tied to the cabinet/verified return framing. |
| A-29 | High | Rigid one-piece parts were templated to the north wall without a demonstrated insertion allowance. | Added full-envelope insertion testing, recorded `NS`, body/plinth blanks shortened by `NS`, and a removable/scribed north closure. |
| A-30 | High | `RA = D - C` could not safely define spacer thickness at a bowed/nonparallel wall. | Reclassified `RA` as planning only; every attachment now records `RA1`, `RA2`… and its solid fitted spacer/anchor ID. |
| A-31 | High | Thermal, pocket, curb, and attachment records lacked worst-case/reproducible fields. | Added actual anchor schedule fields, worst-position 20 lb bin test and deflection record, curb backing/driver criteria, equipment de-energization sequence, and a reproducible thermal protocol. |
| A-32 | High coordination | Parent hardware/acceptance lists retained obsolete Module E angles/structural fasteners and a shelf reaction at the divider landing. | Replaced with E-A01/E-A02/E-A03 positional hardware and independent Module B back-wall bracket + ebizuka support; removed superseded E sheets from the governing list. |
| A-33 | Owner decision | Exact future flooring is deferred and fixed cabinet dimensions use the current subfloor; floor build-up will not exceed 3/4 in. | Fixed plinth `Z = 1 1/2 in` and cabinet top = 28 in above current subfloor; future visible values become `Z - F` and `28 in - F`, with minima of 3/4 in and 27 1/4 in. |

### Door-height arithmetic independently resolved

A delayed audit alleged that a nominal 25 in door had zero lift. That finding used the wrong sign for the lower-groove depth. The correct relationship is `Dh = O + dL + eR`. With `O = 24 1/2`, `dL = 1/8`, `dU = 5/8`, and `Dh = 25`, resting upper engagement is 3/8 in and available upward travel is 1/4 in. The nominal 25 in starting height therefore meets the 1/4 in engagement and 3/16 in lift criteria, subject to the finished mockup.

## Current drawing hierarchy

1. Completed `Module_A_Field_Verification_and_Installation_Record_A7.md` and approved equipment data.
2. `Module_A_Jibukuro_Revised_Plan_Cut_List_A6.md`, internal Revision A.7.
3. Module A sections in `Closet_Build_Spec_v1_22.md` v1.34 and `Closet_Cut_List_v1_26.md` v1.38.
4. `Module_A_Jibukuro_Governing_Views.svg`.
5. `Module_A_North_Storage_Access_Detail.svg`.
6. `Module_A_Shear_Back_Service_Detail.svg`.
7. `Module_A_E_Cabinet_Divider_Interface.svg`.
8. `Module_A_Mockup_Diagrams.svg`.

Never scale an SVG for a cut dimension.

## Remaining field/mockup holds

These are normal project inputs, not unresolved design contradictions:

- final `B`, `W`, `C`, `F`, `J`, `PF`, `TD`, `DB`, `NS`, each `RAi`, wall plane, full-envelope insertion test through dry-fit E/F geometry, recorded A-before-final-F sequence, and north-wall closure template;
- selected Brother HL-L3280CDW: official body size 15.7 W × 15.7 D × 10.8 H in and listed 33.9 lb with supplies are recorded; actual loaded mass, intake/exhaust clearance, open tray/door, rear-jam, cord-bend, consumable-replacement, removal, and thermal envelopes remain on HOLD pending the actual-unit mockup and manufacturer limits;
- exact slide model, clearances, rating, orientation, disconnect, and full-extension travel;
- verified framing, wall build-up, utilities/no-drill zones, cabinet fastener schedule, and solid fitted `RAi` spacers;
- finished track/door caliper, `Dw`, `BO`, lift-out, overlap, pulls, and stops;
- species MC, occupied RH, finished panel tongue geometry, `MW`, `MF`, and retained engagement;
- final vent/opening area only if a deliberate open rear air path is confirmed;
- pocket bin fit/retrieval, 20 lb test, full-extension stability test, and representative thermal test.

## Release condition

Final field-fit cuts may proceed only after the A.7 field record and applicable mockups are completed. No structural engineer is required for the stated conventional cabinet installation, but unexpected damaged/atypical substrates, alteration of building structure, or code-triggered conditions require separate qualified review.
