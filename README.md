# Hongbo Yu (Herbert)

I'm a Master of Computer Science student at **Rice University**, graduating in December 2027. I'm looking for **Summer 2027 software engineering and machine learning engineering internships** in the U.S. and am open to relocation.

[SWE résumé](https://g1lollipop.github.io/assets/Hongbo_Yu_SWE.pdf) · [MLE résumé](https://g1lollipop.github.io/assets/Hongbo_Yu_MLE.pdf) · [Portfolio](https://g1lollipop.github.io/) · [LinkedIn](https://www.linkedin.com/in/herbert-yu-rice/) · [Email](mailto:hy75@rice.edu)

At **Autoagents**, I built ticket workflows that pause for staff input and resume from a Redis checkpoint. At **Aqumon**, I worked on payment processing and authentication, including how to handle a Stripe event delivered twice.

## Backend and distributed systems

### [Atlas](https://github.com/G1lollipop/atlas) · Go, PostgreSQL, Redis

What happens if a worker crashes just after committing a write? I extended a scheduler with resource reservations, leases and stable execution keys. In a [failure test](https://github.com/G1lollipop/atlas/blob/main/docs/CHAOS.md), a second attempt finished the job without duplicating the protected write. [Scaling benchmarks](https://github.com/G1lollipop/atlas/blob/main/docs/BENCHMARKS.md) · [Predictive autoscaler](https://github.com/G1lollipop/atlas-predictive-autoscaler)

### [LSM-KV](https://github.com/G1lollipop/lsm-kv) · C++20, Linux

I built an embedded storage engine and tested recovery by killing the process during flush and compaction. In a [five-run benchmark](https://github.com/G1lollipop/lsm-kv/blob/main/bench/results/docker-20261202-141017-403/summary.md), Bloom filters cut data-block reads per missing-key lookup from **9.90 to 0.08**.

## Machine learning engineering

### [FitCore](https://github.com/G1lollipop/fitcore) · Python, vLLM, FastAPI, Next.js

I replaced direct calorie prediction with USDA food retrieval, Gemma selection and nutrient calculations in Python. With Gemini fallback, the share of estimates in the reference range rose from **39.1% to 87.2%** across 156 held-out food phrases in an [offline evaluation](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r6-5-test.md). [Try the fixed-example demo](https://fitcore-web-eight.vercel.app/quick-log-demo.html)

### [Fraud Risk Scoring](https://github.com/G1lollipop/fraud-risk-scoring) · Python, scikit-learn

I built a daily review queue for 100 cards with a seven-day delay in fraud reports. Across [28 simulated days](https://github.com/G1lollipop/fraud-risk-scoring/blob/main/results/forward_v1/final/daily_metrics.csv), adding terminal history and gradient boosting raised **Precision@100 from 5.14% to 13.14%** over a logistic regression baseline.

### [Atlas Predictive Autoscaler](https://github.com/G1lollipop/atlas-predictive-autoscaler) · Python, NumPy

I trained ridge regression models to predict arrivals for the next three minutes. With equal worker budgets within each pool, forecasting reduced backlog by **95.5%** on simulated periodic CPU traffic but increased it by **55.8%** on periodic GPU traffic. [CPU replay](https://github.com/G1lollipop/atlas-predictive-autoscaler/blob/main/atlas_scaler/cpu-results.json) · [GPU replay](https://github.com/G1lollipop/atlas-predictive-autoscaler/blob/main/atlas_scaler/gpu-results.json)
