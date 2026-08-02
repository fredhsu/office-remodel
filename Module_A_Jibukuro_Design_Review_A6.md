# Module A Jibukuro — coordinated design review

**SUPERSEDED:** This A.6 review is retained for history only. Current review: `Module_A_Jibukuro_Design_Review_A7.md`, dated 2026-08-01.

**Review date:** 2026-07-12  
**Reviewed:** Module A A.6 shop document, coordinated cut list, closet build specification, drawing status, and all Module A SVG content.

## Outcome

The vented plywood-backed concept is buildable as a cabinet design after the corrections below, but final fabrication remains on hold until field dimensions, printer/slide data, framing, utilities, floor build-up, racking performance, and thermal performance are recorded. This review is cabinetry coordination, not a stamped structural or electrical design.

## Corrected issues

| ID | Severity | Finding | Resolution |
|---|---|---|---|
| A-01 | High | A 23 × 25 in door with 1 1/2 in rails has a 20 × 22 in shoulder opening. The prior 20 1/2 × 22 in panel did not include 1/4 in top/bottom tongues. | Corrected nominal panel blank to 20 1/2 × 22 1/2 in; final size comes from the dry-assembled frame and actual groove depth. |
| A-02 | High | The former 19 in south-rail shoulder span produced 22 3/4 in overall depth when combined with a 2 1/4 in front jamb and 1 1/2 in rear stile, conflicting with the named 22 in carcass/deck depth. | Added carcass depth **C** and derived span `S = C - 3 3/4 in`. At C = 22 in, S = 18 1/4 in, rail blank = 19 1/4 in, and panel depth = 18 3/4 in. |
| A-03 | High | The plywood shear back had no opening geometry, screw schedule, anchor zone, or mockup acceptance detail. | Added 3 in connected perimeter/ligaments, 2 in corner radii, approximate 4 in perimeter and 6 in rail screw spacing, reinforced anchor rails, minimum framing embedment, and racking/fastener tests. |
| A-04 | Medium | The only Module A SVG devoted its third panel to a retired ladder frame and showed an unqualified generic 3 in wall screw. Its red retirement overlay also extended into the following panel. | Replaced the entire panel with the current vented-back mockup and qualified anchor section. |
| A-05 | Medium | Width, front/rear depth, deck, vertical stack, and north-pocket datums were not drawn together. | Added `Module_A_Jibukuro_Governing_Views.svg`. |
| A-06 | Medium | Vent, equipment-board, cable-separation, anchor, and test requirements were distributed across prose with no coordinated service drawing. | Added `Module_A_Shear_Back_Service_Detail.svg`. |
| A-07 | Medium | The track specification gave groove dimensions but no pass/fail lift-out criteria. | Added minimum upper engagement, lift clearance, finished side-clearance, overlap, pull, stop, and two-door lift-out checks. |
| A-08 | Medium | The north pocket mixed storage and service functions without a clear access or separation strategy. | Superseded by A-11: the pocket stays openly accessible for storage, while every electrical and ventilation function remains outside it and bins are retained by a low curb. |
| A-09 | Medium | Electrical/thermal language did not explicitly prohibit hidden flexible-cord routing or define measurement points. | Added accessible disconnect, no cord-through-wall instruction, equipment-instruction/local-requirement gate, and four-point temperature logging. |
| A-10 | User decision | The cabinet is to extend physically to the north wall. | Retained full-width continuous decks, plinth, and shear back (`W ≈ 57 1/2 in`, `Wd ≈ 56 in` FV). The initial sealed-extension treatment is superseded by A-11. |
| A-11 | User decision | The approximately 10 in north volume should hold seldom-used items and remain open to the printer bay. | Converted it to a permanently open low-load pocket behind the north jamb. Deleted the partition/access panel; added a low removable bin curb, concealed rear boundary stile, pull-strap bins, 20 lb distributed limit, prohibited-content list, and separation from ventilation/electrical service. |
| A-12 | High | Module E’s 80 in top datum was also used as a physical subfloor-to-top cut length even though all project heights are referenced to future finished floor. | Defined Hf = 80 in AFF and physical Hp = Hf + F. Updated post/rear-stile cuts, installation checks, and E drawings. |
| A-13 | High | The A/E interface lacked an explicit cabinet shadow gap, rear-stile clearance, bottom-shoe/post-anchor plinth keep-out, and cross-fastening prohibition. | Added J ≈1/8 in FV, RA = D − C with 2 in minimum absent an approved mockup, field-templated plinth clearance, shared front datum, independent load paths, and a governing interface drawing. |
| A-14 | High | A nominal 3 in rear stand-off cannot be safely anchored by a long cabinet screw over loose shims. | Added solid RA-depth spacer blocks/ledgers at every structural anchor zone, prohibited unsupported screw spans/stacked shims, and kept the southmost spacer clear of Module E’s rear stile and fasteners. |

## Open hold points

Record these on the field sheet before releasing final cuts:

- **B, W, C, F:** opening width, total span to the north wall, selected carcass depth, and future floor build-up. Derive `Wp = B + 3 in`, `X = W - Wp`, and `Wd = W - 1 1/2 in`, then confirm against the field template.
- **Wall/framing/utilities:** wall plane, stud/blocking locations, receptacle/disconnect, wiring, plumbing, and safe anchor paths.
- **Printer:** exact model, overall/service envelope within the reduced cabinet, intake/exhaust locations, manufacturer ambient limits, cord bend radius, control/paper access, and required free vent area.
- **Slides:** exact 100 lb full-extension model, per-side clearance, hole pattern, disconnect method, and load rating in the intended mounting orientation.
- **Track mockup:** actual finished door caliper, groove width after finish, upper engagement, lift clearance, overlap, pull, stops, and removal sequence.
- **Shear-back mockup:** screw penetration, opening-edge quality, racking response, and anchor rail alignment.
- **Floor interface:** required floating-floor expansion gap and whether the fixed plinth can be completely installed before flooring.
- **Storage access:** prove bin withdrawal with the printer cradle in its required access position. Load-test 20 lb distributed without deck deflection, curb/stile movement, slide interference, or racking.
- **A/E interface:** after Module E is anchored, record the post/BW plane, maximum shoe/post-anchor projection, cabinet south datum, J, RA, and physical Hp. Approve the full-size plinth notch and shadow joint before cutting Module A field-fit parts.
- **Testing:** recorded racking result and representative print-cycle temperatures at the intake, side/rear exhaust clearance, equipment board, and top outlet with doors in the intended operating position.

## Drawing hierarchy

1. Recorded field sheet and approved equipment data.
2. `Module_A_Jibukuro_Revised_Plan_Cut_List_A6.md`.
3. Coordinated Module A rows in `Closet_Cut_List_v1_26.md` and Section 5 of `Closet_Build_Spec_v1_22.md`.
4. `Module_A_Jibukuro_Governing_Views.svg` and `Module_A_Shear_Back_Service_Detail.svg`.
5. `Module_A_Mockup_Diagrams.svg` for test pieces only.

Never scale an SVG for a cut dimension.
