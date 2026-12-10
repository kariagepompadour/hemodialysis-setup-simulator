# Hemodialysis Circuit Setup & Priming Simulator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser%20(PC%20%2F%20Tablet)-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based educational simulator designed for dialysis nurses, clinical engineers, and medical trainees to practice **manual hemodialysis circuit assembly, clamp/forceps control, drip chamber level adjustment, staged priming, and AV fistula needle connection**.

With the widespread adoption of automated dialysis consoles, staff have fewer opportunities to practice manual priming and air-removal skills required during emergencies or air-intrusion events. Includes a **"💡 Lecture" button** that circles and blinks the next recommended control whenever a beginner gets stuck.

**Live demo:** https://kariagepompadour.github.io/hemodialysis-setup-simulator/

**Recommended:** a PC or tablet (it opens on a phone, but the screen is small and hard to operate)

**Bug reports & feedback:** use the "📮 Feedback" button in the app, or [this form](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform) (we cannot promise individual replies)

</td>
<td valign="top" width="320">

<img src="poster_en.png" width="320" alt="Hemodialysis Circuit Setup & Priming Simulator poster (EN)">

</td>
</tr>
</table>

> **⚠️ Medical Disclaimer**  
> This software is an educational training simulator only and is not intended for clinical diagnosis, patient treatment, or as a substitute for official medical device instructions. Content is aligned with the Japanese Association of Dialysis Physicians' *Guidelines for Standard Hemodialysis Procedure and Prevention of Infection in Maintenance Hemodialysis Facilities (6th ed.)* and the Japanese Society for Dialysis Therapy's *Specialist Training Manual (6th ed.)*, but exact procedures vary by facility and manufacturer. Always follow your institution's manuals and manufacturer IFUs in actual clinical practice.

---

## Key Features

1. **Bilingual Interface (`EN / JP`)**
   - Switch instantly between English and Japanese in the top header; all console LCD messages, clamp labels, step guidance, and alarm dialogs update dynamically.
2. **"💡 Lecture" Button (Next-Step Spotlight)**
   - Whenever a trainee is unsure what to click next, toggling **"💡 Lecture"** highlights the exact next part, port, clamp, pump switch, or action button with a blinking ring and explains why. Even after mistaken clamp or pump operations, following the Lecture always leads back onto the procedure.
   - A start screen summarizes the flow and controls when the app opens ("Do not show this again" to skip). Once all parts are placed, a bubble explains how to drag from a port (○) to its partner, and free ports glow while a line is being dragged. The completion screen offers "Start over" or continuing to the blood return app. "▶ Rinseback app" in the header also switches at any time (it asks first if you are mid-practice).
   - Without the Lecture, if saline does not flow during flushing because a clamp or the dialyzer orientation is wrong, the status bar shows a checklist of what is required (✔ / ✖) so trainees can see what to fix.
3. **Dual Training Courses**
   - **Full Procedure:** Assemble the circuit → shut every clamp to seal it → connect saline (or substitution fluid) → fill the arterial tip by gravity → flush the whole circuit with saline using the pump (dialyzer inverted, blue V-side up) → set both drip chamber levels to 2/3–3/4 (if low, open the level line and raise it with the pump; if high, stop the pump and let air in to lower it) → flip the dialyzer upright (red A-side up) for counter-current dialysate priming → set the heparin syringe from the parts tray in the syringe pump and connect it to the anticoagulant line after priming (JADP GL Ch. 1) → close every clamp except the A-chamber outlet → reconnect directly to the patient's AV fistula needles and start dialysis → finally tap the syringe pump to start the anticoagulant (initial dose, then continuous infusion).
   - **Level Drill:** Starts from an assembled, flushed circuit. Chamber levels start at a different height each time (too low or too high), so trainees can repeatedly practise opening the level line, raising the level with the pump or lowering it with "▼ Lower" to 2/3–3/4, and shutting it again.
4. **Standard Guideline-Aligned Hydraulics & Interlocks**
   - **Arterial Tip Priming:** Connecting the arterial tip to the pump creates the Y-port on the A-line; connect saline (or substitution fluid in online mode) there, then flush and de-air the segment from the Y-port to the distal arterial connector before clamping.
   - **Chamber Level Target (2/3 to 3/4):** Following the Japanese Association of Dialysis Physicians' [standard dialysis procedure & infection control guideline (6th ed., in Japanese)](https://www.touseki-ikai.or.jp/htm/05_publish/doc_m_and_g/20231231_infection_control_guideline.pdf), the Japanese Society for Dialysis Therapy's *Specialist Training Manual (6th ed.)* and dialyzer package inserts: after flushing the whole circuit, open the level line: if the level is low, run the pump to raise it and stop at 2/3–3/4; if high, stop the pump and let air in to lower it (like the console's ▼ level button); then shut the level line. The dialysate side can be filled with the pump running or stopped (the standard procedure manual recommends doing it together with blood-side priming). *(A tip notes that whether a circuit has an A-side level line varies: the Japan Association for Clinical Engineers' circuit standard omits it in principle. This app practises on a circuit with level lines on both A and V.)*
   - **Blood Pump ON/OFF Control (`Pump: RUNNING / STOPPED` & `Spacebar`):** Flush the whole circuit with a console-style pump ON/OFF toggle.
   - **Watch the Circuit Fill & Saline Use:** The A-tip fills by gravity; beyond that, saline advances only as far as the pump has pushed it (Y-port → pump → A-chamber → dialyzer → V-chamber → V-tip), (nothing passes a stopped roller pump). Once full, flushing continues until 1,000 mL in total has run through (guideline: at least 1 L of saline for flushing), and then a new saline bag for filling is hung. The saline bag empties while fluid is visibly flowing out and is replaced with a notice when it runs dry (the simulation pauses while a dialog is open).
   - **On-the-Spot Speech Bubbles:** Wrong connections, wiring before the parts are placed, connecting saline before the circuit is assembled and sealed, and running the pump before the A-tip is filled or with clamps/dialyzer orientation wrong are stopped with a speech bubble pointing at what to fix (the screen is not dimmed). If the circuit comes apart while the pump runs, the pump stops.
   - **Assembly Locks Once Correct:** Parts snapped into place and correctly connected lines cannot be removed (tapping a line that has a clamp points you to that clamp). Use "Reset" to start over.
   - **Safety Checks on Action:** Validates clamp states, dialyzer orientation and circuit integrity when advancing steps. Connecting the A/V lines to the wrong needles (recirculation risk) or reconnecting a tip with its clamp open is stopped at the moment of connection.
5. **Saline & Online Priming Modes**
   - Supports both standard **Saline Priming** and **Online (Substitution Port) Priming**. In online mode, on-screen wording refers to substitution fluid instead of saline.

---

## 💡 Tip: Dialyzer Orientation

Each time you turn the dialyzer with "⇅", a bubble shows which step that orientation is for. The same tip appears on the treatment-start screen.

- **Orientation rules vary by product and unit.** As a teaching tool, this app follows the Nikkiso FDZ package insert (blood-side flush with blue (V-side) up; turn the A-side up at the start of treatment). The ready check flags a dialyzer left blue-up for treatment.
- Some units have been told by the manufacturer that orientation does not change air removal. In practice, follow your product's insert and your unit's manual.
- Some units use the orientation as a check signal, e.g. a "primed" marker, or flipping it at the puncturer's check and at the double-check.
- Keeping air out of the patient is the job of the V-chamber and the air detector, not the orientation.

## 💡 Tip: Some Units Invert the A-Chamber

- With conventional circuits, some units prime with the A-chamber upside down, explained as keeping air out of a wet-type dialyzer (preventing air block).
- Some units use circuits with a V-chamber only. This app uses the JSDT standardized circuit (A- and V-chambers, each with a level line).

## 💡 Tip: Taping the Needle Connection

After the circuit is connected to the needle, it is taped down so it cannot slip out. How it's taped varies by unit; two named methods are "alpha fixation" and "ohm fixation". This app's scope ends at the connection itself and does not cover taping -- follow your unit's manual for the actual technique.

## 💡 Tip: Connecting the Dialyzer to the Blood Lines

The fitting between the dialyzer and the blood-line connector should be seated neither loosely nor pushed in too far -- seated until it clicks is the usual guide. A loose fit can later trigger a blood-leak alarm.

## Related Educational Tools
- **[Virtual Anesthesia Machine — B. Braun Diapact CRRT Simulation (University of Florida)](https://vam.anest.ufl.edu/simulations/dialysissimulation.php):** Transparent schematic simulation of continuous renal replacement therapy (CVVH).
- **[OPENPediatrics Peritoneal Dialysis Simulator](https://www.openpediatrics.org/assets/simulator/peritoneal-dialysis-simulator):** Virtual simulator for pediatric peritoneal dialysis procedures.

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR