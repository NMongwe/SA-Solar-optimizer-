# ☀️ ModelForge Hub — SA Solar Optimizer

**From Equation to Impact**

A free, South African solar planner that uses **real NASA POWER data** to compare a **Fixed Tilt** roof vs a **Monthly Adjusted Tilt** roof — and tells you if adjusting your panels is actually worth it.

Built by **Ntusani & Nontando — University of Zululand (UniZulu)**
Part of **ModelForge Hub**.

> Live demo: **Add your Vercel link here**
> Example: https://sa-solar-optimizer.vercel.app

---

## ✨ What It Does

- 📍 **All 9 provinces + 300+ SA towns** — with real lat/lon coordinates
- 📡 **Real NASA POWER data** — `ALLSKY_SFC_SW_DWN` monthly climatology
- ⚙️ **Your system** — System size (kW), efficiency %, Eskom price (R/kWh)
- 📊 **3 Charts:**
    1. NASA solar resource by month
    2. Optimal tilt by month vs your fixed tilt
    3. Fixed vs Adjusted energy you actually get (kWh/month)
- 📋 **Full breakdown table** — NASA sun, optimal tilt, fixed kWh, adjusted kWh, extra gain
- 💡 **Smart recommendation:**
    - Gain < 2% → Keep it FIXED, don't climb on the roof
    - Gain 2–5% → Adjust only 2x per year (Summer / Winter)
    - Gain > 5% → Adjust monthly if you can
- 🧮 **Rand savings** — kWh/year converted to R/year saved

---

## 🧠 How The Model Works

For each month:

- `Fixed Tilt` = average of the 12 monthly optimal tilts
- `Optimal Tilt` = `|Latitude| + Declination × 0.5`, clamped to 5°–45°
- `Declination` uses a standard monthly table for South Africa
- Loss factor ≈ **0.4% per degree** your tilt is off from optimal

This is a **planning estimate**, not an installation design. It does not account for shading, roof orientation, inverter clipping, or hourly weather.

---

## 🚀 Run It Locally

No install needed. It's just one HTML file.

1. Download `index.html` + `logo.jpg`
2. Put them in the same folder
3. Double-click `index.html`

Or with Python:
```bash
python -m http.server 8000
# then open http://localhost:8000