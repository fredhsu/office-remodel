# Module F Design Review — F.1.1

## Disposition

Module F’s casing-free Ballet White portal remains appropriate for the office. Revision F.1.1 corrects the shop geometry and coordination gaps identified in the F.1 review. The work is **coordinated but not released for final cutting** until `Module_F_Field_Verification_and_Installation_Record_F1_1.md` passes its pre-cut gate.

## Corrected issues

| ID | Severity | F.1 issue | F.1.1 correction |
|---|---|---|---|
| F-01 | High | The packet called itself shop/installation-ready after generic FV but had no controlled field/release record. | Added the F.1.1 field, mockup, pre-cut, installation, and acceptance record and an explicit final-cut HOLD. |
| F-02 | High | Clear 80 in head height did not distinguish future-floor datum, subfloor-to-head dimension, liner thickness, or the selected head joints. | Defined physical `H0`, future clear `HO`, `F`, `TL`, physical side length `HS`, and dry-fit split-head spans `LHS/LHN`; head nosing cannot reduce `H0`. |
| F-03 | High | Return depth was nominal only and could be mistaken for a liner cut width. | Added `LRD`, measured from the front nosing shoulder to the rear scribe independently from gross return depth `DR`. |
| F-04 | High | The head detail graphically stacked poplar below the liner, reducing the finished opening, and implied a released repetitive screw schedule. | Redrew the head nosing as an edge cap, retained HO at the liner underside, and reduced the screw graphic to one representative symbol with substrate selection held for survey. |
| F-05 | High | The base/floor detail showed floating floor beneath fixed portal work while its note said the portal reached subfloor. | Redrew side liner/packer bearing to current subfloor with explicit room- and closet-side flooring gaps. |
| F-06 | Medium | The baseboard return was drawn as a long triangular point. | Replaced it with a compact closed mitered return to the room wall plane immediately before the portal. |
| F-07 | High | The full-width upper closure allowed two face-material systems and lacked a fabrication/release schedule. | Selected a sealed 1/2 in paint-grade plywood face over dry 1x3-or-wider framing and 3/4 in backing; added F-C01–F-C03. |
| F-08 | High | Lighting/valance coordination did not guarantee independent backing, cable protection, or pre-closure evidence. | Required dedicated Module D valance backing, protected/grommeted low-voltage routing, accessible Module A driver/disconnect, and pre-closure photographs. |
| F-09 | Medium | The oak continuation appeared mandatory in drawings but optional in room-level documents. | Added owner selection `EX = none / hollow / flat`; optional graphics are dashed and the BW closure remains continuous when none is selected. |
| F-10 | Medium | The optional extension did not explicitly preserve room-side removal or independence from Modules D/E. | Dedicated backing, accessible removable fasteners, noncontact transition/ceiling joints, and no D/E bearing or bracing are now required. |
| F-11 | Medium | Module F had no coordinated part schedule or realistic paint-plywood/poplar planning allowance. | Added F-P01/P02/P03S/P03N/P04/P05, F-S01, F-C01–C03, F-X01–X03, F-B01, sheet-yield notes, poplar/closure stock, and mockup holds to coordinated cut list v1.38. |
| F-12 | Medium | Parent documents and drawing hierarchy still referenced prior internal revisions. | Advanced the current parent spec/cut list and synchronized module pointers plus `DRAWING_STATUS.md`; whole-build review now governs the latest v1.34/v1.38 references. |
| F-13 | High | Rough width, liner/packer build-in, finished zones, and noncontact reveals were not reconciled; nominal 24 + 3 1/2 + 44 1/2 in arithmetic could double-count gaps. | Added `RW`, `BS`, `BN`, `ZD/ZE/ZA`, `JHS/JHN`, both width equations, an explicit reveal convention, and a release hold if the stack cannot survive liner installation. |
| F-14 | High | The overview showed a continuous head band between the 80 in post and optional extension while the detail showed a direct reveal. | Selected split independently backed south/north head-liner and nosing segments; both stop clear of E and the post/extension meet only across the recorded noncontact reveal. |
| F-15 | High | The outer-edge drawings separated the poplar cap from the plywood edge with framing, so the specified glue/pin connection was impossible. | Redrew true horizontal sections with the nosing directly capping the liner edge, packer behind the liner, proud dimension, and flexible wall joint. |
| F-16 | High | Adjacent work could rely on unspecified F backing without released coordinates or no-drill/cable zones. | Added `Module_F_Closure_Backing_and_Service_Map_F1_1.svg` and matching field tables for X/Y extents, thickness, fasteners, cable crossings, photographs, and independent D/EX zones. |
| F-17 | Medium | Extension veneer/miter/finish, anti-rattle retention, and reverse removal were incomplete; prefinish conflicted with glue. | Added vertical veneer sequence, reinforced/tape-fold miter mockup, E-matched hardwax oil, masked glue lands, room-side screws, direct roomward withdrawal, optional nonadhesive pads, and reverse-sequence verification. |
| F-18 | Owner decision | Exact future flooring is deferred and fixed work uses current-subfloor dimensions; floor build-up will not exceed 3/4 in. | Defined physical head `H0 = 80 in`, future clear `HO = H0 - F` = 79 1/4–80 in, and side-liner length `HS = H0 + TL`; flooring remains independent around fixed work. |

## Governing hierarchy

1. Completed `Module_F_Field_Verification_and_Installation_Record_F1_1.md` for released field values and selected options.
2. `Module_F_Painted_Opening_Portal_Spec_F1.md`, internal revision F.1.1.
3. Module F sections in `Closet_Build_Spec_v1_22.md` v1.34 and `Closet_Cut_List_v1_26.md` v1.38.
4. `Module_F_Portal_Overview.svg`, `Module_F_Portal_Edge_Details.svg`, and `Module_F_Closure_Backing_and_Service_Map_F1_1.svg`; diagrammatic and not to scale.

## Remaining field holds

- Record accepted `0–3/4 in` `F`, physical `H0`, resulting `HO = H0 - F`, `RW`, `BS`, `BN`, finished `WO`, `ZD/ZE/ZA`, reveal convention, `JHS/JHN`, wall plane, ceiling slope, opening diagonals, and actual substrates/utilities.
- Select `TL`; derive `HS`, `LHS`, `LHN`, and `LRD` from the released split-head joints and prove both width equations from the full dry fit.
- Approve a full-size liner/nosing/drywall corner and verify the head edge does not reduce HO.
- Verify continuous/closely spaced packers and actual conventional finish-fastener paths.
- Complete/photograph Module B/E concealed work, independent Module D valance backing, and protected low-voltage routing before closure.
- Confirm the fixed-subfloor bearing and both floating-floor gaps with the actual flooring product.
- Record `EX`. If an extension is selected, approve alignment, veneer, removable fastening, and noncontact transition/ceiling gaps.
- Approve Ballet White and Antique Pewter samples at the actual color boundary under daylight and installed lighting.

No engineering review is required for Module F’s intended conventional non-load-bearing finish-carpentry role. Escalate only if demolition reveals damaged/atypical framing or if Module F is proposed to carry an adjacent-module or building reaction.
