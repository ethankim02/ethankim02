# Ethan Kim

**Industrial Engineering & Applied Statistics** student at Yonsei University (exchange year at Georgia Tech).
I build data and optimization tools for operations: spare parts, freight lanes, drone fleets, and the questions an ops team asks every day.

- **Samsung Austin Semiconductor**, EHS Data Analyst Intern (2026)
- **Republic of Korea Air Force**, Supply Chain & Logistics Specialist, 19th Fighter Wing (2022–2024)
- **Georgia Tech**, Research Assistant, influenza forecasting with Prof. Shihao Yang (2025)

[LinkedIn](https://www.linkedin.com/in/ethan-kim-806b90374)

## Operations & supply chain

| Project | Question it answers | Stack |
|---|---|---|
| [**fab-spares-opt**](https://github.com/ethankim02/fab-spares-opt) | How many spares of each part a fab should keep, priced by the output a missing part actually stops. On a synthetic fab, the recommended plan costs about $780k a year less than "95% fill rate on every part", checked in a simulator it was not tuned on. | Python · inventory optimization · simulation |
| [**freight-lane-delay-sim**](https://github.com/ethankim02/freight-lane-delay-sim) | Where parcels lose time on each lane, and how to set promise dates and safety stock around it. Built on 94,542 real delivered shipments (Olist e-commerce data); a lane-quantile promise rule kept 92.4% of promises vs. 91.3% for Olist's own dates on held-out 2018 data. | Python · SQL / DuckDB · Streamlit |
| [**drone-fleet-dispatch**](https://github.com/ethankim02/drone-fleet-dispatch) | Which nest should fly an urgent medical delivery, and what that does to the rest of the queue. A rolling-horizon CP-SAT dispatcher in a discrete-event simulator beats the "urgent first" rule on all 30 simulated days (+11.4 pts on-time). | Python · OR-Tools CP-SAT · Streamlit |
| [**flightline**](https://github.com/ethankim02/flightline) | Which drone has a fault right now, and which part to swap before the next sortie. On a simulated 30-airframe fleet, the maintenance policy prevents 22 of 27 wear failures at about a third of the cost of a fixed replacement schedule. | Python · scikit-learn · LightGBM · Streamlit |

## Data & analytics

| Project | What it does | Stack |
|---|---|---|
| [**ops-sql-eval-agent**](https://github.com/ethankim02/ops-sql-eval-agent) | Turns plain-English questions about operations CSVs and logs into SQL, then scores every answer for accuracy and error type. *In progress.* | Python · SQL · LLM evaluation |
| [**canada-forecasting**](https://github.com/ethankim02/canada-forecasting) | Georgia Tech research: weekly influenza forecasts for Canada with Google Trends. ARIMA vs. tuned ML models over 149 test weeks, with paired significance tests. | Python · statsforecast · LightGBM · Optuna |
| [**eventstream-analytics**](https://github.com/ethankim02/eventstream-analytics) | Product analytics on 5.67M real payment events: SQL warehouse, cohort retention, segmentation and an A/B testing engine. 152 tests. | Python · SQL / DuckDB · Streamlit |

## How I work

- Start from the decision an operator has to make, then pick the model.
- Compare against the simple rule a team would actually run, not a straw man.
- Say what is simulated and what is real, and report uncertainty with the numbers.

## Toolbox

- **Languages:** Python · SQL · R
- **Optimization & simulation:** OR-Tools CP-SAT · discrete-event simulation · inventory models
- **Data & ML:** pandas · DuckDB · PostgreSQL · scikit-learn · LightGBM · time-series forecasting
- **Delivery:** Streamlit dashboards · pytest · GitHub Actions

<details>
<summary>Also: payments and blockchain projects</summary>

- [x402-treasury](https://github.com/ethankim02/x402-treasury): spending controls for AI agents that pay with x402, on an append-only PostgreSQL ledger
- [Veilance](https://github.com/ethankim02/Veilance) (team): supply-chain provenance checks with zero-knowledge proofs on Midnight
- [creator-revenue-bridge](https://github.com/ethankim02/creator-revenue-bridge) (team): research on financing creators' future revenue as on-chain assets

</details>
