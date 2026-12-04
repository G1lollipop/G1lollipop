# Hongbo Yu (Herbert)

Master of Computer Science student at Rice University, graduating December 2027. I build backend services, distributed systems and applied AI, and I measure them to show they work. I'm looking for **Summer 2027 software engineering and AI engineering internships** in the U.S. and am open to relocation.

**Experience:** Agent Development Intern at Autoagents (LLM agent workflows, 2026) · Backend Development Intern at Aqumon (payments and authentication, 2025)

## Selected projects

- **[Atlas](https://github.com/G1lollipop/atlas)** is a distributed job scheduler in Go that places jobs by CPU, memory and GPU and recovers from crashes without duplicating work. It passed 41 checks across 7 injected failures, and throughput scaled 3.9× from 1 to 16 workers. Its [predictive autoscaler](https://github.com/G1lollipop/atlas-predictive-autoscaler) cut queued job-minutes 95.5% vs. queue-triggered scaling at equal worker cost in simulation. [Benchmarks](https://github.com/G1lollipop/atlas/blob/main/docs/BENCHMARKS.md) · [Failure tests](https://github.com/G1lollipop/atlas/blob/main/docs/CHAOS.md)
- **[FitCore](https://github.com/G1lollipop/fitcore)** is an AI fitness and nutrition app. Hybrid retrieval raised hit rate@5 from 52% to 70% over keyword-only search, and a LoRA-fine-tuned Qwen2.5-3B matched a larger model's accuracy within 1 point at 75% lower cost. [Live demo (sign-in required)](https://fitcore-web-eight.vercel.app/) · [Evaluation](https://github.com/G1lollipop/fitcore/blob/main/docs/quick-log-eval.md)
- **[LSM-KV](https://github.com/G1lollipop/lsm-kv)** is a crash-safe key-value storage engine in C++20. It passed 12 crash-recovery tests, and Bloom filters cut block reads per missing-key lookup from 9.9 to 0.08. [Benchmark results](https://github.com/G1lollipop/lsm-kv/blob/main/bench/results/docker-20261202-141017-403/summary.md)

Also: **[Fraud Risk Scoring](https://github.com/G1lollipop/fraud-risk-scoring)**, a daily card-review pipeline where fraud found per 100 cards reviewed rose from 5.14 to 13.14 on simulated transactions.

[Portfolio](https://g1lollipop.github.io/) · [LinkedIn](https://www.linkedin.com/in/herbert-yu-rice/) · [Email](mailto:hy75@rice.edu)
