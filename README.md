# turboarrow
W&amp;B and performance calculator for PA28RT-201-T

# PA-28RT-201T Turbo Arrow IV - Performance & W&B Planner

## 📋 Overview
This web application is a comprehensive flight planning tool designed specifically for the **Piper Turbo Arrow IV (PA-28RT-201T)**. It integrates Weight & Balance calculations with precise Takeoff and Landing performance data based on the official Pilot Operating Handbook (POH).

The app features an **Interpolated Performance Engine**, ensuring that calculations respect the non-linear degradation of aircraft performance at higher density altitudes, specific to the turbocharged engine.

## 🚀 Key Features

### 1. Weight & Balance (W&B)
* **Precision Loading:** Individual stations for Pilot, Front Passenger, Rear Passengers, and Baggage with correct POH Arms.
* **Fuel Management:** Dynamic calculation of Taxi Fuel deduction (default: 1 Gallon/6 lbs).
* **Visual Envelope:** Real-time C.G. (Center of Gravity) plotting for Takeoff, Landing, and Zero Fuel Weight.
* **Traffic Light Logic:** Instant visual feedback (Green/Red) for overweight or out-of-CG conditions.

### 2. Performance Calculator
* **POH Interpolation:** Calculations are derived from digitized POH graphs (Section 5), not generic linear formulas.
* **Configuration Support:** Supports specific Flap settings (0°, 10°, 25° for Takeoff) with accurate ground roll and 50ft distance figures.
* **Environmental Corrections:** Accounts for Density Altitude, Headwind/Tailwind components, and Runway Surface (Paved/Grass).

### 3. Airport Data & Learning Mode
* **Live METAR:** Fetches real-time weather data via VATSIM/NOAA APIs using the ICAO code.
* **Local Learning Database:** The app "learns" new airports. If you enter airport data manually (Elevation, Runways), it saves them to your device's local storage for future offline use.
* **Smart Runway Selection:** Automatically calculates reciprocal runways and headwind components.

### 4. Offline Capable (PWA)
* Designed to work without an internet connection (once cached).
* Can be installed on iPad/iPhone via "Add to Home Screen" for a full-screen, native app experience.

---

## 📖 User Guide

### Step 1: Airport & Weather
1.  Enter the **ICAO Code** (e.g., LILV).
2.  Click **"🔍 Fetch Data"**.
3.  If found, METAR and Runway info will populate automatically.
4.  If *not* found (or for manual entry), type the **Elevation** and select/type the **Runway**.
5.  Click **"💾 Save to DB"** to store this airport in your device memory for future legs.

### Step 2: Weight & Balance
1.  Enter weights for occupants and baggage.
2.  Set **Fuel (Gal)** on board and estimated **Trip Fuel**.
3.  Verify that **TOW (Takeoff Weight)** and **LW (Landing Weight)** are within limits.
4.  Check the **W&B Graph** at the bottom to ensure the blue (TO) and green (Ldg) dots are inside the envelope.

### Step 3: Performance
1.  Verify environmental data (QNH, Temp, Wind). *Note: You can input QNH in hPa or inHg.*
2.  Select **Runway Surface** and **Takeoff Flaps**.
3.  Set a **Safety Factor** (Default is 1.0 POH; 1.3 is recommended for safety).
4.  Review the calculated **Ground Roll** and **50ft Distance**.

### Step 4: Reset
* Click **"❌ Reset"** after your flight to clear variable data while keeping your settings and saved airports intact.

---

## ⚠️ DISCLAIMER & TERMS OF USE

**PLEASE READ CAREFULLY BEFORE USE.**

1.  **NOT FOR NAVIGATION:** This software is provided for **educational and situational awareness purposes only**. It is not a certified aviation device.
2.  **PILOT IN COMMAND (PIC) RESPONSIBILITY:** The Pilot in Command represents the sole authority for the safe operation of the aircraft. It is the pilot's responsibility to verify all data against the official **Pilot Operating Handbook (POH)** and the current Aircraft Flight Manual (AFM) specific to the airframe being flown.
3.  **DATA ACCURACY:** While every effort has been made to match the POH performance tables, software bugs, rounding errors, or data discrepancies may exist. The authors assume no liability for the accuracy of the calculations.
4.  **NO LIABILITY:** By using this software, you agree that the developers and contributors shall not be held liable for any direct, indirect, incidental, or consequential damages arising from the use of this tool.

**ALWAYS REFERENCE THE OFFICIAL POH FOR CRITICAL FLIGHT PLANNING.**

---

*Version 31.0 - 2026*
