# Awesome Mortgage Finance Formulas [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated collection of mortgage calculation formulas, open-source tools, amortization logic, affordability analysis, and UK-specific resources — with runnable code examples for developers and homebuyers.

**Last Updated:** April 2026 | Covers US & UK Mortgage Markets

> **Disclaimer:** All formulas and resources are for educational and informational purposes only. Mortgage products, interest rates, and lending criteria vary by lender and jurisdiction. Nothing here constitutes financial or legal advice. Consult a qualified mortgage advisor or financial planner.

---

## Contents

- [Core Mortgage Formulas](#core-mortgage-formulas)
- [Amortization Schedule](#amortization-schedule)
- [Extra Principal Payments](#extra-principal-payments)
- [Mortgage Affordability](#mortgage-affordability)
- [Refinancing Analysis](#refinancing-analysis)
- [PMI & LTV](#pmi--ltv)
- [ARM vs Fixed Rate](#arm-vs-fixed-rate)
- [UK Mortgage Resources](#uk-mortgage-resources)
- [US Government Mortgage Programs](#us-government-mortgage-programs)
- [Open-Source Libraries](#open-source-libraries)
- [Data Sources & APIs](#data-sources--apis)
- [Learning Resources](#learning-resources)

---

## Core Mortgage Formulas

### Monthly Payment Formula

The fundamental mortgage payment equation:

```
M = P × [r(1+r)^n] / [(1+r)^n - 1]

Where:
  M = Monthly payment
  P = Principal loan amount
  r = Monthly interest rate (annual rate ÷ 12)
  n = Total number of payments (years × 12)
```

### Python Implementation

```python
def monthly_payment(principal: float, annual_rate: float, years: int) -> float:
    """
    Calculate fixed-rate mortgage monthly payment.

    Args:
        principal: Loan amount in USD
        annual_rate: Annual interest rate as decimal (e.g., 0.065 for 6.5%)
        years: Loan term in years

    Returns:
        Monthly payment amount
    """
    if annual_rate == 0:
        return principal / (years * 12)

    r = annual_rate / 12          # Monthly rate
    n = years * 12                # Total payments
    payment = principal * (r * (1 + r)**n) / ((1 + r)**n - 1)
    return round(payment, 2)

# Examples
print(monthly_payment(400_000, 0.065, 30))   # $2,528.27
print(monthly_payment(400_000, 0.065, 15))   # $3,488.57
print(monthly_payment(500_000, 0.07,  30))   # $3,326.51
```

### JavaScript Implementation

```javascript
function monthlyPayment(principal, annualRate, years) {
  if (annualRate === 0) return principal / (years * 12);

  const r = annualRate / 12;
  const n = years * 12;
  const payment = principal * (r * Math.pow(1 + r, n)) / (Math.pow(1 + r, n) - 1);
  return Math.round(payment * 100) / 100;
}

// Total cost comparison
function totalCost(principal, annualRate, years) {
  const mp = monthlyPayment(principal, annualRate, years);
  const total = mp * years * 12;
  return {
    monthlyPayment: mp,
    totalPaid: Math.round(total),
    totalInterest: Math.round(total - principal)
  };
}

console.log(totalCost(400_000, 0.065, 30));
// { monthlyPayment: 2528.27, totalPaid: 910177, totalInterest: 510177 }
```

### Interest vs Principal Split (Month N)

```
Interest portion of payment N:
  Interest_N = Remaining_Balance_(N-1) × r

Principal portion of payment N:
  Principal_N = M - Interest_N

Remaining balance after N payments:
  Balance_N = P × [(1+r)^n - (1+r)^N] / [(1+r)^n - 1]
```

---

## Amortization Schedule

### Full Amortization Table Generator (Python)

```python
def amortization_schedule(principal: float, annual_rate: float, years: int) -> list[dict]:
    """
    Generate complete monthly amortization schedule.
    Returns list of dicts with payment, interest, principal, balance for each month.
    """
    r = annual_rate / 12
    n = years * 12
    payment = monthly_payment(principal, annual_rate, years)

    schedule = []
    balance = principal

    for month in range(1, n + 1):
        interest = round(balance * r, 2)
        principal_paid = round(payment - interest, 2)
        balance = round(balance - principal_paid, 2)

        schedule.append({
            "month": month,
            "payment": payment,
            "interest": interest,
            "principal": principal_paid,
            "balance": max(balance, 0)
        })

    return schedule

# Usage
schedule = amortization_schedule(400_000, 0.065, 30)
print(f"Month 1: Interest=${schedule[0]['interest']}, Principal=${schedule[0]['principal']}")
print(f"Month 180: Interest=${schedule[179]['interest']}, Principal=${schedule[179]['principal']}")
# Month 1: Interest=$2166.67, Principal=$361.60
# Month 180: Interest=$1390.84, Principal=$1137.43
```

### Key Amortization Insights

```
Early payments are mostly interest:
  Month 1 (30-yr, $400k @ 6.5%):
    Interest: $2,166.67  (85.7% of payment)
    Principal: $361.60   (14.3% of payment)

  Month 180 (year 15):
    Interest: $1,390.84  (55% of payment)
    Principal: $1,137.43  (45% of payment)

Equity milestone — when is 50% paid off?
  30-year mortgage: ~Year 21–22 (not year 15!)
  15-year mortgage: ~Year 8
```

---

## Extra Principal Payments

### Impact Calculator

```python
def extra_payment_savings(
    principal: float,
    annual_rate: float,
    years: int,
    extra_monthly: float
) -> dict:
    """
    Calculate interest savings and time reduction from extra monthly principal payments.
    """
    r = annual_rate / 12
    n = years * 12
    base_payment = monthly_payment(principal, annual_rate, years)
    total_payment = base_payment + extra_monthly

    # Standard payoff cost
    standard_total = base_payment * n
    standard_interest = standard_total - principal

    # Extra payment payoff
    balance = principal
    extra_interest = 0
    months_with_extra = 0

    for month in range(1, n + 1):
        interest = balance * r
        extra_interest += interest
        principal_paid = total_payment - interest
        balance -= principal_paid
        months_with_extra = month
        if balance <= 0:
            break

    extra_total = base_payment * months_with_extra + extra_monthly * months_with_extra
    months_saved = n - months_with_extra

    return {
        "standard_interest": round(standard_interest, 0),
        "extra_payment_interest": round(extra_interest, 0),
        "interest_saved": round(standard_interest - extra_interest, 0),
        "months_saved": months_saved,
        "years_saved": round(months_saved / 12, 1),
    }

# Example: $400k loan, 6.5%, 30yr, $500 extra/month
result = extra_payment_savings(400_000, 0.065, 30, 500)
print(result)
# interest_saved: ~$140,000, years_saved: ~8.5 years
```

### Extra Payment Rules of Thumb

```
$100/month extra on a $400k, 30-yr, 6.5% loan:
  → Saves ~$55,000 in interest
  → Pays off ~3 years early

$500/month extra:
  → Saves ~$140,000 in interest
  → Pays off ~8.5 years early

One extra payment per year (13 payments instead of 12):
  → Cuts ~4–5 years off a 30-year mortgage
  → Simple implementation: divide monthly payment by 12, add to each month
```

> For an interactive extra principal calculator showing month-by-month payoff curves, [TaxLogic.cc's Mortgage Extra Principal Calculator](https://taxlogic.cc/tools/finance/mortgage-extra-principal-calculator) provides visual amortization comparison with and without extra payments.

---

## Mortgage Affordability

### 28/36 Rule (Traditional)

```
Front-end ratio (Housing): Monthly PITI ÷ Gross Monthly Income ≤ 28%
  PITI = Principal + Interest + Taxes + Insurance

Back-end ratio (Total debt): All monthly debt payments ÷ Gross Monthly Income ≤ 36%
  Includes: mortgage + car loans + student loans + credit cards
```

### Maximum Affordable Loan

```python
def max_affordable_loan(
    gross_annual_income: float,
    annual_rate: float,
    years: int,
    monthly_debts: float = 0,        # Other monthly debt obligations
    front_end_limit: float = 0.28,
    back_end_limit: float = 0.36,
    annual_property_tax: float = 0,
    monthly_insurance: float = 0,
    monthly_hoa: float = 0
) -> float:
    """
    Calculate maximum mortgage based on income ratios.
    Returns maximum loan principal.
    """
    monthly_income = gross_annual_income / 12
    monthly_tax = annual_property_tax / 12

    # Front-end: max PITI
    max_piti = monthly_income * front_end_limit
    max_pi_front = max_piti - monthly_tax - monthly_insurance - monthly_hoa

    # Back-end: max total debt
    max_total_debt = monthly_income * back_end_limit
    max_pi_back = max_total_debt - monthly_debts - monthly_tax - monthly_insurance - monthly_hoa

    # Use the more restrictive
    max_pi = min(max_pi_front, max_pi_back)

    # Solve for principal: M = P × r(1+r)^n / ((1+r)^n - 1)
    # → P = M × ((1+r)^n - 1) / (r(1+r)^n)
    if annual_rate == 0:
        return max_pi * years * 12

    r = annual_rate / 12
    n = years * 12
    max_principal = max_pi * ((1 + r)**n - 1) / (r * (1 + r)**n)
    return round(max_principal, 0)

# Example: $120k income, 6.5% rate, 30 years, $500/month other debts
max_loan = max_affordable_loan(
    gross_annual_income=120_000,
    annual_rate=0.065,
    years=30,
    monthly_debts=500,
    annual_property_tax=6_000,
    monthly_insurance=150
)
print(f"Maximum Affordable Loan: ${max_loan:,.0f}")
```

### Debt-to-Income (DTI) — Modern Lending Standards (2026)

| DTI | Lender Stance |
|---|---|
| ≤ 36% | Excellent — most lenders, best rates |
| 37–43% | Generally acceptable (Fannie/Freddie conforming limit) |
| 44–50% | May qualify with compensating factors (large down payment, high credit score) |
| > 50% | Typically rejected by conventional lenders |

### Down Payment Impact

| Down Payment | LTV | PMI Required? | Notes |
|---|---|---|---|
| 3% | 97% | Yes | Fannie/Freddie minimum (conventional) |
| 3.5% | 96.5% | Yes (MIP) | FHA minimum |
| 10% | 90% | Yes | |
| 20% | 80% | No | PMI eliminated at closing |
| 25%+ | ≤ 75% | No | Best rates typically |

---

## Refinancing Analysis

### Break-Even Point

```
Break-Even Months = Closing Costs ÷ Monthly Savings

Monthly Savings = Old Payment - New Payment

Example:
  Old rate: 7.5%, New rate: 6.0%
  Old payment (30yr, $400k): $2,797
  New payment (remaining 25yr, $380k balance): $2,437
  Monthly savings: $360

  Closing costs: $8,000
  Break-even: $8,000 ÷ $360 = 22.2 months (1.9 years)

  If you plan to stay > 2 years, refinancing makes sense.
```

### Refinance Decision Matrix

```
Refinance if ALL of the following:
  ✓ Rate drops ≥ 0.75–1.0% (general rule of thumb)
  ✓ Break-even point < time you plan to stay in home
  ✓ Credit score has improved (or stayed strong)
  ✓ No prepayment penalty on existing mortgage

Beware of:
  ✗ Resetting to 30-year term (increases lifetime interest)
  ✗ Cash-out refinance that grows principal
  ✗ Refinancing when close to payoff (little interest left to save)
```

---

## PMI & LTV

### Private Mortgage Insurance (PMI)

```
PMI applies when: LTV > 80% (less than 20% down payment)

PMI Cost: 0.2% – 2.0% of loan balance per year (typically 0.5–1.5%)
  → On a $400,000 loan: $2,000 – $8,000/year ($167–$667/month)

PMI Cancellation:
  • Automatic: When LTV reaches 78% (based on original schedule) — Homeowners Protection Act
  • Request: When LTV reaches 80% (must request; may need appraisal)
  • FHA MIP: Cannot be cancelled if LTV > 90% at origination (must refinance to remove)

LTV Formula:
  LTV = (Loan Balance / Property Value) × 100

Equity to cancel PMI:
  Target Balance = Current Appraised Value × 0.80
```

---

## ARM vs Fixed Rate

### Adjustable Rate Mortgage (ARM) Structure

```
Common ARM products: 5/1, 7/1, 10/1

5/1 ARM means:
  • Fixed rate for first 5 years
  • Adjusts every 1 year after that
  • Caps: 2/2/5 means max 2% per adjustment, max 5% lifetime

ARM Rate Calculation:
  ARM Rate = Index Rate + Margin

Common indices (2026):
  • SOFR (Secured Overnight Financing Rate) — replaced LIBOR
  • CMT (Constant Maturity Treasury)

Example:
  SOFR: 4.30%
  Margin: 2.75%
  ARM Rate: 7.05%
```

### When ARM Makes Sense

```
✓ Plan to sell or refinance within fixed period
✓ ARM rate is significantly lower than fixed (≥ 1%)
✓ Expect rates to fall (refinance before adjustment period)
✗ Long-term homeowner who needs payment certainty
✗ Tight budget where even small payment increases cause hardship
```

---

## UK Mortgage Resources

### UK Mortgage Key Differences vs US

| Feature | US | UK |
|---|---|---|
| Typical fixed term | 15 or 30 years | 2, 5, or 10 years (then revert to SVR) |
| Standard Variable Rate (SVR) | N/A | Lender's default rate after fixed term |
| LTV conventions | 80% = no PMI | 60%, 75%, 85%, 90%, 95% bands |
| Arrangement fees | Points (prepaid interest) | Flat fee or % of loan |
| Overpayments | Freely allowed | Often limited to 10%/year without penalty |
| Government schemes | FHA, VA, USDA | Help to Buy (ended 2023), Shared Ownership |

### UK Mortgage Calculation

```python
def uk_monthly_payment(principal_gbp: float, annual_rate: float, years: int) -> float:
    """Same formula; UK mortgages calculated identically to US fixed-rate."""
    return monthly_payment(principal_gbp, annual_rate, years)

# Bank of England Base Rate (April 2026): 4.25%
# Typical 5-year fix: ~4.5–5.5%
# Typical 2-year fix: ~4.8–6.0%

# Example: £350,000 mortgage at 5.0% for 25 years
uk_payment = uk_monthly_payment(350_000, 0.05, 25)
print(f"£{uk_payment:,.2f}/month")  # £2,046.24
```

### UK SVR Reversion Risk

```
Critical UK-specific trap:
  Initial 2-year fix: 4.8% → £1,800/month
  After 2 years, reverts to SVR: 8.0%+ → £2,500+/month
  
Always model the reversion payment when assessing affordability.
Remortgage before fixed term expires.
```

### UK Official Resources

- [Money Helper Mortgage Calculator](https://www.moneyhelper.org.uk/en/homes/buying-a-home/mortgage-calculator) — UK government-backed affordability tool.
- [UK Finance Mortgage Market Data](https://www.ukfinance.org.uk/data-and-research) — Lending statistics and market data.
- [FCA Mortgage Rules (MCOB)](https://www.handbook.fca.org.uk/handbook/MCOB/) — Mortgage Conduct of Business regulation.
- [Land Registry House Price Index](https://landregistry.data.gov.uk/app/ukhpi) — Official UK property price data.
- [Bank of England Base Rate](https://www.bankofengland.co.uk/monetary-policy/the-interest-rate-bank-rate) — Current policy rate.
- [HMRC Stamp Duty Land Tax Calculator](https://www.tax.service.gov.uk/calculate-stamp-duty-land-tax/#/intro) — UK property purchase tax calculator.

> For interactive UK mortgage repayment comparisons and overpayment analysis, [TaxLogic.cc's UK Mortgage Calculator](https://taxlogic.cc/tools/finance/uk-mortgage-calculator) supports GBP calculations with SVR reversion modeling.

### UK Limited-Company Bridging Finance

For a short-term commercial property bridge, compare the net cash released on completion with the amount due at exit. With interest retained from the advance, the amount repaid can be higher than the cash received. Compare expected refinance proceeds with the repayment to estimate any funding gap.

- [DeedArc Bridging Finance Calculator](https://deedarc.com/quote/) estimates net cash, retained interest, fees and repayment for UK limited companies. In an illustrative case, a £350,000 net request shows £378,788 due at exit. Expected refinance proceeds of £340,000 leave a £38,788 shortfall.
- [FCA Handbook: Mortgage Perimeter Guidance](https://handbook.fca.org.uk/handbook/perg4) explains how the nature of the borrower, property and loan can affect which mortgage rules apply.

---

## US Government Mortgage Programs

### FHA Loans

```
Insured by: Federal Housing Administration (HUD)
Min down payment: 3.5% (credit score ≥ 580) / 10% (score 500–579)
MIP (Mortgage Insurance Premium):
  Upfront: 1.75% of loan amount (typically financed)
  Annual: 0.45%–1.05% depending on LTV and term
Max loan limit (2026): $524,225 (single-family, most areas)
  High-cost areas: up to $1,209,750

FHA vs Conventional PMI comparison:
  FHA: MIP for life of loan if LTV > 90% at origination
  Conventional: PMI removed at 80% LTV → PMI may be cheaper long-term
```

### VA Loans

```
Eligible: Veterans, active duty, surviving spouses
Down payment: 0% required
No PMI (private mortgage insurance)
VA Funding Fee (one-time):
  First use, 0% down: 2.15%
  Subsequent use, 0% down: 3.30%
  With 10%+ down: 1.25%
  Disabled veterans: Funding fee waived
Max guarantee: No limit (but lender limits apply)
```

### USDA Loans

```
Eligible: Rural properties (check USDA eligibility map)
Income limit: 115% of area median income
Down payment: 0% required
Guarantee fee: 1.0% upfront + 0.35% annual (much lower than FHA MIP)
```

### Conforming Loan Limits (2026)

| Area | Single Family | 2-Unit | 3-Unit | 4-Unit |
|---|---|---|---|---|
| Standard | $806,500 | $1,032,650 | $1,248,150 | $1,551,250 |
| High-cost | $1,209,750 | $1,548,975 | $1,872,225 | $2,326,875 |

> Source: [FHFA Conforming Loan Limits](https://www.fhfa.gov/DataTools/Downloads/Pages/Conforming-Loan-Limit.aspx)

---

## Open-Source Libraries

- [numpy-financial](https://github.com/numpy/numpy-financial) — Python financial functions including `pmt()`, `ipmt()`, `ppmt()`, `nper()` for mortgage math.
- [finance.js](https://github.com/esprehn/finance.js) — JavaScript port of Excel financial functions.
- [mortgage-calculator (Python)](https://pypi.org/project/mortgage/) — Simple Python package for amortization schedules.
- [amortize (npm)](https://www.npmjs.com/package/amortize) — Node.js amortization schedule generator.

```python
# numpy-financial example
import numpy_financial as npf

# Monthly payment
pmt = abs(npf.pmt(0.065/12, 30*12, 400_000))
print(f"Monthly payment: ${pmt:,.2f}")  # $2,528.27

# Interest portion of payment 1
ipmt_1 = abs(npf.ipmt(0.065/12, 1, 30*12, 400_000))
print(f"Month 1 interest: ${ipmt_1:,.2f}")  # $2,166.67

# Principal portion of payment 1
ppmt_1 = abs(npf.ppmt(0.065/12, 1, 30*12, 400_000))
print(f"Month 1 principal: ${ppmt_1:,.2f}")  # $361.60
```

---

## Data Sources & APIs

- [Freddie Mac Primary Mortgage Market Survey (PMMS)](https://www.freddiemac.com/pmms) — Weekly US 30-yr and 15-yr fixed rate averages (the most cited benchmark).
- [Mortgage Bankers Association (MBA) Rates](https://www.mba.org/news-and-research/research-and-economics/single-family-research/weekly-mortgage-applications-survey) — Weekly application data with rate context.
- [CFPB Mortgage Data (HMDA)](https://www.consumerfinance.gov/data-research/hmda/) — Home Mortgage Disclosure Act data; all mortgage originations by lender.
- [FHFA House Price Index](https://www.fhfa.gov/DataTools/Downloads/Pages/House-Price-Index-Datasets.aspx) — Monthly property value changes by metro area.
- [Zillow Research Data](https://www.zillow.com/research/data/) — Home value index and rental data (CSV download).
- [Bankrate Mortgage Rate API](https://www.bankrate.com/) — Real-time rate comparison data.

---

## Learning Resources

### Foundational Concepts

- [CFPB Mortgage Guide](https://www.consumerfinance.gov/owning-a-home/) — Official "Owning a Home" guide from the Consumer Financial Protection Bureau.
- [HUD FHA Loan Info](https://www.hud.gov/buying/loans) — Official government mortgage program guide.
- [Bogleheads Wiki: Mortgage](https://www.bogleheads.org/wiki/Mortgage) — Community-authored guide to mortgage decision-making.

### Books

- *The Mortgage Encyclopedia* — Jack Guttentag — Comprehensive reference
- *How to Buy a Home: The No-BS Guide* — Michael Corbett — Plain-language buyer guide
- *Your Money or Your Mortgage* — Michael Fuljenz — Payoff strategy analysis

### Tools & Calculators (Reference)

- [CFPB Mortgage Calculator](https://www.consumerfinance.gov/owning-a-home/mortgage-calculator/) — Official government mortgage payment calculator.
- [USDA Property Eligibility](https://eligibility.sc.egov.usda.gov/eligibility/welcomeAction.do) — Check if property qualifies for USDA loan.
- [VA Loan Calculator (VA.gov)](https://www.benefits.va.gov/homeloans/purchaseco_loan_limits.asp) — VA loan limits and calculator.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding formulas, correcting rate data, or expanding UK/international content.

---

## Repo Info

**GitHub Topics:** `mortgage`, `amortization`, `personal-finance`, `real-estate`, `uk-mortgage`, `home-buying`, `financial-formulas`, `awesome-list`

**About:** A curated collection of mortgage calculation formulas, amortization logic, affordability analysis, and UK mortgage resources with runnable Python and JavaScript code examples.
