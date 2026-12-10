# Flu-Kan-information-
Some RE work. Information has to be double checked. 

# This Repo Holds Notes for AI — 
CAN Bus, UDS and ECUs Function Research

Independent reverse-engineering notes, custom `.dbc` definitions, and Unified Diagnostic Services (UDS) behavioral documentation for **Z.E 22kwh Vehicles**.

> **⚠️ WARNING: HIGH-VOLTAGE, SAFETY & LEGAL DISCLAIMER**
> * **Research Only:** All information in this repository is provided strictly for educational, interoperability, and off-road/bench research purposes.
> * **Hardware & Fire Risk:** Modifying EV control unit parameters—especially BMS capacity, cell voltage/thermal limits, charging currents, or inverter/motor power—can **permanently brick ECUs**, damage battery packs, or cause **thermal runaway / fire**.
> * **Road Legality:** Altering powertrain, power output, or battery management parameters may void manufacturer warranties and invalidate your vehicle's road-use approval (type approval / *Typengenehmigung*).
> * **No Warranty:** Everything in this repository is provided **"AS IS"** with zero warranty. You assume 100% of the risk for any commands or configurations you apply to a vehicle or bench setup.

---

## Repository Contents

* `/dbc/` — Independently reverse-engineered CAN bus `.dbc` signal definitions created from bus logs and analysis.
* `/docs/` — Written documentation covering ECU behavior, UDS services (e.g., `0x22` ReadDataByIdentifier, `0x31` RoutineControl), state machines, and parameter behavior (power, capacity, limits).
* `/scripts/` — Original helper scripts for parsing logs or testing diagnostic queries.

### What Is *Not* Included
To respect third-party intellectual property and applicable anti-circumvention laws, this repository **does not** contain:
* OEM firmware binaries, flash containers (`.bin`, `.frf`, `.odx`, `.pdx`, `.s19`), or raw decompiled code.
* Factory/leaked OEM `.dbc` or `.arxml` files.
* Cryptographic signing keys, immobilizer secrets, or SecurityAccess (`0x27`) bypass keys.

---

## Usage & Licensing (Strict Non-Commercial)

This repository is **not** open-source for commercial or derivative redistribution. Different files in this repository are governed by strict non-commercial terms:

### 1. `.dbc` Files & Scripts (`/dbc`, `/scripts`)
Licensed under the **PolyForm Noncommercial License 1.0.0** (see `LICENSE`).
* **Allowed:** Viewing and using the files strictly for **personal, non-commercial research and experimentation**.
* **Prohibited:** Any commercial use—including integrating these `.dbc` definitions or scripts into paid apps, commercial diagnostic tools, tuning services, fleet products, or consulting work—is strictly forbidden without a separate written commercial license from the author.

### 2. Documentation & UDS Behavioral Notes (`/docs`, `README.md`)
Licensed under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)** license.
* **Allowed:** Reading and sharing the unmodified documentation with proper credit to the author.
* **Prohibited:**
  * **No Commercial Use:** You may not use these notes or tables for commercial products, paid manuals, or tuning/repair businesses.
  * **No Derivatives:** You may not remix, adapt, translate into closed manuals, or redistribute modified versions of this documentation.

---

## Commercial Licensing / Inquiries

If you represent a business, toolmaker, or commercial project and wish to request permission or a separate license, contact **eee291**.

---

*Copyright © 2027 eee291. All rights not explicitly granted above are reserved.*
