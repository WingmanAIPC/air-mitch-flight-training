# Air Mitch Flight Training

Step-by-step airspace and chart training for the FAA Private Pilot knowledge test, built for Mitch.

It's a single static page (`index.html`) with no build step. Deployed on Vercel from this repo.

## What's inside

- **Six legs plus a checkride.** Each leg is a few one-idea cards followed by a short quiz. Every answer cites the rule behind it.
  1. **LAYRS**: airspace classes A through G
  2. **BRAVO**: Class B rules (clearance, certificate, equipment, Mode C veil, speed)
  3. **DCODE**: reading a Class B chart (fractions, DME arcs, radials, frequencies), using the Detroit chart
  4. **VSBLE**: VFR weather minimums and speed limits
  5. **NOFLY**: special use airspace, TFRs, military training routes
  6. **DSNDV**: SIDs and STARs, "climb via" and "descend via"
  7. **CHKRD**: 15 random questions from all legs, 70% to pass
- **Chart lab**: drag an airplane around a Class B side view and see which airspace you're in and what it requires.
- **Kneeboard**: every airspace class on one table.
- **Career route**: FAA hour minimums from private pilot to ATP.

Progress is saved in the browser's local storage on each device.

## Sources

FAA Aeronautical Information Manual (chapters 3 and 5), 14 CFR 91.117, 91.131, 91.155, 91.215 and Part 91 Appendix D, the Private Pilot Airplane ACS (FAA-S-ACS-6C), and Mitch's Navigraph Class B charts for Detroit and San Diego.

**Study aid only. Not for navigation.** Always fly with current charts, NOTAMs and your instructor.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```
