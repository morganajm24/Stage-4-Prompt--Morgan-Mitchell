# Stage-4-Prompt--Morgan-Mitchell
Stage 4 – Prompt Engineering 
FX HEDGING MODEL - AI GENERATION PROMPT
Generated Worksheet- Excel Worsheet Below file:///Users/morganmitchell/Downloads/FX_Hedging_Model_MITCHELL%20(1).html

GOAL
Generate a complete, professional Excel workbook (.xlsx) that models three FX hedging strategies (Forward Contract, Money Market Hedge, and Protective Put Option) for a EUR receivable exposure. The model must calculate net USD proceeds, perform sensitivity analysis, validate Interest Rate Parity, and provide executive-ready decision support.

CONTEXT
Scenario: U.S. Tech Services firm (Scenario 3) expects to receive EUR 12,500,000 in exactly 1 year. The firm faces FX translation risk and must evaluate hedging alternatives to protect budget margins while preserving potential upside from EUR appreciation.
Decision Framework: Compare three strategies:
Hedge A (Unhedged): Accept full market risk, convert at future spot rate
Hedge B (Forward Contract): Lock in guaranteed rate today
Hedge C (Protective Put Option): Establish minimum floor while retaining upside potential

INPUT VARIABLES (Scenario-Specific)
Exposure Details
FC_AMT = 12,500,000 EUR (foreign currency receivable amount)
T_DAYS = 360 days
T_YRS = 1 year (calculated as T_DAYS/360)
Market Rates (Time t=0)
S0_in = 1.1567 USD/EUR (current spot rate - source: Google Finance)
F0_in = 1.0910 USD/EUR (1-year forward rate - provided)
R_USD = 4.50% per annum (USD 1-year interest rate - source: fiscaldata.treasury.gov)
R_EUR = 2.00% per annum (EUR 1-year interest rate - source: ecb.europa.eu)
Option Details
K_PUT = 1.1567 USD/EUR (EUR put option strike price - analyst choice, ATM)
K_CALL = 1.1567 USD/EUR (EUR call option strike price - for reference only)
PREM_PUT = 0.017 USD per EUR (put option premium)
PREM_CALL = 0.022 USD per EUR (call option premium - reference only)

SPREADSHEET REQUIREMENTS
Named Ranges (Required)
Create the following named ranges for all input variables and key outputs:

Inputs:
FC_AMT, T_DAYS, T_YRS
S0_in, F0_in, R_USD, R_EUR
K_PUT, K_CALL, PREM_PUT, PREM_CALL

Outputs:
USDforward (Forward hedge proceeds)
USDMM (Money Market hedge proceeds)
Min_USDput (Guaranteed minimum from put option)
APC (Amortized Premium Cost)
BE_put (Break-even spot rate for put option)

Color Coding (Required)
Apply consistent color coding throughout:
YELLOW (RGB: 255, 255, 0) = User inputs / decision variables
LIGHT BLUE (RGB: 173, 216, 230) = Market assumptions / external data
LIGHT GREEN (RGB: 144, 238, 144) = Formula cells / calculations
LIGHT GRAY (RGB: 211, 211, 211) = Final outputs / KPIs / summary metrics

Workbook Structure
Create a single worksheet named "FX Hedge Analysis" with the following sections:
Section A: Input Variables & Market Data
Table format with columns: Variable Name | Symbol | Value | Unit | Source
Include all variables listed above
Apply YELLOW fill to value cells, LIGHT BLUE fill to market rate values

Section B: Hedge Strategy Calculations
1. Forward Hedge (Hedge B)
Formula: USDforward = FC_AMT × F0_in
Cell should be named USDforward
Apply GREEN fill to formula cell, GRAY fill to result

2. Money Market Hedge (Verification) Three-step calculation with clear sub-steps:
Step a: Borrow EUR today = FC_AMT / (1 + R_EUR × T_YRS)
Step b: Convert to USD at spot = [Result from Step a] × S0_in
Step c: Invest USD to maturity = [Result from Step b] × (1 + R_USD × T_YRS)
Final result should be named USDMM
Include a validation note comparing USDMM to USDforward (IRP check)
Apply GREEN fill to all calculation cells

3. Protective Put Option (Hedge C)
Calculate the following metrics:
Amortized Premium Cost (APC):
Formula: APC = FC_AMT × PREM_PUT × (1 + R_USD × T_YRS)
Named range: APC
Break-Even Spot Rate:
Formula: BE_put = K_PUT + (PREM_PUT × (1 + R_USD × T_YRS))
Named range: BE_put
Guaranteed Minimum Proceeds:
Formula: Min_USDput = (K_PUT × FC_AMT) - APC
Named range: Min_USDput
Apply GREEN fill to all formula cells, GRAY fill to final results.
Section C: Sensitivity Analysis Table
Create a data table with the following structure:

Column Headers:
ST (Future Spot Rate at maturity - USD/EUR)
USDunhedged (Unhedged proceeds)
USDforward (Forward hedge proceeds)
USDput (Net put option proceeds)
EERput (Effective Exchange Rate with put)

Formulas for each row:
USDunhedged = ST × FC_AMT
USDforward = FC_AMT × F0_in (constant for all rows)
USDput = (MAX(K_PUT, ST) × FC_AMT) - APC
EERput = USDput / FC_AMT

Spot Rate Range:
Start: 0.95 × S0_in (approximately 1.0989)
End: 1.05 × S0_in (approximately 1.2145)
Increment: 0.005 USD/EUR
Generate sufficient rows to cover this entire range
Apply standard formatting: headers in BOLD, data cells with GREEN fill for formulas.

Section D: Summary Dashboard (Output Table)
Create a summary table with columns: Strategy | Result (USD) | Key Takeaway
Include rows for:
Forward Hedge (USDforward)
Money Market Hedge (USDMM)
Protective Put - Min Floor (Min_USDput)
Break-Even Spot Rate (BE_put)
Recommendation (placeholder: "TBD - See Stage 5")
Apply GRAY fill to all result cells.

Section E: Payoff Visualization
Create a line chart with:
X-axis: Future Spot Rate (ST) from sensitivity table
Y-axis: Net USD Proceeds
Three series:
Unhedged (ST × FC_AMT) - dashed line
Forward (constant at USDforward) - solid horizontal line
Put Option (hockey stick: floor + upside) - solid kinked line

Chart formatting:
Title: "FX Hedge Strategy Comparison"
Legend position: Bottom
Gridlines: Major horizontal only
Clean, professional appearance

MODEL LOGIC (Pseudocode)
// SECTION B.1: Forward Hedge
USDforward = FC_AMT * F0_in

// SECTION B.2: Money Market Hedge (3-Step)
Step_a_EUR_borrow = FC_AMT / (1 + R_EUR * T_YRS)
Step_b_USD_convert = Step_a_EUR_borrow * S0_in
Step_c_USD_invest = Step_b_USD_convert * (1 + R_USD * T_YRS)
USDMM = Step_c_USD_invest

// IRP Validation
IRP_holds = (USDMM ≈ USDforward) ? TRUE : FALSE
// Note: In this scenario, IRP is violated (USDMM > USDforward)

// SECTION B.3: Put Option Hedge
APC = FC_AMT * PREM_PUT * (1 + R_USD * T_YRS)
BE_put = K_PUT + (PREM_PUT * (1 + R_USD * T_YRS))
Min_USDput = (K_PUT * FC_AMT) - APC

// SECTION C: Sensitivity Analysis (for each ST value)
FOR each ST in range [0.95*S0_in to 1.05*S0_in, step 0.005]:
    USDunhedged = ST * FC_AMT
    USDforward = FC_AMT * F0_in  // constant
    USDput = MAX(K_PUT, ST) * FC_AMT - APC
    EERput = USDput / FC_AMT
END FOR

FORMATTING & LAYOUT REQUIREMENTS
General Formatting
Font: Calibri 11pt for data, Calibri 12pt Bold for section headers
All currency values: Format as Currency USD with 2 decimal places
All interest rates: Format as Percentage with 2 decimal places
All exchange rates: Format as Number with 4 decimal places
Column widths: Auto-fit or set to minimum 15 characters
Section Headers
Use merged cells for section titles (e.g., "Section A: Input Variables")
Apply BOLD + 14pt font
Add thick bottom border
Cell Borders
Apply all borders to data tables
Use thick outside borders for each major section
Worksheet Protection (Optional)
Lock all formula cells (GREEN)
Lock all output cells (GRAY)
Leave input cells (YELLOW) unlocked for scenario testing

VERIFICATION REQUIREMENTS
Before finalizing the workbook, verify the following:

1. Named Range Validation
Confirm ALL named ranges exist and reference correct cells
Test by using Name Manager or clicking in formula bar

2. Formula Accuracy
Forward Hedge: Manually verify USDforward = 12,500,000 × 1.0910 = $13,637,500
Money Market Hedge: Verify three-step calculation produces USDMM ≈ $14,813,131
Put Option Floor: Verify Min_USDput ≈ $14,236,688
Break-Even Rate: Verify BE_put ≈ 1.1745

3. Interest Rate Parity Check
Compare USDMM vs USDforward
Expected result: USDMM > USDforward (IRP violation due to assumed rates)
Include a text note explaining the discrepancy

4. Sensitivity Table Logic
Verify that when ST < K_PUT, the put option proceeds = Min_USDput (constant floor)
Verify that when ST > K_PUT, the put option proceeds increase linearly with ST
Verify that USDforward remains constant across all ST values

5. Chart Validation
Confirm the put option line shows the "hockey stick" pattern (flat floor, then diagonal upside)
Confirm the forward line is perfectly horizontal
Confirm the unhedged line passes through the origin and has slope = FC_AMT

OUTPUT REQUIREMENTS
Deliverable Format
File format: Excel Workbook (.xlsx)
Single worksheet: "FX Hedge Analysis"
No macros or external data connections
File size: < 5 MB
Documentation
Embed the following as a text box or comment in cell A1:
FX HEDGING MODEL - EUR/USD RECEIVABLE EXPOSURE
Scenario: EUR 12,500,000 receivable due in 1 year
Created: [Current Date]
Purpose: Compare Forward, Money Market, and Put Option hedging strategies
Recommendation: See Stage 5 analysis
Formula Mapping (for auditability)
In a separate area of the worksheet (or on a second "Documentation" tab), create a table:
Output Name
Cell Reference
Formula (as text)
USDforward
[cell]
=FC_AMT*F0_in
USDMM
[cell]
=...
Min_USDput
[cell]
=...
APC
[cell]
=...
BE_put
[cell]
=...

EXPORT INSTRUCTIONS
Return a downloadable Excel file (.xlsx) with all requirements implemented.
The file must:
Open without errors in Microsoft Excel 2016 or later
Display all formatting correctly (colors, borders, fonts)
Contain all named ranges as specified
Include the line chart with proper data series
Be immediately usable for presentation to CFO/Treasury

🎨 Color Coding Instructions
The Excel file includes instructions to apply:

YELLOW (RGB 255,255,0): Input cells (FC_AMT, T_DAYS, K_PUT, PREM_PUT)
BLUE (RGB 173,216,230): Market data (S0_in, F0_in, R_USD, R_EUR)
GREEN (RGB 144,238,144): Formula cells (all calculations)
GRAY (RGB 211,211,211): Output cells (USDforward, USDMM, Min_USDput)

ADDITIONAL NOTES
Scenario Context: This model supports Stage 3 of a 5-stage FX hedging project
Assumption: All interest rates use simple annual basis (no compounding)
Option Style: European-style put option (exercise at maturity only)
Quote Convention: Direct quotes (USD per EUR)
Premium Payment: Upfront at t=0, future value calculated using USD interest rate
Expected Key Results (for validation):
Forward Hedge: ~$13.64M
Money Market Hedge: ~$14.81M (IRP violation)
Put Option Floor: ~$14.24M
Break-Even Rate: ~1.1745 USD/EUR

Make Downloadable excel sheet

END OF PROMPT

Excel Worsheet Below
file:///Users/morganmitchell/Downloads/FX_Hedging_Model_MITCHELL%20(1).html 



