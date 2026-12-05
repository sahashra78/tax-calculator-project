# 2026 Canadian Personal Income Tax Calculator

A Python command-line application that **estimates** federal and provincial/territorial personal income tax for the 2026 tax year. It covers Canada's 10 provinces and 3 territories and demonstrates object-oriented programming, inheritance, input validation, and reporting.

## Run the application

Requirements: Python 3.9 or later. No extra libraries should be needed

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

## Team contributions and integration

| Team member | Original assignment | Work on the Canadian integration |
| --- | --- | --- |
| **Nastaran — Dev 1** | `TaxCalculator`, `FederalTaxCalculator`, provincial tax calculator | Review and improve Canadian tax calculations, validate numeric inputs, check 2026 tax assumptions |
| **Sahashra — Dev 2** | `User`, `TaxReport` | Review and adapt input/report behavior for the Canadian integration |
| **Martin — Dev 3** | CLI, integration, documentation | Created the integrated Canadian starter containing the seven modules and connected the workflow |

## Tax assumptions and limitations

- The application is created to estimate 2026 income tax using selected tax brackets and credits.
- It assumes entered deductions and credit amounts are eligible and does not implement every limit, carryforward, income adjustment, or special tax.
- The original provincial tuition calculation has changed and as it was discontinued in Ontario and Saskatchewan (and Alberta), while Québec has different rules.
- The Ontario Health Premium is not included. Marginal-rate and retained-cash figures should be treated as estimates.
- For Manitoba, the current code retains **$47,564 / $101,200** from the **CRA general 2026 personal-tax page**. The **CRA Manitoba-specific payroll tables** instead state **$47,000 / $100,000**. This discrepancy is documented rather than silently changing the code.

## Sample File Output 

![Image description](/home/artemis/Pictures/Screenshots/Screenshot From 2026-12-05 13-41-46.png)

![Image description](/home/artemis/Pictures/Screenshots/Screenshot From 2026-12-05 13-45-11.png) 

![Image description](/home/artemis/Pictures/Screenshots/Screenshot From 2026-12-05 13-46-30.png)

![Image description](/home/artemis/Pictures/Screenshots/Screenshot From 2026-12-05 13-47-29.png)

![Image description](/home/artemis/Pictures/Screenshots/Screenshot From 2026-12-05 13-48-12.png)

![Image description](/home/artemis/Pictures/Screenshots/Screenshot From 2026-12-05 13-49-20.png)


## Official references

- [CRA: 2026 income-tax rates and brackets](https://www.canada.ca/en/revenue-agency/services/tax/individuals/tax-rates-brackets/current-year.html)
- [CRA: Manitoba-specific payroll tables](https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032mb-jan/t4032mb-january-general-information.html)
- [Budget 2026: Medical Expense Tax Credit](https://www.budget.canada.ca/2026/report-rapport/tm-mf-en.html)
- [Ontario: Tuition and education tax credits](https://budget.ontario.ca/2026/fallstatement/provisions.html)
- [Saskatchewan: Personal income tax](https://www.saskatchewan.ca/Residents/Taxes-and-Investments/Personal-Income-Tax)
- [Revenu Québec: Tuition/examination fees credit](https://www.revenuquebec.ca/en/citizens/tax-credits/tax-credit-for-tuition-or-examination-fees/)

**Disclaimer:** For educational use only. Confirm current requirements and individual tax treatment with official government guidance before relying on any result.
