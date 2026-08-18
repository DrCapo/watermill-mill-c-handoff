# WATERMILL by Windmill — Full Handoff Brief
**For another human or AI. Read this first. Do not invent a second product.**

**Date:** 2026-08-18  
**Brand:** Windmill (NYC air-care; window AC ~$298–339, purifier ~$169–268)  
**Working name:** Watermill  
**Current architecture:** **Mill C** (Way B — rotating stainless disc evaporator)  
**Target street:** **$349** (not $80 Levoit, not $800 Dyson)  
**Planning FOB Shenzhen @ 10k:** **$58–65**  
**Carepod FOB benchmark (owner-supplied):** **$34**

Zip with images + L01b CAD is on the owner's Google Drive: https://drive.google.com/file/d/1dBi3H3w_AxDXiUuyOuKYazm1uw4L2jwT/view

Google Doc of this brief: https://docs.google.com/document/d/14VSEJCYIB-PqMI1y9YjObQlbe7mX_LX0YWL9Vf3dBmk/edit

---

## 1. One-sentence product

A low cream-and-stainless stadium humidifier that does **not** spray the tank. A lift-out rack of 14 thin 304 discs turns slowly in a shallow water film. Room air crosses the wet metal. Only vapor leaves. Minerals stay on the steel. Wipe like a skillet.

---

## 2. What we rejected, and why

### L01b — “Way A” — dual 1.7 MHz ultrasonic (on disk, do not tool as v1)

Beautiful execution of the **wrong engine**.

- Stadium 304 bowl 268 × 180 mm, ~3.9 L, cookware-clean
- Single lid-mounted mast, piezo A @ 55 mm LEFT, piezo B @ 20 mm RIGHT
- Fully lift-off cream head, no hinge; stem leaves with lid
- Magnetic Mill-Max pads; lid-off = 24V_SW open = piezos dead
- Discrete class-E, no humidifier ASIC; ≤25–28 dBA centrifugal
- Residual ≤250 mL via slope-to-B
- Rejected already: dual stalks, hinge, float wand, deep round pot

**Why it died as the hero:** it is a rain gun. Droplets = water + minerals + whatever grew in the tank. White dust is not a defect; it is tap water, delivered. Carepod already won “dishwasher stainless ultrasonic” (retail ~$275, FOB ~$34). L01b would be a prettier Carepod with a smarter residual. Fine as a $229 fighter SKU later. Not a reason for Windmill to exist.

### Way B alternatives we did not pick
- **Unheated 10-disc sculpture:** looks right, puts out ~80–150 ml/h. Fails vs Carepod’s ~300–400 ml/h high.
- **Venta-scale 50–80 disc pack, unheated:** works (Venta LW25 = 339 ml/h, LW45 = 499 ml/h). Becomes a heavy airwasher.
- **Gen 2 humidity battery:** most unique. Park it. Not v1.
- **Dyson-price $700–900:** Dyson sells a purifier + fan that also humidifies. Do not take that sticker.

---

## 3. Architecture we are building — Mill C

**Physics (ELI5):**  
Way A smashes water into rain and throws it at the room. Way B spreads water on a warm pan and lets dry air drink. Rocks stay on the pan.

**Equation:** `ṁ = k · A · (p_sat(T_film) − p_v,room)`  
Knobs: area, film temperature, air speed. Ultrasonic is not in the equation.

**Why heat is required at this size**
- 14 × Ø110 mm discs, both faces ≈ **0.27 m²**
- Venta needs ~4 m² unheated to hit 300–400 ml/h
- Latent heat ~**0.68 kWh per liter**. 350 ml/h ≈ **~240 W** thermal. A 40–45 °C film is how a nightstand mill hits Carepod output.
- Periodic **60 °C Friday pasteurize**, then dry-out. No UV, no silver, no additive.

**Self-limits** as room RH rises. Ultrasonic will drive a room to 70% and sweat the windows.

---

## 4. Geometry lock

| Item | Lock |
|---|---|
| Plan | Stadium / capsule, **268 × 180 mm** ID |
| Bowl | Brushed 304, ~1.5 mm, internal height **~130 mm**, unperforated, slope to RIGHT, no sensors |
| Head | Matte **warm cream**, **48 mm** tall, same stadium + **6 mm** overhang, fully lift-off, **no hinge** |
| Total height | **~180 mm**. Furniture. |
| Mill | **14** vertical 304 discs, **Ø110 mm**, ~0.5 mm, pitch **8 mm** |
| Axle | **Horizontal**, long axis of the stadium |
| Axle height | **65 mm** from floor |
| Fill | Typical **30–40 mm** film; max mark ~80 mm |
| Cartridge | Two slim end bells. Lifts out as one toast-rack |
| Fan | **Hidden.** ~40 mm centrifugal in the **front third of the dry head only** |
| Air path | Rear lip slot = in. Front lip slot = out. **No top grille, no circular button** |
| Drive | Motor in dry head. **Magnetic coupling** onto the RIGHT end bell |
| Power | Base-only. **Six flush magnetic pads**. Lid-off = dead |
| Heat | Low-temp film heat in sump/axle. Not visible |
| Color | Cream + brushed stainless only |

**Hard rejects:** stem, mast, piezos, visible mist, round pot, tower, bladeless ring, hinge, tether, wick, paper filter, UV, pancake disc stack.

---

## 5. Cost and price

Carepod FOB ~$34. Mill C planning FOB @ 10k: **$58–65**. Street **$349**.

Do not price $249. Do not price $799. $329–379 is the hole.

---

## 6. Decisions already made

1. Way B is better **for Windmill** than Way A.
2. Mill C = heated **14** disc mill at **$349**.
3. Do not ship L01b and Mill C together at launch.
4. No HEPA bolt-on. No UV / silver / hygiene fluid.
5. Cost-up from $34 FOB is accepted **if** week-one proof is: 300+ ml/h, clean nightstand, skillet-clean ritual.

---

## 7. How to talk to the next model

> Continue Watermill Mill C. Do not revert to ultrasonic. Do not invent a tower or a wick. Owner’s Carepod FOB is $34; we are allowed to cost-up for a $349 SKU.
