# Hebbia: 40% fewer steps with GPT-6.3 — ZeroLabs Companion Recipe

> **Canonical Teardown & Deep Dive:** [Hebbia: 40% fewer steps with GPT-6.3](https://labs.zeroshot.studio/news/hebbia-gets-the-right-answer-in-40-fewer-steps-with-gpt-63?utm_source=github&utm_medium=repo&utm_campaign=hebbia-gets-the-right-answer-in-40-fewer-steps-with-gpt-63)

This directory contains the reproducible code companion and starter configuration for the ZeroLabs technical brief: **"Hebbia: 40% fewer steps with GPT-6.3"**.

## Quick Start

### 1. Prerequisites
- Docker & Docker Compose
- Python 3.11+
- Node.js 20+ (if frontend component included)

### 2. Setup Environment
```bash
cp .env.example .env
# Edit .env with your environment variables
```

### 3. Run Starter
```bash
docker compose up -d
# or run standalone python script
python3 starter.py
```

## Architecture & Workflow Details
For full architectural diagrams, failure mode analyses, and benchmark data, read the complete intelligence brief at [ZeroLabs](https://labs.zeroshot.studio/news/hebbia-gets-the-right-answer-in-40-fewer-steps-with-gpt-63?utm_source=github&utm_medium=repo&utm_campaign=hebbia-gets-the-right-answer-in-40-fewer-steps-with-gpt-63).

---
*Maintained by [ZeroShot Studio](https://zeroshot.studio) & the ZeroLabs Team.*
