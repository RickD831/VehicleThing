# Vehicle Loan Calculator

A client-side, single-file vehicle loan calculator designed to run entirely in the browser and deploy cleanly on **GitHub Pages**.  
No backend, no dependencies, no tracking. 

The tool calculates monthly payments, total interest, total cost, and produces a full amortization schedule with support for common real-world auto-loan variables.

Tool entirely built by ChatGPT 5.2 and handed off to Githup copilot.

---

## Live Demo

https://rickd831.github.io/VehicleThing/vehicle-loan-calculator.html


---

## Features

- Standard amortized auto loan calculation
- Optional:
  - Sales tax (financed or paid up front)
  - Dealer / title / documentation fees
  - Down payment
  - Trade-in value with lien payoff (negative equity supported)
  - Extra monthly payment
  - Balloon / residual value
- Full amortization schedule
- CSV export of payment schedule
- Shareable URLs (inputs are stored in query parameters)
- Fully client-side (HTML + CSS + JavaScript only)

---

## How It Works

### Monthly Payment Formula

The calculator uses the standard amortized loan payment formula with optional balloon (future value):

Payment = ( r × (PV − FV / (1 + r)^n) ) / (1 − (1 + r)^−n)

Where:
- `PV` = amount financed  
- `FV` = balloon / residual value (if any)  
- `r` = monthly interest rate (APR ÷ 12)  
- `n` = number of months  

Extra monthly payments are applied directly to principal and will:
- Reduce the payoff term when no balloon exists
- Be capped to avoid reducing the balance below the balloon when a residual is used

---

## Tax and Trade-In Assumptions

> **Important:** Tax rules vary by state and deal structure.

This calculator assumes:
- Sales tax is calculated on:
Vehicle Price − Trade-In Value

(common in many U.S. states, but not universal)
- Trade-in lien payoff is rolled into financing if negative equity exists
- Sales tax and fees can optionally be financed or paid up front

These assumptions are clearly shown in the deal breakdown for transparency.

---

## Local Usage

You can also run the calculator locally:

- Download `vehicle-loan-calculator.html`
- Double-click to open in any modern browser

No web server required.

---

## CSV Export

The **Download amortization CSV** button exports:
- Month
- Payment
- Interest
- Principal
- Extra payment
- Remaining balance

This is suitable for Excel, Google Sheets, or further analysis.

---

## Browser Compatibility

Tested on:
- Chrome
- Edge
- Firefox
- Safari

Mobile browsers supported.

---

## Disclaimer

This tool is for **informational and planning purposes only**.  
It is not a loan offer and does not account for every jurisdictional, lender, or dealer-specific rule.

Always verify final figures with the lender or dealer.

---

## License

MIT License — use, modify, and distribute freely.
