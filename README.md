# Loan EMI Calculator

A small web component that calculates the monthly EMI for a loan.

## Inputs
- Loan amount in rupees
- Annual interest rate in percent
- Tenure in months

## Outputs
- Monthly EMI
- Total interest
- Total payment

## Validation
- Loan amount must be greater than 0.
- Interest rate must be 0 or more.
- Tenure must be a whole number of months greater than 0.

## Formula
Monthly rate `r = annual rate / 12 / 100`

`EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)`

For 0% interest, `EMI = principal / months`.

## How to run
Open `index.html` in any browser. No installation is needed.

## Test cases checked
| Case | Input | Expected result |
|---|---|---|
| Valid loan | ₹1,00,000, 10%, 12 months | EMI ₹8,791.59 |
| Zero interest | ₹12,000, 0%, 12 months | EMI ₹1,000.00 |
| Invalid amount | ₹0 | Validation message |
| Invalid tenure | 0 months | Validation message |
