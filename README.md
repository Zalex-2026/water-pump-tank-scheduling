# Pump-tank scheduling under demand uncertainty

A small learning project built to prepare for research on water-energy flexibility in urban water systems.

## Question
Can a pump schedule that follows daytime (solar) hours keep a storage tank within its limits when demand is uncertain?

## Stage 1: Fixed schedules and a feedback rule (`pump_tank_uncertainty.ipynb`)

**Method**
- EPANET 2.2 model (`UDG1_pump_tank_v2.net`): reservoir, pump, tank (limits 0.5 to 5 m) and a demand node with a daily pattern.
- Python model of the same tank, run in Google Colab: 200 random demand runs, with demand varying by about 15%.
- Search over pump start and end hours, plus a simple feedback rule.

**Results**
- Fixed schedule 8:00 to 17:00 in EPANET: tank level stayed between about 1.3 and 3.1 m over 24 hours.
- Best fixed schedule under uncertain demand: 7:00 to 15:00, but about 12% of runs still broke a limit.
- Feedback rule (pump on below a low level, off above a high level): 0% of 200 runs broke a limit for all nine low/high combinations tested, using about 7 to 9 pump hours per day.

![EPANET tank level](epanet_tank_level.png)
![Uncertainty, 13% case](colab_tank_uncertainty_13pct.png)
![Uncertainty, 24% case](colab_tank_uncertainty_24pct.png)
![Schedules ranked](colab_tank_uncertainty_ranked.png)
![Fixed schedule results](colab_schedule_results.png)
![Feedback rule results](colab_feedback_results.png)

## Stage 2: Solar control rule, stress-tested (`pump_tank_solar_rule.ipynb`)

Stage 1 showed the feedback rule works under normal demand. Stage 2 asks whether it still holds with a smaller tank (12 m diameter), higher and more uncertain demand, and longer horizons, and how much pumping stays in solar hours.

**Method:** Monte Carlo simulation, 1000 runs per scenario, 30-day horizon. Stress case: demand 20% higher on average (SD 0.20). Failure = tank level below 0.5 m or above 5.0 m at any time.

**Final rule:** emergency level 1.4 m, high level 4.0 m.

| 30-day runs | Normal demand | Stress demand (+20%) |
|---|---|---|
| Failures | 0 / 1000 | 0 / 1000 |
| 95% upper bound | 0.4% | 0.4% |
| Pump hours/day | 7.8 | 9.3 |
| Pumping in sun | 76% | 71% |
| Off-sun pumping | 1.8 h/day | 2.7 h/day |

**Key findings**
- Rules that pass short normal-demand tests can fail under stress. Emergency levels ≤ 1.2 m failed in 30-day runs, but only under sustained demand ~70% above normal.
- A high level of 4.5 m caused frequent overflow, so 4.0 m is the practical maximum.
- Off-sun pumping (1.8–2.7 h/day) sets the backup power requirement. Raising sun use further needs hardware changes (more PV, larger pump or tank), not threshold tuning.

**Assumptions:** demand scale drawn once per run and held for 30 days; fixed random seed (`default_rng(1)`) for reproducibility. Full results: `pump_tank_final_rule.xlsx`.

## Files
| File | Contents |
|---|---|
| `UDG1_pump_tank_v2.net` | EPANET 2.2 model |
| `pump_tank_uncertainty.ipynb` | Stage 1: schedules and feedback rule |
| `pump_tank_solar_rule.ipynb` | Stage 2: solar rule stress tests |
| `pump_tank_final_rule.xlsx` | Stage 2 results table |
| `epanet_tank_level.png` | EPANET tank level, fixed 8:00–17:00 schedule |
| `colab_schedule_results.png` | Fixed-schedule search under uncertain demand |
| `colab_feedback_results.png` | Feedback rule results |
| `colab_tank_uncertainty_13pct.png` | Tank level under uncertain demand (13% case) |
| `colab_tank_uncertainty_24pct.png` | Tank level under uncertain demand (24% case) |
| `colab_tank_uncertainty_ranked.png` | Schedules ranked highest to lowest |
