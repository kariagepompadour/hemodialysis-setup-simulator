# Hemodialysis Circuit Setup & Priming Simulator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser%20(PC%20%2F%20Smartphone)-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based educational simulator designed for dialysis nurses, clinical engineers, and medical trainees to practice **manual hemodialysis circuit assembly, clamp/forceps control, drip chamber level adjustment, staged priming, and AV fistula needle connection**.

With the widespread adoption of automated dialysis consoles, staff have fewer opportunities to practice manual priming and air-removal skills required during emergencies or air-intrusion events. Includes a **"💡 Lecture" button** that circles and blinks the next recommended control whenever a beginner gets stuck.

**Live demo:** https://kariagepompadour.github.io/hemodialysis-setup-simulator/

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
   - Without the Lecture, if the chamber level does not rise during leveling because a clamp is set wrong, the status bar shows a checklist of the required clamp states (✔ / ✖) so trainees can see what to fix.
3. **Dual Training Courses**
   - **Full Procedure:** Assemble circuit components → prime arterial tip → adjust A/V drip chamber levels → prime blood side (blue V-side up) → flip dialyzer upright (red A-side up) for counter-current dialysate priming → stop the pump and close every clamp except the A-chamber outlet → reconnect directly to the patient's AV fistula needles and start dialysis.
   - **Level Training:** Starts with the circuit pre-assembled so trainees can repeatedly practice manual A/V chamber leveling and clamp/forceps handling in ~30 seconds.
4. **Standard Guideline-Aligned Hydraulics & Interlocks**
   - **Arterial Tip Priming:** Connecting the arterial tip to the pump creates the Y-port on the A-line; connect saline (or substitution fluid in online mode) there, then flush and de-air the segment from the Y-port to the distal arterial connector before clamping.
   - **Chamber Level Target (2/3 to 3/4):** Aligned with the Japanese Association of Dialysis Physicians' [standard dialysis procedure & infection control guideline (6th ed., in Japanese)](https://www.touseki-ikai.or.jp/htm/05_publish/doc_m_and_g/20231231_infection_control_guideline.pdf) and the Japanese Society for Dialysis Therapy's *Specialist Training Manual (6th ed.)*, maintaining both arterial and venous drip chamber levels within the 2/3–3/4 (approx. 67–75%) target zone using the A-chamber outlet forceps and pressure/level-adjustment lines. *(Note: Facilities using circuits without an arterial pressure monitor line may fill the arterial chamber to 100% per local protocol.)*
   - **Blood Pump ON/OFF Control (`Pump: RUNNING / STOPPED` & `Spacebar`):** Toggle the blood pump on and off during setup and leveling for precise one-handed fluid level control.
   - **Watch the Circuit Fill & Saline Use:** The A-tip fills by gravity; beyond that, saline advances only as far as the pump has pushed it and the chamber level starts rising once it arrives (nothing passes a stopped roller pump). The saline bag empties as you go and is replaced with a notice when it runs dry (saline mode).
   - **Clamp Checks Before Moving On:** A dialog warns if you try to run the pump with the A-tip still open (it would draw in air) or move on to the V-side with the A-Level clamp still open.
   - **Safety Checks on Action:** Validates clamp states, dialyzer orientation, circuit integrity, and AV fistula needle orientation (detecting A/V line reversal / recirculation risk) when advancing steps.
5. **Saline & Online Priming Modes**
   - Supports both standard **Saline Priming** and **Online (Substitution Port) Priming**. In online mode, on-screen wording refers to substitution fluid instead of saline.

---

## Related Educational Tools
- **[Virtual Anesthesia Machine — B. Braun Diapact CRRT Simulation (University of Florida)](https://vam.anest.ufl.edu/simulations/dialysissimulation.php):** Transparent schematic simulation of continuous renal replacement therapy (CVVH).
- **[OPENPediatrics Peritoneal Dialysis Simulator](https://www.openpediatrics.org/assets/simulator/peritoneal-dialysis-simulator):** Virtual simulator for pediatric peritoneal dialysis procedures.

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR