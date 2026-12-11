# Credit Samadhaan — EMI Calculator

A responsive, dependency-free EMI calculator built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Download and extract `emi-calculator.zip`.
2. Open `index.html` in any modern browser.

No build step, package installation or API key is required.

## Features
- Loan amount, annual interest rate and tenure inputs
- Synchronized number fields and range sliders
- Months / years tenure switch
- Live monthly EMI, total interest and total repayment
- Principal / interest visual breakdown
- Indian Rupee formatting and responsive layout
- Handles a 0% interest rate
- Basic input validation and accessible labels

## Formula
For a reducing-balance loan:

`EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)`

Where `P` is principal, `r` is the monthly interest rate (annual rate / 1200), and `n` is the number of monthly instalments. At 0% interest, EMI is `P / n`.

## Publish
Upload `index.html` to a GitHub repository and enable GitHub Pages in the repository settings, or import the folder into CodeSandbox as a static project.

## Note
The calculator provides estimates. Actual lender calculations may differ due to fees, rate changes, dates and loan terms.
