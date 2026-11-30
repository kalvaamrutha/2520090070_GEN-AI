# Token Economics – What-If Analysis & Go/No-Go Recommendation

## 1. Baseline Sample Output

Saved in `sample_output.txt` (`python budget.py` using `.env`):

- **Input tokens/day:** 2,400,000
- **Output tokens/day:** 600,000
- **Total tokens/day:** 3,000,000
- **Estimated daily cost:** \$1.4400 (\$1.7280 with 20% safety margin)
- **Estimated monthly cost:** \$43.20 (\$51.84 with 20% safety margin)
- **Peak RPM with 20% margin:** 36.0 (limit: 60) → **PASS**
- **Peak TPM with 20% margin:** 54,000 (limit: 100,000) → **PASS**
- **Daily budget (\$2.00):** **PASS**
- **Monthly budget (\$50.00):** **REVIEW** (\$51.84 > \$50.00 with 20% margin)

## 2–5. What-If Scenarios (One Assumption Changed at a Time)

| Scenario | Change | Daily Cost (w/ 20% margin) | Monthly Cost (w/ 20% margin) | Peak RPM (w/ margin) | Peak TPM (w/ margin) | Checks Failing |
|---|---|---|---|---|---|---|
| Baseline | — | \$1.4400 (\$1.7280) | \$43.20 (\$51.84) | 36.0 | 54,000 | Monthly budget |
| Double requests/day | `REQUESTS_PER_DAY=4000` | \$2.8800 (\$3.4560) | \$86.40 (\$103.68) | 36.0 | 54,000 | Daily budget, Monthly budget |
| RPM failure threshold | `PEAK_REQUESTS_PER_MINUTE=51` | \$1.4400 (\$1.7280) | \$43.20 (\$51.84) | 61.2 | 91,800 | RPM capacity, Monthly budget |
| TPM failure threshold | `PEAK_REQUESTS_PER_MINUTE=56` | \$1.4400 (\$1.7280) | \$43.20 (\$51.84) | 67.2 | 100,800 | RPM capacity, TPM capacity, Monthly budget |
| Larger retrieved context | `AVG_INPUT_TOKENS=2400` | \$2.1600 (\$2.5920) | \$64.80 (\$77.76) | 36.0 | 97,200 | Daily budget, Monthly budget |
| Reduced output tokens | `AVG_OUTPUT_TOKENS=150` | \$1.0800 (\$1.2960) | \$32.40 (\$38.88) | 36.0 | 48,600 | **None (ALL PASS)** |

### Key Observations
- **Doubling requests/day** doubles daily and monthly token volume and spend (\$1.44 → \$2.88/day; \$43.20 → \$86.40/month), exceeding both daily (\$2) and monthly (\$50) budgets while peak rate-limit checks remain unaffected unless peak RPM also increases.
- **Increasing peak requests/minute** leaves daily/monthly cost unchanged but pushes capacity checks past limits: `RPM capacity` fails at **51 RPM** (`51 × 1.2 = 61.2 > 60`), and `TPM capacity` fails at **56 RPM** (`56 × 1,500 × 1.2 = 100,800 > 100,000`).
- **Doubling average input tokens (1,200 → 2,400)** raises daily cost by \$0.72/day (\$21.60/month) and brings Peak TPM near the 100,000 limit (97,200), failing both budget checks.
- **Halving average output tokens (300 → 150)** reduces daily cost by 25% (\$1.44 → \$1.08/day) and monthly cost with margin to \$38.88, because output tokens are priced 4× higher (\$1.20/1M vs \$0.30/1M) than input tokens. All four checks pass.

## 6. Go / No-Go Recommendation

**Conditional GO (Revise Before Build):**
- Under baseline assumptions, raw monthly cost (\$43.20) is below \$50, **but with the 20% safety margin (\$51.84) it triggers `REVIEW` on the monthly budget** (and does not yet include retry overhead).
- Capacity headroom is healthy at 36.0 peak RPM (vs. 60 limit) and 54,000 peak TPM (vs. 100,000 limit).
- **Recommended actions before launch:**
  1. Tighten response-length targets (e.g., capping average output around 150–250 tokens), which brings margin-adjusted monthly spend well under \$50.
  2. Keep retrieved RAG context concise and enable prompt caching for repeated system/instruction prefixes.
  3. Re-verify provider pricing and tier rate limits, and add a retry allowance if automated retries are enabled.
