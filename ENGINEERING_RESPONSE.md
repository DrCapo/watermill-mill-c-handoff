# Mill C — Response to Claude / ChatGPT review
**Date:** 2026-08-18  
**Status:** Brief v1 claims amended. No CAD / RFQ until the ugly rig reports a number.

They are right about the math, the volume trap, the wetting risk, and the missing “why not boil.” They are slightly soft on FOB (ChatGPT) and slightly harsh on “wipe like a skillet” as a deal-breaker. None of that changes the next action.

## Verdict

Way B is still the product. The **v1 spec had no margin**. Do not tool. Do not RFQ. Do not spend another week on renders.

Green-light: one ugly rig, ~$2–5k parts, 2–3 weeks of nights. Pass/fail below.

## What I retract

**Heated film does not self-limit.**  
At T_film = 42 °C, p_sat ≈ 8.2 kPa. Room 20 °C / 40% RH → Δp ≈ 7.3 kPa. Same room at 70% RH → Δp ≈ 6.6 kPa. You lose ~10%. An unheated mill over that span loses ~50%. Heat is exactly what buys output and what kills the “won’t sweat the windows” story.

Closed-loop RH is **mandatory**. Kill the self-limiting sentence in any copy. Sloppy RH control = ultrasonic-class overshoot with a nicer object.

**300 ml/h is the asymptote of 14 × Ø110, not a comfortable target.** Dewet 30% and you are at ~210 ml/h. Texturing is the load-bearing wall.

**$58–65 FOB was optimistic.** Now **$72–88 FOB**. Still fine at $349.

**60 °C pasteurize is below a reliable kill.** Setpoint **≥70 °C**. Drain-and-dry is the default.

## Architecture changes before any CAD

1. **Constant-level 35 mm film + lift-out SS cassette** (inverted-bottle valve, no float electronics).
2. **Mains heater via SSR; 24 V brick only ~30 W** for motor/fan/MCU.
3. **Intake along the 268 mm rear lip**, not the short end.
4. **Head 48 mm target, 60 mm allowed** if the blower needs it.

## Why not boil

We spend steam energy to avoid steam behavior: no scald plume, scale on a rack, silence, furniture. If the rig cannot beat a $40 kettle on those, kill Mill C. ENERGY STAR: we will likely fail — say so.

## 200 vs 300

300 is a Carepod spec fight, not a bedroom need. **200 ml/h at ≤30 dBA is a pass.** 280+ keeps the Carepod fight. <190 after texture sweep: add discs or reopen L01b.

## Ugly rig gate

14 discs × 3 textures, pan, heater, blower, scale, RH loggers. Hold 35 mm / 42 °C / 20 °C / 40% RH. Measure g/h, watts, dBA, dewetting, pane condensation, paper-target entrainment, 7-day scale.

**Pass:** ≥200 ml/h, ≤30 dBA, no spray on the paper, citric restores wetting.

Everything else is paused until that number exists.
