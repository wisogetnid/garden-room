# Adversarial Review Brief: Removing the 60mm Wood Fibre and Re-Detailing the Plinth

**Status (26 Dec 2026): decided.** The user removed both the wood fibre and the XPS skirt (not option A) and dropped the Passivhaus-style target; see `thoughts/decisions_log.md` and MASTER_PLAN v1.2. §3.3 is closed too: the walls have timber splines every ~1200mm, and the user accepts the OSB + spline anchorage without a pull-out test. Note §1 above wrongly says insulated splines.

**Purpose:** an independent second opinion. The author of this brief (an AI agent working with the owner-builder) reached the conclusions below. **Do not defer to them.** Try to break them. Read `plans/MASTER_PLAN.md` (attached) first, then check every claim here against it and against your own knowledge. Where this brief and the master plan disagree, say so.

## 1. Project context (fixed, do not re-litigate)

- Single-storey garden workshop, Cowes, Isle of Wight (exposed coastal site, driven rain, salt air). Owner-builder DIY in weekend sessions. Exempt from Building Regulations (Schedule 2, Class VI), so Part L does not apply. Part P applies to the electrics.
- Footprint is final: SIP core **3408 × 4924mm**, external 3600 × 5116mm with the current build-up. The user has decided not to resize. Boundary clearance is ≥1000mm from the wall to the East boundary, with ~40mm of tolerance in hand.
- Shell by New Forest SIPs (NFS): 125mm EPS-core SIP walls (11mm OSB / 103mm EPS / 11mm OSB), 125mm SIP roof, 141×125mm laminated timber ring beam on ground screws. Wall panels join with **insulated splines at 1200mm** (MASTER_PLAN §2.4), not timber splines. Timber exists only at the 47mm sole plate, 47mm top plate, lintels (2 × 47 × 97mm over openings) and corners.
- Current wall build-up, inside to out (MASTER_PLAN §2.3C): 15mm Fermacell glued direct to SIP OSB; SIP 125mm; **60mm rigid wood fibre**; Tyvek facade membrane; 25 × 50mm treated vertical battens at 400mm; 25mm ventilated cavity; **James Hardie VL 11mm fibre cement plank**. Cladding face is 96mm out from the SIP face.
- Plinth: **60mm XPS skirt** from -125mm (ring beam underside) to +175mm (ring beam outer face is flush with the SIP outer face). Datum Zero is the ring beam top and the SIP base. The lawn datum is also 0. South, East and North have an open ~400mm trench (floor at about -300mm); the West has a slatted gap cover with slat tops at -25mm. 6 × 6mm galvanised rodent mesh sits in front of the lower XPS. Cladding bottoms: -100mm S/E/N, +25mm West. The XPS is the rot-proof splash layer and keeps wood fibre off the ground.
- Heating: 2.5kW air-to-air heat pump, 1.2kW IR panel, dMVHR. Plan holds 12–14°C year-round. Glazing: uPVC windows (Uw 1.42 / 1.31) and a half-glazed door (~1.5). West-facing windows and door are the main solar gains.
- Screws are Torx-only (no Pozi/Phillips).

## 2. The proposal under review

1. **Remove the 60mm wood fibre** from all walls. The Tyvek would sit directly on the SIP OSB. Cladding face moves from 96mm to **36mm** from the SIP face (25mm batten + 11mm plank). The SIP core and roof orders do not change.
2. **Re-detail the plinth ("option A"):** keep the 60mm XPS skirt, but stop the planks on top of it at +175mm. The XPS then projects ~24mm past the new cladding plane (still inside the old 96mm envelope).
   - Sloped cap flashing on top of the XPS with an upstand against the OSB; Tyvek lapped **over** the upstand and taped. Perforated bug mesh trim above the flashing is the new cavity inlet (+175mm instead of -100mm / +25mm).
   - Plinth finished with a 6–8mm fibre cement board **over** the rodent mesh (not render), mesh continuous up to the board and the flashing.
   - NFS temporary breather wrap stripped from each face first; one permanent membrane only.
3. Option B (not preferred): thin the XPS to ~25mm in the batten layer so the face is flush with the planks. Option C (rejected): XPS on the ring beam face only.

## 3. Claims and calculations to attack

### 3.1 Energy (derived from MASTER_PLAN §7.2; method: HTC × 24 × HDD / 1000 ÷ SCOP)

Inputs: 1,500 HDD, SCOP 3.5, £0.245/kWh, opaque wall area 31.98 m² (37.41 gross − 5.43 glazing). Plan U for the wall with wood fibre is 0.18 (derived from NFS base panel U = 0.26 and 60mm wood fibre). Roof, floor, glazing and ventilation unchanged.

| Case | Wall U | HTC | Thermal kWh/yr | Electric kWh/yr | £/yr |
|---|---|---|---|---|---|
| Plan | 0.18 | 24.16 W/K | 870 | 248 | 60.90 |
| No wood fibre, XPS skirt kept | 0.26 | 26.72 W/K | 962 | 275 | 67.30 |
| No wood fibre, no XPS skirt | 0.26 | ~27.6 W/K | ~994 | ~284 | ~69.60 |

- The ~0.9 W/K for dropping the XPS is an estimate: bare ring beam face 2.08 m² at U ≈ 0.8 against ≈ 0.35 with 60mm XPS. Confidence 2/5.
- Sensitivity: with wood fibre λ 0.043 the plan wall is 0.19, not 0.18, and the penalty shrinks to ≈ £5.50.
- Option B (25mm XPS) is estimated at about +£1/yr more than option A.
- **Attack:** Is 0.26 for the NFS base wall panel a declared U-value including the splines, and is 0.18 with wood fibre right? Are the HDD, SCOP and the opaque-area assumptions sound? Would a heating-demand-dominant case (occupied at 18–20°C) change the conclusion?

### 3.2 Summer overheating

- Claim: with ventilated rainscreen cladding the SIP never sees direct sun, so the wall is a minor summer gain. Estimated peak wall gain 100 W (U 0.26) against 70 W (U 0.18): ~30 W difference, assuming 28°C outside, cavity air ~8K above ambient, 24°C inside. West glazing and the dark EPDM roof (60–70°C surface, ~100+ W at U 0.15) dominate.
- Claim: wood fibre's decrement delay is weak here, because it sits **outside** the EPS core and so is thermally decoupled from the room, and the vented cavity removes heat first. The plan's decrement-delay argument (MASTER_PLAN §7.1) is therefore overstated.
- **Attack:** Is the cavity temperature rise realistic for a 25mm cavity with dark or light plank colour? Does the cavity vent effectively with the inlet and outlet as detailed? Does the decrement-delay argument really fail for an EPS-core SIP? Is 30 W negligible in a 31 m³ room?

### 3.3 Fixing the battens and cladding to a SIP (the most important section)

- Cladding weight: Hardie VL 11mm ≈ 13.6 kg/m² (James Hardie install guide figure, from search summaries; **not checked against the primary PDF**), battens ≈ 1.7 kg/m², wood fibre ≈ 7.5 kg/m² (the last drops out if removed). Total ≈ 23 kg/m² (~0.23 kPa), ~950 kg over ~41.5 m². About 21 kg per batten line, ~35–80 N per screw.
- Plan fixing: ~250 × 150mm A4 EWI screws through batten and wood fibre, **alternating 60° downward and 90° horizontal** (truss-screw method), ~6 per batten (about one per 400mm), plus the South/East/North battens screwed through the XPS into the ring beam at the bottom. No pitch is stated in the plan; ~250 is the cost-sheet count. Only the 11mm OSB skin is available for anchorage in the field of the wall (insulated splines; EPS holds almost nothing).
- Wind suction estimate (my rough BS EN 1991-1-4 reading, ±30%): ~1.2–1.8 kPa ULS suction, higher at corners. That is ~200–300 N per screw in the field and 400 N+ near corners at a 400 × 400mm tributary area. The assumed withdrawal capacity of a 6mm screw held by 11mm OSB: ~250–350 N design (assumed from general OSB withdrawal values, no test or NFS data). Margin thin or negative, **confidence 2/5**.
- Hardie plank screw: 4.2 × 40mm through an 11mm plank (thinner at the VL tongue) into a **25mm** batten: ~4mm+ of tip protrudes through the batten into the Tyvek. About 600 fixings (one per batten per plank, ~41.5 m² ÷ (0.4m × ~0.18m cover)). I have not verified Hardie's required batten width, centres, screw length or embedment for VL.
- Without wood fibre, the screw's 60mm of soft layer disappears, so shorter screws (still into 11mm OSB) are possible; the OSB-only anchorage problem stays.
- Mitigations proposed: NFS written withdrawal/lateral values; pull-out test on an NFS offcut (target ≥1 kN failure per screw, ≥3× demand); halve the pitch (~200mm field, ~150mm within ~600mm of corners, ~500 screws); confirm the Hardie screw length; add batten sealing tape.
- An email to NFS has been drafted asking for skin grade/thickness, per-screw capacity, spline type, recommended fixing, and an offcut. The owner will not fix battens or bulk-order screws until NFS answers.
- **Attack:** Is the wind load estimate sound for Cowes (terrain category, altitude, cavity pressures, internal pressure)? Is the OSB-only withdrawal capacity assumption fair, and does skin-to-EPS delamination or screw pull-through govern instead? Is 400mm batten pitch right for VL planks and wind? Do the 60° screws actually help in withdrawal under suction? Is a ~200mm pitch enough, and is there a better detail (e.g. counter-battens to timber, through-fixings to the top and bottom plates, a different screw type)? Is the Hardie screw length genuinely a problem?

### 3.4 Plinth (option A) and membrane

- Rationale: with no wood fibre the planks sit 36mm out, so a 60mm XPS skirt behind the planks would stick out past them. Stopping the planks at +175mm and treating the XPS as a visible plinth avoids pushing the planks out again. The plinth stays inside the old 96mm envelope.
- Membrane: strip the NFS temporary wrap; fit the cap flashing; lap permanent Tyvek over the upstand; no membrane below the flashing. Alternatively keep the NFS wrap as the permanent membrane only if NFS confirms a permanent-grade, UV-rated, vapour-open facade product (not yet asked).
- Rodents: render does not stop rats or mice, since they gnaw through render and XPS. The existing 6mm welded mesh does the work; a fibre cement board over the mesh is preferred to render (dry trade, UV-proof, not gnawed).
- **Attack:** Does the flashing and membrane order shed water correctly, and where does the water in the cavity go? Is a cavity inlet at +175mm adequate for ventilation and drainage, and does the sloped flashing block it? Is the XPS-over-OSB band (the lower 175mm) a moisture trap that cannot dry outwards? Is the 24–34mm plinth step acceptable (water running off the cap, boundary, appearance)? Does the board-over-mesh actually stop rodents at the edges and the base, and is the beam underside still an entry route? Is keeping 60mm XPS (versus option B) the right call?

## 4. Other consequences not yet resolved

- Acoustic: the Rw ≈ 40 dB estimate (confidence 2/5) falls by a guessed 1–3 dB with the wood fibre gone.
- Spline thermal bridging: the plan credits the wood fibre with breaking the insulated-spline bridges every 1200mm. Without it the 0.26 figure carries them (confidence 3/5).
- dMVHR: Zehnder needs a 275–600mm wall; the plan's 236mm wall needs a 60mm internal build-out to reach 296mm. With no wood fibre the wall is 176mm, so a 120mm build-out would be needed, or a re-think. Not yet checked.
- AC core and service core holes, window/door reveal depth, flashings and cills (IOW Glass windows already ordered), and the batten noggins around the dMVHR pipe all change.
- Roof overhang: the SIP roof cantilevers 120mm past the SIP face, which would clear the cladding by 84mm instead of 24mm. The fascia/vent gap logic (§2.6) would need a re-check.
- The plan's "Passivhaus-style" U ≤ 0.15 W/m²K target is already missed at 0.18; at 0.26 it is 73% over.

## 5. What I have not verified

- The Hardie VL weight, the screw size and the batten and wind-load tables (the primary install guide PDF could not be fetched).
- Any NFS fixing guidance or test data for the OSB skin.
- The wood fibre λ and density actually specified (Steico/Gutex), and the NFS wall U-value declaration.
- The wind speed and exposure category inputs.
- Whether NFS's temporary wrap is permanent-grade.

## 6. What I want from you (the reviewer)

1. **Independent verdict:** does removing the wood fibre make sense for this build? Does option A make sense? Say yes/no/conditional and why.
2. **Break it:** list every error, wrong assumption, missing consideration or risk in sections 3 and 4. Rank by severity (build-stopping / likely failure / minor). Anything that could lead to cladding falling off, moisture damage to the SIP, rodent ingress or regulatory problems goes first.
3. **Check the numbers:** recompute the energy figures, the cladding load per screw and the wind load. Show your inputs. Mark which of my numbers you think are wrong and by how much.
4. **Check against the master plan:** list every section of `MASTER_PLAN.md` that this change would invalidate (dimensions, openings, MVHR, AC core, windows, roof, costs) and that I missed.
5. **Alternatives:** propose better options if any exist (for example a thinner insulation layer, a different fixing method, different cladding, or keeping the wood fibre at 40mm).
6. **State your confidence** (1–5) for each major finding and cite sources (standards, manufacturer data, or published tests). Separate what you verified from what you assume.
7. Do not edit any files. Report only.
