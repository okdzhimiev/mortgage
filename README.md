# Mortgage Loss Assessment
- Single Page Application.
- Safe. No 3rd party deps, no building, no web server. 
- Private. Personal data is not sent anywhere - stays in your browser.
- One can simply open index.html as a file in a browser.
- Live: https://mortgagestrats.com/#loan=700000&apr=7

![Screenshot](screenshot.png)

## Features
- **Mortgage / Loan** switch: *Loan* is for a car, personal or any other loan with fixed monthly payments. It leaves out the home price, down payment, recasts (with the recast estimate) and the investment vs home value section. Each side keeps its own numbers; a shared link holds the side shown, with `type=loan` for a loan, e.g. https://mortgagestrats.com/#type=loan&loan=45000&apr=7&term=6
- **Key numbers** at the top: monthly payment, total interest, total cost and time to payoff, with what the extras save. The monthly payment includes the monthly extra and other costs, if set. With a recast, it is the one after it. The total cost is every payment until payoff, with extras and other costs, plus the down payment for a home.
- **Inputs:** home price, down payment ($ or %), loan amount, interest rate, term, and under **More options**: other costs ($/mo: escrow, PMI, HOA…) and extra principal ($/mo). The current payment # is at the top of the one-off extra payments: it moves to the latest one when you add, change or remove one, or you can type it in.
  - **Home price − down payment = loan**, and any of them can be edited. The down payment % stays put unless you change it: a new price updates the loan, a new loan updates the price. A note shows when less than 20% down makes PMI likely.
- **Interest vs principal**, in words and as a red/green bar, extras included:
  - **This payment:** how the current payment splits. It follows the mouse when you hover the chart.
  - **Paid / left:** a small table of principal and interest, shown below the current payment # when it is set.
- **Extra principal payments:**
  - **Recurring:** a monthly extra, starting at the current payment # you typed in (from the first payment otherwise).
  - **One-off:** lump sums after any payment #, each with an optional **recast**. A recast re-amortizes the balance over the remaining original term, which lowers the payment and keeps the payoff date; the row shows by how much the payment drops.
  - **Interest saved**, for each extra payment and for all together. Each payment counts what it saves on top of the ones before it (the monthly extra comes first), so a later payment never changes the interest saved by an earlier one. A later recast does: it turns the savings so far into lower payments.
- **Loan amortization:**
  - Stacked principal and interest areas, with a grey band for other costs.
  - Labelled monthly-payment levels, including each new level after a recast (levels too short for a label go without).
  - Total interest and principal shown inside their areas.
  - A line marking the current payment.
  - **Hover:** reads as "pay this, save that": paying the principal of the payments up to the hovered month early (green) saves interest (red) and ends the loan sooner. Lump sums and recasts still to come are taken into account.
  - The numbers are the extra to pay and the interest it saves, on the left, and the principal and interest still left after that, on the right. Small markers show each range.
- **Download CSV**, by the chart title: downloads a spreadsheet file with every payment until payoff: principal, interest, extra principal, recast (yes or blank), other costs, total paid, remaining balance and interest to date. Extras and recasts are included; an extra paid before the first payment is row 0.
- **Recast estimate** (click to open, mortgage only): what a lump sum after a given payment # (while empty: the current payment #) would do. Compares the current loan, the lump sum alone (same payment, paid off sooner) and the lump sum with a recast (lower payment, same payoff date, plus the servicer's fee): monthly payment, time to payoff, interest left, fee and total left to pay. A warning shows when the recast lowers the monthly payment but raises the total cost, as it can after earlier extra payments. Extra payments and recasts already planned count in all three. It is only an estimate: the key numbers, chart and CSV don't change; to add a recast to the plan, use a one-off payment. Optional URL parameters: `recast_after`, `recast_amount`, `recast_fee`.
- **Refinance estimate** (click to open): compares keeping the loan with moving its balance to a new one after a given payment # (while empty: the current payment #), given its interest rate (while empty: 1% below the current one), term and closing costs (paid up front; 3% of the balance while empty, nothing for other loans): monthly payment, time to payoff, interest left, total left to pay, and when the interest saved covers the closing costs. A warning shows when the monthly payment goes down but the total cost goes up. Extra payments and recasts up to the refinance are made on the current loan, any later ones count for both loans; the monthly payments shown are the ones after the recasts. The key numbers, chart and CSV keep showing the current loan. Optional URL parameters: `refi_after`, `refi_apr`, `refi_term`, `refi_costs`.
- **Investment vs home value** (click to open): a one-time investment at a given APY against a home price at a given growth rate, over the mortgage term. Both compound once a year; a note by each rate says how long the value takes to double (or halve). The money invested follows the down payment, its APY follows the one equivalent to the loan's interest rate (compounded monthly, also shown under the interest rate: 7% rate = 7.23% APY), and the home price follows the one in the main inputs, until you enter your own; clear a field to follow again. A dashed **equity** line shows the home value minus the remaining loan balance, extra payments included. Its gain is after interest: equity minus the down payment and all loan payments so far. Other costs and saved rent are not counted.
- **Saved numbers:** the inputs of both sides are saved in the browser (`localStorage`) as you type and are there when you come back. They are not sent anywhere, and don't follow you to another browser or device.
- **Reset** (link next to the title): back to the default numbers on both sides, one-off payments included, and deletes the saved ones. It can't be undone. It stays on the Mortgage or Loan side you are on.
- **Shareable links:** the link under the title has the inputs of the side shown after the `#`, a part browsers don't send to the server. Anyone who gets the link can see the numbers in it. Opening one replaces the numbers saved for that side, and then removes them from the address bar. Older links with a `?` instead still work. The home price is `loan` + `down`; links without `down` assume 20%. `#price=500000&down=100000` works too.
  - `extra`: one-off extra payments as `payment#-amount`, joined by `_`, with an `r` at the end for a recast. `extra=12-10000_24-5000r` is $10,000 after payment #12, and $5,000 after #24 with a recast.
  - `paid`: the current payment # you typed in, e.g. `paid=36`. The page adds an `f` (`36f`) when the number shown has since moved to a later one-off payment.
- **Average loss to date** (the **Average loss to date** checkbox right above the chart, saved with the numbers and in links as `&avg`, e.g. https://mortgagestrats.com/#loan=700000&apr=7&avg): a dashed line showing, at each month, the loss so far (interest + other costs, the money that doesn't pay down the loan) divided by the number of payments made; hover shows its value.

## License
Copyright (C) 2026 Oleg Dzhimiev

Licensed under the [GNU Affero General Public License v3.0](LICENSE) or later (AGPL-3.0-or-later).
You may use, modify and share it. If you distribute it or run a modified version as a website, you must release your source under the same license.
