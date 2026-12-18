# Hongbo Yu (Herbert)

I'm a Master of Computer Science student at **Rice University** in Houston, graduating in December 2027. I'm looking for **Summer 2027 software engineering and machine learning engineering internships** in the US and am open to relocation.

[SWE résumé](https://g1lollipop.github.io/assets/Hongbo_Yu_SWE.pdf) · [MLE résumé](https://g1lollipop.github.io/assets/Hongbo_Yu_MLE.pdf) · [Portfolio](https://g1lollipop.github.io/) · [LinkedIn](https://www.linkedin.com/in/herbert-yu-rice/) · [Email](mailto:hy75@rice.edu)

I work on backend systems and machine learning. One problem keeps coming up across my projects. What happens when a request succeeds but the caller never gets a response? I handled duplicate payment events at Aqumon, then tackled the same problem in [Atlas](#atlas), where a worker can crash between committing a write and reporting success, and in [FitCore](#fitcore), where retrying a meal log could count the same calories twice.

I also study when a model is worth deploying. In my [LLM Post-Training Lab](#llm-post-training-lab), I track how many tokens a model spends to solve a problem. In my [autoscaling experiments](#atlas-predictive-autoscaler), I measure how long jobs wait when two policies get the same amount of worker time.

[Internships](#internships) · [Projects](#projects) · [Team projects](#team-projects) · [Open source](#open-source)

## Internships

### Autoagents · Agent Development Intern
*Beijing, China · March–July 2026 · Python, LangGraph, LangSmith, Redis, Pydantic*

I worked on a support workflow that handled about 300 tickets a day across eight categories. Some tickets needed a staff member to fill in missing information. Restarting the workflow meant repeating work that had already succeeded. I stored checkpoints in Redis so staff could supply the missing details and resume at the interrupted step, saving about **five minutes per interrupted ticket**.

I used LangSmith traces to locate steps where the model returned invalid output. I added Pydantic checks and targeted retries, and limited which tools each step could call. On a 300-case evaluation, invalid outputs fell from **11% to 2%**. Shorter prompts and fewer redundant calls also cut token use per ticket by 30% and latency from nine seconds to six.

Across the redesigned workflow, the share of tickets resolved without staff intervention rose from **35% to 75%**.

### Aqumon · Backend Development Intern
*Shenzhen, China · March–July 2025 · Java, Spring Boot, RocketMQ, Redis, Kubernetes, AWS EKS*

I worked on payments and authentication. For Stripe webhooks, I saved incoming events before dispatching them through RocketMQ so the receiving service could hand off downstream processing. I combined Redis idempotency keys, database uniqueness constraints and order-state checks to prevent repeated deliveries from applying the same payment update twice.

For a service with more than 10,000 users, I implemented device binding and a single active session per account using a dual-token JWT flow. This stopped sharing across **500+ accounts**. Redis handled access-token checks without a database lookup on each request.

I also worked on handling traffic bursts. On Amazon EKS, I combined leaky-bucket rate limiting with Kubernetes autoscaling from two to four pods. Sustained throughput rose from **300 to 500 requests per second**.

## Projects

### FitCore
[Repository](https://github.com/G1lollipop/fitcore) · [Interactive demo with sample inputs](https://fitcore-web-eight.vercel.app/quick-log-demo.html) · [Architecture](https://github.com/G1lollipop/fitcore#architecture)

FitCore lets someone type “I ate two eggs and ran for 20 minutes” and get separate meal and workout entries. I designed Quick Log so both entries and the daily totals are saved in one PostgreSQL transaction. A request ID scoped to the user prevents a retry from counting the same meal twice. The coaching assistant has read-only access and uses a FastAPI retrieval service to find sources it can cite.

**Getting calories right.** I replaced direct calorie prediction with a pipeline that searches USDA food records, uses Gemma 4 E4B to select a food and portion, and calculates nutrients in Python. In an [offline evaluation of 156 held-out food phrases](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r6-5-test.md), the share of estimates within the reference calorie range rose from **39.1% to 87.2%** with Gemini fallback.

**Choosing what to deploy.** I fine-tuned Gemma 4 E2B and E4B with LoRA. When I held prompts and retrieval candidates fixed, the [controlled comparisons](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r7a-controls.md) showed no clear advantage for the adapter. I kept the base E4B model in production, served through vLLM on an NVIDIA L40S. Quick Log gives each food eight seconds before trying a validated fallback.

### LLM Post-Training Lab
[Repository](https://github.com/G1lollipop/LLM-Post-Training-Lab) · [Experiment report](https://github.com/G1lollipop/LLM-Post-Training-Lab/blob/main/OVERNIGHT.md) · [Run metrics](https://github.com/G1lollipop/LLM-Post-Training-Lab/blob/main/night_results.json)

I'm studying how supervised fine-tuning (SFT), direct preference optimization (DPO) and reinforcement learning with GRPO affect mathematical reasoning in Qwen3.5-0.8B. I built a local training and evaluation workflow that saves checkpoints, checks final answers and tracks generation length. The official GSM8K test split stays untouched while I compare training choices.

On the same 192 development questions, the base model solved **66**, and two SFT checkpoints each solved **86**. After 64 GRPO updates, one run solved **93**. Compared with the SFT checkpoint, it got 17 previously missed questions right and missed 10 it had solved before. I want to see whether that seven-question gain holds up across runs with the same generation budget.

### Atlas
[Repository](https://github.com/G1lollipop/atlas) · [Failure tests](https://github.com/G1lollipop/atlas/blob/main/docs/CHAOS.md) · [Benchmarks](https://github.com/G1lollipop/atlas/blob/main/docs/BENCHMARKS.md) · [Project origins](https://github.com/G1lollipop/atlas/blob/main/docs/PROVENANCE.md)

I extended a Go scheduler to account for CPU, memory, GPU and VRAM when assigning jobs. Atlas reserves those resources and assigns a job in one PostgreSQL transaction. In a race between 32 workers, only one acquired the assignment.

The failure case I cared most about was a worker dying just after a database commit. I killed a worker at that point and let another attempt pick up the job. The retry reused the execution key, and the database contained **one protected write across two attempts**. Atlas provides at-least-once delivery, so handlers that call external services still need to handle retries safely.

In local benchmarks, throughput rose from 25 to 97 jobs per second as I scaled from one to 16 workers. To investigate why scaling slowed, I held the pool at eight workers and shortened the scheduler polling interval from 100 ms to 20 ms. Median throughput rose 14%, while the fraction of database samples showing lock waits rose from 17.9% to 25.7%.

### Atlas Predictive Autoscaler
[Repository](https://github.com/G1lollipop/atlas-predictive-autoscaler) · [CPU replay](https://github.com/G1lollipop/atlas-predictive-autoscaler/blob/main/atlas_scaler/cpu-results.json) · [GPU replay](https://github.com/G1lollipop/atlas-predictive-autoscaler/blob/main/atlas_scaler/gpu-results.json)

Waiting for a queue to grow before starting workers can leave jobs waiting through a predictable burst. I trained ridge regression models to forecast arrivals three minutes ahead and built a simulator to compare scaling early with reacting to queue length.

I gave both policies the same worker-minutes within each pool and measured total time spent in the queue across all jobs. Across three simulated days of periodic traffic, forecasting **reduced CPU backlog by 95.5%** but **increased GPU backlog by 55.8%** under a tighter GPU budget. The GPU result illustrates the risk of scaling too early when the pool has little capacity to spare.

### Fraud Risk Scoring
[Repository](https://github.com/G1lollipop/fraud-risk-scoring) · [Daily pipeline](https://github.com/G1lollipop/fraud-risk-scoring/blob/main/fraudrisk/batch.py) · [Daily evaluation](https://github.com/G1lollipop/fraud-risk-scoring/blob/main/results/forward_v1/final/daily_metrics.csv)

An analyst can investigate 100 cards a day, and confirmed fraud reports arrive a week late. I built a Python pipeline that ranks distinct cards at the end of each day. It trains only on labels available at the cutoff and waits for later reports before scoring the review queue.

I replayed 267,908 simulated transactions across two 14-day windows. With the same 2,800 review slots, logistic regression using card history flagged 144 fraud-positive card-days. Adding payment-terminal history and switching to gradient boosting raised that count to 368. **Precision@100 rose from 5.14% to 13.14%**. A card can count again if fraud occurs on another day.

### LSM-KV
[Repository](https://github.com/G1lollipop/lsm-kv) · [Recovery tests](https://github.com/G1lollipop/lsm-kv/blob/main/tests/recovery.py) · [Benchmark results](https://github.com/G1lollipop/lsm-kv/blob/main/bench/results/docker-20261202-141017-403/summary.md)

I built an embedded key-value store in C++20 to explore what it takes to preserve an acknowledged write across a process crash. The engine uses a write-ahead log, an in-memory table, indexed SSTables and a manifest that tracks which files belong to the current database. I tested 12 recovery and integrity scenarios, including forced exits during flush and compaction.

I also measured how much work the engine does looking for a key that isn't there. For missing keys within the tables' key ranges, Bloom filters reduced median data-block reads per lookup from **9.90 to 0.08**. With Bloom filters disabled, merging ten tables into one reduced reads from **7.79 to 1.00** on a mix of hits and misses.

## Team projects

### NOVA-MAT · Materials screening
[Team repository](https://github.com/number8868/agentic-scientific-discovery) · [My interactive replay](https://github.com/number8868/agentic-scientific-discovery/pull/27) · [Evidence review](https://github.com/number8868/agentic-scientific-discovery/pull/15)

In a 24-hour hackathon, our team built a prototype in which agents propose materials-screening experiments, challenge the evidence and choose a follow-up. I checked the agents' claims against saved results and built an interactive replay of a completed run. Visitors can pause at each decision, compare the alternatives and see how the findings change between discovery and holdout data.

### Blur pooling and image stability · Rice University
[Team repository](https://github.com/Zifeng-Zhou/BlurPooling-Shift-Invariance) · [Paper](https://github.com/Zifeng-Zhou/BlurPooling-Shift-Invariance/blob/main/report/paper.tex) · [My contribution](https://github.com/Zifeng-Zhou/BlurPooling-Shift-Invariance/pull/1)

If a photo moves one pixel, does the classifier change its answer? I led the evaluation for our CIFAR-10 study, pairing runs by random seed and checking how shift direction and border padding affected the results. I also prepared the poster figure comparing one-, two- and four-pixel shifts.

For models already trained on shifted images, blur pooling reduced the prediction flip rate from **15.68% to 10.04%** at one pixel, with little change in accuracy. The benefit disappeared at four pixels.

## Open source

**[DeepEval · PR #3478](https://github.com/confident-ai/deepeval/pull/3478)** — I submitted a patch to preserve voice evaluation data lost when exporting and reloading conversation datasets. I added regression tests for JSON, JSONL and CSV, including cases where zero latency and a false interruption flag need to survive serialization.

**[LiteLLM · PR #47053](https://github.com/BerriAI/litellm/pull/47053)** — I proposed a change to help administrators diagnose spend-permission errors. The patch checks decoded permission names and returns an explanatory HTTP 403 when a feature requires an enterprise license. The proposal was closed without merging.

## More work

[Personal website](https://g1lollipop.github.io/) · [Website source](https://github.com/G1lollipop/G1lollipop.github.io) · [Rice COMP 576 scientific computing exercises](https://github.com/G1lollipop/comp576-assignment0)
