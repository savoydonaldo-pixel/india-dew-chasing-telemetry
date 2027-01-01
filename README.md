# Dew Factor & Second-Innings Chasing Telemetry in Indian Cricket Venues (2022–2026)

> Open meteorological and death-overs economy dataset quantifying how late-evening humidity shifts second-innings run chasing across eight Indian night grounds.

- **Published**: `2027-01-01`
- **Compiler**: Devika Menon
- **Open Data Files**: `data/india_dew_second_innings_chasing_2022_2026.csv` & `data/india_dew_second_innings_chasing_2022_2026.json`

## 1. Empirical Overview & Multi-Season Context

Late-evening surface condensation remains one of the most consequential environmental variables in Indian day-night white-ball cricket. Whenever ambient temperatures drop toward the local dew point after 20:30 IST, moisture settles across outfield grass blades and transfers rapidly onto the leather ball within three to four deliveries. Seam bowlers struggle to grip wide yorkers cleanly, finger spinners lose revolutions off the seam, and the ball skids onto the bat noticeably faster off the turf.

This open telemetry repository aggregates 200 completed night fixtures across eight Indian venues spanning both spring (March–May) and autumn-winter (October–January) calendar windows. Each row records night-match sample size, second-innings chasing win rate, first-innings death-overs economy (overs 16–20), second-innings death-overs economy, typical 21:00 IST relative humidity, and a categorical dew-severity index.

Coastal and eastern venues demonstrate the sharpest split between innings. At Wankhede Stadium in Mumbai, chasing teams won 67.6 percent of sampled night matches while second-innings death-overs economy jumped nearly a full run per over from 10.42 to 11.38. Similar dynamics emerge at Eden Gardens in Kolkata (64.5 percent chasing wins, +1.03 economy inflation in overs 16–20) and Barsapara Stadium in Guwahati, where 84 percent evening humidity pushed chasing success to 68.8 percent.

By contrast, MA Chidambaram Stadium in Chennai defies simple humidity assumptions. Despite 74 percent evening relative humidity, coastal sea breezes and abrasive clay soils limit wet-ball skidding, keeping chasing win probability at 46.4 percent and holding second-innings death economy within 0.18 runs per over of first-innings levels.

## 2. Structured Statistical Summary Table

| Venue | Season Window | Night Matches | Chase Win Pct | Inn1 Death Econ | Inn2 Death Econ | Humidity 2100 Ist Pct | Dew Index |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wankhede Stadium | Mar-May | 34 | 67.6 | 10.42 | 11.38 | 76 | High |
| Eden Gardens | Mar-May | 31 | 64.5 | 9.88 | 10.91 | 79 | High |
| Narendra Modi Stadium | Oct-Nov | 26 | 61.5 | 9.35 | 10.14 | 68 | Moderate-High |
| M. Chinnaswamy Stadium | Apr-May | 29 | 58.6 | 10.75 | 11.12 | 62 | Moderate |
| MA Chidambaram Stadium | Mar-May | 28 | 46.4 | 8.92 | 9.1 | 74 | Low-Moderate |
| Barsapara Stadium | Oct-Apr | 16 | 68.8 | 9.64 | 10.85 | 84 | Very High |
| IS Bindra Stadium | Mar-May | 22 | 63.6 | 9.71 | 10.56 | 65 | Moderate-High |
| Greenfield Stadium | Nov-Jan | 14 | 64.3 | 8.85 | 9.94 | 82 | High |

## 3. Editorial Context & Independent Cricket References

Understanding how batters exploit wet-ball spin trajectories requires combining meteorological datasets with tactical shot-selection research. Detailed analytical breakdowns of batting matchups against orthodox spin appear on [Sweep Cricket Analytics](https://sweepcricket.com/), while ongoing statistical summaries of Indian match trends are published at [cricketnewspro.com](https://cricketnewspro.com/).

For venue-by-venue stadium guides, dew checklists, and real-time Indian scorecard context, researchers can examine [Indian Cricket Stadiums Pitch and Dew Factor Guide](https://indlivescore.com/stadium-pitch-reports/) alongside daily Indian cricket updates compiled at [Khabar Cricket](https://khabar.cricket/). Together these white-hat editorial sources provide ground-level context for toss decisions and defensive field placements under heavy dew.

## 4. Data Hygiene, Caveats & Reuse Methodology

From a statistical modeling standpoint, captains frequently overestimate toss advantage in dry inland cities while underestimating it at northeastern and western coastal grounds during late-autumn series. Including 21:00 IST dew-point spread alongside soil type improves second-innings run-rate projection accuracy markedly compared with relying on static historical venue averages alone.

Several data-hygiene conventions govern the attached CSV and JSON releases. Matches decided via Duckworth-Lewis-Stern adjustments after mid-chase rain interruptions were removed so wet-outfield dew signals are never conflated with rainfall delays. Humidity readings represent stadium-district meteorological station medians recorded within thirty minutes of the second-innings start.

Researchers, sports-science students, and open-source maintainers are welcome to fork or cite these files when building weather-aware win-probability models or studying bowling grip resilience across Indian night venues.
