# Input-shape reconnaissance (no candidate answers computed)

Inspected 2026-07-11 before candidate generation. This records only schemas, archive members, byte sizes, supplied coverage, and join keys. No candidate statistic, distribution, effect, or hypothesis answer was computed.

## Pinned inputs

| Kaggle slug | downloaded archive SHA-256 | members / schema |
|---|---|---|
| `berkeleyearth/climate-change-earth-surface-temperature-data` | `d43eb24148c7ea1451ede2e6c742b5177eff2a4255ae2edbb42a3d9c86a6a656` | `GlobalTemperatures.csv`: date; land mean/max/min and corresponding uncertainty; land+ocean mean and uncertainty. City and major-city: date, mean, uncertainty, city, country, latitude, longitude. Country: date, mean, uncertainty, country. State: analogous state/country table. |
| `sudalairajkumar/daily-temperature-of-major-cities` | `107d8d7f998c4f535b410b77f2b3fceae3cb630a54880299f1d705b7e7925ef6` | `city_temperature.csv`: region, country, state, city, month, day, year, average temperature. Fahrenheit; `-99` is missing and must be removed before conversion. |

The Berkeley archive has five CSV members; the daily archive has one. Supplied coverage is monthly through 2013-09 (some series reaching the eighteenth century) and daily 1995–2020. Feasible joins are normalized city-country plus month; geographic work can parse Berkeley latitude/longitude strings. The daily table has no uncertainty column or coordinates, so uncertainty-aware cross-source work must carry Berkeley uncertainty and treat daily sampling error separately. Entity-name ambiguity, partial endpoint years, changing panel composition, and daily sentinel cleaning are mandatory audit dimensions.

Acquisition commands:

```bash
kaggle datasets download -d berkeleyearth/climate-change-earth-surface-temperature-data
kaggle datasets download -d sudalairajkumar/daily-temperature-of-major-cities
sha256sum *.zip
unzip -l *.zip
```
