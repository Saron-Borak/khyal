# Khyal open data — indoor air readings

Hourly indoor air readings from the [Khyal](https://saron-borak.github.io/khyal) air quality monitor in Phnom Penh, Cambodia.
Published every night by the monitor itself. Browse and download: https://saron-borak.github.io/khyal/data/

**Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share and adapt; please credit
"Khyal air quality monitor (saron-borak.github.io/khyal)". The outdoor PM2.5 column is from the Copernicus
Atmosphere Monitoring Service via [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0) and must be credited to them.

## Files
- `all-hourly.csv` — every hour so far, one row per hour
- `daily/YYYY-MM-DD.csv` — one file per day
- `index.json` — list of days, where the monitor was, and the column descriptions

## Columns
| Column | Unit | Description |
|---|---|---|
| `time_start` | ISO 8601, UTC+07:00 | Start of the hour (Cambodia time). |
| `minutes` | min | Minutes of that hour with readings (60 = complete). |
| `co2_ppm` | ppm | Carbon dioxide, hourly average (Sensirion SCD41). Shows how stale the air is: under 800 good, 800-1,200 moderate, 1,200-2,000 poor, 2,000+ bad. |
| `co2_ppm_min` | ppm | Lowest CO2 reading in the hour. |
| `co2_ppm_max` | ppm | Highest CO2 reading in the hour. |
| `pm1_ugm3` | µg/m³ | PM1.0 fine particles, hourly average (Plantower PMS7003). |
| `pm25_ugm3` | µg/m³ | PM2.5 fine dust inside, hourly average (Plantower PMS7003). WHO 2021 24-hour guideline: 15. |
| `pm25_ugm3_max` | µg/m³ | Highest PM2.5 reading in the hour. |
| `pm10_ugm3` | µg/m³ | PM10 particles, hourly average (Plantower PMS7003). |
| `voc_index` | index 1-500 | VOC index (Sensirion SGP41 gas index algorithm): 100 = this room's usual air, higher = more gases/smells than usual. |
| `nox_index` | index 1-500 | NOx index (Sensirion SGP41): 1 = usual air, higher = more NOx (e.g. combustion). |
| `temp_c` | °C | Air temperature, hourly average (Bosch BME280). |
| `rh_pct` | % | Relative humidity, hourly average (Bosch BME280). |
| `pressure_hpa` | hPa | Air pressure, hourly average (Bosch BME280). |
| `pm25_outdoor_ugm3` | µg/m³ | Outdoor PM2.5 for that hour from the CAMS forecast (Copernicus Atmosphere Monitoring Service via Open-Meteo.com), model value for Phnom Penh - not measured by Khyal. |

## Notes on quality
- Low-cost sensors, not reference instruments. CO2 (SCD41) is the most reliable; PM readings from the PMS7003 can read high in very humid air.
- Impossible values are removed before averaging (e.g. CO2 under 350 ppm, which happened while the CO2 sensor had a power wiring fault until 26 Nov 2026).
- VOC/NOx are relative indexes that learn each room's usual air; the SGP41 was connected on 26 Nov 2026 at 23:33.
- Empty cells mean that sensor had no valid readings in that hour; hours with no readings at all are left out.
- `place` in index.json says where the monitor was on each day (a home test room before the classroom pilot).

Last updated: 2026-11-27T02:59+07:00
