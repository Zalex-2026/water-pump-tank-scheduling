# Pump-tank scheduling under demand uncertainty

A small learning project built to prepare for research on water-energy flexibility in urban water systems.

## Question
Can a pump schedule that follows daytime (solar) hours keep a storage tank within its limits when demand is uncertain?

## Method
- EPANET 2.2 model: reservoir, pump, tank (limits 0.5 to 5 m) and a demand node with a daily pattern.
- Python model of the same tank, run in Google Colab: 200 random demand runs, with demand varying by about 15%.
- Search over pump start and end hours, plus a simple feedback rule.

## Results
- Fixed schedule 8:00 to 17:00 in EPANET: tank level stayed between about 1.3 and 3.1 m over 24 hours.
- Best fixed schedule under uncertain demand: 7:00 to 15:00, but about 12% of runs still broke a limit.
- Feedback rule (pump on below a low level, off above a high level): 0% of 200 runs broke a limit for all nine low/high combinations tested, using about 7 to 9 pump hours per day.![EPANET tank level](epanet_tank_level.png)
![Feedback rule results](colab_feedback_results.jpg)

![EPANET tank level](epanet_tank_level.png)
![Feedback rule results](colab_feedback_results.jpg)

## Limits
- This is a simplified single-tank model, not a real network, and it has not been validated against field data.
- The feedback rule pumps at any hour and is not yet linked to solar availability.
- It is a first step towards model predictive control and optimisation under uncertainty.

## Files
- pump_tank_uncertainty.ipynb: Python notebook (open in Colab)
- UDG1_pump_tank_v2.net: EPANET model

Author: Alemayehu Tadesse Deyasso
