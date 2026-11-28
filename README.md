# VayuMitra AI — Urban Air Quality & Low-Emission Assistant

Built for **Hack2skill Virtual: PromptWars — Challenge 6 (Urban Air Quality Assistant)**.

## Overview
**VayuMitra AI** helps Indian families, commuters, students, and senior citizens navigate severe winter smog and urban air pollution by combining **real-time environmental telemetry** with **Google Gemini AI reasoning**. Rather than showing raw AQI numbers alone, it produces personalized, scientifically justified recommendations across three core pillars:

1. **Low-Emission & Low-Exposure Daily Routines:** Time-slotted guidance (Morning, Afternoon, Evening) tailored to boundary-layer smog inversion and household schedules.
2. **Indoor Air Quality (IAQ) Protection Hacks:** Actionable steps for HEPA purifier scheduling, safe cross-ventilation windows, wet-mopping, and kitchen/combustion particle control.
3. **Sustainable Alternatives & Direct Impact:** Practical commute and lifestyle swaps paired with clear explanations of personal inhalation reduction and neighborhood emission savings.

---

## System Architecture
- **Live Data Grounding:**
  - **Open-Meteo Geocoding API:** Resolves any Indian city or locality into exact coordinates.
  - **Open-Meteo Air Quality API (Copernicus CAMS):** Fetches real-time **US AQI, European AQI, PM2.5, PM10, NO₂, O₃, and CO** with verified IST observation timestamps (no hardcoded or hallucinated AQI values).
- **GenAI Reasoning Engine:**
  - **Google Gemini (`gemini-2.5-flash`):** Uses structured JSON Schema output (`responseSchema`) to synthesize live pollutant metrics with household profile, commute mode, and home ventilation setup.
  - **Grounded Multi-Turn Q&A:** Interactive assistant anchored directly to the user's active city telemetry.

---

## Quick Evaluator Test Scenarios
The app includes **1-Click Evaluator Presets** on the dashboard for rapid testing:
1. **Delhi Family (Kids Outdoor Play):** Evaluates evening park play at 5 PM, school drop-off, and indoor HEPA/sealing guidance under winter haze.
2. **Lucknow Bike Commuter:** Evaluates a 14 km daily two-wheeler commute and morning jog against live PM2.5 and NO₂ readings.
3. **Mumbai Senior Citizen Care:** Evaluates early-morning walks and balcony ventilation for older adults in a main-road apartment.

---

## Running & Deploying
- **Zero-Build Static App:** Open `index.html` directly in any modern browser, or host directly on **GitHub Pages** / **Vercel**.
- **Optional Gemini API Key:** Enter a free key from Google AI Studio in the top navigation bar (stored only in `sessionStorage`) to run live Gemini structured generation and multi-turn Q&A.
