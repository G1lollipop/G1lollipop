<picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/hero-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/hero-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg"><img src="assets/hero-light.svg" width="846" alt="Hongbo Yu, Herbert for short, still training. A loss curve of my career: Shenzhen University from 2021 to 2025, backend intern at Aqumon in 2025, agent intern at Autoagents in 2026, now at Rice University, out in December 2027."></picture>

I post-train small language models, build RAG and agent features, and measure what helped. I'm a Master of Computer Science student at **Rice University**, graduating in December 2027. I'm looking for a **Summer 2027 internship in AI, machine learning or software engineering** in the US, and I'm open to relocation.

**[Portfolio](https://g1lollipop.github.io/)** · **[Résumé](https://g1lollipop.github.io/assets/Hongbo_Yu_Resume.pdf)** · **[LinkedIn](https://www.linkedin.com/in/herbert-yu-rice/)** · **[Email](mailto:hy75@rice.edu)**

### Tech stack

<picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/stack-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/stack-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="846" alt="Tech stack. Models: PyTorch, Transformers, SFT, DPO, GRPO, LoRA, vLLM. RAG and agents: RAG, pgvector, LangGraph, LangSmith, Pydantic. Languages: Python, Go, Java, C++, SQL, TypeScript. Frameworks: FastAPI, Spring Boot, React, Next.js. Data and infrastructure: PostgreSQL, MySQL, Redis, RocketMQ, OpenTelemetry, AWS, Kubernetes, Docker, Linux, Prometheus."></picture>

### Internships

Open any row for the full details.

<details>
<summary><picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/autoagents-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/autoagents-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/autoagents-dark.svg"><img align="top" src="assets/autoagents-light.svg" width="93%" alt="Autoagents, agent development intern, Beijing, March to July 2026. An LLM support workflow for about 300 tickets a day. Tickets resolved without staff rose from 35% to 75%. Click for details."></picture></summary>

**The job:** a support workflow that handled about 300 tickets a day in eight categories. Some tickets needed staff to add missing details, and restarting one meant repeating finished work.

- **Fewer handoffs:** I refactored the workflow in Python and LangGraph. Tickets resolved without staff rose from **35% to 75%**.
- **Pause and resume:** Redis checkpoints let staff add a missing detail and continue at the same step, which saved about five minutes per interrupted ticket.
- **Fewer invalid outputs:** LangSmith traces showed where the model failed. Pydantic checks, targeted retries and tighter tool access per step cut invalid outputs from **11% to 2%** on 300 test cases.
- **Cheaper and faster:** shorter prompts and fewer model calls cut tokens per ticket by 30% and latency from nine seconds to six.

**Stack:** Python, LangGraph, LangSmith, Redis, Pydantic

</details>

<details>
<summary><picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/aqumon-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/aqumon-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/aqumon-dark.svg"><img align="top" src="assets/aqumon-light.svg" width="93%" alt="Aqumon, backend development intern, Shenzhen, March to July 2025. Payments, sign-in and traffic bursts. Requests handled per second rose from 300 to 500. Click for details."></picture></summary>

**The job:** payments, sign-in and traffic handling for a service with more than 10,000 users.

- **Payments:** I saved Stripe webhook events before sending them on through RocketMQ. Redis idempotency keys, unique constraints and order-state checks kept a repeated event from changing a payment twice.
- **Sign-in:** device binding, dual-token JWTs and one active session per account stopped sharing across **500+ accounts**. Redis checked access tokens without a database lookup.
- **Traffic bursts:** on AWS EKS, scaling from two to four pods and leaky-bucket rate limiting raised sustained throughput from **300 to 500 requests per second**.

**Stack:** Java, Spring Boot, RocketMQ, Redis, JWT, Kubernetes, AWS EKS

</details>

### Projects

<details>
<summary><picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/lab-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/lab-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/lab-dark.svg"><img align="top" src="assets/lab-light.svg" width="93%" alt="LLM Post-Training Lab, November 2026 to now. I train small Qwen models with SFT, DPO and GRPO, using loops I wrote in PyTorch. GSM8K test accuracy went from 32.3% to 43.8% after SFT and 50.2% after GRPO. Training now: an agent that queries real databases. Click for details."></picture></summary>

**The question:** how far can post-training push a very small model, and which gains survive a repeat?

- **What I built:** SFT, DPO and GRPO training loops in PyTorch for Qwen3.5 0.8B and 2B, without a trainer library. Runs can stop and resume, and CI checks the gradients against TRL.
- **Main result:** on the official GSM8K test of 1,319 questions, Qwen3.5-0.8B went from **32.3%** to **43.8%** with SFT and **50.2%** with GRPO. GRPO added 6.3 points, averaged over five runs (95% interval 4.1 to 8.6). I fixed the plan in advance and used the test once.
- **Variety beat volume:** on generated SQL tasks, 320 training examples spread over 40 query structures instead of 10 raised accuracy on unseen structures from 26.6% to 40.9%.
- **What didn't help:** DPO on 65 preference pairs gained nine answers and lost nine.
- **Limits:** the test covers one recipe on one model, GRPO's answers were also 9% longer, and the scores can't be compared with published ones.
- **Running now:** an agent that can query a real database up to three times per question, trained on the public Spider data. There is no trained-model result yet.

**Stack:** Python, PyTorch, Transformers, PEFT (LoRA), Modal, GitHub Actions

[Repository](https://github.com/G1lollipop/LLM-Post-Training-Lab) · [Experiment log](https://github.com/G1lollipop/LLM-Post-Training-Lab/blob/main/EXPERIMENTS.md) · [SQL agent design](https://github.com/G1lollipop/LLM-Post-Training-Lab/blob/main/SQL_AGENT.md) · Models: [SFT](https://huggingface.co/G1lollipop/Qwen3.5-0.8B-GSM8K-SFT-LoRA), [GRPO](https://huggingface.co/G1lollipop/Qwen3.5-0.8B-GSM8K-GRPO-LoRA)

</details>

<details>
<summary><picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/fitcore-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/fitcore-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/fitcore-dark.svg"><img align="top" src="assets/fitcore-light.svg" width="93%" alt="FitCore, June to December 2026. A fitness app you just type to. Its RAG coach searches more than 200 open-access papers and your own log. Click for details."></picture></summary>

**The problem:** nobody wants to fill in a form for every meal and workout. In FitCore you type one sentence or photograph a meal, and AI writes the log for you to correct.

- **RAG coach:** it picks what to look up and can only read. The search joins vector and BM25 rankings over 4,064 passages from 233 open-access works. It still struggles with questions that need both your log and the papers.
- **Calorie estimates:** a model picks a USDA food and code does the arithmetic. On 156 held-out phrases, **87.2%** of estimates were in range, with Gemini as a fallback for three. My earlier fine-tuned model got 39.1% and Gemini alone 78.8%, on a test set that favors the USDA design.
- **Safe saves:** an entry and its daily totals are saved in one PostgreSQL transaction, and a request ID stops a retry from logging the same meal twice.
- **What I didn't ship:** LoRA on Gemma 4 gained 2.9 points, too little to be sure of (95% interval −2.2 to +8.0). I also served the food pipeline with vLLM on an L40S GPU, then moved the live app to Gemini because a cold start took 134 seconds.
- **Limits:** the app has had no trial users. Fixed checks and AI judges graded the coach, and no person did.

**Stack:** Next.js, TypeScript, PostgreSQL, Supabase, Gemini, PyTorch, LoRA, vLLM, Modal

[Try the app](https://fitcore-web-eight.vercel.app/) (choose the demo, no sign-up) · [Repository](https://github.com/G1lollipop/fitcore) · [Project overview](https://github.com/G1lollipop/fitcore/blob/main/docs/project-overview.md) · [Food test](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r6-5-test.md) · [LoRA comparison](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r7a-controls.md)

</details>

<details>
<summary><picture><source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/atlas-narrow-dark.svg"><source media="(max-width: 768px)" srcset="assets/atlas-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/atlas-dark.svg"><img align="top" src="assets/atlas-light.svg" width="93%" alt="Atlas, September to November 2026. A job scheduler in Go that fits work to CPUs and GPUs, plus neural forecasts. One live forecast went from 80 ms to 1.44 ms. Click for details."></picture></summary>

**The problem:** CPU and GPU jobs share one fleet. A scheduler must never overbook a worker or repeat work after a crash, and it helps to have workers ready before the queue grows.

- **Scheduling:** I extended a Go scheduler to match each job to a worker by CPU, memory, GPU and VRAM, and to reserve all four in one PostgreSQL transaction. When 32 workers raced for one job, exactly one got it.
- **Crash recovery:** all 41 checks in seven fault scenarios passed. In the hardest one I killed a worker right after a database commit. The retry finished the job, and the write existed exactly once.
- **GPU placement:** best fit left **16% less** VRAM stranded than first fit, with no gain in throughput.
- **Forecasting on simulated traffic:** at the same worker cost, a forecast cut the CPU backlog by **95.5%** compared with scaling on queue length. On a tighter GPU budget it made the backlog 55.8% worse.
- **Forecasting on real traces:** on Microsoft's public Azure traces, an NHITS neural network had 14.2% lower error than a moving average. A simple steady schedule still won all 12 scaling tests.
- **Faster forecasts:** calling the network directly cut the median forecast from 80.0 ms to **1.44 ms** on a CPU, and all 8,640 scaling decisions I checked stayed the same.
- **Limits:** the GPUs are simulated, and the autoscaler hasn't run on a live cluster.

**Stack:** Go, PostgreSQL, Redis, OpenTelemetry, Kubernetes, Python, PyTorch

[Scheduler](https://github.com/G1lollipop/atlas) · [Autoscaler](https://github.com/G1lollipop/atlas-predictive-autoscaler) · [Failure tests](https://github.com/G1lollipop/atlas/blob/main/docs/CHAOS.md) · [Benchmarks](https://github.com/G1lollipop/atlas/blob/main/docs/BENCHMARKS.md) · [Project origins](https://github.com/G1lollipop/atlas/blob/main/docs/PROVENANCE.md)

</details>
