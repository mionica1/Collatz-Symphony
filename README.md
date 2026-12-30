> **Official Provenance & Priority Record:**  
> Originated by **Physicist Ion Murgu (Ohio, USA)** — building upon his published 2024 *Murgu Table2To3* and $G_6$ modular trajectory framework (*ISBN 978-1-63972-042-2*) and developed through consecutive public releases on [collatzconjectureend.com](https://collatzconjectureend.com) and [https://github.com](https://github.com). Software engineering, Web Audio DSP, and MIDI synthesis implemented in collaboration with **Google Gemini**.

# Collatz Symphony Creator V4.5 — Multi-Track Symphonic Edition

**Deterministic Number-Theoretic Sonification & 4-Track DAW MIDI Engine ($3n + 1$)**

* **Live Web Application (Primary):** [Collatz Symphony Creator V4.5 on collatzconjectureend.com](https://collatzconjectureend.com/Collatz_Symphony_Creator_V_4_5.html)
* **Mirror Portal:** [Collatz Symphony Creator V4.4 on h-intel.com](https://h-intel.com)
* **Theoretical Framework & Monograph:** [Murgu Table2To3 & $\mathbb{G}_6$ Group Theory Framework](https://collatzconjectureend.com) (USA ISBN-978-1-63972-055-2 & ISBN-978-1-63972-042-2)
* **Companion Repository:** [mionica1/Number-Theory-Cosmic-Symphony](https://github.com) ($3x - 1$ MCVR Domain)

---

## Overview

**Collatz Symphony Creator V4.5** translates deterministic Collatz trajectories ($3n + 1$)—including arbitrary-precision `BigInt` seeds beyond $2^{70}$—into a structured 4-voice orchestral arrangement using the native Web Audio API and a built-in Type-1 multi-track MIDI exporter.

Rather than mapping integers to raw, unquantized frequencies, Version 4.5 separates parity transitions and modular congruence milestones ($\mathbb{G}_6$) into distinct orchestral voices so listeners, students, and composers can hear the structural dynamics of a trajectory in real time.

---

## 4-Voice Event-Driven Orchestration & MIDI Mapping

When exporting a `.mid` file (`Collatz_Symphony_V4.5_4Track_seed_<N>.mid`), the engine generates a **Type-1 Multi-Track Standard MIDI File** with four separate, named staves ready for Digital Audio Workstations (Logic Pro, Cubase, Ableton Live, MuseScore):

* **Track 1 — Violin Ensemble ($3n + 1$ Expansion):** Detuned 3-oscillator string section with subtle vibrato triggered on odd expansion steps (GM Program 48, Channel 1).
* **Track 2 — Concert Piano ($n / 2$ Contraction):** Multi-harmonic overtone piano triggered on even division steps (GM Program 0, Channel 2).
* **Track 3 — Cello Bass Anchor ($\mathbb{G}_6$ Milestones):** Low-register harmonic foundation triggered when trajectories pass through $\mathbb{G}_6 \equiv 0$ or $3$ (GM Program 42, Channel 3).
* **Track 4 — Peak Chime & $2^k$ Timpani (Inflection Points):** Celestial chime on every new trajectory maximum, paired with a resonant timpani strike upon entering the final $2^k \to 1$ power-of-two cascade (GM Program 14, Channel 4).

---

## Key Features in V4.5

* **Arbitrary-Precision `BigInt` Engine:** Computes and sonifies seeds well past $2^{70}$ without floating-point overflow.
* **Composer Harmonic Modes:** Quantizes integer residues into **F Lydian**, **C Major**, **G Major Pentatonic**, or **D Major**.
* **Real-Time Telemetry & Visualizer:** Displays step count, $\mathbb{G}_6$ residue class, bit depth, parity bars, and peak markers.
* **Direct Browser Exports:** One-click `.webm` audio capture and 4-track `.mid` export with zero external dependencies.

---

## Project Origin & Attribution

* **Original Mathematical Scope & Architecture:** **Physicist Ion Murgu** (Ohio, USA) — Author of *Murgu Table2To3* and the $\mathbb{G}_6$ parity/modular framework.
* **Software Implementation & Synthesis:** Web Audio API synthesis, multi-track MIDI binary encoder, and UI developed in collaboration with **Google Gemini**.

---

## License

* **Source Code:** Licensed under the [MIT License](https://opensource.org) (&copy; 2026 Ion Murgu).
* **Generated Audio & MIDI Compositions:** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org).


# Collatz-Symphony (V4.4 — Expressive Chamber Orchestra Edition)
* **[V4.4 — Expressive Chamber Orchestra Edition](https://collatzconjectureend.com/Collatz_Symphony_Creator_V_4_4.html))** (`Collatz_Symphony_Creator_V_4_4.html`)

**Official Live Portal:** https://collatzconjectureend.com

## What's New in V4.4
- **Expressive Phrasing Engine:** Maps odd steps ($3n + 1$) to sustained violin notes and even steps ($n / 2$) to rapid piano cascades, with a live toggle to switch between expressive and uniform timing.
- **Harmonic String Pad Accompaniment:** Adds a polyphonic string pad (MIDI Channel 3 / Program 49) that shifts chords at modular $G_6 \equiv 0, 3 \pmod 6$ checkpoints and new trajectory peaks.
- **Visual & Audio Upgrades:** Includes a dedicated String Pad mix slider and violet chord-shift markers on the real-time canvas.

## Release History
- **V4.4 (Latest — Dec 2026):** Added Expressive Phrasing note durations and Harmonic String Pad accompaniment across Web Audio and `.mid` export.
- **V4.3:** Added *Composer Positive Mode* scale selector, zero-dependency `.mid` export, and real-time pitch/peak canvas.
- **V4.2 – V2.4.0:** Earlier polyphonic chamber synthesis, `.webm` recording, and lossless `BigInt` DOM engine releases.



# Collatz-Symphony (V4.3 — Composer Edition)
* **[V4.3 — Composer Edition](https://collatzconjectureend.com/Collatz_Symphony_Creator_V_4_3.html))** (`Collatz_Symphony_Creator_V_4_3.html`)
**Official Live Application (Latest V4.3):** [https://collatzconjectureend.com](https://collatzconjectureend.com)

**Collatz-Symphony** is an open-access, browser-based algorithmic composition engine and high-precision mathematical trajectory tester. It transforms arbitrary-precision Collatz Conjecture ($3n + 1$) trajectories—including large integers around $2^{70}$ and beyond—into chamber orchestra music, real-time visual pitch graphs, and standard downloadable MIDI scores.

---

## What's New in V4.3 (Composer Edition)
* * **[V4.3 — Composer Edition]([(https://collatzconjectureend.com/Collatz_Symphony_Creator_V_4_3.html)])** (`Collatz_Symphony_Creator_V_4_3.html`)
* **Composer Positive Mode:** Live harmonic scale selector allowing composers to map trajectories onto uplifting, consonant tonalities (**C Major**, **F Lydian**, **G Major Pentatonic**, and **D Major**) with automatic root-octave cadence resolution at $1$.
* **One-Click Standard MIDI Export (`.mid`):** Built-in zero-dependency binary MIDI encoder that exports polyphonic tracks (Channel 1 String Ensemble for $3n + 1$ steps; Channel 2 Acoustic Grand Piano for $n / 2$ steps) ready for **MuseScore**, **Logic Pro**, **Finale**, or **Ableton Live**.
* **Live Visual Pitch & Peak Canvas:** Synchronized HTML5 `<canvas>` displaying ascending odd violin bars (gold), descending even piano bars (sky blue), and record trajectory peak markers in real time.
* **Arbitrary-Precision `BigInt` Engine:** Non-blocking execution with bounded memory registers capable of tracing integers past $2^{70}$ smoothly in any modern browser.

---

## Multi-Instrument Web Audio Synthesis
* **Ascending Odd Expansions ($3n + 1$):** Voiced by a 3-oscillator detuned violin ensemble with vibrato.
* **Descending Even Halvings ($n / 2$):** Voiced by a multi-harmonic concert grand piano.
* **Modular $G_6$ Checkpoints ($n \equiv 0, 3 \pmod 6$):** Anchored by warm low-register cello drones.
* **Trajectory Peak Milestones:** Highlighted by high-octave harmonic chimes whenever a sequence reaches a new maximum.
* **Direct Audio Capture:** Built-in `MediaRecorder` stream export to save live performances as `.webm` audio files.

---

## Release History
* **V4.3 (Latest — Dec 2026):** Added *Composer Positive Mode* scale selector, zero-dependency `.mid` MIDI file export, and real-time visual pitch/peak `<canvas>`.
* **V4.2:** Introduced the 4-scale *Composer Positive Mode* harmonic selector and automatic root cadence resolution.
* **V4.1 (`V_4.0.1`):** Upgraded audio engine to multi-harmonic chamber strings, concert grand piano overtones, and impulse-response concert hall reverb.
* **V3.2.0:** Added concert hall low-pass filtering, `.webm` audio recording, and live bit-depth telemetry.
* **V3.1.0 (`V_3_1`):** Introduced 4-voice polyphonic chamber orchestration and $G_6$ residue tracking.
* **V2.4.0 – V2.5.0:** Foundational lossless `BigInt` DOM architecture and initial trajectory sonification engine.
---

## Companion Project: Number Theory Cosmic Symphony — MCVR (`3x − 1`)

Together with **Collatz-Symphony ($3n + 1$)**, this project forms a twin pillar of the **Number Theory Cosmic Symphony** initiative by **Physicist Ion Murgu (Ohio, USA)**. Explore the companion $3x - 1$ **Murgu Conjecture Vicious Redundancy (MCVR)** chamber strings and concert piano synthesizer, featuring 10-odd rolling cycle detection and multi-pass cycle reverberation (**USA ISBN-978-1-63972-055-2**):

* **GitHub Repository:** [mionica1/Number-Theory-Cosmic-Symphony](https://github.com)
* **Live Portal & MCVR Manuscript:** [h-intel.com/mcvr/](https://h-intel.com/mcvr/)
* **MCVR Symphony Creator V1.2:** [Launch V1.2](https://h-intel.com)

---

## Software Engineering & Musical Synthesis Collaboration
The Web Audio DSP architecture, multi-harmonic instrument synthesis, positive-mode scale mappings, real-time HTML5 visual canvas, binary `.mid` file generator, and user interface implementation in V4.3 were engineered and developed in collaboration with **Google Gemini**.

---

## The Initiator & Original Vision — Physicist Ion Murgu
Every version of **Collatz-Symphony** began with the original idea, mathematical vision, and scientific initiative of **Physicist Ion Murgu (Ohio, USA)**.

* **The Initiator's Idea:** Conceived originally as a high-magnitude Collatz Conjecture tester capable of exploring large integers around $2^{70}$ through the lens of modular base-6 grids ($G_6$), *Murgu Table2To3* coordinate structures, and *Functional Divergence*, Ion Murgu envisioned marking every numerical step toward unity with sound—transforming an abstract number-theory problem into a living musical and educational experience for humanity.
* **Continuing Legacy:** While AI-assisted engineering brought the chamber orchestra synthesis and MIDI tools to life, the foundational concept, mathematical architecture, and driving creative spark belong to **Ion Murgu** as the project's **Initiator**.




---

## License & Attribution
* **Software Source Code:** Licensed under the [MIT License](https://opensource.org) — Copyright (c) 2026 Ion Murgu.
* **Generated Compositions (`.mid` / `.webm`):** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org). Composers and creators are free to perform, arrange, and publish generated music with attribution to *Physicist Ion Murgu — Collatz Symphony Creator (collatzconjectureend.com)*.

* 
> ** To make easy My work and for Historic - I will keep here also anterior README.md  **
> **   **


> **Official Provenance & Priority Record:**  
> Originated by **Physicist Ion Murgu (Ohio, USA)** — building upon his published 2024 *Murgu Table2To3* and $G_6$ modular trajectory framework (*ISBN 978-1-63972-042-2*) and developed through consecutive public releases on [collatzconjectureend.com](https://collatzconjectureend.com) and [https://github.com](https://github.com). Software engineering, Web Audio DSP, and MIDI synthesis implemented in collaboration with **Google Gemini**.

# Collatz-Symphony
# Collatz-Symphony Engine (V2.5.1)

A Matrix-Driven Audio-Visual Symphony Engine & High-Power BigInt Tracker designed for lossless structural validation of large trajectories inside the positive integer domain ($\mathbb{Z}^+$).

## Core Scientific Foundations
The engine utilizes the Murgu 1D Array Framework to organize positive integer space into modular base-6 grids ($G_6$), categorizing odd integer domains into specific node classes (LET₁, LET₂, and LDN) with verified trajectory tracking and unicity proofs.

## Lossless State Resolution
Implements in-place overwriting, a static DOM footprint to lock RAM consumption, and decoupled BigInt counters to bypass standard 64-bit precision limits.

## Musical Synthesis & Repository Structure
Maps computational tracing transitions to real-time audio frequencies via the Web Audio API, supported by `index.html` and formal documentation.

For complete academic details, BibTeX citations, and intellectual property notices, please refer to the official repository and documentation at {Link: collatzconjectureend.com https://collatzconjectureend.com}.


# Murgu Unicity Symphony Engine (Collatz G₆ Acoustic Sonification)

**Method Architecture & Domain Expansion Genesis:** Physicist Ion Murgu (Ohio, USA)  
**Web Audio DSP, Polyphonic Synthesis & Vector Optimization:** Google Gemini Open Source Contribution  

**Official Live Portal:** [collatzconjectureend.com](https://collatzconjectureend.com)

---

## Overview
The **Murgu Unicity Symphony Engine** translates arbitrary-precision (`BigInt`) trajectories of the Collatz Conjecture ($3n+1$) and the **Murgu $G_6$ ($\pmod 6$) Structural Coordinate Grid** into real-time polyphonic music using the browser's native Web Audio API.

## Version Releases

* **[V3.2.0 — Concert Hall Edition](https://collatzconjectureend.com/Collatz_Symphony_Creator_V_3_2.html) *(Latest)*
  * **Concert Hall DSP:** Warm low-pass acoustic filter with stereo feedback reverb.
  * **One-Click Audio Recording:** Built-in `MediaRecorder` stream capture to export performances directly as `.webm` audio files.
  * **Live Bit-Depth Telemetry:** Real-time binary bit-length tracking for high-bit `BigInt` seeds (e.g., 72-bit coordinate `2727132157921334577773`).
* **[V3.1.0 — Polyphonic Ensemble](https://collatzconjectureend.com/Collatz_Symphony_Creator_V_3_1.html)** (`Collatz_Symphony_Creator_V_3_1.html`)
  * **4-Voice Chamber Orchestration:** Simultaneous mapping of mathematical events to distinct instruments:
    * **Solo Violin:** Ascending odd expansions ($3n + 1$).
    * **Concert Piano:** Descending even halvings ($n / 2$).
    * **Cello Bass Drone:** Structural $G_6$ congruence checkpoints ($n \equiv 0, 3 \pmod 6$).
    * **Celestial Chime:** New trajectory peak milestones.
* **[V3.0.0 — Multi-Instrument Soloist](https://collatzconjectureend.com/Collatz_Symphony_Creator_V_3_0.html)** (`Collatz_Symphony_Creator_V_3_0.html`)
  * Introduces live switching between Concert Piano, Solo Violin, and Dual Harmonic Synth with real-time tempo control and $G_6$ residue tracking.

## How to Run
1. Play directly online via the official links above, **or**
2. Download any `.html` file from this repository and open it locally in any modern web browser (Chrome, Edge, Firefox, Safari). No server or installation is required.

   ---

## Companion Project: Number Theory Cosmic Symphony — MCVR (`3x − 1`)

Together with **Collatz-Symphony ($3n + 1$)**, this project forms a twin pillar of the **Number Theory Cosmic Symphony** initiative by **Physicist Ion Murgu (Ohio, USA)**. Explore the companion $3x - 1$ **Murgu Conjecture Vicious Redundancy (MCVR)** chamber strings and concert piano synthesizer, featuring 10-odd rolling cycle detection and multi-pass cycle reverberation (**USA ISBN-978-1-63972-055-2**):

* **GitHub Repository:** [mionica1/Number-Theory-Cosmic-Symphony](https://github.com/mionica1/Number-Theory-Cosmic-Symphony)
* **Live Portal & MCVR Manuscript:** [h-intel.com/mcvr/](https://h-intel.com/mcvr/)
* **MCVR Symphony Creator V1.2:** [Launch V1.2](https://h-intel.com/mcvr/MCVR_Symphony_Creator_V_1_2.html)

