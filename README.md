# VSI.TOURS European Hub Travel Price & Package-vs-DIY Open Dataset

**100% real-data open dataset** tracking live tour-operator package prices across **10,500+ active resort hotels** departing four Eastern/Central European hubs (**Warsaw WAW/WMI, Krakow KRK, Chisinau RMO, Bucharest OTP**), paired with **dual-API verified Package vs DIY comparisons** (0% synthetic DIY numbers).

- Interactive Index: **[https://vsi.tours/compare](https://vsi.tours/compare)**
- Live Package vs DIY Calculator: **[https://vsi.tours/en/calculator](https://vsi.tours/en/calculator)**
- Departure Hub Analytics: [Warsaw](https://vsi.tours/from/warsaw) · [Krakow](https://vsi.tours/from/krakow) · [Chisinau](https://vsi.tours/from/chisinau) · [Bucharest](https://vsi.tours/from/bucharest)
- Live Endpoints: [`https://vsi.tours/api/benefit-index.json`](https://vsi.tours/api/benefit-index.json) · [`https://vsi.tours/data/benefit-index.csv`](https://vsi.tours/data/benefit-index.csv)

---

## Methodology (Zero Synthetic DIY Estimates)

1. **`live_market_median_package_uah`:** Median 7-night tour-operator package price (2 adults, flight + hotel + transfer + basic insurance) aggregated daily from live operator feeds across 18+ resort countries.
2. **`live_api_verified_pairs` & `live_api_*` columns:** Strictly pairs where **both** standalone components succeeded via live external APIs on the same hotel, dates, and occupancy:
   - Live standalone hotel rate via Travala API (`hasLiveFlight=true && hasLiveHotel=true`)
   - Live standalone round-trip flight fare via Travelpayouts/Aviasales Data API + standard transfer & insurance
   - Countries without dual-API checks remain empty (`null`), never filled with synthetic estimates.

---

## Files

- `data/latest.csv` — latest monthly snapshot (UTF-8 CSV, ready for pandas / Excel / Datawrapper / Kaggle)
- `data/latest.json` — full JSON payload including hub metadata, methodology, and monthly dynamics
- `data/history/YYYY-MM.csv` — immutable monthly archive updated automatically via GitHub Actions on the 2nd of every month

---

## License & Attribution

Published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
You are free to use, chart, and republish this dataset in articles, research, or dashboards with attribution:

> Source: [VSI.TOURS Travel Price Index](https://vsi.tours/compare)
