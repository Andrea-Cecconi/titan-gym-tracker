# 🏋️ Titan Gym Tracker — Offline-First Sport-Tech Web App

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black) ![Offline-First](https://img.shields.io/badge/Architecture-Offline--First-10b981)

A zero-dependency, single-file **offline-first strength training & performance analytics web application** built with HTML5, CSS3, and Vanilla JavaScript. Designed for mobile-first gym use, it translates sports science principles (ACWR, MEV/MRV volume landmarks, RIR, mesocycle auto-deload) into a fast, privacy-preserving browser tool.

> 🔗 **Live Demo:** `https://andrea-cecconi.github.io/titan-gym-tracker/` *(activate GitHub Pages to enable)*

---

## ✨ Key Features

### 📊 Sport-Tech Analytics & Visualization (HTML5 Canvas)
* **ACWR (Acute:Chronic Workload Ratio):** Compares 7-day acute load against 28-day chronic rolling average to monitor fatigue and overtraining risk.
* **MEV / MRV Volume Landmarks:** Tracks weekly sets per muscle group against customizable Minimum Effective Volume and Maximum Recoverable Volume targets.
* **Biomechanical & Stimulus Balance:** Visualizes Push/Pull/Legs distribution and Strength (1–5 reps) vs. Hypertrophy (6–12 reps) rep-zone breakdown.
* **Strength & Relative Performance:** Tracks estimated 1RM, Relative Strength (`× BW` ratio), Personal Records (PRs), monthly tonnage, and head-to-head session comparisons.

### ⏱️ Workout Execution & Browser Web APIs
* **Smart Progression & Periodization:** Automated double-progression suggestions, plateau detection (3-session stall alert), and mesocycle planner with automatic deload scheduling.
* **Integrated Timers & Audio:** Rest timer, HIIT/AMRAP/EMOM/Tabata finisher timer, and Time Under Tension (TUT) metronome powered by the **Web Audio API**, **SpeechSynthesis (TTS)**, **Notifications API**, and **Screen Wake Lock API**.
* **Gym Utilities:** Inverse 1RM/20RM calculator, warm-up ramp generator, barbell plate loader (KG/LBS), supersets, drop-sets, Focus Mode, Left-Handed Mode, and OLED/Dark/Light themes.

### 🔒 Local-First Privacy & Data Portability
* **100% Client-Side Persistence:** All workout logs, body metrics, and compressed progress photos stay locally in `localStorage`.
* **Export & Sharing:** Full JSON backup/restore, CSV export for external data analysis, print-ready PDF summaries, and program sharing via Base64 codes or QR code.

---

## 🚀 Usage

No build step or backend required:
1. Open the **Live Demo** on mobile or desktop (supports *Add to Home Screen* for a native-like full-screen experience).
2. Or clone the repository and open `index.html` directly in any modern browser.
