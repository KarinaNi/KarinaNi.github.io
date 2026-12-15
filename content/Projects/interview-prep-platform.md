+++
title = "Interview Prep Platform"
date = "2026-09-01"
weight = 2
tags = ["Flask", "PostgreSQL", "Docker", "pytest", "GitHub Actions"]
summary = "Flask REST API + PostgreSQL + React, containerized with Docker Compose. pytest suite in GitHub Actions CI caught a real access control bug."
+++

**Code:** [github.com/KarinaNi/interview-platform](https://github.com/KarinaNi/interview-platform)

A full-stack practice app: browse problems by difficulty, submit solutions, track stats, and see a leaderboard.

**Architecture**
- Flask REST API with SQLAlchemy ORM over PostgreSQL, JWT auth.
- React + Tailwind front end served by Nginx, which also reverse-proxies `/api/` to Flask.
- The whole stack runs from one `docker-compose up`.

**Testing and the bug it found**
- pytest suite with an isolated database per test, covering auth, submissions and access control. It runs on every push in GitHub Actions against PostgreSQL.
- The suite exposed a broken access control defect. The ownership check lived in the client-side router, so the API returned any user's profile to any logged-in caller. I moved the check into the API and added regression tests.

**Stack:** Python, Flask, SQLAlchemy, PostgreSQL, React, Nginx, Docker Compose, pytest, GitHub Actions
