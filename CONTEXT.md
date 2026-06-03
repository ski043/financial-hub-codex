# Finance Hub

Finance Hub helps an individual understand their personal financial position across cash flow, recurring spending, assets, liabilities, investments, and net worth.

## Language

**User**:
The authenticated person using Finance Hub to track their own financial life.
_Avoid_: Account, customer

**Financial Account**:
A cash-like place where money sits or moves through, such as checking, savings, cash, or a credit card payment source. A **User** can have many **Financial Accounts**; positive balances contribute to the asset side of net worth.
_Avoid_: Account

**Asset**:
Something the **User** owns that contributes positive value to net worth, excluding cash-like balances represented as **Financial Accounts** and portfolio positions represented as **Investment Holdings**.
_Avoid_: Holding, account

**Liability**:
Something the **User** owes that reduces net worth, such as a credit card balance, loan, mortgage, or other obligation. "Debt" may appear in user-facing copy, but the domain term is **Liability**.
_Avoid_: Debt

**Credit Card**:
A **Financial Account** used as a transaction payment source whose outstanding balance is represented as a linked **Liability**.
_Avoid_: Debt account

**Investment Holding**:
A manually maintained portfolio position owned by the **User**, such as a stock, ETF, crypto asset, or similar investment. Investment Holdings contribute to net worth through their current value and should not be duplicated as **Assets**.
_Avoid_: Investment, asset

**Subscription**:
A recurring service or commitment the **User** pays for. Subscriptions forecast recurring spend and upcoming renewals, but they do not create **Transactions** automatically.
_Avoid_: Recurring transaction

**Transaction**:
A dated income or expense event recorded by the **User**. Transaction amounts are treated as positive magnitudes; whether they increase or decrease cash flow is determined by whether the Transaction is income or expense. Transactions represent actual money movement, not forecasted subscription renewals, and they do not automatically change **Investment Holdings**.
_Avoid_: Renewal, payment

**Transfer**:
A dated movement of money between two **Financial Accounts** owned by the same **User**. Transfer amounts are treated as positive magnitudes. Transfers may appear in account activity but do not count as income or expense; credit card payments are Transfers that reduce the card's linked **Liability**.
_Avoid_: Transaction

**Loan Payment**:
A **Transaction** representing money paid toward a non-credit-card **Liability**, such as a car loan, student loan, mortgage, or personal loan. In the MVP, Loan Payments are treated as expenses and do not automatically split principal from interest.
_Avoid_: Transfer

**Expected Monthly Income**:
A planning value set by the **User** for comparison against actual income. It does not count as income unless represented by an income **Transaction**.
_Avoid_: Monthly salary

**Net Worth Snapshot**:
A dated record of the **User's** total net worth at a point in time. Historical net worth charts use Net Worth Snapshots; current net worth is calculated from current **Financial Accounts**, **Assets**, **Liabilities**, and **Investment Holdings**.
_Avoid_: Derived history

**Savings Rate**:
The percentage of actual income left after actual expenses for a period. Transfers, including transfers to savings accounts, do not directly affect Savings Rate.
_Avoid_: Savings transfer rate

**Cash Balance**:
The sum of positive cash-like **Financial Account** balances, such as checking, savings, and cash. Cash Balance excludes credit card available credit and **Investment Holdings**.
_Avoid_: Available credit, portfolio value

**Monthly Expenses**:
The sum of actual expense **Transactions** in a month. Monthly Expenses exclude forecasted **Subscription** spend unless the subscription charge is recorded as an expense Transaction.
_Avoid_: Recurring spend

**Monthly Subscription Spend**:
The normalized monthly equivalent of active **Subscriptions**. Upcoming renewals separately show the actual renewal amount and renewal date.
_Avoid_: Renewal total

**Demo Data**:
Realistic starter financial records used to make Finance Hub understandable immediately. Demo Data belongs to a specific **User** once loaded, so edits do not affect other users. New Users start with Demo Data by default and may clear it to start fresh.
_Avoid_: Mock data, shared sample data

**Preferred Currency**:
The single currency a **User** uses for entering and viewing financial values in the MVP. Finance Hub does not convert between currencies or calculate mixed-currency totals in the MVP. Demo Data uses USD by default.
_Avoid_: Multi-currency, exchange rate

**Insight**:
A rule-based observation generated from the **User's** current financial records. Insights are generated fresh from current data in the MVP and are not saved, dismissed, or tracked as read.
_Avoid_: Alert, notification

**Notification Preference**:
A **User** setting that expresses how the user would like to be notified in a future version. Notification Preferences do not trigger emails, push notifications, scheduled reminders, or background jobs in the MVP.
_Avoid_: Notification

**Connected Account Placeholder**:
A non-functional settings element that signals future support for external financial connections. It does not start OAuth, Plaid, bank-linking, or simulated connection flows in the MVP.
_Avoid_: Connected account

**Data Export Placeholder**:
A non-functional settings element that signals future support for exporting the **User's** records. It does not produce files or export data in the MVP.
_Avoid_: Export

## Example Dialogue

Dev: "Should login accounts and bank accounts use the same Account model?"

Domain expert: "No. The authenticated person is the User. Checking and savings records are Financial Accounts."

Dev: "Does a stock position count as an Asset?"

Domain expert: "It contributes to net worth like an Asset, but the canonical term for the portfolio item is Investment Holding."

Dev: "Should VOO also be entered as an Asset?"

Domain expert: "No. VOO is an Investment Holding, and its current value contributes to net worth from there."

Dev: "If the user records a $1,000 investment transaction, should VOO quantity increase?"

Domain expert: "No. Investment Holdings are manually maintained in the MVP."

Dev: "If the user moves $500 from checking to savings, did they spend $500?"

Domain expert: "No. That is a Transfer between Financial Accounts and should not affect income or expense metrics."

Dev: "If the user pays $1,000 toward a credit card, is that a new expense?"

Domain expert: "No. The card charges were expenses; the card payment is a Transfer that reduces the linked Liability."

Dev: "If the user pays $450 toward a car loan, is that handled the same way as a credit card payment?"

Domain expert: "No. In the MVP, a car loan payment is a Loan Payment Transaction, and the Liability balance is maintained separately."

Dev: "Is a credit card an account or a liability?"

Domain expert: "Both concepts are involved. The card is a Financial Account for transactions, and its outstanding balance is a linked Liability."

Dev: "Should a Netflix subscription create an expense every month?"

Domain expert: "No. The Subscription forecasts recurring spend, while the actual charge is a Transaction if the user records it."

Dev: "If the user sets expected income to $5,000, should the dashboard count that as this month's income?"

Domain expert: "No. Actual income comes from Transactions; expected income is only a planning value."

Dev: "If today's checking balance changes, should January's net worth chart change too?"

Domain expert: "No. January's chart value comes from a Net Worth Snapshot captured for January."

Dev: "If the user transfers $1,000 to savings, does that increase Savings Rate?"

Domain expert: "No. Savings Rate is based on income minus expenses, divided by income; transfers are excluded."

Dev: "Should unused credit card limit count as cash?"

Domain expert: "No. Cash Balance only includes positive cash-like Financial Account balances."

Dev: "If Netflix is an active Subscription but no charge was recorded this month, does it count in Monthly Expenses?"

Domain expert: "No. It counts in subscription spend, but Monthly Expenses only include actual expense Transactions."

Dev: "If a subscription costs $120 per year, does Monthly Subscription Spend show $120 this month?"

Domain expert: "No. Monthly Subscription Spend includes the normalized $10 monthly equivalent; upcoming renewals show the actual $120 renewal."

Dev: "If one user edits a demo transaction, should every other demo user see that edit?"

Domain expert: "No. Demo Data is copied for a specific User when loaded."

Dev: "Should a new User see an empty dashboard after signup?"

Domain expert: "No. New Users start with Demo Data so the product is useful immediately, with an option to clear it."

Dev: "Can one User track checking in AED, investments in USD, and property in EUR?"

Domain expert: "No. In the MVP, each User has one Preferred Currency for all financial values."

Dev: "What currency should seeded demo records use?"

Domain expert: "Demo Data uses USD by default."

Dev: "If an Insight says spending is up this month, should the user be able to dismiss it permanently?"

Domain expert: "No. MVP Insights are generated fresh from the current data and are not persisted."

Dev: "If subscription renewal notifications are enabled, should the MVP send an email?"

Domain expert: "No. Notification Preferences are placeholders in the MVP and do not send messages."

Dev: "Should clicking connected accounts start a fake bank-linking flow?"

Domain expert: "No. Connected Account Placeholder is static in the MVP."

Dev: "Should the export button download a CSV in the MVP?"

Domain expert: "No. Data Export Placeholder is visible but non-functional in the MVP."
