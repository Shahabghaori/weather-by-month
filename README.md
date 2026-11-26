# 🌤️ Weather By Month

> **WeatherSpark-style "Weather By Month" climate charts** for any city, generated from free hourly reanalysis data.

[![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Data: Open-Meteo](https://img.shields.io/badge/data-Open--Meteo-2E8B57.svg)](https://open-meteo.com/)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](#-quick-start)

One notebook → one figure. It downloads ~10 years of hourly weather for a city,
turns it into day-of-year climatologies, and renders a single dark-themed
"weather by month" panel chart:

- ☁️ **Cloud cover** — share of hours that are clear → overcast
- 🌧️ **Precipitation** — smoothed daily rainfall curve
- 💧 **Humidity comfort** — dew-point bands from comfortable → muggy → oppressive
- 🌡️ **Temperature seasons** — a coloured bar of "cool / warm / hot / sweltering" stretches
- 🏖️ **Beach / pool score** — 0–10 comfort index, with the best 25 % of days highlighted

![Islamabad weather by month](docs/islamabad_weather_by_month.png)

---

## ✨ Features

- **Zero API keys.** Uses the free [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) archive.
- **Fast re-runs.** Hourly data is cached to a local CSV after the first download.
- **Smooth, not noisy.** Day-of-year climatologies are Gaussian-smoothed and interpolated with cubic splines (wrapping across the year boundary) so the curves look like climate, not weather.
- **Leap-day safe.** Feb 29 is dropped so every year maps onto exactly 365 days.
- **Publishable output.** Saves a 1054×520 px PNG plus a full XLSX of the raw hourly data.
- **Colab-native.** Automatically triggers `files.download()` when run in Colab, and quietly saves locally elsewhere.
- **One-line city swap.** Change four constants to re-target any city on Earth.

---

## 🚀 Quick start

### Google Colab (easiest)

1. Open `weather_by_month.ipynb` in Colab.
2. `Runtime ▸ Run all`.
3. The PNG and XLSX download automatically.

### Local

```bash
git clone https://github.com/<your-user>/weather-by-month.git
cd weather-by-month
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab weather_by_month.ipynb
```

Or run headless:

```bash
jupyter nbconvert --to notebook --execute weather_by_month.ipynb --output out.ipynb
```

---

## ⚙️ Configuration

Everything lives in the `CONFIG` block at the top of the notebook:

```python
CITY      = "Islamabad"
LAT, LON  = 33.68, 73.04
TZ_NAME   = "Asia/Karachi"
YEAR_FROM, YEAR_TO = 2015, 2025
```

| Constant | Meaning |
|---|---|
| `CITY` | Title text + output filenames |
| `LAT`, `LON` | Decimal degrees passed to Open-Meteo |
| `TZ_NAME` | IANA timezone (`"Europe/Lisbon"`, `"America/Lima"`, …) |
| `YEAR_FROM` / `YEAR_TO` | Inclusive archive range (keep ≥ 5 years for a stable climate signal) |

Also tunable:

| Constant | Effect |
|---|---|
| `CLOUD_EDGES` | Cloud-cover bin edges in % |
| `DEW_EDGES_F` | Dew-point bin edges in °F |
| `TEMP_EDGES_F`, `TEMP_NAMES` | Daily-high bins + their labels |
| `BEACH_TEMP_X`, `BEACH_TEMP_Y` | Apparent-temperature comfort window (°C) for the beach score |
| `BEACH_CLOUD_PENALTY`, `BEACH_RAIN_FACTOR` | How much clouds / rain degrade the score |
| `BEST_QUANTILE` | Cut-off for the "best days" highlight (default top 25 %) |
| `gaussian_filter1d` `sigma` values | Smoothing strength per panel |

**Swap the city in 30 seconds:** change `CITY`, `LAT`, `LON`, `TZ_NAME`, and optionally delete the stale `*_hourly_*.csv` cache so fresh data is pulled.

---

## 📊 Output

| File | Contents |
|---|---|
| `<city>_weather_by_month.png` | The rendered chart (1054 × 520 px, 100 dpi) |
| `<city>_hourly_<from>_<to>.csv` | Cache of the downloaded hourly data |
| `<city>_weather_data.xlsx` | Same data as a spreadsheet |

---

## 🔬 How it works

The pipeline is four steps: **fetch → prep → climatology → draw.**

### 1. Fetch
For each year, a request to `archive-api.open-meteo.com/v1/archive` pulls
`temperature_2m, apparent_temperature, dew_point_2m, cloud_cover, precipitation, is_day`.
HTTP 429s are retried with backoff. The result is cached to CSV.

### 2. Prep
Rows with missing values are dropped, Feb 29 is removed, and a leap-year-free
`doy` (1–365) is attached.

### 3. Climatology
Each panel is a **fraction of time** or **daily mean** per day-of-year, then
smoothed with a Gaussian filter (`mode="wrap"`) and interpolated across the
year boundary with a periodic cubic spline:

| Panel | Quantity | Unit handling |
|---|---|---|
| Cloud | fraction of hours per cloud bin, per day | — |
| Precip | mean hourly mm → ×24 → 31-day rolling mean → inches | ÷ 25.4 |
| Humidity | fraction of hours per dew-point bin | dew point → °F |
| Temperature | mean daily maximum | °C → °F |
| Beach | apparent temp → comfort curve × cloud penalty × rain penalty | °C |

### 4. Beach / pool score
Apparent temperature is mapped through `[18, 27, 34, 46] °C → [0, 1, 1, 0]`
(i.e. peak comfort between 27 °C and 34 °C, tapering off either side), then
multiplied by up to a 50 % cloud penalty and a 0.25× rain penalty, averaged per
day, smoothed, and scaled to 0–10.

---

## 🧱 Project structure

```
weather-by-month/
├── weather_by_month.ipynb   # the whole pipeline + chart
├── docs/                    # sample render(s)
├── requirements.txt
├── LICENSE
└── README.md
```

The notebook is organised into clearly labelled sections:
`CONFIG` → `LAYOUT` → `DATA` → `DRAWING HELPERS` → `FIGURE` → `main()`.
Helpers (`px`, `curve`, `fractions`, `stack`, `tag`) are pure functions, so
extracting them into a `.py` module later is straightforward.

---

## 📝 Notes & caveats

- **`data` vs `climate`.** The chart shows *typical* conditions, not a forecast. Ten years of reanalysis is enough for a smooth shape but will not capture rare extremes.
- **Reanalysis, not a weather station.** Open-Meteo's archive is model-based reanalysis on a grid cell — it may differ from an on-site thermometer, especially in complex terrain.
- **Rate limits.** The archive endpoint is generous but free; a 10-year pull is ~10 requests. Keep the CSV cache in place to avoid re-downloading.
- **`is_day` filtering.** The beach score only uses daytime hours, so it reflects "how it feels when you'd actually be outside".
- **Colour palettes** are hand-picked (and non-standard) — tweak `TEMP_COLORS`, `CLOUD_COLORS`, `HUMID_COLORS` to taste.

---

## 🗺️ Roadmap

- [ ] Extract the notebook into an importable `weather_by_month/` package + CLI (`python -m weather_by_month --city Lisbon`)
- [ ] Batch mode: render a grid of cities for comparison
- [ ] Optional "wind" and "snow" panels
- [ ] Export vector (SVG/PDF) alongside PNG
- [ ] GitHub Actions job that re-renders the sample chart monthly

---

## 🤝 Contributing

Issues and PRs welcome. If you generate a chart for a new city, feel free to
add it to `docs/` and link it below.

<details>
<summary>Gallery of cities</summary>

| City | Chart |
|---|---|
| Islamabad, PK | *(sample above)* |

</details>

---

## 📄 License

[MIT](LICENSE) — do whatever you like, attribution appreciated.

## 🙏 Acknowledgements

- **[Open-Meteo](https://open-meteo.com/)** for the free, key-less historical weather API.
- **[WeatherSpark](https://weatherspark.com/)** for the original chart concept that inspired this layout.
- Built with `numpy`, `pandas`, `scipy`, and `matplotlib`.
