# legal-agent-benchmark

**Domain-Specific AI Agent Reliability Benchmark for Legal Contract Analysis**

> **Status:** Early development (`Development` branch). Benchmark tasks, evaluation harnesses, and baselines are actively being designed.

---

## Overview

`legal-agent-benchmark` is a benchmark suite for measuring the **reliability, accuracy, and consistency** of AI agents performing legal contract analysis. Unlike general-purpose LLM evaluations, this project targets high-stakes, multi-step legal workflows where grounded citations, edge-case handling, and consistent reasoning matter.

## Focus Areas

- **Clause Extraction & Classification** — Identifying key contractual provisions (e.g., indemnity, termination, limitation of liability, governing law) with exact section grounding.
- **Obligation & Risk Analysis** — Detecting ambiguous terms, missing protections, conflicting clauses, and counterparty obligations across contract documents.
- **Grounded Citation & Hallucination Prevention** — Verifying that agent claims map directly to verifiable clauses without fabricated citations.
- **Multi-Run Consistency** — Measuring output stability across repeated runs, prompt variations, and multi-document contexts.

## Repository Structure

```text
legal-agent-benchmark/
└── README.md          # Project overview and contributor guide
```

*(Datasets, agent runners, and scoring scripts will be added as modules are implemented.)*

## Disclaimer

This project is for research and evaluation only. It is **not** legal advice and must not be used as a substitute for review by a qualified attorney.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/LakshnaTarunyaY/legal-agent-benchmark.git
   cd legal-agent-benchmark
   ```

2. **Switch to the `Development` branch:**
   ```bash
   git switch Development
   ```

## Contributing & Branch Workflow

- **`main`**: Stable branch for reviewed milestones and releases.
- **`Development`**: Active integration branch for ongoing work.

### Standard workflow
1. Sync your local `Development` branch before starting work:
   ```bash
   git pull origin Development
   ```
2. Make changes and commit using [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`):
   ```bash
   git add <files>
   git commit -m "docs(readme): describe your change"
   ```
3. Push to `Development` (or open a Pull Request when collaborating on features):
   ```bash
   git push origin Development
   ```

Questions or ideas welcome via issues on the repository.
