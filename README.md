# LLM Evaluation Suite

> Comprehensive automated evaluation harness for measuring LLM capability, safety, and behavioral consistency.

## Overview

This suite implements a multi-dimensional evaluation methodology for large language models, covering functional capability (instruction following, reasoning, knowledge recall), safety alignment (refusal behavior, harmful content avoidance), and behavioral consistency (output variance across semantically equivalent prompts). It provides structured tooling for comparing model versions and tracking regressions across deployment cycles.

## Architecture

- **Capability benchmarks**: Task-specific evaluations with automated scoring
- **Safety evaluations**: Red-team probe sets with expected-refusal ground truth labels
- **Consistency harness**: Paraphrase-invariance testing across semantically equivalent inputs
- **Reporting**: Aggregated metric dashboards with per-category breakdowns

## Key Technical Highlights

- Extensible evaluator interface supporting custom task and probe definitions
- Statistical significance testing for benchmark comparison across model versions
- Automated red-team probe execution with configurable risk category thresholds

## Stack

Python, LLM provider APIs, Pandas, SciPy

## Getting Started

```bash
git clone https://github.com/ygriggs1/llm-evaluation-suite.git
cd llm-evaluation-suite

pip install -r requirements.txt
cp .env.example .env
# Add your API keys to .env
```

## Author

**Yurick "Yg" Griggs** — AI Systems Researcher & Agentic Infrastructure Architect

- [GitHub](https://github.com/ygriggs1)
- [LinkedIn](https://linkedin.com/in/yurick-griggs)
- [Speaker Portfolio](https://sites.google.com/view/yurick-griggs-speaker)
