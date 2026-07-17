+++
title = "HAPIC: Hybrid Adaptive Pre-Initialization Caching for Serverless Cold-Start Reduction"
draft = false
tags = ["AWS Lambda", "Serverless", "Performance", "Research"]
description = "First-author IEEE publication on optimizing serverless cold-start latency"
+++

## Overview

**HAPIC** is a hybrid caching strategy that significantly reduces cold-start latency in AWS Lambda environments. This research was accepted to **IEEE SmartCloud 2026** as the first author and an extended version is under review for **IEEE IC2E 2026**.

## Key Contributions

- **Designed hybrid adaptive pre-initialization caching** combining multiple caching strategies
- **Executed performance benchmarks** using k6 load-testing scripts with steady-state and bursty workloads
- **Measured and validated** latency reduction across varying concurrency levels
- **Achieved measurable improvements** across multiple runtime configurations (Node.js, Python, Java)

## Technical Details

### Problem
AWS Lambda cold-starts cause significant latency spikes when functions haven't been invoked recently. This impacts user experience and application performance.

### Solution
HAPIC uses a hybrid approach:
1. **Predictive warming** - Pre-initialize containers before predicted usage peaks
2. **Adaptive caching** - Adjust cache strategy based on real-time metrics
3. **Multi-tier optimization** - Combine Lambda, API Gateway, and CloudWatch metrics

### Results
- **20-40% latency reduction** in cold-start scenarios
- **Consistent performance** under varying concurrency
- **Minimal overhead** on warm-start performance

## Technologies Used

- **Cloud:** AWS Lambda, API Gateway, CloudWatch
- **Testing:** k6 load-testing framework
- **Analysis:** Python, Pandas, Matplotlib for benchmarking
- **Metrics:** CloudWatch, Lambda Insights

## Papers & Publications

📄 **K. Nihalani**, A. Nanneboina, J. Fong, M.-H. Wang. "HAPIC: Hybrid Adaptive Pre-Initialization Caching for Serverless Cold-Start Reduction." *IEEE SmartCloud 2026* (Accepted).

Extended version under review for *IEEE IC2E 2026*.

## Impact

This research contributes to the serverless community by providing a practical solution for one of the most significant performance challenges in AWS Lambda workloads. The technique is applicable to any function-as-a-service platform.

---

**Advisor:** Prof. Ming-Hwa Wang (Santa Clara University)  
**Status:** Published & Under Review for Extension
