+++
title = "Publication"
url = "/publications/"
summary = "Peer-reviewed research"
+++

### Taxonomy-Guided Serverless Cold-Start Reduction in AWS Lambda: Packaging, Budget-Aware Warming, and Predictive Control

**K. Nihalani** (first author), A. Nanneboina, J. Fong, M.-H. Wang
*2026 IEEE 11th International Conference on Smart Cloud (SmartCloud)*

[IEEE Xplore author page](https://ieeexplore.ieee.org/author/794911855305854)

**What it's about.** Cold starts are the latency spike a serverless function pays when AWS has to spin up a fresh execution environment. The paper uses a taxonomy of cold-start causes to guide three techniques on AWS Lambda: deployment packaging, budget-aware warming, and predictive control.

**My part.** I instrumented a Lambda + API Gateway service with CloudWatch telemetry and wrote k6 load tests for steady and bursty traffic. I also ran the latency experiments across concurrency levels and runtime configurations.

An extended version is in preparation.

Research advisor: Prof. Ming-Hwa Wang, Santa Clara University.
