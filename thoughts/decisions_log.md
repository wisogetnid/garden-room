# Decisions Log

The decisions the build follows now, one entry per topic, oldest first. Each date is the latest change to that topic. Dimensions and running costs live in `plans/MASTER_PLAN.md`; earlier wording is in git history. Replaced decisions are listed at the end so they don't get raised again.

## [2026-05-23] - Roof: Sloped SIP, Flat PIR on Top, EPDM
**Decision:** The roof SIP is laid at a 1:60 fall, with flat glass-tissue-faced PIR on top (now 125mm SIP + 80mm PIR) and fully bonded 1.5mm EPDM. The West wall is the high side; the roof drains East.
**Why:** The insulation above the SIP keeps its outer OSB warm and dry. Using flat PIR rather than tapered keeps the build-up simple.
**Result:** Roof U-value ~0.15 W/m²K. Costs some ceiling height (now 2218.5mm West / 2161.7mm East above the finished floor).

## [2026-10-07] - Ventilation: Zehnder ComfoAir 70 on an Internal Build-Out
**Decision:** One Zehnder ComfoAir 70 room ventilation unit with heat recovery, in the East wall between the two clerestories. The wall is 236mm thick but the unit needs at least 275mm, so a 60mm build-out on the inside brings it to 296mm at the unit. New Forest SIPs (NFS) cut the Ø280mm core on site. Dust extraction is a separate closed loop. Machines, heating, controls, ventilation and sockets each get their own RCBO.
**Why:** Zehnder confirmed an internal build-out is fine. The Blauberg alternative is a single reversing unit, which suits an airtight building poorly.
**Open:** Zehnder's sound figure (Dn,e,w) for noise reaching the neighbours.

## [2026-10-07] - NFS Erect and Wrap the Shell
**Decision:** New Forest SIPs supply and erect the shell, including all structural fixings (walls to ring beam, roof to walls), and wrap it in a temporary breather membrane to cover the weather hold while the user is away for work.
**Result:** No DIY sole plate, wall erection or roof lift. The temporary membrane comes off each face before the wood fibre (walls) or PIR (roof) goes on.
**[OPEN RISK FLAG]:** the temporary membrane has a UV limit and lets water through on a 1:60 roof. Do the roof first after the hold.

## [2026-10-10] - Door: Single 900mm Leaf, Half-Glazed Aluminium
**Decision:** Thermally broken marine aluminium door with a single 900mm leaf (~800mm clear opening). Standard double glazing in the top half, insulated panel below, plus a full seal set. The frame is fitted with movement gaps, fixings in the side jambs only, and adjustable hardware, so small foundation movement is taken up by adjusting the door rather than straining the frame.
**Why:** On a 1.5-leaf door, the joint between the two leaves was the worst path for air and sound. The door faces the user's own house, so it doesn't need acoustic glass. Half-glazing cuts West summer sun through the door from ~510W to ~215W at peak. The user confirmed the machines fit through.

## [2026-10-10] - West Front: Even Spacing
**Decision:** Door at the South end and two 1000mm windows, with equal piers between them. The door's mid-rail lines up with the window sills (~1080mm above the floor). The inner piers sit over ground screws P07 and P11, so the loads at the window and door sides go straight down into the foundation.

## [2026-10-11] - Ring Beam: Full-Length Plies, Halved Corners
**Decision:** Every ring beam ply is one full length, with no butt joints. The corners are halved (141 × 62.5mm), with the East/West beams underneath, and each corner gets 4 × 8 × 100mm stainless screws. Every cut face gets end-grain preservative.
**Why:** 26C070/1 allows joints only over ground screws, and a butted corner would rely on screws in end grain.

## [2026-10-11] - Platform Sheet Materials from Jewson
**Decision:** The sub-deck is 22mm Caberdek P5 (rated for 42 days exposed), because Jewson doesn't sell Egger Protect. It stops 135mm in from the ring beam's outer face to leave room for the NFS sole plate. The M10 carriage bolts are dropped because screws now do the lamination. A 4 × 10m tarp covers the platform.

## [2026-10-12] - Levels: Ring Beam Top Is Datum Zero
**Decision:** The ground screw heads are at -135mm. 10mm packers put the ring beam at -125mm to 0mm, so its top is Datum Zero. The sole plate and DPC sit at 0mm. The heave gap above the -300mm pit floor is 175mm. Finished floor level (FFL) is +40mm. External height stays at 2480mm. The wall SIPs are 2273.5mm (West) and 2216.7mm (East).
**Why:** These are the screw heights as installed. Every height above the floor is measured from 0mm.
**Conditions (engineer review done by the user):** the oak stays; the gravel margin stays below the starter track.

## [2026-10-12] - Floor Finish: Birch Plywood
**Decision:** 18mm exterior birch plywood BB/BB, glued and screwed onto the Caberdek and finished with hard-wax oil or lacquer. This replaces OSB3 with floor paint.
**Result:** 2mm more headroom. Costs ~£600–1,100 more than OSB.

## [2026-10-14] - XPS Skirt from -125mm to +175mm
**Decision:** The starter track sits at the underside of the ring beam (-125mm). A 60mm XPS skirt runs from -125mm to +175mm, ripped from 1250 × 600mm boards into 300mm strips. The 125mm lower piece goes on in Weekend 2 and the 175mm upper piece in Week 6. The wood fibre starts at +175mm.
**Why:** The ring beam's outer face was bare timber, so heat could escape between the floor insulation and the wall insulation.
**Result:** The rodent mesh goes in front of the XPS. The Tyvek stops at 0mm on the XPS face.
**Open:** NFS to confirm the lower strip doesn't clash with their DPC and sole plate fixings; the wood fibre maker's minimum height above ground; a UV-resistant finish for the XPS exposed above ground.

## [2026-10-18] - Internal Beam Ends: Angled Screws, No Notches
**Decision:** The internal East-West beams butt square, full depth, against the inner faces of the East/West ring beams over P04, P07, P08 and P11. Each end is held by 2 × 8 × 160mm fully threaded structural screws, driven at 45° from the top of the beam. Neither beam is notched.
**Why:** The engineer is no longer available. Halving the joint would have cut the ring beam to half depth right over a support, and a hidden hanger would have taken the face needed for the plate fixing.
**Result:** Each end holds ~6 kN against ~3 kN needed.
**[OPEN RISK FLAG]:** this departs from the hanger note in 26C070/1 without engineer review.

## [2026-10-18] - Floor Joists: Single Joists at ~342mm, 125mm PIR
**Decision:** Single joists throughout, 10 per bay at ~342mm centres. That leaves 295mm gaps, so one 1200mm PIR board rips into four strips. No twin or sister joists anywhere; the floor is built to garage load, which covers the machines. The floor insulation is 125mm PIR, the full joist depth.
**Result:** Floor U-value ~0.23 W/m²K.

## [2026-10-18] - Floor PIR Held on Stainless Angle Brackets
**Decision:** The floor PIR rests on small A2 stainless angle brackets (GS Products SSWAB41) screwed to the joist sides from above, set with a 125mm height jig: 3 per side in each gap, plus extras at piece ends (~200 in total).
**Why:** The fixing band it replaces could only be fitted from below, and the 175mm void is too tight to work in.

## [2026-10-18] - Floor Tie: Edge-Joist Screws and Glued Deck, No Straps
**Decision:** No restraint straps and no strutting. The East/West ring beams are tied into the floor in two ways: (1) the edge joists are screwed to the ring beam with 8 × 140mm stainless screws at 300mm; (2) the Caberdek is glued at every joint and screwed into every joist, and the birch ply is glued on top.
**Why:** Straps under the joists can't be fitted in the 175mm void. Straps on top would need noggins that cut up the PIR.
**Result:** Every PIR gap stays clear from end to end.
**[OPEN RISK FLAG]:** this departs from the strap and strutting notes in 26C070/1 without engineer review.

## [2026-10-24] - West Retaining Boards: UC3, Protected by DPC
**Decision:** Keep the UC3 gravel boards Jewson quoted (SGGFHV36) rather than chase UC4. One continuous 450mm polythene DPC runs behind both courses, folded under the bottom edge (an L shape, never a U that holds water) and over the top edge. Two coats of preservative go on the soil face, long edges and cuts.
**Why:** The boards never touch the clay and can dry out towards the ventilated void. Geotextile behind the boards was rejected: it would let the boards stay as wet as the clay.
**[OPEN RISK FLAG]:** shorter life than UC4. Inspect them under the gap-cover slats.

## [2026-11-04] - Ring Beam and Joists: UC2 Timber Kept
**Decision:** Keep Jewson PAJT4712 (C24, kiln dried, regularised, UC2) for the ring beam, internal beams and joists.
**Why:** Cost; the build is already over budget. The use class only sets how much preservative is in the wood; strength and size are the same. The timber stays dry: 175mm ventilated void, no ground contact, DPC pads under it, end-grain preservative on every cut, tarped until built in.
**Open:** not checked by the engineer against 26C070/1. Keep the vents in the slatted cover clear for the life of the building.

## [2026-11-10] - North Window Removed; AC Head on the North Wall
**Decision:** The North clerestory is removed. The North wall has no openings and carries the AC indoor head in its East half, with its top ≥150mm below the ceiling. The air blows along the East side, away from the West workbench. The outdoor unit sits on rubber feet on the gravel in the ~1m North strip.
**Why:** A 2.5kW wall head needs ~450mm of solid wall below the ceiling and ~750–850mm of width. No other wall had that much space. The North window gave little light (daylight factor ~3.1% → ~2.8%, still above 2%).
**Result:** 5 fixed windows (2 West, 3 clerestories). Heating ~£62/yr. A solid wall now faces the North neighbour instead of glass. NFS sign-off pack v4 (11 Nov) shows the change. The Lawful Development Certificate drawings still show the window; the building stays lawful under Class E, but no longer matches that elevation exactly.

## [2026-11-30] - Windows & Door: IOW Glass, Standard Double Glazing
**Decision:** IOW Glass supplies the five fixed windows and the door for £3,100 + VAT (£3,720 inc), delivered: REHAU TOTAL70 white uPVC with 180mm cills, **standard Low-E / argon / warm-edge double glazing (no acoustic laminate)**, and a Smart Alitherm 400 half-glazed door with SFS 3D hinges. Accepted as quoted: two hinges, the coastal finish, the door U-value (not declared) and co-extruded gaskets (replaceability unconfirmed). Supply only or IOW fitting is decided after the survey.
**Why:** Best price and closest match to the spec (£1,028 ex VAT under Joedan). Standard glass costs ~2–4 dB at the neighbour façades (East ~1–2 dB if the dMVHR terminal is the weak link); the user accepts that, with secondary glazing in the clerestory reveals as the remedy.
**Result:** Heating ~£61/yr (Uw 1.42 / 1.31). Details in `thoughts/glazing_impact_breakdown.md` §14.

## [2026-12-10] - Structural Screws: Swiftfix A4 for Lamination and Corners, SPAX for Beam Ends
**Decision:** The ring beam and internal beams are laminated with **Swiftfix 8 × 140mm A4 countersunk TX40, part thread (80mm), ETA-11/0283** (3 boxes of 100). The halved corners take **Swiftfix 8 × 100mm A4 full thread** (1 box of 100), with each halving clamped tight before screwing. The internal beam ends keep **SPAX 8 × 160mm A2 full thread** (Jewson SP/4741237). Ordered direct from swiftfix.co.uk (£407.76 inc, incl. 10 TX40 bits and £10 delivery); Jewson couldn't source Swiftfix.
**Why:** SPAX's 8mm countersunk range is full thread only, and 26C070/1 approved the part-thread lamination screw; Swiftfix A4 is the engineer-approved alternative. It also has a plain TX40 drive (the user's rule: plain Torx only) and cost £73 less than the SPAX lines. A part-thread 8 × 100mm wouldn't clamp the 62.5mm halving either. Swiftfix's 8 × 160mm is part thread, so it can't serve the beam ends.

## Replaced Decisions
- **Concrete slab, dry moat and flush slab with Compacfoam plinth (May–Jul 2026):** replaced by ground screws and a timber ring beam.
- **2000mm door height and 1200 × 1000mm West windows (May 2026):** replaced by the current opening sizes in MASTER_PLAN §1.0a.
- **Heat-loss figures from before October 2026:** see MASTER_PLAN §7.2 for current figures.
- **Blauberg Vento ventilation unit:** replaced by the Zehnder ComfoAir 70.
- **Triple glazing and aluminium window frames:** replaced by acoustic double glazing in uPVC (10 Oct 2026).
- **Acoustic laminated double glazing (D-AC, Rw ≥ 39):** replaced by standard double glazing (30 Nov 2026).
- **Joedan windows and door:** IOW Glass chosen (30 Nov 2026).
- **SPAX 8 × 140mm A2 lamination screws (11 Oct 2026):** replaced by Swiftfix A4 (10 Dec 2026); SPAX countersunk 8mm is full thread only.
- **1.5-leaf door and full-glazed door:** replaced by the single 900mm half-glazed leaf.
- **T-halved internal beams, beam hangers and twin joists:** replaced by angled screws and single joists.
- **Sister joists under machines:** dropped. Single joists throughout.
- **Fixing band under the floor PIR:** replaced by angle brackets.
- **Restraint straps and strutting:** replaced by edge-joist screws and the glued deck.
- **Sole plate at -25mm, FFL +17mm (11 Oct):** replaced by ring beam top at Datum Zero, FFL +40mm.
