# B2C Personalization Engine

An email recommender that picks 6 products per customer for a weekly newsletter.

This is a public rebuild of a next-best-offer system I took to production at Bertelsmann for 12M+ customers. The original code and data are private, so I rebuilt it on the public H&M fashion dataset (31M purchases, 1.4M customers).

## Demo

https://github.com/user-attachments/assets/b58259c3-1c3a-4c70-96a9-96782d1de66d



## How it works

1. **Data checks.** Airflow validates the new data before anything runs.
2. **Candidates.** A LightFM basket model, trained on purchases only, suggests what each customer might buy next.
3. **Ranking.** A hybrid LightFM taste model (WARP loss, with user and item features for cold start) scores the candidates.
4. **Re-ranking.** Rules fill the 6 slots: exposure caps, season rules and frequency capping.
5. **Delivery.** Emails are rendered and sent over SMTP.

Everything runs inside Snowflake as Snowpark Python stored procedures, orchestrated by Airflow 3.

## Keeping bad models out

- The model is retrained every month.
- A model gate blocks the new model if it does worse than the previous one or a best-seller baseline.
- 5% of customers are held out and get no personalised email, so lift can be measured.
- Slot order is shuffled to reduce position bias.

I replayed 23 send dates at 20,000 customers each. Each send is scored against purchases in the next 90 days, using buy rate per slot and holdout lift with bootstrap confidence intervals.

## Tests and CI

GitHub Actions runs unit, SQL, DAG and integration tests on every pull request. Moving from DEV to PROD needs a manual approval. Code style is checked with ruff.

```bash
pip install -r requirements-dev.txt
pytest
```

## Monitoring

Prometheus and Grafana read from a PostgreSQL reporting layer.

## Repo layout

```
airflow/      DAGs
snowflake/    stored procedures and SQL
tests/        unit, SQL, DAG and integration tests
ci/           CI scripts
deploy/       deployment config
monitoring/   Prometheus and Grafana
```

## Note

This ran on a free Snowflake trial that has now ended. The scheduled Monday run can no longer connect, so the DEV check shows red. The code and tests are unchanged.

## Stack

Python, LightFM, Snowflake (Snowpark), Airflow 3, GitHub Actions, pytest, ruff, PostgreSQL, Prometheus, Grafana, Docker
