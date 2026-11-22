# Air Mitch Flight Training

Step-by-step airspace and chart training for the FAA Private Pilot knowledge test, built for Mitch.

It's a single static page (`index.html`) with no build step. Deployed on Vercel from this repo.

## What's inside

- **Home**: a landing page on a live, animated blue sky (drifting clouds, a plane with a contrail) with a glass dashboard showing progress and the next lesson.
- **Lessons**: seven short lessons that unlock in order, then a final quiz. Each lesson is full screen, one idea per screen, in plain beginner language, with a quick check at the end.
  1. What airspace is
  2. Class B: the busiest airports
  3. Reading a Class B chart (uses the Detroit chart)
  4. Weather you need to fly
  5. Areas to avoid
  6. How airliners arrive and depart (SIDs and STARs)
  7. Flying over LAX: reads the real Los Angeles chart on SkyVector, then teaches the LAX Special Flight Rules Area (the no-clearance corridor over the runways), with a "Cross LAX" sim where you set direction, altitude, speed, squawk and lights
  8. Final quiz: 12 random questions, 70% to pass
- **Practice**: drag an airplane around a Class B side view and see which airspace you're in. Unlocks after Lesson 3.
- **Cheat sheet**: one airspace class at a time. Unlocks after Lesson 1.
- **Path**: the steps from student to airline pilot.

Progress is saved in the browser's local storage on each device.

## Sources

FAA Aeronautical Information Manual (chapters 3 and 5), 14 CFR 91.117, 91.131, 91.155, 91.215 and Part 91 Appendix D, 14 CFR 91.159, 14 CFR Part 93 Subpart G (LAX Special Flight Rules Area), the Private Pilot Airplane ACS (FAA-S-ACS-6C), and Mitch's Navigraph Class B charts for Detroit and San Diego, and the FAA VFR chart for Los Angeles as shown on SkyVector.

**Study aid only. Not for navigation.** Always fly with current charts, NOTAMs and your instructor.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```
