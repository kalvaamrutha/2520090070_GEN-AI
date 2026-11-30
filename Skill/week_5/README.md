# Week 5 Lab: Token Economics — Cost and Rate-Limit Budgeting

A reusable Python budget planner that estimates per-request, daily, and 30-day token usage and API cost, checks peak traffic against RPM/TPM rate limits with a configurable safety margin, and outputs a pre-build go/no-go check.

---

## Project Structure

```text
week_5/
├── .env.example           # Sample planning assumptions and rate/budget limits
├── .gitignore             # Excludes .env, .venv/, __pycache__/, and OS metadata
├── README.md              # Lab documentation, execution instructions, and expected output
├── budget.py              # FeatureBudget planner and CLI report
├── requirements.txt       # Project dependency (python-dotenv)
├── sample_output.txt      # Saved baseline output from budget.py
├── test_budget.py         # Automated unit tests (4 tests)
└── what_if_analysis.md    # What-if scenario comparisons and go/no-go recommendation
```

---

## Setup & Execution

### 1. Create Environment & Install Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### 2. Run the Budget Planner

```bash
python budget.py
```

### 3. Run Automated Unit Tests

```bash
python -m unittest test_budget.py -v
```

---

## Baseline Output (`python budget.py`)

```text
TOKEN ECONOMICS REPORT
-----------------------------------
Input tokens/day: 2,400,000
Output tokens/day: 600,000
Total tokens/day: 3,000,000
Estimated daily cost: $1.4400
Estimated monthly cost: $43.20
Peak RPM with margin: 36.0
Peak TPM with margin: 54,000

CHECKS
RPM capacity: PASS
TPM capacity: PASS
Daily budget: PASS
Monthly budget: REVIEW

Recommendation: REVISE assumptions, limits, or design before build.
```

> **Note:** With the 20% safety margin applied (`$43.20 × 1.2 = $51.84`), the margin-adjusted monthly estimate slightly exceeds `MONTHLY_BUDGET_USD=50`, triggering `Monthly budget: REVIEW`. See [what_if_analysis.md](what_if_analysis.md) for scenario tests and recommendations.
