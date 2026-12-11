# Mortgage Loss Assessment
- Single Page Application.
- Safe. No 3rd party deps, no building, no web server. 
- Private. Personal data is not sent anywhere - stays in your browser.
- One can simply open index.html as a file in a browser.
- Live: https://mortgagestrats.com/?loan=700000&apr=7 (mirror: https://okdzhimiev.github.io/mortgage/?loan=700000&apr=7)

![Screenshot](screenshot.png)

## Features
- **Inputs:** loan amount, APR, term, current payment #, extra principal ($/mo), and other costs ($/mo: escrow, PMI, HOA…).
- **Results table:**
  - **Month N:** the breakdown for the current payment. It follows the mouse when you hover the chart.
  - **To Date / Remaining:** up to the current payment, and from it to the end.
  - **Total:** the plain loan, without extras.
  - **With Extras:** shown when extras are set.
  - **Other and Total rows:** shown when other costs are set.
- **Extra principal payments:**
  - **Recurring:** a monthly extra, starting at the current payment #.
  - **One-off:** lump sums after any payment #, each with an optional **recast**. A recast re-amortizes the balance over the remaining original term, which lowers the payment and keeps the payoff date; the row shows by how much the payment drops.
  - **Interest saved**, for each extra payment and for all together. Each payment counts what it saves on top of the ones before it (the monthly extra comes first), so a later payment never changes the interest saved by an earlier one. A later recast does: it turns the savings so far into lower payments.
  - **Summary note:** new payment, interest saved, and months paid off early.
- **Loan amortization:**
  - Stacked principal and interest areas, with a grey band for other costs.
  - Labelled monthly-payment levels, including each new level after a recast.
  - Total interest and principal shown inside their areas.
  - A line marking the current payment.
  - **Hover:** shows interest and principal summed from the current payment to the hover point, and from there to payoff. Small markers show each range.
- **Investment vs home value:** a one-time investment at a given APY against a home price at a given growth rate, over the mortgage term. Both compound once a year; a note by each rate says how long the value takes to double (or halve). The home price follows the loan amount, taken as 80% of the price, until you enter your own; clear the field to follow again.
- **Shareable links:** the main inputs are kept in the URL.
- **Average interest curve, Ī** (the **Show Average Interest** checkbox by the chart title, kept in the URL as `&avg`, e.g. https://mortgagestrats.com/?loan=700000&apr=7&avg): a dashed line of (interest + other costs) paid to date divided by the number of payments; hover shows its value.

## License
Copyright (C) 2026 Oleg Dzhimiev

Licensed under the [GNU Affero General Public License v3.0](LICENSE) or later (AGPL-3.0-or-later).
You may use, modify and share it. If you distribute it or run a modified version as a website, you must release your source under the same license.
