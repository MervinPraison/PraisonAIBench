---
title: Installation
description: Install PraisonAI Bench with pip or uv, configure an LLM API key, and verify your benchmarking environment.
---

# Installation

Install **PraisonAI Bench** (`praisonaibench`) from PyPI to run declarative YAML LLM benchmarks, evaluate outputs, and track token cost and latency across models.

## Prerequisites

- **Python 3.10 or newer**
- An API key for at least one supported LLM provider (for example `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or a local OpenAI-compatible server)

## Install from PyPI

```bash
pip install praisonaibench
```

To include optional extras for extended evaluators and reporting:

```bash
pip install "praisonaibench[all]"
```

## Verify Installation

Confirm the CLI is available on your `PATH`:

```bash
praisonaibench --help
```

Set your provider API key in the environment before running your first benchmark suite:

```bash
export OPENAI_API_KEY="your-api-key"
```

## Next Steps

Continue to the [Quick Start](/docs/getting-started/quick-start) guide to create and execute your first YAML benchmark test suite, or explore [Test Suites](/docs/features/test-suites) and [Cost Tracking](/docs/features/cost-tracking).
