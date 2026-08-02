# Closet Remodel — Whole-Build Design Review R1

**Date:** 2026-08-02  
**Scope:** Modules A–F, room-level closet composition, interfaces, installation sequence, finish/material hierarchy, service access, and Japanese-design consistency.  
**Disposition:** **Coordinated design; not released for unrestricted fabrication.** Final cuts remain governed by the applicable module records and support releases.

## 1. Governing hierarchy

1. Completed module field/support records and approved product data for released values.
2. `Closet_Build_Spec_v1_22.md` internal v1.34.
3. `Closet_Cut_List_v1_26.md` internal v1.38.
4. Governing module specifications: A.7, B.4, D.2.1, E.1.5, and F.1.1.
5. Governing drawings indexed in `DRAWING_STATUS.md`.
6. `Closet_Simplified_Design_v1_0.svg` internal v1.1 for whole-build composition only.
7. `Office_Remodel_Final_Design_v1_0.md` internal v1.1 and room PNGs for room-level intent; never for closet cut dimensions.

Stable filenames intentionally retain older suffixes. Internal revision labels and `DRAWING_STATUS.md` govern.

## 2. Whole-build technical disposition

| Module/interface | Classification | Coordinated role | Release state |
|---|---|---|---|
| A — jibukuro | Built-in furniture/cabinetry | Low walnut storage datum; printer, service board, bypass doors, open north pocket | HOLD final field-fit cuts pending A.7 field/equipment/mockup record |
| B — chigaidana | Display shelving on independent supports | Two asymmetrical shallow oak shelves; no E reaction | HOLD B-SB01/B-KB01 and mortises until `Module_B_Support_Release_and_Mockup_Record_B4.md` passes |
| C — omitted tenbukuro | No cabinet | Full-width framed Ballet White closure under F | No C fabrication; closure held under F.1.1 |
| D — tokonoma platform | Display architecture only | Split walnut platform/wing, removable tokogamachi, one serviceable warm valance | HOLD final platform/base/batten/seam/beam cuts pending D.2.1 pre-cut record and insertion/volume/movement tests |
| E — tokobashira/divider | Conventional non-load-bearing architectural divider | Primary oak boundary; position, anti-tip/slide/rattle only | Ordinary field verification and access mockup; no shelf/platform/cabinet/portal reaction |
| F — portal/closure | Non-load-bearing finish carpentry | Casing-free liner/nosing, split head around E, upper closure/backing map, optional removable extension | HOLD final liner/nosing/closure/extension cuts pending F.1.1 pre-cut release |

No engineering gate is required for the stated conventional non-load-bearing E/F work. Separate qualified review is appropriate only if demolition reveals damaged/atypical framing, work alters a load-bearing member, or a building reaction is intentionally introduced.

## 3. Governing cross-module equations and datums

- Owner-selected Option 3 datum: fixed A, D, E, and F work bears on and takes physical vertical dimensions from the current exposed subfloor/fixed blocking. Future floating flooring stops clear and may be `0–3/4 in` thick; exact product/color is deferred. The freestanding tatami platform is a separate room-level assembly on the completed floor.
- The physical closet head/post datum is 80 in above current subfloor. Future finished clear height is `80 in - F`, 79 1/4–80 in; exact finished alignment with existing window/door heads is intentionally not preserved.
- Module F proves `WO = RW - BS - BN` after liner/packer build-in.
- The split head proves `WO = LHS + JHS + ZE + JHN + LHN` from identified finished faces.
- Nominal D/E/A proportions of 24 / 3 1/2 / 44 1/2 in do not automatically absorb additional movement or reveal gaps. The F.1.1 record states whether those gaps are included within `ZD/ZA` or require a revised finished opening/zone.
- A/E maintain recorded noncontact gap `J`; D/E maintain movement-safe `JN`; B/E maintain at least the released noncontact shelf/reveal condition. No paint, caulk, shim, or finish bridge may convert a reveal into bearing.

## 4. Concealed-work and installation dependency

1. Demolish and expose framing, subfloor, utilities, return conditions, and ceiling/head geometry.
2. Start A.7, D.2.1, E.1.5, and F.1.1 records; select/release B support hardware.
3. Approve material/paint samples and full-size geometry, movement, access, and aesthetic mockups.
4. Install backing/blocking and protected low-voltage routing for E positioning, B concealed supports, D valance, F liners/closure, and any selected F extension.
5. Install and accept E. Photograph its positional connections and keep-outs.
6. Prove A’s full-envelope insertion through dry-fit E/F geometry; field-template/install A independently and verify A/E, door, printer, and service-board access.
7. From installed A/E datums, install and photograph released B concealed support/return work plus independently building-anchored D valance backing and a cable route separated from all B drill paths.
8. Install the sealed F closure face and final liners/nosing only after Step 7 inspection; confirm F does not trap A service or removal access.
9. Install D’s independent bases/wing/main top, movement-safe retainers, and last-closing removable tokogamachi.
10. Install B shelves, ebizuka, and restrained fude-gaeshi without contact with E.
11. Install selected F `EX` last and prove roomward removal.
12. Install floating flooring around fixed work, then commission service access, lighting, printer travel/temperature, door removal, movement gaps, and display-use limits.

## 5. Japanese-design evaluation

### Coherent choices to retain

- **Asymmetrical hierarchy:** the 24 in dark tokonoma and longer light toko-waki/chigaidana create a clear unequal balance rather than mirror symmetry.
- **Ma and restraint:** concealed storage allows the recesses, north wall, former getabako zone, and credenza surroundings to remain open.
- **Single focal light:** the 2700 K tokonoma wash establishes one evening focus; B remains unlit.
- **Material hierarchy:** walnut anchors low horizontal planes; rift oak identifies the post, shelves, and small joinery; Ballet White recedes; Antique Pewter is concentrated in the tokonoma.
- **Boundary detail:** flat painted portal, slight proud nosing, compact baseboard return, open shadow joints, and concealed hardware are compatible with the project’s quiet Japanese direction.
- **Useful typologies:** tokonoma, tokobashira, chigaidana, jibukuro, kamoi/shikii, and tokogamachi organize real functions rather than serving as pasted-on decoration.

### Risks and controls

| Risk | Control |
|---|---|
| The room reads as generic “Japandi” beige minimalism | Describe it as Japanese-inspired contemporary; preserve asymmetry, shadow, joinery logic, and typological function rather than adding trend motifs |
| Too many Japanese signifiers create a theme room | No faux shoji, slat feature wall, lantern collection, extra screen, ornamental peg field, or additional shelf array |
| White-oak floor, credenza, sill, table, post, and shelves split into competing yellow/gray/pink families | Approve one physical material board under daylight, 3000 K room light, and 2700 K tokonoma light |
| Walnut door grain conflicts with project summary | Use sequence-matched vertical grain across the two A door panels; retain front-to-back grain on D’s top |
| Chigaidana becomes visually heavy or storage-like | Start at 14 in depth; one light object/group per plane; keep hardware invisible and no visible rear cleat |
| Decorative B reveal looks like false support | Omit B-DR01 in the baseline; add only after a convincing full-size noncontact mockup |
| Optional post extension looks like a veneer appliqué pretending to be solid | Prefer a precisely matched removable hollow continuation with acknowledged shadow joints; use `none` if the mockup is not convincing; avoid flat face |
| Tokonoma competes with shelves, art, or room lighting | One principal tokonoma object, no B light, one south-wall artwork, controlled dimming, and no additional focal-wall treatment |
| Traditional terminology implies historical authenticity | State clearly that this is contemporary North American architectural woodwork informed by Japanese typologies, not period reconstruction |

## 6. Aesthetic recommendations

1. Retain the existing 24 / 3 1/2 / 44 1/2 nominal proportional hierarchy, subject to the released reveal convention rather than forced arithmetic.
2. Set Module B’s starting shelf depth to 14 in and review it from the room doorway, desk, zaisu, and standing positions before release.
3. Omit B-DR01 by default; let the upper shelf terminate with a deliberate shadow gap at E.
4. Keep the fude-gaeshi near the low end of its 4–6 in range and size the ebizuka as slenderly as the released joints/support allow.
5. Sequence-match vertical walnut figure across Module A’s bypass doors and avoid cathedral grain at the focal front.
6. Default to `EX = none` to preserve the common 80 in head datum. Select `EX = hollow` only if the room/corner mockup proves it necessary and veneer sequence, miters, reveal, ceiling scribe, anti-rattle fit, and roomward removal all pass.
7. Use Antique Pewter only inside the tokonoma/its immediate return and valance; do not repeat it as a room accent wall.
8. Keep all visible sheen matte/low-sheen, all metal concealed or dark neutral, and all service cuts subordinate to the architectural lines.

## 7. Remaining whole-build decisions and holds

- Actual rough/finished opening and reveal convention.
- Brother HL-L3280CDW actual-unit service/removal/thermal envelope, selected slides, electrical arrangement, and thermal result. The official body size and weight are recorded in A.7 but do not release the moving envelope.
- B-SB01 and B-KB01 product/fabrication release, actual photograph-frame masses/placement, and movement-compatible mortises. Owner use is limited to a few light photographs.
- Selected potted plant/bonsai, combined wet plant/pot/tray mass, waterproof removable tray, stock moisture/RH movement calculation, platform insertion, support heights, batten reliefs, and seam gaps.
- E finished-panel coupon, positional hardware/access, and installed keep-outs.
- F liner thickness/depth, backing/service coordinates, floor/base interface, and `EX` selection.
- Flooring Ivory/Brushed sample choice is deferred until after fixed closet completion. Walnut, rift/quarter white oak, and matte hardwax-oil direction are owner-accepted; production samples and the Ballet White/Antique Pewter brush-outs remain to be approved.
- HVAC/register condition beneath the room’s tatami-platform footprint.

## 8. Overall verdict

The revised design is **internally coherent and recognizably Japanese-inspired without requiring decorative imitation**. Its strongest ideas are the asymmetrical tokonoma/chigaidana composition, disciplined material zoning, one warm focal light, flat portal, and concealed modern utility. The principal aesthetic threat is accumulation—extra shelves, lighting, slats, screens, reveals, or accessories would weaken the current hierarchy. Build the quiet baseline first and add nothing until the completed room demonstrates a functional need.
