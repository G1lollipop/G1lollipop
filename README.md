<picture>
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/banner-dark-narrow.svg">
  <source media="(max-width: 768px)" srcset="assets/banner-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Hongbo Yu (Herbert). I post-train small language models, build RAG and agent features, and measure what helped. Accuracy of Qwen3.5-0.8B on the GSM8K test: 32.3% at the start, 43.8% after SFT, 50.2% after GRPO.">
</picture>

I'm a Master of Computer Science student at **Rice University** in Houston, graduating in December 2027. I'm looking for **Summer 2027 internships in AI, machine learning and software engineering** in the US, and I'm open to relocation.

[Portfolio](https://g1lollipop.github.io/) · [Résumé](https://g1lollipop.github.io/assets/Hongbo_Yu_SWE.pdf) · [LinkedIn](https://www.linkedin.com/in/herbert-yu-rice/) · [Email](mailto:hy75@rice.edu)

| What I work on | Where to see it |
| :-- | :-- |
| **Post-training:** SFT, DPO and GRPO | [LLM Post-Training Lab](#llm-post-training-lab) |
| **RAG and fine-tuning:** hybrid search, LoRA | [FitCore](#fitcore) |
| **Agents:** LangGraph workflows, tool use | [Autoagents](#autoagents), [FitCore](#fitcore) |
| **GPU scheduling and forecasting** | [Atlas](#atlas), [Autoscaler](#atlas-predictive-autoscaler) |

## Internships

### Autoagents
**Agent development intern** · Beijing · March–July 2026 · Python, LangGraph, LangSmith, Redis, Pydantic

I worked on an LLM support workflow that handled about 300 tickets a day. Across the redesigned workflow, the share of tickets resolved without staff rose from **35% to 75%**.

- **Reliability:** invalid model outputs fell from **11% to 2%** on a 300-case evaluation. I traced failures in LangSmith, then added Pydantic checks, targeted retries and limits on which tools each step could call.
- **Cost and speed:** shorter prompts and fewer redundant calls cut tokens per ticket by 30% and latency from nine seconds to six.
- **People in the loop:** Redis checkpoints let staff add missing details and resume at the interrupted step, which saved about five minutes per interrupted ticket.

### Aqumon
**Backend development intern** · Shenzhen · March–July 2025 · Java, Spring Boot, RocketMQ, Redis, Kubernetes, AWS EKS

I worked on payments and authentication.

- **Payments:** saved Stripe events before dispatch through RocketMQ. Idempotency keys, database constraints and order-state checks kept repeated deliveries from applying the same payment update twice.
- **Accounts:** device binding and a single active session stopped sharing across **500+ accounts**, in a service with more than 10,000 users.
- **Traffic bursts:** rate limiting and autoscaling from two to four pods raised sustained throughput from **300 to 500 requests per second**.

## Projects

### LLM Post-Training Lab
*In progress* · PyTorch, Transformers, PEFT · Qwen3.5 0.8B and 2B

<picture>
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/lab-dark-narrow.svg">
  <source media="(max-width: 768px)" srcset="assets/lab-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/lab-dark.svg">
  <img src="assets/lab-light.svg" width="100%" alt="SFT on 3,000 worked solutions, then 64 GRPO updates, then five repeat runs at +6.1 points, then the official test at +6.3 points over SFT. A SQL agent is running now and has no result yet.">
</picture>

I train small language models after pre-training, with my own SFT, DPO and GRPO loops in PyTorch.

- **Result:** on the official GSM8K test, GRPO added **6.3 points** to the supervised model, averaged over five runs (95% interval 4.1 to 8.6). I fixed the plan in advance and used the test once. Answers also got 9% longer.
- **What didn't help:** DPO on 65 preference pairs gained nine answers and lost nine.
- **Running now:** a SQL agent that can query a real database up to three times per question, trained on the public Spider data. There is no trained-model result yet.

[Repository](https://github.com/G1lollipop/LLM-Post-Training-Lab) · [Experiment log](https://github.com/G1lollipop/LLM-Post-Training-Lab/blob/main/EXPERIMENTS.md) · [Roadmap](https://github.com/G1lollipop/LLM-Post-Training-Lab/blob/main/ROADMAP.md) · Models on Hugging Face: [SFT](https://huggingface.co/G1lollipop/Qwen3.5-0.8B-GSM8K-SFT-LoRA), [GRPO](https://huggingface.co/G1lollipop/Qwen3.5-0.8B-GSM8K-GRPO-LoRA)

### FitCore
*Live app, RAG in progress* · Next.js, PostgreSQL, Gemini · Research in PyTorch and vLLM

<picture>
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/fitcore-dark-narrow.svg">
  <source media="(max-width: 768px)" srcset="assets/fitcore-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/fitcore-dark.svg">
  <img src="assets/fitcore-light.svg" width="100%" alt="A question goes to the coach, which picks what to look up and can only read. It uses your log, or a paper search that joins vector and BM25 rankings and is still in progress, and answers with the papers it used.">
</picture>

A phone-first fitness app. You type one sentence or photograph a meal, and AI writes the log for you to correct. A coach answers questions from your log and from research papers.

- **RAG, in progress:** hybrid search joins vector and BM25 rankings over passages from more than 200 open-access works. Questions that need both your log and the papers are still an open problem, because the coach often looks up only one.
- **Food estimates:** a model picks a USDA food and code does the arithmetic. On 156 held-out phrases, **87.2%** of calorie estimates were in range, with Gemini as a fallback for three. That compares with 39.1% for my earlier fine-tuned model and 78.8% for Gemini alone, on a test set that favors the USDA design.
- **What I didn't ship:** LoRA on Gemma 4 E4B gained 2.9 points, too little to be sure of (95% interval −2.2 to +8.0). I also served the food pipeline with vLLM on an L40S GPU, then moved the live app to Gemini because one cold start took 134 seconds.

[Try the app](https://fitcore-web-eight.vercel.app/) (choose the demo, no sign-up) · [Repository](https://github.com/G1lollipop/fitcore) · [Project overview](https://github.com/G1lollipop/fitcore/blob/main/docs/project-overview.md) · [Food test](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r6-5-test.md) · [LoRA comparison](https://github.com/G1lollipop/fitcore/blob/main/nutrition/eval/results/r7a-controls.md)

### Atlas
Go, PostgreSQL, Redis, Kubernetes, OpenTelemetry

<picture>
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/atlas-dark-narrow.svg">
  <source media="(max-width: 768px)" srcset="assets/atlas-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/atlas-dark.svg">
  <img src="assets/atlas-light.svg" width="100%" alt="A job that needs one GPU with 4 GB reaches the Atlas scheduler, which checks fit and reserves CPU, memory, GPU and VRAM together. It chooses the 8 GB GPU and leaves the 48 GB GPU free for a big job.">
</picture>

A job scheduler for mixed CPU and GPU work. I extended a Go scheduler to match each job to a worker by CPU, memory, GPU and VRAM.

- **GPU placement:** best fit left **16% less** VRAM stranded than first fit, with no gain in throughput. The GPUs in these tests are simulated.
- **Crash recovery:** I killed a worker right after a database commit. The retry reused the same execution key, and the database held **one protected write** across two attempts.

[Repository](https://github.com/G1lollipop/atlas) · [Benchmarks](https://github.com/G1lollipop/atlas/blob/main/docs/BENCHMARKS.md) · [Failure tests](https://github.com/G1lollipop/atlas/blob/main/docs/CHAOS.md) · [Project origins](https://github.com/G1lollipop/atlas/blob/main/docs/PROVENANCE.md)

### Atlas Predictive Autoscaler
Python, NumPy, ridge regression · Based on the HPA-Plus design

<picture>
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/autoscaler-dark-narrow.svg">
  <source media="(max-width: 768px)" srcset="assets/autoscaler-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/autoscaler-dark.svg">
  <img src="assets/autoscaler-light.svg" width="100%" alt="Queued job-minutes per day in simulation. CPU pool: 91,276 with a queue trigger and 4,092 with the forecast. GPU pool: 37,122 with a queue trigger and 57,823 with the forecast.">
</picture>

Can a forecast shorten the queue without paying for more worker time? I trained a model to predict job arrivals three minutes ahead, then compared it with scaling on queue length. Both got the same worker-minutes.

- **CPU:** forecasting cut the backlog by **95.5%** on periodic traffic.
- **GPU:** under a tighter budget, forecasting made the backlog **55.8% worse**. Scaling too early hurts when there is little capacity to spare.

These are simulations, and a trial on a live cluster is still to come.

[Repository](https://github.com/G1lollipop/atlas-predictive-autoscaler) · [CPU results](https://github.com/G1lollipop/atlas-predictive-autoscaler/blob/main/atlas_scaler/cpu-results.json) · [GPU results](https://github.com/G1lollipop/atlas-predictive-autoscaler/blob/main/atlas_scaler/gpu-results.json)
