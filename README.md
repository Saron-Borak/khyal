# ខ្យល់ Khyal — classroom air quality monitor

**Live demo: https://saron-borak.github.io/khyal**

Khyal (ខ្យល់, "air") is an indoor air quality monitor for classrooms and offices in Cambodia. It measures CO₂, fine dust (PM2.5), temperature and humidity, and tells teachers in Khmer **when to open the windows and for how long**, using open data about the air outside.

The demo page shows the live screen of the prototype, a Raspberry Pi 5 with a Sensirion SCD41 (CO₂), BME280 (°C, %) and Plantower PMS7003 (PM). It is only online while the Pi is switched on.

## What's on the live demo
- **Screen**: CO₂ gauge, advice and reason in Khmer (EN button), readings, 1-hour CO₂ trend with a 15-minute forecast, and the best time to air the room.
- **History** (`/history`): day, week, month, 6-month and year views for every sensor, like a phone's health app.
- **Open data** (`/open`): what Khyal uses and what it shares.
- **Telegram**: [@KhyalAQ_bot](https://t.me/KhyalAQ_bot) sends classroom alerts, plus a daily heat & smoke outlook for any place or school (`/outlook`, `/school`).

## Open data
| Data | Used for | Licence |
|---|---|---|
| Copernicus CAMS air-quality forecast, via [Open-Meteo](https://open-meteo.com/) | Outdoor PM2.5, best time to air, smoke warnings, outlook | CC BY 4.0 |
| [Open-Meteo](https://open-meteo.com/) weather forecast | Cooler hours to air, heat and UV outlook | CC BY 4.0 |
| Open-Meteo geocoding (GeoNames) | Place names for `/outlook` | CC BY 4.0 |
| [School locations 2012](https://data.opendevelopmentcambodia.net/dataset/school-of-cambodia-2012), MoEYS via OCHA/HDX, published by Open Development Cambodia | `/school` outlook for teachers | Creative Commons Attribution |

Air quality data by Open-Meteo.com, Copernicus Atmosphere Monitoring Service. Weather data by Open-Meteo.com.

## How this page reaches the Pi
The Pi is at home, behind a normal router. A free Cloudflare quick tunnel gives it a public `https://…trycloudflare.com` address, which changes whenever the Pi restarts. The Pi writes its current address to [`live.json`](live.json). This page reads that file, checks that the Pi answers, and shows the live screen; otherwise it says the monitor is offline.

Built by Kyoo (Saron Borak) for the Open Data × AI Venture Hackathon 1.0, Phnom Penh, December 2026.
