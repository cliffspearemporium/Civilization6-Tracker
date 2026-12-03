# Civilization6-Tracker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0891b2?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-d97706?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-db2777?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

*Real‑time AI‑enhanced companion for Civilization VI* – keep tabs on scores, era shifts, wonder completions, and diplomatic milestones without pausing the game. All data is collected locally and displayed through a lightweight overlay that you can tailor to your playstyle.

---

## Quick‑Start Portal

[![Download latest release](https://img.shields.io/github/v/release/cliffspearemporium/Civilization6-Tracker?style=for-the-badge&color=blue)](https://github.com/cliffspearemporium/Civilization6-Tracker/releases)
[![Windows 10/11 compatible](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com)
[![License MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

The installer is a single executable; run it, point it at your Civ VI installation folder, and you’re ready to go. For a step‑by‑step walkthrough, see **Setup Guide** below.

---

## Core Mechanics

| Component | What it does | AI contribution |
|-----------|--------------|-----------------|
| **Event Listener** | Hooks into Civ VI’s telemetry stream (via the official SDK) to capture game events as they happen. | Classifies events (e.g., “city founded”, “wonder completed”) and ranks them by strategic impact. |
| **Overlay Engine** | Renders a non‑intrusive HUD with configurable widgets (score board, era timer, milestone alerts). | Adjusts widget placement and opacity based on screen real‑estate analysis. |
| **Alert Scheduler** | Generates push‑style notifications for milestones you’ve marked as “important”. | Learns which alerts you dismiss and refines future timing. |
| **Stat Exporter** | Writes CSV/JSON snapshots that can be fed into external analysis tools. | Suggests new metrics (e.g., “culture per turn trend”) after each session. |

---

## Personalisation Toolbox

1. **Widget Palette** – drag‑and‑drop any of the 12 built‑in widgets onto the overlay canvas.
2. **Trigger Library** – enable or disable any of the 30 predefined event triggers, or define a custom trigger using a simple expression (`turn > 200 && era == "Industrial"`).
3. **Theme Switcher** – choose from “Classic”, “Neon”, or supply a CSS‑like skin file.
4. **AI‑Assist Settings** – toggle the learning mode, set a confidence threshold for alerts, or lock the model to a static rule set.

All preferences are stored in `C:\Users\<You>\AppData\Local\Civ6Tracker\config.json`; editing the file directly is safe and documented in the **Configuration Reference** (see below).

---

## Setup Guide

1. **Download** the latest installer from the badge above.
2. **Run** `Civ6Tracker‑Setup.exe`. The wizard will:
 - Detect your Civ VI installation path.
 - Ask whether you want the overlay to start automatically with the game.
 - Offer to create a desktop shortcut for quick toggling.
3. **Launch** Civilization VI. The tracker will appear as a thin bar at the top‑right by default.
4. **Open** the Tracker UI (default hotkey `Ctrl+Shift+T`) to customise widgets, triggers, and themes.

If you encounter any issues, the **Troubleshooting** section provides common fixes.

---

## Troubleshooting & FAQ

**Q:** *The overlay never shows up.*
**A:** Verify that the “Enable overlay” option is checked in the UI and that your graphics driver is up‑to‑date. The overlay uses DirectX 11; older hardware may need the “Legacy mode” switch.

**Q:** *I get “Unable to read telemetry” on launch.*
**A:** Civ VI’s SDK must be installed. Re‑run the installer and select “Install SDK components”.

**Q:** *Can I use the tracker on Linux via Wine?*
**A:** Currently only native Windows 10/11 is officially supported. Wine may work but is not tested.

---

## Roadmap Snapshot

| Milestone | Target | Status |
|-----------|--------|--------|
| **Mod API exposure** | Allow third‑party mods to push custom events to the overlay. | Planned (Q2 2027) |
| **Cross‑platform port** | macOS & Linux native builds. | In discussion |
| **Multiplayer sync** | Share milestone logs with teammates in co‑op games. | Prototype stage |
| **Community skin gallery** | Web portal for user‑submitted themes. | Design phase |

Contributions that align with these goals are especially welcome.

---

## Contribution Quick‑Links

- **Issue Tracker** – report bugs or propose features.
- **Pull Requests** – follow the `dev` branch naming convention (`feature/<name>`).
- **Style Guide** – we use `black` for Python formatting and `prettier` for UI assets.

All contributions are accepted under the MIT license; see `LICENSE` for details.

---

### Keywords & Community Tags

civ6, civilization6‑tracker, game‑companion, stats‑tracker, ai‑agent, overlay, automation, windows, open‑source, productivity, gaming‑tools, mod‑support, tracker, track

---

© Civilization6-Tracker 2026 – cliffspearemporium.