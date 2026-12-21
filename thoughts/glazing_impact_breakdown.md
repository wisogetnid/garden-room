# Glazing & Door Impact Breakdown

**Date:** Sat 10 Oct 2026 (consolidated after all same-day revisions)
**Persona:** @strategist / @architect
**Trigger:** The triple-glazed window quotes alone came to **~£10k**, which is over budget. The user switched to **double glazing** and asked for the thermal, acoustic and price impact of each opening. This document is the **current adopted specification**, and it is mirrored in `plans/MASTER_PLAN.md` §2.7, §7.1 and §7.2. Superseded options are listed in §11 for traceability only.

> **Update 10 Nov 2026:** the **North clerestory is removed** (user decision; the North wall carries the AC indoor head). Now 3 clerestories (S ×1, E ×2, 1.35m²). The figures below still assume 4; MASTER_PLAN §2.7 and §7.2 carry the current numbers.

---

## 0. Adopted Specification (Summary)

| Opening | Qty / size | Frame | Glass | Uw (whole unit) | Rw (fitted, assumed) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fixed clerestories** (N ×1, S ×1, E ×2) | 4 × 300 × 1500mm (1.80m²) | **uPVC**, white, BS EN 12608 Class A, glazed directly into the frame (no dummy sash) | **D-AC:** 6mm toughened / 16mm argon, warm edge / 8.8mm acoustic-PVB laminated Low-E | ~1.5 W/m²K | ~38 dB |
| **West fixed windows** | 2 × 1000 × 1000mm (2.00m²) | **uPVC**, white or heat-reflective foil (no dark standard foil on the West) | **D-AC** (as above) | ~1.3 W/m²K | ~38 dB |
| **West entrance door** | 1 × **single leaf, 900mm**; opening ~1000 × 2080mm (2.08m²); ~800mm clear | **Thermally broken marine aluminium** (Qualicoat Seaside), 316 / BS EN 1670 Grade 5 hardware, 3D-adjustable hinges | **Half-glazed:** upper vision panel ~0.65m², **D-STD** 4mm toughened / 16mm argon / 4mm toughened Low-E; lower insulated aluminium infill panel (≥28mm) | ~1.3 W/m²K | ~32 dB (~34 with optional drop seal) |

**No side panel.** The SIP door opening is cut to the single-leaf doorset (~1000mm). The West façade uses an even rhythm: door (right / South end, seen from outside) and two windows, all ~1000mm, separated by four equal 481mm piers. The inner piers land over ground screws P07 / P11 (see MASTER_PLAN §2.7). The door mid-rail sits at ~1080mm FFL, level with the window sills. The door is made to order to suit the ~1000mm SIP opening after the SIP drawings are confirmed (decision 25 Oct 2026).

**Supplier check (25 Oct 2026):** the IOW Glass estimate (4/18Ar/6.8 acoustic lam, REHAU TOTAL70, Smart Systems door) is assessed against this spec in **§12**. The Master Plan now uses ~1.5 W/m²K for every unit (HTC 25.24 W/K, ~£63.60/yr); §0–§11 keep the earlier figures for traceability.

**Whole building:** glazed and door area **5.88m²**, area-weighted Uw **~1.36 W/m²K**, glazing heat loss **8.00 W/K**, HTC **24.54 W/K** (after the 2026-10-11 taller-wall revision), **~£62/yr** heating. Cost ballpark **≈ £2.8–5.5k supply only** (§9).

---

## 1. What Drives the Decision

| Driver | Finding | Consequence |
| :--- | :--- | :--- |
| **Regulation** | The building is exempt from the Building Regulations (Schedule 2, Class VI; confirmed by IoW Building Control, MASTER_PLAN §1.0). Part L sets **no** U-value limit for these windows. | Double glazing is not a compliance problem. The thermal spec is a running-cost and comfort choice only. |
| **Heating cost per W/K** | `24h × 1500 HDD ÷ 1000 ÷ SCOP 3.5 × £0.245/kWh` = **£2.52 per W/K per year**. | Each extra W/K of heat loss through glazing costs about £2.50/yr. Thermal savings cannot repay a glazing upgrade costing hundreds of pounds. |
| **Neighbour exposure** | Neighbours are on the **North, South and East** boundaries (1m wall clearance). The **West** façade faces the user's own house. | Acoustic money goes first to the N/S/E openings. |
| **Fence line** | The clerestory head is at 1997mm FFL ≈ **+2037mm absolute** and the sill at ≈ +1737mm, against **1.8m** boundary fences. | The clerestories sit almost entirely **above the fence**, with a direct line of sight to the neighbours' gardens. They are small but the most exposed openings. |
| **Wall acoustic baseline** | 125mm EPS SIP, 15mm Fermacell glued direct, 60mm wood fibre, ventilated cavity, 11mm Hardie VL. Estimated **Rw ≈ 40 dB**, sensitivity case 45 dB. *(Confidence 2/5. EPS-core SIPs have a poor mass-spring-mass resonance and there is no lab test for this build-up.)* | A window is "good enough" once it passes **only a small share of the façade's sound energy**. Going beyond the wall's own Rw gains almost nothing. |
| **Noise source** | Table saw / planer-thicknesser: **~95–105 dB(A) at 1m**, with mostly mid- and high-frequency energy. | Acoustic laminated glass (PVB damping) targets exactly this band. Low-frequency motor hum is a matter for mass and vibration isolation. |

---

## 2. Glass Build-Up Catalogue

| Code | Build-up (outer / cavity / inner) | Centre-pane Ug | Glass Rw (Rw+Ctr) | Glass weight | Assumed price vs. D-STD | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **D-STD** | 4mm toughened / 16mm 90% argon, warm edge / 4mm toughened Low-E | ~1.1 W/m²K | ~30–31 dB (~26) | ~20 kg/m² | baseline | **Adopted: door vision panel** |
| D-ASYM | 6mm toughened / 16mm argon / 4mm Low-E | ~1.1 W/m²K | ~33–35 dB (~30) | ~25 kg/m² | +£15–30/m² | Not used |
| **D-AC** | 6mm toughened / 16mm argon / **8.8mm acoustic-PVB laminated** Low-E (e.g., Pilkington Optiphon™, Saint-Gobain Stadip Silence®) | ~1.1 W/m²K | **~39–41 dB** (~35) | ~37 kg/m² | **+£60–120/m²** | **Adopted: all six fixed lights** |
| T-AC | 6T / 16 / 4 / 16 / 8.8 acoustic laminated (triple) | ~0.6 W/m²K | ~40–42 dB (~36) | ~47 kg/m² | +£150–250/m² | Withdrawn on cost |

**Key finding:** with the same acoustic laminated inner pane, **D-AC double performs within ~1–2 dB of the T-AC triple**. The acoustic benefit comes from the laminated pane and the asymmetric pane thicknesses, not from a third pane. The laminated inner pane also holds the glass together if it is hit (kickback, long boards), which suits the workbench windows.

---

## 3. Thermal Impact by Opening

uPVC frames have a lower Uf (~1.2–1.3) than thermally broken aluminium (~2.0–2.4). This matters most on the 300mm clerestories, where the frame is ~45–50% of the unit area.

| Opening | Area | Uw adopted | Heat loss | Running cost | Old triple-alu spec (realistic Uw) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 4 × uPVC clerestory | 1.80m² | ~1.5 W/m²K | 2.70 W/K | £6.80/yr | ~1.4 → 2.52 W/K |
| 2 × uPVC West fixed | 2.00m² | ~1.3 W/m²K | 2.60 W/K | £6.55/yr | ~0.95 → 1.90 W/K |
| 1 × alu half-glazed door, 900mm leaf | 2.08m² | ~1.3 W/m²K | 2.70 W/K | £6.80/yr | 1400 × 2078 1.5-door, ~1.15 → 3.35 W/K |
| Extra solid wall from the narrower door opening | 0.83m² | 0.18 W/m²K | 0.15 W/K | £0.38/yr | – |
| **Total** | | **~1.36 W/m²K** (openings) | **8.15 W/K** | **≈ £20.50/yr** | **7.77 W/K** |

**Reading:** the adopted double-glazed set comes within **~0.4 W/K (≈ £1/yr)** of the original triple-glazed aluminium spec. The penalty from dropping the third pane is recovered by the uPVC frames, the single-leaf door and the half-glazed leaf. *Confidence 3/5. Ask suppliers for the declared Uw per unit size.*

**Condensation check:** at 0°C outside and 14°C inside, the double-glazed centre pane sits at ~12°C. A frame edge with **fRsi ≥ 0.70** sits at ≥ 9.8°C, or ~8.9°C at −3°C outside. Dew point at 14°C is **6.2°C at 60% RH** and **8.6°C at 70% RH**. **Pass**, provided the humidistat-controlled dehumidifier (MASTER_PLAN §4) keeps RH ≤ 60%. uPVC frames typically reach fRsi ≥ 0.75. Make fRsi ≥ 0.70 and a warm-edge spacer mandatory.

---

## 4. Acoustic Impact by Façade (Composite Sound Reduction)

Composite R = −10·log₁₀( Σ Sᵢ·10^(−Rᵢ/10) ÷ S_total ). Fitted window Rw is taken as **glass Rw − 2 dB**. The door Rw is seal-limited. **"Share"** is that element's share of the sound energy getting through the façade.

### 4.1 Neighbour Façades (Clerestories)

| Façade | Option | Façade R (wall 40 dB) | Window share | Façade R (wall 45 dB) | Window share |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **East** (2 clerestories, 0.9m² of 10.67m²) | D-STD | 37.5 dB | 48% | 39.5 dB | 74% |
| | **D-AC (adopted)** | **39.8 dB** | **13%** | **43.7 dB** | **32%** |
| | T-AC (withdrawn) | 40.0 dB | 8% | 44.3 dB | 23% |
| **North / South** (1 clerestory, 0.45m² of 7.48m²) | D-STD | 38.1 dB | 39% | 40.5 dB | 67% |
| | **D-AC (adopted)** | **39.8 dB** | **9%** | **44.1 dB** | **24%** |
| | T-AC (withdrawn) | 40.0 dB | 6% | 44.5 dB | 17% |

### 4.2 West Façade (Own House; 2.0m² Windows + 2.08m² Door of 10.95m²)

| Option | Façade R (wall 40) | Share wall / windows / door |
| :--- | :--- | :--- |
| D-STD windows + door Rw 32 | 34.4 dB | 17 / 50 / 33% |
| D-AC windows + door Rw 30 (poorly adjusted seals) | 35.5 dB | 22 / 10 / 67% |
| **D-AC windows + single-leaf door Rw 32 (adopted)** | **36.7 dB** | 30 / 14 / 57% |
| D-AC windows + door Rw 34 (optional drop seal) | 37.8 dB | 38 / 17 / 45% |

**Readings:**
1. On every neighbour façade, **D-AC is within 0.2–0.6 dB of the triple spec**, which is inaudible.
2. With D-STD the clerestories would pass **40–75%** of the neighbour-façade sound energy and become the weak link above the fence. That is why they keep the acoustic laminate.
3. On the West façade **the door dominates**. Its seals and their adjustment are worth more than any glass upgrade, so the door glass is plain D-STD. The single leaf has no meeting stile, which removes the worst leak path of the old 1.5 door.
4. Operational rule: **the door stays shut while machines run.**

**Rough meaning:** a façade at ~40 dB brings a ~100 dB(A) planer down to the **low 60s dB(A) just outside the wall**, falling further with distance and behind the fences. *Very rough; confidence 2/5.*

---

## 5. Per-Opening Decision Table

| Opening | Neighbour exposure | Adopted | Acoustic effect vs D-STD | Thermal effect | Assumed price Δ vs D-STD glass |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **N clerestory** | **High.** Above fence, ~1m from boundary | uPVC + D-AC | **+1.7 dB** façade (window share 39% → 9%) | 0 (same Ug) | +£45–90 |
| **S clerestory** | **High.** As North | uPVC + D-AC | **+1.7 dB** | 0 | +£45–90 |
| **E clerestories ×2** | **High.** As North; shares the façade with the dMVHR terminal | uPVC + D-AC | **+2.3 dB** (48% → 13%) | 0 | +£90–180 |
| **West fixed ×2** | Low–Medium. Face own house | uPVC + D-AC | +2.3 dB West façade | 0 | +£130–260 |
| **West door** | Low–Medium. Own house side, but the largest opening | Alu single leaf 900mm, half-glazed D-STD | Seal-limited; acoustic glass would add ≤1 dB, so it is not used | Half-glazed: −0.6 W/K vs fully glazed | baseline |

---

## 6. Door: Single Leaf, 900mm, Half-Glazed (No Side Panel)

### 6.1 Leaf Width

The **leaf** is the opening part; the **frame** (doorset) is the fixed outer part.

| Category | Typical leaf | Doorset (outer frame) | Clear opening | Source / confidence |
| :--- | :--- | :--- | :--- | :--- |
| Off-the-shelf composite / uPVC doorsets | 736–816mm | 840 / 920mm | ~680–760mm | Wickes Door-Stop range (4/5) |
| Made-to-order composite / uPVC | up to ~1000mm | ~1100mm | ~900mm | Composite max ~1000 × 2300mm (3/5) |
| Made-to-order aluminium | up to ~1200mm | ~1300mm | ~1100mm | e.g., AZ-45 single leaf max 1200 × 2360mm (3/5) |
| **Adopted** | **900mm, aluminium** | **~1000mm** | **~800mm** | User confirmed the machinery fits |

**Why 900mm:** a narrower leaf changes less across its width for the same frame movement, and it sags less on its hinges. This suits a building on a ground-screw foundation that may see small movement. Aluminium leaves are routinely made at 900mm, well inside every system's limits.

### 6.2 Glazing Ratio and Thermal / Solar Impact (900mm leaf, 2.08m²)

| Leaf option | Glass area | Ud | Heat loss | Running cost | Peak summer solar gain (West, ~550 W/m², g ≈ 0.6) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Fully glazed | ~1.35m² | ~1.6 | 3.32 W/K | £8.38/yr | ~445W |
| **Half-glazed (adopted)** | **~0.65m²** | **~1.3** | **2.70 W/K** | **£6.81/yr** | **~215W** |
| Solid insulated | 0 | ~1.0 | 2.08 W/K | £5.24/yr | ~0W |

**Reading:** the options differ by only ~£3/yr on heating, so the choice comes down to **summer overheating and daylight**. The half-glazed leaf cuts peak door solar gain by ~230W, which matters in a 31m³ room that already has machine heat. It still keeps a vision panel at standing eye height (mid-rail ~1080mm FFL, level with the window sills).

### 6.3 Movement-Tolerant Installation (Small Foundation Movement)

The aluminium frame is stiff and springs back. It does not absorb movement: it rides with the opening or, if fixed rigidly, gets loaded until the leaf binds, the gaskets lose compression or the mitred corner cleats open. Rigid tilting of the whole SIP wall is largely harmless, because frame and leaf tilt together. The damaging case is the opening going **out of square**.

| Measure | Specification | What it absorbs |
| :--- | :--- | :--- |
| Installation gaps | ~10mm at each jamb, **~15mm at the head**; sill fully bedded and packed on the continuous SIP sole plate | ~10mm before the frame is loaded |
| Fixings | Jamb fixings only (3 per jamb, packer behind each); **no rigid fixing through the head** (sliding or slotted restraint or head clip) | Head of the opening can move freely |
| Seals across the gap | Pre-compressed expanding foam tape (e.g., illbruck TP600); internal Pro Clima Contega SL / Tescon Profil with a **~10mm movement fold at the head**; no gun-foam-only seals | Weather and airtightness kept while moving |
| Hardware | **3D-adjustable hinges** (±2–3mm) and **adjustable lock keeps** | ~2–3mm of out-of-square, by adjustment alone |
| Monitoring | Record the opening diagonals and sill level at install; re-measure after the first winter and summer | Change ≤3mm: adjust hinges and keeps. >3mm or recurring: check ring-beam levels at the screw heads |

---

## 7. uPVC Durability in Cowes (Coastal Solent)

| Factor | Effect at Cowes | Mitigation in the spec |
| :--- | :--- | :--- |
| **Salt spray on the profile** | uPVC is non-metallic and does not react with salt. Aluminium, by contrast, depends on its powder coat staying intact. | Wash down 2× a year. |
| **Hidden steel reinforcement** | Galvanised steel in the chambers can corrode where drainage slots or cut ends are exposed. Fixed lights carry little reinforcement. | Galvanised (not bare) reinforcement; drainage slots that don't expose the steel. |
| **Hardware** | Not applicable: the fixed lights have no hardware. (The aluminium door has 316 / Grade 5 hardware.) | – |
| **UV and heat** | South- and west-facing frames degrade fastest. **Dark foils on the West** reach 60–70°C, which risks bowing and foil lift. White profiles chalk slightly but stay stable. | White, or a heat-reflective foil (e.g., Renolit Exofol with solar-reflective technology), on the West. Profiles to **BS EN 12608 Class A** (Rehau / VEKA / Deceuninck / Kömmerling class). |
| **Thermal expansion** | uPVC expands ~3× more than aluminium: a 1500mm clerestory moves ~4mm over a 40°C swing. | 10–12mm perimeter gap with expanding foam tape; fix to the profile maker's expansion guidance. |
| **Gaskets** | They harden and shrink after ~15–20 years. | **Replaceable** (not co-extruded) gaskets. |
| **Lifespan** | Good-quality uPVC: **~20–35 years**. Marine-coated aluminium: **~40+ years**. | uPVC for the six fixed lights; **aluminium for the door** (leaf width, hardware load, security). |

---

## 8. Upgrade Paths and Open Items

* **Secondary glazing (if a neighbour complains):** DIY 6mm acrylic or polycarbonate inside the 236mm reveal with a ~100mm gap adds **~8–12 dB** per clerestory, for £30–60 each.
* **Optional automatic drop seal on the door:** ~+1 dB on the West façade (door Rw 32 → 34), £80–150.
* **Door width (resolved 25 Oct 2026):** the SIP opening stays ~1000mm and the bespoke doorset is made to it. Before the SIP order, only confirm the door system gives ~800mm clear in that opening; if it can't, widen the opening and spread the difference equally across the four 481mm piers.
* **[OPEN] CAD drawings** still show the 1400mm door. Update them before the SIP order.
* **[OPEN] Zehnder Dn,e,w:** still needed to rank the dMVHR terminal against the East clerestories (MASTER_PLAN §4.2.1).

---

## 9. Cost Ballpark: Adopted Setup

**Supply only, DIY install** (per WORKPLAN Week 7). Confidence **2/5**: web benchmarks, not quotes. Validate with itemised quotes.

| Item | Basis | Ballpark |
| :--- | :--- | :--- |
| uPVC fixed clerestory 300 × 1500, standard double, white | Small bespoke unit, minimum-charge driven; fixed 1200 × 1200 supply-only benchmark £200–300 | £120–200 each |
| + D-AC acoustic lam upgrade per clerestory | 8.8mm acoustic lam pane £90–180/m², min 0.5m² charge per pane | +£45–90 each |
| **4 × clerestories** | | **£660–1,160** |
| uPVC fixed West 1000 × 1000, standard double | Supply-only benchmark | £180–280 each |
| + D-AC acoustic lam upgrade (~0.72m² glass) | as above | +£65–130 each |
| + heat-reflective foil (if not white) | ~15–25% uplift | +£30–60 each |
| **2 × West windows** | | **£490–940** |
| **Aluminium door**, single 900mm leaf, half-glazed D-STD, insulated lower panel, marine coating, 316 / Grade 5 hardware, 3D hinges (**no side panel**) | Supply-only alu singles from ~£920 (900mm) up to £3.3–4.0k (premium ranges) | **£1,200–2,500** |
| Optional automatic drop seal | Surface-mounted | £80–150 |
| Install sundries | Expanding foam tapes, Contega / Tescon Profil, packers, frame fixings for 7 openings | £250–450 |
| Delivery to the Isle of Wight | Bespoke delivery ~£70 mainland plus Solent premium | £100–300 |
| **Total, supply only** | | **≈ £2,800–5,500** (central ~£3,800) |
| *If fitted by an installer* | ~£80–150 per window, £200–400 for the door | *+£700–1,300* |

**Compared with the triple quote:** ~£10k for the windows alone (door extra) → **~£3–5.5k for windows and door**. Most of the saving comes from the uPVC frames and supply-only purchase, not from dropping the third pane.

**Sources:** [less.co.uk window costs](https://less.co.uk/home-improvements/windows/cost); [Just Value Doors stocked/bespoke windows](https://www.justvaluedoors.co.uk/stocked-windows); [trade2base window installation costs](https://www.trade2base.com/blog/window-installation-costs-uk); [8.8mm acoustic laminate cut to size](https://buyglass.co/?p=32202); [Saint-Gobain Stadip Silence](https://www.saint-gobain-glass.co.uk/stadipr-silence); [900mm aluminium single door](https://homebuilddoors.co.uk/products/900mm-white-heritage-aluminium-single-door); [Doors Direct 2U aluminium door pricing](https://doorsdirect2u.co.uk/?p=174441); [Self Build entrance door costs](https://www.self-build.co.uk/how-to-cost-an-entrance-door); [AZ-45 single-leaf door](https://www.bimobject.com/en-au/morad/product/az-45-single-leaf-door); [Wickes composite doorsets](https://www.wickes.co.uk/Door-Stop-2-Panel-1-Square-Anthracite-Grey-Left-Hand-GRP-Composite-Door---920-x-2100mm/p/311418); [REHAU coastal guidance](https://sadecor.co.za/interior-design-blog/hardware-decorative/doors/rehau-coastal-weather-is-a-test-for-windows-and-doors).

---

## 10. Self-Verification (AGENTS.md §4; `/tests` retired, run by hand)

* **Red Line:** installation position and airtight tapes are unchanged; a movement fold is added at the door head, and the narrower door opening adds solid insulated wall. **Pass.**
* **Weather-Tight:** same install week (Week 7). Expanding foam tape is the primary weather seal on every frame. D-AC units (~37 kg/m²) are lighter than triple (~47 kg/m²). **Pass.**
* **Condensation:** fRsi ≥ 0.70 with RH ≤ 60% → **Pass** (§3).
* **Sequence:** no change. **Pass.**

---

## 11. Decision History (10 Oct 2026, superseded options)

1. Triple acoustic glazing (T-AC) in marine aluminium throughout → **withdrawn on cost** (~£10k for the windows).
2. D-AC double in marine aluminium for the fixed lights, with a **1400mm asymmetric 1.5 door** (D-SAFE glass and an acoustic seal package) → door superseded.
3. Single-leaf door options considered: a 1000mm leaf in a ~1100mm opening, and a single leaf plus fixed side panel filling the 1400mm opening → **side panel rejected**; opening cut to the doorset instead.
4. Acoustic glazing in the door → **dropped** (seal-limited, faces own house).
5. Fully glazed leaf → **half-glazed** (summer solar gain).
6. 1000mm leaf → **900mm leaf** (movement tolerance; machinery access confirmed by user).
7. Aluminium fixed lights → **uPVC fixed lights** (cost, salt immunity, lower Uf).

---

## 12. IOW Glass Estimate: Thermal & Acoustic Recalculation (25 Oct 2026)

**Source:** `comms/quotes/iow-glass_windows-door.txt` (estimate, valid 14 days). **£3,450 + VAT (£4,140 inc)**, supply and delivery only. That is within the §9 ballpark (central ~£3,800). Fitting team optional at £750 + VAT/day.
**Persona:** @strategist. **Status:** MASTER_PLAN §2.7 / §7 now use **~1.5 W/m²K for every unit** (scenario B below, 26 Oct 2026) and describe the glass generically (acoustic laminated inner pane, glass Rw ≥ 39 dB). The quote itself is not yet accepted.

### 12.1 Quoted vs Adopted Specification

| Item | Adopted (§0) | IOW Glass estimate | Delta |
| :--- | :--- | :--- | :--- |
| Fixed-light frame | uPVC, BS EN 12608 Class A, galvanised reinforcement, replaceable gaskets, direct-glazed | **REHAU TOTAL70**, white/white, Class A, galvanised reinforcement, direct-glazed; gasket arrangement "to be confirmed" | Match (confirm replaceable gaskets). TOTAL70 takes glass up to 44mm. |
| Fixed-light glass | 6T / 16 Ar / **8.8** acoustic lam Low-E, 30.8mm, ~36 kg/m² | **4 Low-E / 18 (Ar "to be confirmed") / 6.8 acoustic lam**, black warm edge, 28.8mm, ~25 kg/m² | Thinner, lighter unit; argon not yet committed |
| Glass acoustic rating | Rw ≥ 39 dB (assumed 39–41), Rw+Ctr ~35 | **Rw (C;Ctr) = 39 (−2;−6) → Rw+C 37, Rw+Ctr 33** (supplier figure, no test report) | Meets the ≥ 39 floor, at its bottom; ~2 dB lower at low frequency |
| Fixed-light Uw | Clerestory ~1.5, West ~1.3 | "~1.5 or better" for all six | West units possibly +0.2 |
| Door | Thermally broken marine alu, 900mm leaf, half-glazed 4T/16Ar/4T, Ud ~1.3 | **Smart Systems** thermally broken alu, half-glazed over insulated panel, low threshold; Ud "~1.5 or better"; leaf width, glass and hardware not yet stated | +0.2 W/m²K; coastal coating spec and 316 hardware not named |
| Solar control | None (external blinds) | None | Match |

### 12.2 Thermal Recalculation

Uw per unit to BS EN ISO 10077-1: `Uw = (Ag·Ug + Af·Uf + lg·ψ) ÷ Aw`. Assumes ~65mm visible frame per side, Uf 1.3 (sensitivity 1.4), ψ 0.045 W/mK (black warm-edge spacer in uPVC). Ug: 1.1 with argon + soft-coat Low-E (ε ≤ 0.03), **1.4 if air-filled**. *Confidence 3/5: REHAU publishes no fixed-frame Uf; get the declared Uw per unit size.*

| Glass fill | Clerestory 1500 × 300 (52% glass) | West 1000 × 1000 (76% glass) |
| :--- | :--- | :--- |
| **Argon, Ug 1.1** | **1.50** (1.55 at Uf 1.4) | **1.31** (1.33) |
| Argon, Ug 1.0 (e.g., Planitherm One class) | 1.45 | 1.23 |
| **Air, Ug 1.4** | **1.66** (1.71) | **1.53** (1.56) |

So the quote's "~1.5" matches the clerestory calculation with argon. For the West units it's a blanket figure: with argon they should come out ~1.3. Without argon they don't, which is why argon has to go in the formal spec.

Whole-building effect (base: MASTER_PLAN §7.2, glazing 8.00 W/K, HTC 24.42 W/K, 1,500 HDD, SCOP 3.5, £0.245/kWh):

| Scenario | Clere / West / Door Uw | Glazing loss | Δ | HTC | Thermal demand | Heating cost | Δ cost |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Current plan | 1.5 / 1.3 / 1.3 | 8.00 W/K | – | 24.42 W/K | 879 kWh | £61.55/yr | – |
| **A. Quote, argon confirmed (calculated)** | 1.5 / 1.3 / 1.5 | **8.42 W/K** | **+0.42** | **24.84 W/K** | 894 kWh | **£62.60/yr** | **+£1.05** |
| B. Quote as written (all ~1.5) | 1.5 / 1.5 / 1.5 | 8.82 W/K | +0.82 | 25.24 W/K | 909 kWh | £63.60/yr | +£2.05 |
| C. Air-filled, door 1.5 | 1.66 / 1.53 / 1.5 | 9.17 W/K | +1.17 | 25.59 W/K | 921 kWh | £64.48/yr | +£2.95 |
| D. Air-filled, door 1.6 (worst) | 1.66 / 1.53 / 1.6 | 9.38 W/K | +1.38 | 25.80 W/K | 929 kWh | £65.01/yr | +£3.45 |

**Reading:** at worst ~£3.50/yr more heating and **~+25W** on the 1.1–1.4kW peak load (1.38 W/K × ~17K). Area-weighted opening Uw moves from 1.36 to 1.43 (A) or 1.50 (B). The heat pump sizing doesn't change.

**Condensation (§3):** Ug unchanged with argon and the same warm-edge spacer, so the check still passes at RH ≤ 60%. Air fill lowers the centre-pane surface temperature by ~1°C (~11°C at 0°C outside), still above the 8.6°C dew point at 70% RH. Frame fRsi ≥ 0.70 still has to be declared.

### 12.3 Acoustic Recalculation

Same method as §4: fitted Rw = glass Rw − 2 → **37 dB** (was 38). Wall Rw 40 dB (sensitivity 45 dB). Door stays seal-limited at Rw 32.

| Façade | Wall 40: adopted → quote | Window share | Wall 45: adopted → quote | Window share |
| :--- | :--- | :--- | :--- | :--- |
| **East** (2 clerestories) | 39.8 → **39.65 dB** (−0.15) | 13% → 16% | 43.7 → **43.4 dB** (−0.35) | 32% → 37% |
| **North / South** (1 clerestory) | 39.85 → **39.75 dB** (−0.1) | 9% → 11% | 44.1 → **43.8 dB** (−0.25) | 24% → 29% |
| **West** (2 windows + door Rw 32) | 36.75 → **36.6 dB** (−0.15) | wall / windows / door 29 / 17 / 55% | – | – |
| West, door seals poorly adjusted (Rw 30) | 35.4 dB | 22 / 13 / 66% | – | – |
| West, optional drop seal (Rw 34) | 37.6 dB | 36 / 21 / 43% | – | – |

**Readings:**
1. **Saw / planer noise (mid-high frequency, Rw / Rw+C is the right metric): −0.1 to −0.35 dB** at the neighbour façades. Inaudible (about 1 dB is the smallest change people notice; 3 dB is clearly noticeable). The clerestories remain a minority path; the wall still dominates.
2. **Low-frequency noise (dust extractor and motor hum; Rw+Ctr):** glass Rw+Ctr 33 vs ~35. The lighter unit (25 vs 36 kg/m²) moves the mass-air-mass resonance from ~160 Hz to ~180 Hz. At the façade this is still only ~−0.3 dB, because the EPS SIP wall is weak at low frequency too. Low-frequency hum is handled by machine isolation (§3.2) and keeping the extractor away from the N/S/E walls, not by glass.
3. **West:** the door is still the dominant path (55%). Ask for the Smart Systems door's tested Rw or its seal arrangement, and keep the drop-seal option open. The low threshold is the weakest seal line.
4. **The Rw 39 (−2;−6) is a supplier figure for this build-up, with no test report.** A 4/16/6 acoustic unit is commonly listed at the same 39 (−2;−6), so the figure is plausible. Ask for the glass maker's datasheet (Pilkington Optiphon / Saint-Gobain Stadip Silence) for 4/18/6.8.
5. **Secondary glazing upgrade path (§8) unchanged**: +8–12 dB per clerestory if a neighbour complains.

**Side effect (handling):** a West 1000 × 1000 unit's glass drops from ~27kg to ~19kg, so DIY glazing is easier (WORKPLAN Week 7).

### 12.4 Verdict & What to Pin Down in the Formal Quote

**Verdict:** accept the glass and frame spec in principle. Thermally it costs ≤ £3.50/yr and acoustically ≤ 0.35 dB, both negligible against the §9 saving and well inside the "Rw ≥ 39" requirement in MASTER_PLAN §2.7. To stop scenario C/D happening, these go in the formal quote:

1. **Argon fill (≥ 90%) committed**, not "to be confirmed", plus **soft-coat Low-E** (ε ≤ 0.03; declared Ug ≤ 1.1).
2. **Declared Uw per unit size** (1500 × 300 and 1000 × 1000) and the door's whole-unit Ud; **frame fRsi ≥ 0.70**.
3. **Glass datasheet / test report** for the 4/18/6.8 Rw 39 (−2;−6).
4. **Replaceable (not co-extruded) gaskets** confirmed (§7).
5. **Door:** system name (e.g., Alitherm range), frame made to the ~1000mm SIP opening after the SIP drawings are confirmed; **before the SIP order, only confirm the system gives ~800mm clear in that opening** (§8), vision-panel glass (4T/16Ar/4T Low-E or better), **coastal finish spec** (Qualicoat Seaside or equivalent marine pretreatment), **316 / BS EN 1670 Grade 5 hardware**, 3D-adjustable hinges, multi-point lock, threshold seal detail at the +40mm FFL, and the drop-seal option price.
6. **Sizes = structural opening minus fitting gaps.** The estimate lists the windows at the nominal SIP opening sizes (1500 × 300, 1000 × 1000), which leaves no installation gap. Order the frames ~20mm smaller than the confirmed SIP openings (e.g., ~1480 × 280, ~980 × 980). On a 300mm clerestory that costs ~20mm of visible glass; the alternative is cutting the clerestory openings 20mm taller (head zone 179.7 → ~160mm, still above the ~80–90mm minimum).
7. **Cills / drainage** (excluded, priced separately): agree the detail before ordering. It is not a thermal or acoustic issue, but it affects the head-of-cladding weathering at every opening.

**If adopted:** MASTER_PLAN §2.7 (D-AC → 4/18Ar/6.8 acoustic lam, glass Rw 39 (−2;−6), Ud ~1.5), §7.1 (area-weighted ~1.43) and §7.2 (glazing 8.42 W/K, HTC 24.84 W/K, 894 kWh, ~£62.60/yr, scenario A) need updating. The WORKPLAN only changes if IOW Glass fits.

**Sources:** quote above; [REHAU TOTAL70 brochure](https://www.rehau.com/downloads/419572/rehau-total70-brochure.pdf) (glass up to 44mm); [Copeland planning doc, REHAU TOTAL70 Uw calc](https://www.copeland.gov.uk/sites/default/files/planning-applications/energy_efficient_windows_millom_u_value.pdf) (1.34 W/m²K, 4/20Ar/4 casement); [BuildHub acoustic DGU thread](https://forum.buildhub.org.uk/topic/42967-acoustic-double-glazing-units) (4/18/6.8 offer; 4/16/6 listed at 39 (−2;−6)); [Smart Systems Alitherm 400 doors (NBS)](https://source.thenbs.com/product/alitherm-400-doors/siQKUbhtnW7nGc5gEFveHF/h6QFf14DcUFFGGMkSr5tPH); [Smart Visoglide Plus (NBL)](https://www.nationalbimlibrary.com/en/smart-systems-ltd/visoglide-plus-patio-doors/?lo=en) (alu systems ~1.5–1.6 W/m²K).

---

## 13. Joedan Proposal vs IOW Glass (17 Nov 2026)

**Source:** `comms/quotes/joedan_windows-door.pdf` (design proposal 17112026, Newport IoW design centre; re-price risk after 30 days). **£4,128.47 ex VAT (£4,954.16 inc)** after a 25% discount. It includes 150mm cills; **fitting and delivery are not stated**.
**Persona:** @strategist. **Status:** comparison only; MASTER_PLAN unchanged.

### 13.1 What Was Quoted

| Item | Plan (§2.7) | IOW Glass (§12) | Joedan |
| :--- | :--- | :--- | :--- |
| Profile | uPVC, Class A, direct-glazed fixed | REHAU TOTAL70, fixed, direct-glazed | **Portofino Sculptured** 70mm uPVC, "fully reinforced (thermal)"; Class A not stated |
| Clerestories | **3** × fixed, frame 1500 × 300 in a 1510 × 310 opening | 4 × fixed 1500 × 300 (old count) | **4** (old count) × 1460 × 300 frame, from an assumed **1500 × 350** opening; drawn fixed, but the sheet is the casement template ("sash internally glazed", lock type, dog bolts) |
| West windows | 2 × **fixed** | 2 × fixed 1000 × 1000 | 2 × **top-hung opening casements**, frame 960 × 950, inline espag handles, Extreme 1 locks |
| Glass | Acoustic lam inner pane, glass Rw ≥ 39 | 4 Low-E / 18 Ar / 6.8 acoustic lam, Rw 39 (−2;−6) | **6mm SN 70/35 toughened / 18 Ar, Swisspacer V / 4mm toughened clear.** No laminate. Solar-control Low-E: LT ~70%, **g ~0.35**, Ug ~1.0 |
| Door | Alu, thermally broken, half-glazed, 900mm leaf, low threshold, 3D hinges | Alu (Smart Systems), half-glazed, low threshold | **uPVC, fully glazed, opens inwards**, frame 960 × 2028, 70mm PVCu threshold, **2D** hinges, Ultion thumbturn, hinge bolts |
| Cills | Detail open | Excluded, priced extra | **150mm cills included** on every unit |
| Fitting gaps | Frames ~10–15mm under the opening | Not stated | 40mm off the width, 50mm off the height (≈ 20mm per jamb) |

**Sizes:** Joedan worked from 1000 × 1000 / 1500 × 350 / 1000 × 2078 openings and 4 clerestories. The SIP openings are **1010 × 1010, 1510 × 310 (×3) and 1010 × 2090 above FFL** (§1.0a). The West windows and door just get slightly bigger frames. **The clerestory doesn't fit:** a 300mm frame plus a clipped-on cill won't go into a 310mm opening. By Joedan's own deduction the frame would be ~260mm, leaving ~130mm of visible glass.

### 13.2 Thermal

Same method as §12.2 (BS EN ISO 10077-1). Joedan: Ug 1.0, ψ 0.035 (Swisspacer V), Uf 1.3 fixed / 1.35 casement / 1.6 door, casement sightline ~115mm. *Confidence 3/5: no Portofino Uf found.*

| Unit | IOW Uw | Joedan Uw | Visible glass (IOW → Joedan) |
| :--- | :--- | :--- | :--- |
| Clerestory | 1.50 | 1.38 (1.43 at 260mm high) | 0.233 → 0.226m² (0.173 at 260mm; **0.086 if it has a dummy sash**) |
| West window | 1.31 | 1.26 casement (1.20 if fixed) | 0.757 → **0.526m²** casement (0.681 if fixed) |
| Door | ~1.5 | ~1.31 | ~0.65 → ~1.21m² (fully glazed) |

| Scenario | Glazing loss | HTC | Heating |
| :--- | :--- | :--- | :--- |
| Plan (all 1.5) | 8.15 W/K | 24.65 W/K | £62.10/yr |
| IOW calculated | 7.75 W/K | 24.25 W/K | £61.10/yr |
| **Joedan calculated** | **7.30 W/K** | **23.80 W/K** | **£60.00/yr** |
| Joedan worse case (1.5 / 1.4 / 1.6) | 8.15 W/K | 24.65 W/K | £62.10/yr |

**Reading:** a wash; Joedan is marginally better (better coating and spacer). The SN 70/35 coating also removes ~40% of the summer solar gain through the glass, but costs ~12% of the daylight. The fully glazed door at g 0.35 lets in about the same peak sun as the half-glazed clear door (~230W vs ~215W).

**Daylight at the workbench:** each West casement admits **~40% less daylight** than the IOW fixed unit (smaller glass × 70% vs ~80% light transmission). With the North clerestory already gone, that's the largest daylight hit in the comparison.

### 13.3 Acoustic

Joedan glass: 6/16–18/4 argon is listed at **Rw 35 (−1;−5)** (calculated, Saint-Gobain). Fitted: 33 dB fixed, ~32 dB opening casement (extra seal line). IOW: 37 fitted.

| Façade | IOW | Joedan | Δ | Window share of sound (Joedan) |
| :--- | :--- | :--- | :--- | :--- |
| **East** (2 clerestories), wall 40 / 45 | 39.65 / 43.4 dB | 38.7 / 41.5 dB | **−0.9 / −1.9** | 32% / 59% |
| **South** (1 clerestory), wall 40 / 45 | 39.75 / 43.8 dB | 39.1 / 42.2 dB | **−0.7 / −1.6** | 24% / 50% |
| **West** (own house), door Rw 32 | 36.6 dB | 35.3 dB | −1.3 | wall / windows / door 21 / 39 / 40% |
| East, low frequency (Rw+Ctr, wall ~35) | 34.5 dB | 33.7 dB | −0.8 | 32% |

**Reading:** at the neighbours, Joedan's plain double glazing makes the clerestories a main sound path (a third to over half of what gets through). That's the case MASTER_PLAN §2.7 rules out ("never downgrade to standard glass"). **−1 to −2 dB** is at the edge of audible, not dramatic. The fix is cheap: an **acoustic laminated inner pane on the three clerestories** brings Joedan back to the IOW figures. On the West, the opening casements and the uPVC door matter more than the glass, but that façade faces the house.

### 13.4 "Top-Hung Opening Casement"

A **casement** is a window with an opening sash (a frame within the frame) on hinges. **Top-hung**: the hinges run along the top, and the bottom swings **outwards** from a handle at the bottom, like an awning. The plan has the West windows **fixed** (glass straight in the frame, no sash, never opens).

| | Fixed (plan) | Top-hung opening (Joedan) |
| :--- | :--- | :--- |
| Glass / daylight | 0.68–0.76m² | **0.53m²** (sash frame ~50mm wider all round) |
| Airtightness / sound | No moving seal | Extra gasket line; ~1 dB worse; gaskets age |
| Coastal durability | No hardware | Espag gearing, hinges and keeps in salt air |
| External blinds (West) | No conflict | **Clash:** an outward-opening sash can't open with a face-fixed blind down |
| Outside | Flush | Opened sash projects at ~1.1m above the patio: hip height for anyone walking past |
| Ventilation | dMVHR only | Purge air for finishing / solvent work and summer evenings, without the interlocked makeup-air damper (§4.2) |
| Cost | Cheaper | Dearer (sash, hardware) |

**Recommendation:** keep both West windows fixed unless you want purge or summer ventilation. If you do, make **one** of them opening and check the blind type (side-guided screens clash; an awning or a blind fitted inside the reveal doesn't).

### 13.5 Verdict & Questions

**IOW Glass is closer to the spec and ~£680 ex VAT cheaper** (both quote 4 clerestories). Joedan includes the cills and may include fitting: **find out first**, because fitting is worth £900–1,350 inc VAT at IOW's day rate. The IOW estimate (14 days from ~24 Oct) has lapsed; ask for it to be re-confirmed.

**To make Joedan comparable, ask for:**
1. **3 clerestories**, sized to the **1510 × 310mm** openings; confirm direct-glazed (no dummy sash) and how the cill fits (or no cill on the clerestories).
2. **Acoustic laminated inner pane** at least on the 3 clerestories (e.g., 6.8 or 8.8mm acoustic PVB), with the declared Rw.
3. **West windows fixed** (or one opening; see §13.4).
4. Glass coating: keep SN 70/35 (less summer heat; the external blinds may become optional) or switch to clear soft-coat Low-E (more daylight, keep the blinds). User decision.
5. **Door:** confirm the clear opening is ≥ ~800mm in a 960mm frame; **low threshold** (not a stepped standard threshold) sitting on the planed sole plate at FFL; **3D-adjustable hinges** (foundation movement); inward vs outward opening (inward swings ~850mm into the workshop's SW corner; outward resists driving rain better and keeps the floor clear); half-glazed with an insulated lower panel if you want the plan's look.
6. **Fitting and delivery:** included or not; door to suit the 1010 × 2090mm opening.
7. Profile: BS EN 12608 Class A, replaceable gaskets, Uw per unit.

**Sources:** quote above; [Guardian Glass Digital Selector](https://www.guardianglass.com/content/dam/guardianindustriesholdings/technical-center/europe/architectural/digital-glass-selector/Guardian-Glass-Digital-Selector-EN.pdf) (SN 70/35: 6-16-4 Ar, LT 70%, g 0.35, Ug 1.0); [Saint-Gobain evidence of performance](https://www.saint-gobain-glass.co.uk/wp-content/uploads/techhub/16-003401-PR01%20PB%208-H01-04-EN-01.PDF) (6/16Ar/4 Rw 35 (−1;−5), calculated); [IFT Rosenheim 4/16Ar/4](https://cdn.pressglass.com/wp-content/uploads/2015/05/IFT_Rosenheim_Rw31_4-16Ar-4_en.pdf) (Rw 31 (−2;−5)).

---

## 14. IOW Glass Revised Estimate (30 Nov 2026)

**Source:** `comms/quotes/iow-glass_windows-door_2026-11-30.txt` (emails of 29 and 30 Nov) and `comms/iowglass/IOW_Glass_Tobi_Drawings_and_Hinge_Info_Rev_C.pdf` (IOWG-W-001 Rev C, 27 Nov). **£3,100 ex VAT (£3,720 inc)**, supply and delivery, "best price". The 29 Nov estimate is valid 14 days (to ~13 Dec 2026).
**Persona:** @strategist. **Status:** **accepted by the user, 30 Nov 2026, with standard glass throughout.** Also accepted as quoted: two hinges, coastal finish, door U-value (undeclared), gasket replaceability (unconfirmed). Open: survey and deposit terms; supply only vs fitting. MASTER_PLAN §2.7 / §7 updated.

### 14.1 What Changed Since §12

| Item | Plan (§2.7) | IOW 24 Oct (§12) | IOW 30 Nov |
| :--- | :--- | :--- | :--- |
| Count | 3 clerestories + 2 West + door | 4 + 2 + door | **3 + 2 + door** ✓ |
| Glass | Acoustic lam inner pane, Rw ≥ 39 | 4 / 18 Ar / 6.8 acoustic lam, Rw 39 (−2;−6) | **Standard low-e / argon / black warm edge; no laminate** ("replacing the acoustic laminated option") |
| Uw | ~1.5 | ~1.5 (blanket) | **1.42** clerestory, **1.31** West (supplier-advised, to be checked at final sizes) |
| Cills | Detail open | Excluded | **180mm white cills included.** Overall heights include the 30mm cill: frames **1500 × 270** (×3), **1000 × 970** (×2) |
| Gaskets | Replaceable | To confirm | **Co-extruded**; replaceability still to confirm |
| Door | Alu, half-glazed, 900mm leaf, low threshold, 3D hinges, marine finish, 316 hardware | Smart Systems, details open | **Smart Alitherm 400**, white, half-glazed, insulated lower panel, SFS Dynamic 3D hinges, stainless lever/lever, low threshold allowed (reviewed at survey; any change priced first). Ud and coastal finish still to confirm |
| Fitting | DIY (WORKPLAN Week 7) | Optional | Optional: 1½–2 days, **£1,350–1,800 inc** |
| Lead time | – | – | 2–3 weeks from approved order and final sizes |

**Against Joedan (§13):** £1,028 ex VAT cheaper, cills now included both sides, and IOW matches the plan on every item except the glass.

### 14.2 Thermal

Supplier Uw (1.42 / 1.31) are at or better than the §12.2 calculation (1.50 / 1.31), so glazing loss drops ~0.1 W/K below the §13 IOW figure (7.75 W/K): **~£61/yr heating, no change worth tracking.** Ug and condensation are unchanged (argon, Low-E, warm edge all still in).

**Daylight:** the clerestory frame drops from 300 to 270mm to make room for the cill, so visible glass is ~1370 × 140mm (**~0.19m² each, −18%** vs §13). The West frames lose 30mm (−~4%).

### 14.3 Acoustic: Standard Glass

Glass taken as 4 / 16 Ar / 4, **Rw 31 (−2;−5)** (IFT Rosenheim, §13 sources) → fitted 29 dB. Same method as §4.

| Façade | Acoustic lam (§12) | Standard glass (30 Nov) | Δ | Window share of sound |
| :--- | :--- | :--- | :--- | :--- |
| **East** (2 clerestories), wall 40 / 45 | 39.65 / 43.4 dB | 37.0 / 38.7 dB | **−2.6 / −4.7** | 54% / 79% |
| **South** (1 clerestory), wall 40 / 45 | 39.75 / 43.8 dB | 37.7 / 39.8 dB | **−2.1 / −4.0** | 45% / 72% |
| **West** (own house), door Rw 32 | 36.6 dB | 33.85 dB | −2.75 | wall / windows / door 15 / 56 / 29% |

**Reading:** this is the case §4.1 reading 2 and MASTER_PLAN §2.7 rule out ("never downgrade to standard glass"). The clerestories become the **main** sound path at both neighbour façades (half to four-fifths of what gets through). −2 to −5 dB is noticeable (3 dB is clearly audible). It is worse than Joedan (−0.7 to −1.9 dB, §13.3), whose 6/18/4 asymmetric unit is Rw ~35. Secondary point: a laminated inner pane stays in the frame when cracked (kickback, long boards at the West workbench); a standard inner pane drops shards inside, although the outer pane still keeps the weather out.

**East: the dMVHR terminal (user, 30 Nov).** The ComfoAir 70 shares the East façade, and its Dn,e,w is still open (MASTER_PLAN §4.2.1). If the terminal is the weak link, the glass matters less there:

| dMVHR Dn,e,w | East, wall 40: lam → standard | Δ | East, wall 45: lam → standard | Δ |
| :--- | :--- | :--- | :--- | :--- |
| 35 dB | 33.9 → 33.1 | −0.9 | 34.7 → 33.7 | −1.0 |
| 40 dB | 36.9 → 35.4 | −1.6 | 38.6 → 36.4 | −2.1 |
| 45 dB | 38.6 → 36.4 | −2.2 | 41.2 → 37.8 | −3.4 |
| 50 dB | 39.3 → 36.8 | −2.5 | 42.6 → 38.4 | −4.2 |

With a weak terminal (~35 dB) the East glass upgrade is worth only ~1 dB; the South façade (no terminal) stays at −2.1 / −4.0 dB. Zehnder's Dn,e,w decides the East.

**Middle option:** acoustic lam on the **3 clerestories only** (the neighbour façades) restores the §12 figures there; the West windows face the house and the door dominates that façade anyway, so standard glass is acceptable there acoustically (impact retention is the only loss). Cost: ask Scott; the clerestory glass is ~0.6m² in total, so the uplift should be small. Fallback: the secondary glazing upgrade path (§8, +8–12 dB per clerestory) later.

### 14.4 Door Hinges (SFS Dynamic 3D, brochure in Rev C)

* Steel / Zamak, zinc + polyester powder coat, **corrosion class 5 to EN 1670 (≥1000h)**: meets the plan's "BS EN 1670 Grade 5" for the hinges. Stainless lever/lever handle: fine, and it can be swapped later if it corrodes (user).
* Load 160kg on 2 hinges, but SFS's own guidance: doors **over 2000mm high** need a **third (centre) hinge** to compress the gasket. The frame is ~2080mm, so ask for **3 hinges**.

### 14.5 Other Checks

1. **Cill projection:** cills are cut to size (user). Cutting only shortens them, so the one check is that 180mm reaches ≥ ~30mm past the cladding face (96mm outside the SIP face) from wherever the frame sits. Confirm at survey. *Confidence 2/5: cill section not in the pack.*
2. **Clerestory fit:** 270 frame + 30 cill = 300mm in a 310–320mm as-built opening: fits, with the fitting gap still to agree (MASTER_PLAN §1.0a risk flag).
3. **Gaskets:** co-extruded; the plan asks for replaceable. Get the answer before ordering (low consequence on fixed lights; a co-ex gasket can usually be cut out and replaced with a push-in one).
4. **Payment before survey:** the formal quote and an initial payment come before the survey; changes from the survey are agreed before manufacture. Ask for the deposit amount and whether it is refundable if the survey can't confirm the door or threshold.
5. **Threshold:** IOW may propose a higher weathered threshold at survey. The plan's flush threshold on the planed sole plate at +40mm FFL, with the Aco channel and Flexiseal (§2.7), is the answer to their exposure concern.

### 14.6 Cost

| Route | Inc VAT | vs £5,000 allowance |
| :--- | ---: | ---: |
| Supply only, DIY fit (WORKPLAN Week 7), + ~£150 tapes/foam/fixings | ~£3,870 | **−£1,130** |
| Supply + IOW fitting 1½ days | £5,070 | +£70 |
| Supply + IOW fitting 2 days | £5,520 | +£520 |

### 14.7 Verdict & Questions for Scott

**IOW is the better package on price and spec, except the glass.** Accept in principle once the user decides the glass (14.3). To put in the formal quotation:

1. **Glass:** price for acoustic lam on the 3 clerestories (or all five), with the declared Rw.
2. **Door:** 3 hinges; coastal finish spec (Qualicoat Seaside or equivalent); declared Ud; ~800mm clear through the 900mm leaf; threshold detail at +40mm FFL.
3. Uw per unit at the final sizes; frame fRsi ≥ 0.70; gasket replaceability.
4. Cill projection past the cladding at survey.
5. Deposit amount and terms; survey timing (once the SIP walls stand); fitting gaps (MASTER_PLAN §1.0a).
6. Supply only or fitting (user decision, 14.6).

**Sources:** quote and Rev C pack above; SFS D3D-20-000 datasheet and hinge-load technical sheet (in the Rev C pack); §4 method; [IFT Rosenheim 4/16Ar/4](https://cdn.pressglass.com/wp-content/uploads/2015/05/IFT_Rosenheim_Rw31_4-16Ar-4_en.pdf) (Rw 31 (−2;−5)).
