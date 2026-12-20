# Project Context & Handoff: River Corrib Level & Flow Monitor (`corrib-levels`)

* **Created:** December 12, 2026
* **Last Updated:** December 20, 2026
* **Location / Domain:** Galway, Ireland — River Corrib rowing safety & conditions dashboard for outings between **Tribesmen Rowing Club** (below the Galway Barrage / Salmon Weir), **Dangan**, and **Lough Corrib**.
* **Stack:** Python 3.11 (`monitor.py`), static HTML5/Canvas + vanilla JS (`index.html`), JSON state store (`data.json`), GitHub Actions (`.github/workflows/check.yml`), GitHub Pages hosting, and **ntfy.sh** push notifications.

---

## 1. Core Objectives & Rowing Context
1. **Pre-Outing Decision Support:** Provide rowers and coaches with an at-a-glance web dashboard and daily morning mobile briefing (`07:00 Europe/Dublin`) covering water levels, rate of change, estimated river flow (`m³/s`), water temperature (`°C`), and Galway Barrage sluice gate activity.
2. **Primary Route Benchmark:** Standard outings launch from **Tribesmen Rowing Club** (below the weir), lock/pass upstream toward **Dangan (`30098`)** (roughly halfway to Lough Corrib), and return. Dangan is therefore the primary benchmark for upstream river conditions and water temperature.
3. **Zero-Cost, Zero-Backend Architecture:** Everything runs serverless via GitHub Actions committing `data.json` back to `main`, served statically via GitHub Pages with no external database or paid servers.

---

## 2. Monitored OPW Stations & Sensors (`waterlevel.ie`)
Polled from OPW 24-hour CSV endpoints (`https://waterlevel.ie<STATION_ID>_<SENSOR>.csv`, logged every 15 minutes):

| Station Name | OPW ID | Sensors | Role & Local Calibration (`p50` / `p90` / `p95` / `max_rec`) |
| :--- | :--- | :--- | :--- |
| **Dangan** | `30098` | `0001` (Level), `0002` (Temp) | Upper training stretch & primary temp (`0.45 / 0.72 / 0.85 / 1.25 m`) |
| **Quincentennial Bridge** | `30096` | `0001` (Level), `0002` (Temp) | Mid-course stage & flow estimation baseline (`0.55 / 0.80 / 0.92 / 1.30 m`) |
| **Barrage Upstream** | `30099` | `0001` (Level), `0002` (Temp) | Headwater pool above Salmon Weir (`0.22 / 0.42 / 0.55 / 0.85 m`) |
| **Barrage Downstream** | `30097` | `0001` (Level) | Tidally influenced tailwater below weir (`1.50 / 2.45 / 2.75 / 3.20 m`) |

---

## 3. Core Logic & Algorithms Implemented in `monitor.py`
1. **Flow Estimation (`estimate_flow_m3s`):**
   * Uses power-law stage–discharge approximation on Quincentennial Bridge (`30096`):
     $$Q = 165.0 \times (h - 0.10)^{1.65}$$
     (clamped at `15.0 m³/s` when $h \le 0.15\text{ m}$).
   * Mapped into 7 descriptive stream bands (`NORMAL / LIGHT STREAM <50%` up to `EXTREME / RECORD FLOOD ≥208 m³/s`).
   * **Known Caveat:** Barrage gate openings create backwater/drawdown effects where stream velocity rises while upstream stage stays flat or drops; stage-only flow is an order-of-magnitude indicator (~±15–30%), not an official OPW gauging.
2. **Barrage Gate-Opening Detection:**
   * Flags probable sluice gate opening when **Barrage Downstream (`30097`)** rises by `≥ 8.0 cm/hr` while **Barrage Upstream (`30099`)** changes by `≤ +1.5 cm/hr`.
   * Fires a high-priority `ntfy.sh` alert once when crossing upward across the `8.0 cm/hr` threshold.
3. **High-Water Threshold Alerts (With Cooldown):**
   * Fires a high-priority `ntfy.sh` alert only when `30098`, `30096`, or `30099` crosses upward into a higher severity rank (`HIGH >90%`, `VERY HIGH >95%`, `AT/ABOVE RECORD MAX`).
4. **Resilient Daily Morning Briefing (`07:00 Europe/Dublin`):**
   * Uses `ZoneInfo("Europe/Dublin")` for automatic GMT/IST handling and stamps every notification with local Irish date/time.
   * Triggers on the first run where `now_local.hour >= 7` AND `last_morning_report_date != today_local_str` (persisted in `data.json`), eliminating missed briefings when cron runs are delayed.
5. **Water Temperature (`0002`):**
   * Fetches sensor `0002` for `30098`, `30096`, and `30099`, computing both **Dangan (`30098`)** and the **3-station upstream average**, plus a 24-hour aligned time series (`history_24h`).

---

## 4. Frontend Dashboard (`index.html`)
* Zero-dependency HTML5 + Canvas UI fetching `data.json?t=<timestamp>`.
* **Overview Banner:** Estimated discharge (`m³/s`), stream band, Dangan water temp (`°C`) + upstream average + 24h delta, and Barrage gate status badge.
* **4 Station Cards:** Current level (`m`), percentile band, 1-hour delta (`cm`), and 24-hour delta (`cm`).
* **Dual-Axis 24-Hour Water Level Chart:** Left Y-axis scales `30098`, `30096`, and `30099` (`0.05 m` grid steps); Right Y-axis scales `30097` (dashed red line, `0.20 m` grid steps) so ~1.5–2.5 m Galway Bay tides do not flatten subtle upstream changes.
* **24-Hour Water Temperature Chart:** Plots Upstream Average (solid teal) and Dangan (dashed sky blue) across 97 15-minute intervals.

---

## 5. Issues Encountered & Resolved
1. **Barrage Downstream (`30097`) False `RECORD MAX` Alerts:** Initial `max_rec` (`2.10 m`) was below normal Galway Bay high tides (`2.16–2.35 m`). Resolved by recalibrating `30097` thresholds (`p50: 1.50`, `p90: 2.45`, `p95: 2.75`, `max_rec: 3.20`) and moving `30097` onto a secondary Y-axis.
2. **Missed 07:00 Morning Notifications:** Narrow `minute < 15` check failed when GitHub Actions delayed runs. Resolved by tracking `last_morning_report_date` inside `data.json`.
3. **GitHub Actions Free-Tier Cron Stalling (ACTIVE / IN PROGRESS):**
   * GitHub's `schedule:` cron (`*/15`, `*/30`, and `7,37 * * * *`) repeatedly stalled for hours without firing on this repo.
   * **Planned Fix (Next Step):** Trigger `.github/workflows/check.yml` externally every 30 minutes via **cron-job.org** hitting the GitHub REST API (`POST https://github.com<USER>/corrib-levels/actions/workflows/check.yml/dispatches` with a fine-grained PAT having `Actions: Read and write`), and set `is_manual_test = False` in `monitor.py` so `workflow_dispatch` runs update `data.json` silently without sending notifications every 30 minutes.

---

## 6. Next Steps & Future Enhancements
1. **Verify Reliable 30-Minute Scheduling:** Confirm whether GitHub cron has stabilized or complete the **cron-job.org** API trigger setup + set `is_manual_test = False` in `monitor.py`.
2. **Spring Tide vs. Gate Opening Refinement:** Monitor `30097` across spring high tides to verify whether `DS_GATE_SPIKE_CM_HR = 8.0` produces false positives during peak tidal inflow, and if needed, cross-reference predicted Galway tide tables or tighten the upstream drawdown check.
3. **Empirically Calibrate Stage–Discharge Constants:** Compare `estimate_flow_m3s` against historical OPW Hydro-Data gaugings (`30061` Wolfe Tone Bridge / `30098` Dangan) to refine `C = 165.0` and `b = 1.65`.
4. **Optional Club Distribution:** Evaluate WhatsApp group integration documented in `WHATSAPP_OPTION.md`.
