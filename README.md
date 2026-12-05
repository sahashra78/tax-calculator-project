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
```text 

artemis@Artemis-VSS:~/3PR3 Codes/tax-calculator-new$ python3 ca_tax_calculator/main.py

========================================================================================================================
 2026 CANADIAN INCOME TAX CALCULATOR (FEDERAL & PROVINCIAL)
========================================================================================================================
     1. Start New Tax Calculation
     2. View Supported Provinces & Territories
     3. View CRA Non-Taxable Income Guidelines
     4. Exit
------------------------------------------------------------------------------------------------------------------------
Select an option (1-4): 1

Enter taxpayer's name (press Enter for 'Taxpayer'): 

--- STEP 1: ESTABLISH CANADIAN TAX RESIDENCY (AS OF DEC 31, 2026) ---
       1. Alberta (AB)
       2. British Columbia (BC)
       3. Manitoba (MB)
       4. New Brunswick (NB)
       5. Newfoundland and Labrador (NL)
       6. Northwest Territories (NT)
       7. Nova Scotia (NS)
       8. Nunavut (NU)
       9. Ontario (ON)
      10. Prince Edward Island (PE)
      11. Quebec (QC)
      12. Saskatchewan (SK)
      13. Yukon (YT)
------------------------------------------------------------------------------------------------------------------------
Select a number (1-13) or enter province/territory code/name: on
Residency confirmed: Ontario (ON)

========================================================================================================================
    2026 TAX DATA COLLECTION | TAXPAYER (Ontario)
========================================================================================================================
     1. Enter/Edit Taxable Income (T4, Self-Employed, Dividends, Cap Gains, etc.)
     2. Enter/Edit Non-Taxable Income (TFSA, Primary Residence, Gifts, CCB/GST)
     3. Enter/Edit Tax Deductions (RRSP, FHSA, Child Care, Union Dues)
     4. Enter/Edit Non-Refundable Credit Inputs (CPP/EI, Donations, Medical, Tuition)
     5. Review Current Totals & Summary
     6. Finalize & Proceed to Tax Calculation
------------------------------------------------------------------------------------------------------------------------
Select a category (1-6): 1

--- TAXABLE INCOME SOURCES (2026) ---
  Employment Income (T4 Box 14) [Current: $0.00] (Enter amount or press Enter to keep): **80000**
  Net Self-Employment / Business Income (T2125) [Current: $0.00] (Enter amount or press Enter to keep): 
  Interest & Foreign Investment Income (T5/T3) [Current: $0.00] (Enter amount or press Enter to keep): 
  Canadian Eligible Dividends (Actual Cash Received) [Current: $0.00] (Enter amount or press Enter to keep): 
  Canadian Non-Eligible Dividends (Actual Cash Received) [Current: $0.00] (Enter amount or press Enter to keep): 
  Total Realized Capital Gains (Before 50% Inclusion) [Current: $0.00] (Enter amount or press Enter to keep): 
  Net Rental Income (T776) [Current: $0.00] (Enter amount or press Enter to keep): 
  Pension, CPP/OAS, EI, or RRSP Withdrawals [Current: $0.00] (Enter amount or press Enter to keep): 
---

========================================================================================================================
    2026 TAX DATA COLLECTION | TAXPAYER (Ontario)
========================================================================================================================
     1. Enter/Edit Taxable Income (T4, Self-Employed, Dividends, Cap Gains, etc.)
     2. Enter/Edit Non-Taxable Income (TFSA, Primary Residence, Gifts, CCB/GST)
     3. Enter/Edit Tax Deductions (RRSP, FHSA, Child Care, Union Dues)
     4. Enter/Edit Non-Refundable Credit Inputs (CPP/EI, Donations, Medical, Tuition)
     5. Review Current Totals & Summary
     6. Finalize & Proceed to Tax Calculation
------------------------------------------------------------------------------------------------------------------------
Select a category (1-6): 4

--- NON-REFUNDABLE TAX CREDIT INPUTS ---
  CPP/QPP & EI Premiums Paid (T4 Boxes 16/17/18) [Current: $0.00] (Enter amount or press Enter to keep): 
  Charitable Donations Made in 2026 [Current: $0.00] (Enter amount or press Enter to keep): 
  Eligible Medical Expenses Paid [Current: $0.00] (Enter amount or press Enter to keep): 
  Eligible Post-Secondary Tuition Fees (T2202) [Current: $0.00] (Enter amount or press Enter to keep): **5000**
---

========================================================================================================================
    2026 TAX DATA COLLECTION | TAXPAYER (Ontario)
========================================================================================================================
     1. Enter/Edit Taxable Income (T4, Self-Employed, Dividends, Cap Gains, etc.)
     2. Enter/Edit Non-Taxable Income (TFSA, Primary Residence, Gifts, CCB/GST)
     3. Enter/Edit Tax Deductions (RRSP, FHSA, Child Care, Union Dues)
     4. Enter/Edit Non-Refundable Credit Inputs (CPP/EI, Donations, Medical, Tuition)
     5. Review Current Totals & Summary
     6. Finalize & Proceed to Tax Calculation
------------------------------------------------------------------------------------------------------------------------
Select a category (1-6): 6

Data collection finalized. Preparing payload for tax calculators...


===========================================================================
 2026 CANADIAN PERSONAL INCOME TAX REPORT (T1 SUMMARY)
      Taxpayer: Taxpayer | Residency: Ontario (ON)     
===========================================================================

[1] INCOME & TAXABILITY RECONCILIATION
---------------------------------------------------------------------------
  Total Actual Gross Cash Inflow        :  $    80,000.00
  Less: Non-Taxable Receipts            : -$         0.00
---------------------------------------------------------------------------
  CRA Line 15000 - Total Income         :  $    80,000.00
  Less: Total Deductions (RRSP/FHSA/etc): -$         0.00
  CRA Line 23600 - Net Income           : $    80,000.00
  CRA Line 26000 - Taxable Income       :  $    80,000.00

[2] FEDERAL INCOME TAX BREAKDOWN (CRA)
---------------------------------------------------------------------------
  Gross Federal Tax on Brackets         :  $    12,596.01
  Federal BPA Claimed                   :  $    16,452.00
  Less: Non-Refundable & Donation Cred. : -$     3,213.42
  Net Federal Tax Payable               :  $     **9,382.59**

[3] ONTARIO TAX BREAKDOWN
---------------------------------------------------------------------------
  Gross Provincial/Territorial Tax      :  $     5,110.47
  Provincial/Territorial BPA Claimed    :  $    12,989.00
  Less: Non-Refundable & Donation Cred. : -$       655.94
  Net Ontario Tax Payable : $     **4,454.53**

[4] FINAL SUMMARY & TAX RATES
---------------------------------------------------------------------------
  Total Combined Income Tax Payable     :  $    13,837.12
  Approx. Combined Marginal Rate        :         29.65%
  Average Tax Rate (on Taxable Income)  :         17.30%
  Effective Tax Rate (on Gross Cash)    :         17.30%
  Net After-Tax Cash Retained           :  $    66,162.88
===========================================================================


========================================================================================================================
 2026 CANADIAN INCOME TAX CALCULATOR (FEDERAL & PROVINCIAL)
========================================================================================================================
     1. Start New Tax Calculation
     2. View Supported Provinces & Territories
     3. View CRA Non-Taxable Income Guidelines
     4. Exit
------------------------------------------------------------------------------------------------------------------------
Select an option (1-4): 1

Enter taxpayer's name (press Enter for 'Taxpayer'): 

--- STEP 1: ESTABLISH CANADIAN TAX RESIDENCY (AS OF DEC 31, 2026) ---
       1. Alberta (AB)
       2. British Columbia (BC)
       3. Manitoba (MB)
       4. New Brunswick (NB)
       5. Newfoundland and Labrador (NL)
       6. Northwest Territories (NT)
       7. Nova Scotia (NS)
       8. Nunavut (NU)
       9. Ontario (ON)
      10. Prince Edward Island (PE)
      11. Quebec (QC)
      12. Saskatchewan (SK)
      13. Yukon (YT)
------------------------------------------------------------------------------------------------------------------------
Select a number (1-13) or enter province/territory code/name: 9
Residency confirmed: Ontario (ON)

========================================================================================================================
    2026 TAX DATA COLLECTION | TAXPAYER (Ontario)
========================================================================================================================
     1. Enter/Edit Taxable Income (T4, Self-Employed, Dividends, Cap Gains, etc.)
     2. Enter/Edit Non-Taxable Income (TFSA, Primary Residence, Gifts, CCB/GST)
     3. Enter/Edit Tax Deductions (RRSP, FHSA, Child Care, Union Dues)
     4. Enter/Edit Non-Refundable Credit Inputs (CPP/EI, Donations, Medical, Tuition)
     5. Review Current Totals & Summary
     6. Finalize & Proceed to Tax Calculation
------------------------------------------------------------------------------------------------------------------------
Select a category (1-6): 1

--- TAXABLE INCOME SOURCES (2026) ---
  Employment Income (T4 Box 14) [Current: $0.00] (Enter amount or press Enter to keep): **80000**
  Net Self-Employment / Business Income (T2125) [Current: $0.00] (Enter amount or press Enter to keep): 
  Interest & Foreign Investment Income (T5/T3) [Current: $0.00] (Enter amount or press Enter to keep): 
  Canadian Eligible Dividends (Actual Cash Received) [Current: $0.00] (Enter amount or press Enter to keep): 
  Canadian Non-Eligible Dividends (Actual Cash Received) [Current: $0.00] (Enter amount or press Enter to keep): 
  Total Realized Capital Gains (Before 50% Inclusion) [Current: $0.00] (Enter amount or press Enter to keep): 
  Net Rental Income (T776) [Current: $0.00] (Enter amount or press Enter to keep): 
  Pension, CPP/OAS, EI, or RRSP Withdrawals [Current: $0.00] (Enter amount or press Enter to keep): 
---

========================================================================================================================
    2026 TAX DATA COLLECTION | TAXPAYER (Ontario)
========================================================================================================================
     1. Enter/Edit Taxable Income (T4, Self-Employed, Dividends, Cap Gains, etc.)
     2. Enter/Edit Non-Taxable Income (TFSA, Primary Residence, Gifts, CCB/GST)
     3. Enter/Edit Tax Deductions (RRSP, FHSA, Child Care, Union Dues)
     4. Enter/Edit Non-Refundable Credit Inputs (CPP/EI, Donations, Medical, Tuition)
     5. Review Current Totals & Summary
     6. Finalize & Proceed to Tax Calculation
------------------------------------------------------------------------------------------------------------------------
Select a category (1-6): 4

--- NON-REFUNDABLE TAX CREDIT INPUTS ---
  CPP/QPP & EI Premiums Paid (T4 Boxes 16/17/18) [Current: $0.00] (Enter amount or press Enter to keep): 
  Charitable Donations Made in 2026 [Current: $0.00] (Enter amount or press Enter to keep): 
  Eligible Medical Expenses Paid [Current: $0.00] (Enter amount or press Enter to keep): 
  Eligible Post-Secondary Tuition Fees (T2202) [Current: $0.00] (Enter amount or press Enter to keep): **0**
---

========================================================================================================================
    2026 TAX DATA COLLECTION | TAXPAYER (Ontario)
========================================================================================================================
     1. Enter/Edit Taxable Income (T4, Self-Employed, Dividends, Cap Gains, etc.)
     2. Enter/Edit Non-Taxable Income (TFSA, Primary Residence, Gifts, CCB/GST)
     3. Enter/Edit Tax Deductions (RRSP, FHSA, Child Care, Union Dues)
     4. Enter/Edit Non-Refundable Credit Inputs (CPP/EI, Donations, Medical, Tuition)
     5. Review Current Totals & Summary
     6. Finalize & Proceed to Tax Calculation
------------------------------------------------------------------------------------------------------------------------
Select a category (1-6): 6

Data collection finalized. Preparing payload for tax calculators...


===========================================================================
 2026 CANADIAN PERSONAL INCOME TAX REPORT (T1 SUMMARY)
      Taxpayer: Taxpayer | Residency: Ontario (ON)     
===========================================================================

[1] INCOME & TAXABILITY RECONCILIATION
---------------------------------------------------------------------------
  Total Actual Gross Cash Inflow        :  $    80,000.00
  Less: Non-Taxable Receipts            : -$         0.00
---------------------------------------------------------------------------
  CRA Line 15000 - Total Income         :  $    80,000.00
  Less: Total Deductions (RRSP/FHSA/etc): -$         0.00
  CRA Line 23600 - Net Income           : $    80,000.00
  CRA Line 26000 - Taxable Income       :  $    80,000.00

[2] FEDERAL INCOME TAX BREAKDOWN (CRA)
---------------------------------------------------------------------------
  Gross Federal Tax on Brackets         :  $    12,596.01
  Federal BPA Claimed                   :  $    16,452.00
  Less: Non-Refundable & Donation Cred. : -$     2,513.42
  Net Federal Tax Payable               :  $    **10,082.59**

[3] ONTARIO TAX BREAKDOWN
---------------------------------------------------------------------------
  Gross Provincial/Territorial Tax      :  $     5,110.47
  Provincial/Territorial BPA Claimed    :  $    12,989.00
  Less: Non-Refundable & Donation Cred. : -$       655.94
  Net Ontario Tax Payable : $     **4,454.53**

[4] FINAL SUMMARY & TAX RATES
---------------------------------------------------------------------------
  Total Combined Income Tax Payable     :  $    14,537.12
  Approx. Combined Marginal Rate        :         29.65%
  Average Tax Rate (on Taxable Income)  :         18.17%
  Effective Tax Rate (on Gross Cash)    :         18.17%
  Net After-Tax Cash Retained           :  $    65,462.88
===========================================================================


========================================================================================================================
 2026 CANADIAN INCOME TAX CALCULATOR (FEDERAL & PROVINCIAL)
========================================================================================================================
     1. Start New Tax Calculation
     2. View Supported Provinces & Territories
     3. View CRA Non-Taxable Income Guidelines
     4. Exit
------------------------------------------------------------------------------------------------------------------------
Select an option (1-4): 4
Thank you for using the 2026 Canadian Tax Calculator. Goodbye!
artemis@Artemis-VSS:~/3PR3 Codes/tax-calculator-new$ 

```


## Official references

- [CRA: 2026 income-tax rates and brackets](https://www.canada.ca/en/revenue-agency/services/tax/individuals/tax-rates-brackets/current-year.html)
- [CRA: Manitoba-specific payroll tables](https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032mb-jan/t4032mb-january-general-information.html)
- [Budget 2026: Medical Expense Tax Credit](https://www.budget.canada.ca/2026/report-rapport/tm-mf-en.html)
- [Ontario: Tuition and education tax credits](https://budget.ontario.ca/2026/fallstatement/provisions.html)
- [Saskatchewan: Personal income tax](https://www.saskatchewan.ca/Residents/Taxes-and-Investments/Personal-Income-Tax)
- [Revenu Québec: Tuition/examination fees credit](https://www.revenuquebec.ca/en/citizens/tax-credits/tax-credit-for-tuition-or-examination-fees/)

**Disclaimer:** For educational use only. Confirm current requirements and individual tax treatment with official government guidance before relying on any result.
