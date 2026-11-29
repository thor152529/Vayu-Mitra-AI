# Vayu-Mitra-AI v3.0 — Urban Air Quality & Low-Emission Assistant

Built for **Hack2skill Virtual: PromptWars — Challenge 6 (Urban Air Quality Assistant)**.

## Overview

**Vayu-Mitra-AI v3.0** is a tactical, zero-CDN urban air quality command center and low-emission lifestyle assistant built for Indian cities. It combines **live Open-Meteo Copernicus CAMS pollution & wind telemetry**, an **official Indian CPCB NAQI 8-band engine**, an **interactive 24-Hour Atmospheric Pollutant Dispersion Forecast**, and **Google Gemini 2.5 Flash reasoning** (with a deterministic scientific fallback engine) to deliver actionable, personalized guidance across three pillars:

1. **Low-Exposure & Low-Emission Daily Routines:** Hourly guidance (Morning, Afternoon, Evening) calibrated to boundary-layer thermal mixing and smog inversion windows.
2. **Indoor Air Quality (IAQ) Protection Hacks:** HEPA purifier scheduling, optimal cross-ventilation windows derived from the 24-hour curve, wet-mopping, and kitchen combustion controls.
3. **Sustainable Alternatives & Direct Impact:** Commute and micro-route swaps paired with quantified personal inhalation reduction and neighborhood CO₂/PM emission savings.

## v3.0 Architecture & Security Highlights

- **Strict Content Security Policy (`STRICT CSP · PROTECTED`):** Enforces a strict `<meta http-equiv="Content-Security-Policy">` policy, zero inline event handlers, DOM XSS sanitization, and `sessionStorage`-isolated API key handling.
- **Zero-CDN Self-Contained Runtime:** 100% self-contained single-file architecture (`index.html`) with zero external `<script>` or `<link>` CDN dependencies for instantaneous offline/sandboxed reliability.
- **24-Hour Atmospheric Pollutant Dispersion Forecast:** Real-time HTML5 Canvas wind-advection streamline engine and Gaussian thermal plume model synchronized with 24-hour interactive timeline scrubbing (`00:00`–`23:00`) and hourly AQI, PM2.5, and NO₂ sparklines.
- **Official Indian CPCB NAQI + US/EU AQI Engine:** Computes sub-indices across PM2.5, PM10, NO₂, O₃, and CO to identify the dominant pollutant risk driver alongside live Open-Meteo telemetry with 10-minute TTL caching.
- **Automated CLI & Live Test-Suite:** Built-in interactive diagnostic terminal (`./test-suite --run-all`) verifying Strict CSP headers, Real-time Vector Engine, Dispersion Forecast Model, Zero-CDN Asset Load, and CPCB NAQI calculations in real time.

## Quick Evaluator Test Scenarios

1. **Delhi Family (Kids):** Evaluates evening outdoor play at 17:00 IST, HEPA filtration, and inversion sealing.
2. **Lucknow Bike Commuter:** Evaluates a 14 km morning two-wheeler commute against live PM2.5 and NO₂ readings.
3. **Mumbai Senior Care:** Evaluates early-morning walks and cross-ventilation windows for older adults in a main-road apartment.

## Running & Deploying

- **Zero-Build Static App:** Open `index.html` directly in any modern browser, or deploy via **GitHub Pages** / **Vercel**.
- **Optional Gemini API Key:** Paste a free key from Google AI Studio in the top bar (`sessionStorage` only) to enable live `gemini-2.5-flash` JSON synthesis alongside the built-in grounded scientific engine.
