# 2026 Canadian Personal Income Tax Calculator

A Python command-line application that **estimates** federal and provincial/territorial personal income tax for the 2026 tax year. It covers Canada's 10 provinces and 3 territories and demonstrates object-oriented programming, inheritance, input validation, and reporting.

**Academic scope:** This is an educational estimator, not software for filing an actual tax return. The group should confirm that a Canadian calculator is acceptable if the original assignment specifies U.S. tax calculations.

## Run the application

Requirements: Python 3.9 or later; standard library only (no extra packages).

From the repository root:

```bash
python3 ca_tax_calculator/main.py
```

On Windows, use `python` or `py` if appropriate.

Choose **1** to start, select your province/territory, and enter income, non-taxable receipts, deductions, and credit inputs. Use **5** to review your entries and **6** to generate the estimated tax report.

## Code structure

| File | Responsibility |
| --- | --- |
| `ca_tax_calculator/canadian_tax_data.py` | 2026 tax brackets, province/territory codes, and parameters |
| `ca_tax_calculator/tax_calculator.py` | Abstract `TaxCalculator` parent; progressive brackets and shared calculation methods |
| `ca_tax_calculator/federal_tax_calculator.py` | Federal tax, selected credits, and Québec federal abatement |
| `ca_tax_calculator/provincial_tax_calculator.py` | Provincial/territorial calculations and selected provincial rules |
| `ca_tax_calculator/user.py` | Validated input menus and structured `tax_profile` |
| `ca_tax_calculator/tax_report.py` | Summary of federal, provincial, and combined estimated tax |
| `ca_tax_calculator/main.py` | CLI flow and integration of the classes |

The application collects a `tax_profile` using `User`, passes it to the two calculator classes, and sends both calculation results to `TaxReport`.

The repository also contains an earlier `us_tax_calculator/` starter and generated development files. They are **not required to run the Canadian CLI** and should be excluded from the final Canada-only submission after team agreement.

## Team contributions and integration

| Team member | Original assignment | Work on the Canadian integration |
| --- | --- | --- |
| **Nastaran — Dev 1** | `TaxCalculator`, `FederalTaxCalculator`, provincial tax calculator | Review and improve Canadian tax calculations, validate numeric inputs, check 2026 tax assumptions |
| **Sahashra — Dev 2** | `User`, `TaxReport` | Review and adapt input/report behavior for the Canadian integration |
| **Martin — Dev 3** | CLI, integration, documentation | Created the integrated Canadian starter containing the seven modules and connected the workflow |

The original assignments and the authorship of Martin's integrated starter are different. The final submission should reflect the actual contributions confirmed by the team.

### Changes recorded in `dev1-canada-improvements`

- Added finite-number validation to the input menu and shared tax calculation methods, preventing inputs such as `nan` and `inf` from being accepted.
- Supplied the **$2,890** federal 2026 medical-expense threshold in the federal calculator, rather than changing the shared helper for all provinces.
- Added a separate `line_23600_net_income` value in the simplified tax profile and used it in selected income-tested calculations.
- Added clean handling of Ctrl+C/EOF during application exit.
- Improved selected input and report labels.

These are changes visible in the Dev 1 branch. They should be reviewed and integrated through the team's Git workflow before being described as part of the final `main` branch.

## Checks before submission

- Confirm the CLI starts and produces a report for multiple provinces/territories.
- Confirm **gross bracket tax before credits**: federal tax on $50,000 is **$7,000**; Saskatchewan tax on $50,000 is **$5,250**.
- Check valid income inputs and invalid values such as `nan`, `inf`, `1e309`, and negative amounts.
- Check the federal medical-expense calculation: $5,000 eligible expenses and $100,000 net income produce **$2,110** above the 2026 federal threshold, before applying the credit rate.
- Compare federal and provincial figures with official sources and test at bracket boundaries.
- Verify that the program's report labels match the amounts actually calculated.

These are suggested checks; this README does **not** claim a complete automated test suite or that all scenarios have passed.

## Tax assumptions and limitations

- The application estimates 2026 income tax using selected tax brackets and credits; it is not a complete CRA or Revenu Québec tax return.
- It assumes entered deductions and credit amounts are eligible and does not implement every limit, carryforward, income adjustment, or special tax.
- The simplified model does not implement all differences between CRA **line 23600 (net income)** and **line 26000 (taxable income)**.
- The original provincial tuition calculation needs correction: new provincial tuition credits were discontinued in Ontario and Saskatchewan (and Alberta), while Québec has different rules. Historical unused credits are a separate case.
- Provincial medical-expense, dividend, and donation credit rules require jurisdiction-specific review. The federal **$2,890** medical threshold should not automatically be applied to every province.
- The Ontario Health Premium is not included. Marginal-rate and retained-cash figures should be treated as estimates.
- For Manitoba, the current code retains **$47,564 / $101,200** from the **CRA general 2026 personal-tax page**. The **CRA Manitoba-specific payroll tables** instead state **$47,000 / $100,000**. This discrepancy is documented rather than silently changing the code.

## Official references

- [CRA: 2026 income-tax rates and brackets](https://www.canada.ca/en/revenue-agency/services/tax/individuals/tax-rates-brackets/current-year.html)
- [CRA: Manitoba-specific payroll tables](https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032mb-jan/t4032mb-january-general-information.html)
- [Budget 2026: Medical Expense Tax Credit](https://www.budget.canada.ca/2026/report-rapport/tm-mf-en.html)
- [Ontario: Tuition and education tax credits](https://budget.ontario.ca/2026/fallstatement/provisions.html)
- [Saskatchewan: Personal income tax](https://www.saskatchewan.ca/Residents/Taxes-and-Investments/Personal-Income-Tax)
- [Revenu Québec: Tuition/examination fees credit](https://www.revenuquebec.ca/en/citizens/tax-credits/tax-credit-for-tuition-or-examination-fees/)

**Disclaimer:** For educational use only. Confirm current requirements and individual tax treatment with official government guidance before relying on any result.
