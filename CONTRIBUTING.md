# Contributing to Awesome Mortgage Finance Formulas

Thank you for contributing! This list helps homebuyers, developers, and financial planners understand and implement mortgage mathematics correctly.

---

## What We Welcome

### High-Value Contributions

- **Formula corrections** — If any formula produces incorrect results, please open an issue immediately with: the error, the correct formula, and your test case.
- **New code implementations** — The same mortgage formulas in additional languages (TypeScript, Go, Rust, R, Excel VBA). Each must include a test case with known-correct output.
- **Conforming loan limit updates** — FHFA announces new limits each November. Annual updates are always welcome.
- **UK mortgage rate updates** — Bank of England base rate changes and their impact on SVR mortgages.
- **Government program updates** — Changes to FHA MIP rates, VA funding fees, USDA guarantee fees.
- **New amortization edge cases** — Handling of irregular payment dates, biweekly payment schedules, balloon mortgages.
- **Country-specific mortgage sections** — Canada (CMHC), Australia (LMI), Ireland, etc.

### What We Don't Accept

- Specific lender recommendations or affiliate links
- Rate predictions or market commentary
- Resources that require login to access (without noting this)
- Code that doesn't include a worked example with verifiable output

---

## How to Contribute

1. Fork the repository
2. Create a branch: `git checkout -b add/biweekly-payment-formula`
3. Add your contribution
4. Test all code examples
5. Submit a Pull Request with:
   - What you added
   - Test case(s) confirming correctness
   - Source for any official data (FHFA, HUD, FCA, etc.)

---

## Style Guide

### Adding a Formula

```markdown
### Formula Name

Brief conceptual explanation (1–2 sentences).

\```python
def formula_name(param1: type, param2: type) -> type:
    """
    One-line description.

    Args:
        param1: Description with units
        param2: Description with units

    Returns:
        Description of return value with units
    """
    # implementation
    return result

# Test case with known-correct output
result = formula_name(400_000, 0.065, 30)
print(result)  # Expected: 2528.27
\```
```

### Adding a Data Resource

```markdown
- [Resource Name](https://official-url.gov) — What data it contains, how often it's updated, and why it's useful for mortgage calculations.
```

Always prefer official government sources (.gov, .fca.org.uk, bankofengland.co.uk) over third-party aggregators.

### Code Standards

- Python: Type hints on all function arguments and return values
- JavaScript: JSDoc comments on public functions
- All implementations: At least one test case with expected output in comments
- Variable names: Spell out `principal`, `annual_rate`, `monthly_payment` — no single-letter variables except in pure math formulas

---

## Accuracy Standards

**Formula Verification:** For any new formula:
1. Cross-check against a known-correct reference (Excel `PMT()` function, numpy-financial, or a recognized textbook)
2. Include the verification in your PR description
3. Provide at least 2 test cases with different inputs

**Official Data:** All conforming loan limits, FHA limits, and VA funding fees must cite FHFA, HUD, or VA.gov respectively. Never use estimated or rounded figures for regulatory values.

**UK Resources:** UK mortgage resources should cite FCA (fca.org.uk), Money Helper (moneyhelper.org.uk), or Bank of England (bankofengland.co.uk).

---

## Updating Annual Limits

When government agencies update mortgage limits (typically November each year):

1. Update the conforming loan limit table with new values
2. Update FHA/VA/USDA program limits if changed
3. Update the "Last Updated" date in the README header
4. Link to the official announcement

---

## Questions?

Open an issue with the `question` label. For disputes about formula accuracy, include your test case and the reference you used to verify.
