---
name: screw-layout
description: Set out screw positions in the laminated ring beams, internal beams, edge joists, corner halvings and inclined beam-end screws without crowding or splitting the timber. Use whenever the user asks for a screw pattern, set-out, count, spacing, pilot-hole advice or a screw substitution (length, thread, supplier) for any beam or joint.
---

# Screw Layout

The timber is wet UC2 C24, 47mm plies, hand-laminated on site. Crowded, mis-gauged or mis-specified screws split plies, trap bows in the wood and leave joints that don't hold. Do the checks below before presenting any layout, and show the working.

## 1. Use verified numbers, not nominal ones

- **Beam width:** the user measured **140mm**, not the nominal 141mm. Halving length, internal beam length (3128mm) and set-outs all follow from it. If a plan file says 141 or 3125, flag it rather than silently mixing the two.
- **Screw thread:** read the thread length from the datasheet or listing, never from memory. Swiftfix 8 × 140mm has an 80mm thread; the 8 × 160mm screws found so far are part thread (80mm, one 95mm). Do not call a screw "full thread" without a source.
- **Ply height:** plies vary (one 3408mm ply is 121mm). Gauge from the face that stays flush (top for S/N beams, bottom for E/W beams).
- **Position conventions:** state the origin (from the east end for S/N, from the south end for E/W) and the row (outer row 45mm from the top, inner row 45mm from the bottom).

## 2. Pitch and spacing (lamination screws)

- **Engineer-approved:** 150mm alternating faces, 300mm per face (26C070/1). Any other pitch must be flagged as a change.
- **One grid per row.** Do not mix a 300mm outer grid with a 342mm inner pitch. Build the two rows from the same start and pitch so they interleave.
- **No bunching:** the longitudinal gap between any two screws, on either face, is at least **100mm** (target 150mm). Check every adjacent pair across both rows, not just within a row. A pair 50mm apart (e.g. 1650 and 1703) concentrates the splitting stress in the middle ply. This is a site-practice figure for wet treated timber, not a code minimum: the ETA minimum along the grain for a predrilled 8mm screw is only ~5d (40mm), so 100mm is deliberately conservative.
- **Maximum gap:** no gap over the approved 300mm per face unless a bracket or joint zone forces it; state the gap and what covers it.

## 3. Keep-out zones (set these first, then place screws)

- **Halvings:** no screw in the wood that gets cut away. The first screw is **at least 60mm** (7.5d, the bottom of the predrilled end-distance range of 7d) from the halving shoulder, **preferably 100mm** (12d, the range for non-predrilled self-drilling tips), and **at least 200mm** from the ply end on E/W beams. Corner shoulder is at 140mm.
- **Brackets:** no lamination screw within ±80mm of any bracket centreline (all brackets on the inner face).
- **Internal beam joints:** no inner-face lamination screw within 100mm of an internal beam end on the E/W beams (the inclined tips land there).
- **Edge-joist screws** (8 × 140mm, 35mm from the top, driven from the inner side) clash with the outer-row lamination screws (45mm from the top, only 10mm apart vertically). Put each edge-joist screw midway between two outer-row screws (~150mm offset).
- **Bracket screws** (6 × 80mm, ~77mm deep from the inner face): keep corner and end screws clear (at least 40mm).

## 4. Splitting and tension

- **Pilot every structural screw.** 5mm to full depth, through all plies. The drill bit must be at least as long as the depth: a 70mm bit does not pilot the middle ply. Trial on an offcut first.
- **Clamp the far joint first.** A part-thread screw only closes the joint on its head side. Clamp, then drive from the middle outward.
- **Drive slowly, sink the head 2-3mm, stop at flush.** Never force a screw that binds. Back it out, re-pilot or move it 20-30mm.
- **Do not add screws to "make it safer".** More screws in the same section raise splitting risk. If a gap exceeds the approved pitch, say what covers it instead.
- **Cracks:** a crack heard on driving means stop on that beam, inspect ends and screw heads, back out one test screw. Do not continue the row until checked.

## 5. Inclined screws (beam ends, edge joists) — work out the geometry

Always calculate, with numbers:

- Start point (distance back from the end), angle, and **path length to the joint** (for 45°: distance back ÷ 0.707).
- **Thread position:** the thread runs from the tip for its thread length. State how much thread is in each member.
- **Tip depth:** vertical drop to the tip and the **clearance to the underside** (keep at least 20mm).
- **Embedment:** at least 6 × the diameter (48mm for 8mm) of **thread** in the member that holds the load. Only the threaded length counts: a short run of thread (e.g. 18mm of an 8 × 140mm in the internal beam) cannot be relied on for withdrawal there, and the smooth shank counts for nothing. Head pull-through then governs on the head side; take its value from the screw's ETA, do not invent one.
- **Clash check:** the tip must not land on a lamination screw or a bracket screw.

State the **load path** (compression, tension, shear), not just "screws are fine". Tight cutting stops compression only.

## 6. Check before presenting

1. Every position is within the beam length and clear of every keep-out zone in section 3.
2. Every adjacent pair, across both rows, is at least 100mm apart.
3. Counts per beam and in total, reconciled against the order (Swiftfix 8 × 140: 3 boxes of 100; 8 × 100: 1 box of 100).
4. Thread length and screw length are sourced.
5. Any change from the engineer-approved detail is flagged with `**[OPEN RISK FLAG: ...]**` (AGENTS.md §5.3) and noted in `thoughts/site_journal.md`. Do not edit the plan files until the user approves the change.

## Where the numbers come from

- **Code/ETA-based (d = 8mm):** along the grain ~5d = 40mm; across the grain 3-4d = 24-32mm; unloaded edge 3-5d = 24-40mm; loaded end 7d = 56mm (predrilled) to 12d = 96mm (non-predrilled self-drilling tips). Source: Rothoblaas minimum-distance guide (ETA-11/0030, EN 1995-1-1, screws with d ≥ 5mm). These are for that product; **the governing values are in the ETA of the screw actually used (Swiftfix ETA-11/0283 has not been read).**
- **EN 1995-1-1 §8.7:** minimum pointside penetration 6d for axially loaded screws (4d lateral); only the threaded length counts. From secondary sources; confirm against the standard.
- **Inclined 45° screws** are common practice for carrying axial tension. Withdrawal does not drop for angles above ~30° to the grain. No design value for head pull-through was found: use the ETA.
- **Plan values:** 150mm alternating, ±80mm bracket zone, 100mm internal beam joint zone, 100mm from cut ends (26C070/1 and MASTER_PLAN §1.2).
- **Site practice, not code:** 100mm minimum gap between adjacent screws, 5mm pilot, 20mm tip clearance, 60mm shoulder clearance. Treat as conservative defaults and say so when asked.
- **Unverified:** the 5mm pilot for an 8mm screw. Confirm against the ETA's predrilling clause.

## Output

Give the set-out as a table (position, row, gap to previous screw, note) per beam, then the total count and any flagged risks. Show the working for inclined screws. Keep plain Torx only; never Pozi or pin-type star recesses. Follow the Swiftfix-first rule for any screw that needs ordering.
