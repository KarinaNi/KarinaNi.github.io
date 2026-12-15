+++
title = "Serverless Cold-Start Reduction on AWS Lambda"
date = "2026-06-01"
weight = 1
tags = ["AWS Lambda", "Serverless", "Performance", "Research"]
summary = "First-author IEEE SmartCloud 2026 paper. Instrumented Lambda + API Gateway, load-tested with k6, and measured cold-start latency across concurrency levels and runtimes."
+++

**Published:** IEEE SmartCloud 2026 · [Publication details](/publications/)

**Problem.** A serverless function that hasn't run recently pays a cold start: AWS has to create a fresh execution environment before handling the request. For latency-sensitive APIs that spike is the difference between "fine" and "noticeably slow."

**What I built and measured**
- A Lambda service behind API Gateway, instrumented with CloudWatch telemetry.
- k6 load-testing suites for steady-state and bursty traffic.
- Latency analysis across concurrency levels and runtime configurations, comparing packaging, budget-aware warming and predictive control.

**Stack:** AWS Lambda, API Gateway, CloudWatch, S3, k6, Python
