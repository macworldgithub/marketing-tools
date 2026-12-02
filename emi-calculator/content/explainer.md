# How EMI Calculator Works

The Equated Monthly Installment (EMI) Calculator models loan amortizations under reducing-balance and flat-rate credit structures using arbitrary-precision decimal arithmetic.

## Reducing Balance Formula
For standard mortgages, auto loans, and personal financing, the reducing balance monthly installment is computed as:
$$\text{EMI} = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}$$
where:
- $P$ is the principal loan amount.
- $r = \frac{\text{Annual Interest Rate}}{12 \times 100}$ represents the periodic monthly interest rate.
- $n = \text{tenure in months}$.

## Flat Rate Mode
In retail consumer electronics or vehicle dealer financing, lenders occasionally advertise "flat rate" interest. In flat-rate loans, interest is computed against the entire original principal regardless of ongoing repayments:
$$\text{EMI}_{\text{flat}} = \frac{P + \left(P \times \frac{\text{Rate}}{100} \times \text{Years}\right)}{n}$$
Our tool labels this mode explicitly to help borrowers identify the substantially higher effective interest cost of flat loans compared to diminishing balance financing.

## Standard USD & Currency Formatting
All calculations default to US Dollars ($ USD) using standard international thousands grouping (`en-US`, e.g., `$100,000.00` and `$1,000,000.00`) rounded to two decimal places. Additional major currencies including EUR (€), GBP (£), CAD (C$), and AUD (A$) are available in the currency selector.

## Amortization Schedule Integrity
Each month, interest is calculated on the remaining balance: $\text{interest} = \text{round}(\text{balance} \times r, 2)$, and principal repayment is $\text{EMI} - \text{interest}$. The final payment adjusts by the few accumulated fractional cents to guarantee the ending balance is exactly $0.00$.

## Important Financial Disclaimer
This EMI calculator is provided exclusively for personal educational and informational modeling purposes. It does not constitute formal financial, investment, lending, or tax advice. Actual loan terms, processing fees, insurance charges, and prepayment penalties vary across banking institutions. Always consult your financial advisor or lending officer before finalizing credit agreements.