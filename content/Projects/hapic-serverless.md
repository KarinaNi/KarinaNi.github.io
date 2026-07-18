+++
title = "HAPIC: Hybrid Adaptive Pre-Initialization Caching for Serverless Cold-Start Reduction"
draft = false
tags = ["AWS Lambda", "Serverless", "Performance", "Research", "Published"]
description = "First-author IEEE publication on optimizing serverless cold-start latency using hybrid caching strategies"
date = "2025"
github = "" # Add GitHub link
preview = "" # Add demo link
+++

## Overview

**HAPIC** is a peer-reviewed research paper that presents a hybrid caching strategy to significantly reduce cold-start latency in AWS Lambda environments. This work was **accepted to IEEE SmartCloud 2026** as first author, with an extended version under review for **IEEE IC2E 2026**.

## Problem Statement

AWS Lambda cold-starts cause significant latency spikes (200-500ms) when functions haven't been invoked recently. This severely impacts user experience in production systems and makes serverless less viable for latency-sensitive applications.

## Solution & Approach

HAPIC combines three complementary strategies:
1. **Predictive warming** - ML-based prediction of usage peaks to pre-initialize containers
2. **Adaptive caching** - Dynamic cache strategy adjustment based on real-time CloudWatch metrics
3. **Multi-tier optimization** - Coordinated optimization across Lambda, API Gateway, and networking layers

## Key Features & Achievements

- ✅ **20-40% latency reduction** in cold-start scenarios
- ✅ **Consistent performance** across varying concurrency levels (10-1000 concurrent requests)
- ✅ **Minimal overhead** on warm-start performance (<5% impact)
- ✅ **Cross-runtime validation** - tested on Node.js, Python, and Java runtimes
- ✅ **Peer-reviewed publication** - accepted to top-tier IEEE conference

## Technologies Used

**Languages:** Python, JavaScript, Bash  
**Cloud Platforms:** AWS Lambda, API Gateway, CloudWatch, S3  
**Testing & Benchmarking:** k6 load-testing framework, steady-state & bursty workloads  
**Analysis Tools:** Python, Pandas, Matplotlib, Seaborn  
**Metrics & Monitoring:** CloudWatch Insights, Lambda Insights, Custom monitoring  

## Impact & Metrics

- **Latency Reduction:** 20-40% decrease in cold-start latency across all configurations
- **Performance Stability:** Reduced variance in response times under bursty workloads
- **Scalability:** Solution maintains effectiveness at 100-1000x scale
- **Industry Impact:** Contributes solution to one of serverless computing's biggest challenges

## What I Learned

- Deep understanding of AWS Lambda architecture and cold-start mechanics
- Performance benchmarking methodology for serverless applications
- Hybrid systems design combining multiple optimization strategies
- Research publication process and peer review
- How to validate performance improvements across diverse runtime environments

---

**Research Advisor:** Prof. Ming-Hwa Wang (Santa Clara University)  
**Publication Status:** Published in IEEE SmartCloud 2026  
**Extended Version:** Under review for IEEE IC2E 2026  
**Duration:** 6 months (Jan 2025 - Present)  
**GitHub:** [Coming soon]  
**Paper:** [Link to be added]
