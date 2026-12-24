# Loan portfolio: where the money went and what came back

![Cover](docs/cover.png)

A two-page Power BI report on a consumer loan book. 38,576 applications, 435.76M funded, 473.07M received back.

**Tools:** Power BI, DAX (time intelligence, field parameters), data modelling

![Summary](docs/summary.png)

## The question

The book grew every quarter. The question a risk team actually needs answered is whether the loans that perform pay for the ones that fail, and what the failures cost.

## The data

One row per loan application: funded amount, amount received, interest rate, grade, term, purpose, debt-to-income ratio, home ownership, address state, issue date and loan status (Fully Paid, Current, Charged Off). Originations run through 2021.

## What I built

**Page 1, portfolio summary.** KPI cards for total applications, total funded, total received and month-to-date applications; a month-by-month trend; funded and received by loan purpose; applications by state on a map; term mix; and four slicers (purpose, grade, state, loan status).

A field parameter called Selected Measure drives the trend, the map and the purpose chart, so the reader can switch all three between applications, funded amount and received amount without leaving the page. Month-to-date applications is a time-intelligence measure rather than a static number.

**Page 2, repayment performance.** Cards and a table split by loan status, a quarterly table, interest rate by status, debt-to-income against loan amount as a scatter, term distribution as a 100% stacked bar, and loan amount by home ownership.

## What it shows

- 32,145 loans are fully paid (83.3%), 5,333 are charged off (13.8%) and 1,098 are current (2.8%).
- Fully paid loans returned 411.59M on 351.36M funded, a 117% return.
- Charged-off loans took 65.52M of funding and returned 37.28M, so about 28.24M of principal was never recovered.
- Across the whole book, 473.07M came back on 435.76M funded, an 8.6% gross return. That is the number the 28.24M sits against.
- Origination grows every quarter: 7,238 applications in Q1 to 12,146 in Q4, with funded amount moving from 55.9M to 146.6M over the same four quarters.
- 36-month terms are 73.2% of the book (28.24K loans); 60-month terms are 26.8%.
- Debt consolidation is the largest purpose by funded amount and dominates the purpose chart.

## What I would do with it

1. **Price the failure rate into the rate.** A 117% return on the performing book against 28.24M of lost principal is the entire margin argument, and it belongs in the pricing conversation, not only in the monthly report.
2. **Screen on debt-to-income at application.** It is in the file at origination and it is the field most likely to separate the statuses once it is plotted as an average rather than a sum.
3. **Watch the quarter where funded and received start to separate.** That divergence is the earliest warning that growth is coming from weaker loans.

## Limits

- One year of originations. Without a vintage view, the loans have not had equal time to mature, so the status split is a snapshot rather than a survival curve.
- "Received" is total payments, not profit. Cost of funds, servicing costs and post-write-off recoveries are not in the file.
- Status is as recorded in the snapshot; current loans will move.

## In this repo

- `powerbi/loan-portfolio.pbix` — the report
- `docs/summary.png`, `docs/repayment-performance.png` — page screenshots
