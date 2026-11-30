Almond Packer EUR Hedge — Workbook vs. Independent Recalculation
Inputs

Named range
Value
Unit
Source
FC_AMT
2,400,000
EUR
Scenario 30 invoice
S0_in
1.0992
USD per EUR
ECB reference rate, 2026-11-19
F0_in
1.1653
USD per EUR
Bank quote, kept from Scenario 30
R_USD
4.20063%
annual, ACT/360
3-month CME Term SOFR, 2026-11-19
R_FC
2.847%
annual, ACT/360
3-month Euribor, 2026-11-19
K_PUT
1.0992
USD per EUR
Set at live spot
PREM_PUT
0.0147
USD per EUR
Scenario assumption
T_DAYS / BASIS
91 / 360
days
Scenario; ACT/360 both legs

Comparison: workbook vs. Claude
Every figure agrees. The differences are $0, apart from rounding errors where the workbook displays whole dollars.
Step
Formula
Workbook
Claude
Difference
Forward
FC_AMT × F0_in
$2,796,720
$2,796,720.00
$0
DF_FC
1 + R_FC × 91/360
1.0071966
1.0071966
0
MM borrow
FC_AMT / DF_FC
€2,382,852
€2,382,851.61
Rounding
MM convert
borrow × S0_in
$2,619,230
$2,619,230.49
Rounding
DF_USD
1 + R_USD × 91/360
1.0106183
1.0106183
0
MM invest
convert × DF_USD
$2,647,042
$2,647,042.16
Rounding
Put premium at settlement
PREM_PUT × FC_AMT × DF_USD
$35,654.61
$35,654.61
$0
Put floor
K_PUT × FC_AMT − premium
$2,602,425
$2,602,425.39
Rounding


1. Forward
The forward locks in $2,796,720.00 at inception, whatever the spot rate is at settlement.
USD_FWD = FC_AMT × F0_in = 2,400,000 × 1.1653 = $2,796,720.00
2. Money market
The money-market hedge locks in $2,647,042.16, which is $149,677.84 below the forward.
Step 1: EUR growth factor.
DF_FC = 1 + 0.02847 × 91 / 360 = 1 + 0.0071966 = 1.0071966
Step 2: borrow EUR today, sized so the €2,400,000 receivable repays the loan plus interest exactly.
Borrow = 2,400,000 / 1.0071966 = €2,382,851.61
Step 3: convert the borrowed EUR to USD at spot.
Convert = 2,382,851.61 × 1.0992 = $2,619,230.49
Step 4: USD growth factor.
DF_USD = 1 + 0.0420063 × 91 / 360 = 1 + 0.0106183 = 1.0106183
Step 5: invest the USD to settlement.
Invest = 2,619,230.49 × 1.0106183 = $2,647,042.16
Check: €2,382,851.61 × 1.0071966 = €2,400,000.00, so the loan repays exactly (spec check V8).
3. Put floor
The put guarantees at least $2,602,425.39 at settlement, after the premium carried forward at R_USD.
Step 1: premium paid today.
Premium today = 0.0147 × 2,400,000 = $35,280.00
Step 2: carry the premium to settlement with DF_USD = 1.0106183 from the money-market step 4.
Premium at settlement = 0.0147 × 2,400,000 × 1.0106183 = $35,654.61
Step 3: floor.
Floor = 1.0992 × 2,400,000 − 35,654.61 = 2,638,080.00 − 35,654.61 = $2,602,425.39
If the premium were not carried forward, the floor would be $2,602,800.00, which is $374.61 higher. Your workbook shows $2,602,425, so it carries the premium forward as spec §4 requires.

Conclusion
The workbook and the independent recalculation agree on every step, so there is no LLM error and no workbook error.

