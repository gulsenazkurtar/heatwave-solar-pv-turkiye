# Heatwaves and Solar PV Performance in Türkiye (Summer 2024)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gulsenazkurtar/heatwave-solar-pv-turkiye/blob/main/heatwave_solar_pv_turkiye.ipynb)

How did the record heatwaves of summer 2024 affect solar PV efficiency and energy yield across different climates in Türkiye?

This project was developed as the final project of the **S4IF – Green and Digital Skills Training Programme** (a joint initiative of the EBRD and UNDP ICPSD) and was selected as one of 15 projects presented at the programme's closing session on 4 December 2026.

## Study area

Five provinces representing different climate types:

| City | Climate |
|---|---|
| Antalya | Mediterranean coast |
| İzmir | Aegean coast |
| Konya | Central Anatolian plateau |
| Diyarbakır | Hot continental |
| Erzurum | High, cold plateau |

## Data & methods

- **Data:** ERA5 reanalysis, accessed via the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (no API key needed)
  - Daily maximum temperature, 1991–2024
  - Hourly 2 m temperature and shortwave radiation, June–August 2024
- **Heatwave definition:** at least 3 consecutive days with Tmax above the calendar-day 90th percentile (15-day window, 1991–2020 baseline), following Perkins & Alexander (2013)
- **Panel temperature:** NOCT model, Tc = T + (NOCT − 20) / 800 × G, with NOCT = 45 °C
- **PV yield:** E = H × [1 − β (Tc − 25)], with temperature coefficient β = 0.4 %/°C (sensitivity range 0.3–0.5 %/°C)

## Results

### 1. Summer 2024 had 3–8 times more heatwave days than normal

![Heatwave days](fig1_heatwave_days.png)

| City | Mean heatwave days (JJA), 1991–2020 | 2024 |
|---|---|---|
| Antalya | 4.8 | **37** |
| İzmir | 4.6 | **22** |
| Konya | 5.3 | **19** |
| Diyarbakır | 5.5 | **21** |
| Erzurum | 6.2 | **21** |

### 2. Heat reduces PV efficiency, but sunny heatwave days still produce more energy

![PV performance](fig2_pv_heatwave.png)

![Table](table1_pv_loss.png)

- On heatwave days, panel temperatures reached about 57–70 °C, and temperature-related efficiency losses rose by **0.3–2.1 percentage points** compared with normal summer days (β = 0.4 %/°C).
- The largest increases were in **Konya** (+2.1 pp) and **Antalya** (+1.8 pp). Antalya had the highest loss overall at 14.4 %.
- Heatwave days were also sunnier, so net daily yield was still slightly higher (6.5–6.9 vs. 6.2–6.6 kWh/kWp). **However, the heat cancelled a significant part of the extra solar energy.**

## Limitations

- Horizontal surface; no panel tilt, orientation or wind cooling
- ERA5 grid-cell values, not on-site measurements
- Simple temperature model, without soiling, inverter or other system losses

## How to run

Open the notebook in Google Colab with the badge above and run all cells. The required libraries are `pandas`, `numpy`, `matplotlib` and `requests`.

## Reference

Perkins, S. E., & Alexander, L. V. (2013). On the measurement of heat waves. *Journal of Climate*, 26(13), 4500–4517.

## Author

**Gülsenaz Kurtar**, MSc Meteorology student, LMU Munich
