# RiskER

A chest strap and a nurse dashboard that rank ER waiting-room patients by who should be rechecked next. After triage, patients can wait a long time without a second set of vitals, and some get worse in that time. Most monitors use the same alarm limits for everyone; RiskER adjusts them to each patient and looks 15 minutes ahead.

Built with Peyton Nagle at LA Hacks ([Devpost](https://devpost.com/software/risker)). It is a research prototype, not a medical device.

## How it works

1. **Wearable.** A Polar H10 strap streams heart rate and beat-to-beat intervals over Bluetooth; breathing rate is estimated from those intervals. SpO2 and temperature are simulated.
2. **Ingest.** Strap and simulator readings are merged into a 30-second window per patient.
3. **Limits per patient.** Each vital starts from a normal range for people of the same age, sex and conditions (heart rate and blood pressure from quantile regression on NHANES 2017-2020, the rest from published reference ranges and NEWS2). While the patient waits, the range narrows toward their own baseline. It never widens.
4. **Context adjuster.** An LLM (StepFun step-5-preview) reads the intake notes and proposes stricter limits from a fixed list of seven rules. Code drops any proposal that would loosen a limit or whose quote is not word for word in the chief complaint. Without an API key it falls back to the rules that fire from structured fields only.
5. **Scoring and forecast.** NEWS2 on the windowed vitals, plus a LightGBM model trained on MIMIC-III minute data that forecasts each vital's worst value over the next 15 minutes. If the cautious (10th percentile) forecast crosses a danger limit, it raises a warning with a reason such as "SpO2 may reach 90% within 15 min".
6. **Alerts.** A condition has to persist for a set window before it alerts (2 minutes for danger, 10 for warning), so one noisy reading does not page anyone.
7. **Dashboard and agent.** A React board shows every patient, their trends and the reason for each alert. A Fetch.ai agent lets a nurse ask "Who needs a recheck right now?" from ASI:One through read-only tools.

## Results

All evaluations are on ICU data (eICU, MIMIC-III), where patients are much sicker than in a waiting room, so absolute alert rates overstate what a waiting room would see.

| Component | Evaluation | Result |
|---|---|---|
| 15-minute forecast | Fresh MIMIC-III patients not used in training | Error 26-54% below a no-change baseline; cautious forecasts exceeded 9.4-11.2% of the time against a 10% target |
| Forecast as an alarm | 203 fresh patients, shipped cutoff | 87% of danger events had an alert in the 20 minutes before onset, at 1.6 alerts per hour, 83% of which were not followed by an event |
| Alert persistence windows | 1,945 eICU stays | Survivor alerts per hour fell from 3.47 with no windows to about 2.4; all 167 non-survivors still alerted |
| LLM context adjuster | 70 held-out labeled intake cases | 69/70 exact; precision 1.00, recall 0.98; no attempt to loosen a limit got through |

The full evidence for each modelling choice, including what was tried and dropped, is in `notes/decisions.md`.

## Limitations

- Training and tuning data are from ICUs, not waiting rooms; the alert budget for a real waiting room is unknown.
- Only heart rate and breathing come from the strap. SpO2 and temperature are simulated, and blood pressure is a single triage reading.
- Most forecast alerts are false alarms at the shipped cutoff. The fresh-patient test used about a third of the planned second batch.
- The adjuster test cases were drafted and labeled with an LLM and spot-checked by hand on a 20-case sample, so the near-perfect score is likely optimistic.

## Running it

Requires Python 3.12 with [uv](https://docs.astral.sh/uv/) and Node 20.19 or newer. The strap and all API keys are optional: the built-in simulator supplies patients, and without a StepFun key the adjuster uses structured rules only.

```bash
uv sync
cp .env.example .env    # optionally add STEPFUN_API_KEY
uv run --env-file .env uvicorn backend.app:create_app --factory --port 8000
```

In a second terminal, start the dashboard and open the URL Vite prints:

```bash
cd frontend
npm ci
npm run dev
```

Tests:

```bash
uv run pytest
```

Optional pieces:

- Live strap: `uv run --env-file .env python -m receiver.main` (close the Polar phone app first so it does not hold the connection).
- Fetch.ai agents: `uv sync --all-groups`, then see `agent/README.md`. Needs ASI:One and Agentverse keys.
- Retraining: the scripts in `training/` download eICU and MIMIC-III from PhysioNet and NHANES from the CDC into `data/raw/`. Fitted models are already committed in `models/`.

Code is in `backend/` (ingest, risk engine, alerts, adjuster, simulator), `frontend/` (dashboard), `receiver/` (strap), `training/` (model fitting) and `agent/` (Fetch.ai agents). Interface contracts are in `notes/component-map.md`.
