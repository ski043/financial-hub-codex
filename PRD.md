# Finance Hub MVP PRD

## 1. Summary

Finance Hub is a full-stack personal finance web app that gives everyday users a clear, centralized view of their financial life. The MVP should feel like a real, polished consumer finance product: users can sign up, manage their own financial records, see dashboard metrics calculated from those records, and explore realistic demo data immediately after setup.

Finance Hub is not a banking integration product, tax product, accounting system, or trading terminal. The MVP should focus on manual data management, realistic seed data, useful calculations, clean visualizations, and a credible demo experience.

## 2. Problem

Most people have financial information spread across accounts, cards, subscriptions, investment apps, loans, and spreadsheets. This makes simple questions hard to answer:

- How much money do I have right now?
- How much came in and went out this month?
- Where is my money going?
- What recurring subscriptions am I paying for?
- What assets do I own and what debts do I owe?
- Is my net worth improving or declining?

The MVP solves this by giving users one place to manually track and understand their cash flow, assets, debts, subscriptions, investments, and net worth.

## 3. Why Now

This product is being built as a demo-quality MVP that tests whether a coding agent can deliver a realistic full-stack consumer finance app. The timing matters because the MVP should demonstrate product structure, CRUD workflows, dashboard calculations, data modeling, responsive UI, realistic demo data, and financial logic in one cohesive product.

The priority is not production-grade financial infrastructure. The priority is a working app that feels credible when clicked through, presented, and lightly used.

## 4. Target User

The target user is an everyday person who wants a clearer overview of their finances without using a complex accounting tool.

They may have salary income, regular expenses, rent or mortgage payments, subscriptions, cash accounts, investments, crypto holdings, credit card debt, loans, and savings goals.

After using Finance Hub, they should be able to quickly understand their current financial position and whether it is improving.

## 5. Product Principles

- **Clear over complex:** prioritize readable summaries, simple flows, and obvious calculations.
- **Real data over static mockups:** dashboard numbers should come from underlying user or seed data.
- **Demo-ready by default:** the app should look alive immediately after setup.
- **Manual-first MVP:** users can add, edit, and delete records without bank or market integrations.
- **Finance-appropriate design:** premium, calm, trustworthy, responsive, and low-noise.

## 6. Goals

- Provide a protected personal finance dashboard with calculated financial metrics.
- Let users manage transactions, subscriptions, assets, liabilities, and investments.
- Show meaningful charts for cash flow, spending, net worth, and allocation.
- Include realistic seed/demo data that makes the app presentable immediately.
- Support basic authentication and protected app routes.
- Deliver a polished responsive UI suitable for desktop, tablet, and mobile.

## 7. Non-Goals

- Real bank connections or Plaid integration.
- Payment processing.
- Required real-time stock or crypto market APIs.
- Regulated financial advice.
- Advanced tax planning.
- Multi-user household sharing.
- Native mobile apps.
- Enterprise roles, permissions, audit logs, or compliance systems.
- Complex accounting workflows such as reconciliation, double-entry accounting, invoicing, or tax categorization.

## 8. Success Criteria

The MVP is successful when:

- A new user can sign up, log in, and access protected app routes.
- The app can be demoed immediately with realistic seed data.
- Dashboard metrics are calculated from app data, not manually hardcoded.
- Users can create, update, and delete core records in the main sections.
- Net worth, income, expenses, cash flow, subscription spend, debts, and investment value are visibly reflected across the app.
- Charts update when underlying data changes.
- The app has a coherent responsive layout across desktop, tablet, and mobile.
- A viewer can understand the product value within 30 seconds of seeing the landing page and dashboard.

Suggested implementation acceptance checks:

- Dashboard loads with non-empty demo charts and metrics.
- Adding an expense changes monthly expenses, cash flow, spending category chart, and recent transactions.
- Adding a financial account, asset, investment holding, or liability changes net worth as appropriate.
- Adding a subscription changes monthly subscription spend and upcoming renewals.
- Adding a transfer does not change monthly income or monthly expenses.
- Logging out prevents access to protected dashboard routes.

## 8.1 Resolved Domain Decisions

The MVP should follow the domain language in [CONTEXT.md](./CONTEXT.md). These decisions are especially important for implementation:

- Use **User** for the authenticated person. Do not use "account" for authentication.
- Use **Financial Account** for cash-like places money sits or moves through, such as checking, savings, cash, and credit cards.
- Use **Asset** for owned value that is not a Financial Account balance or Investment Holding.
- Use **Liability** as the domain term for obligations. "Debt" may appear in user-facing copy.
- A **Credit Card** is a Financial Account for transaction/payment-source purposes, with its outstanding balance represented as a linked Liability.
- Use **Investment Holding** for manually maintained portfolio positions. Investment Holdings contribute to net worth and should not be duplicated as Assets.
- Use **Transaction** for dated income or expense events. Amounts are positive magnitudes; income/expense type determines cash-flow effect.
- Use **Transfer** for money moved between Financial Accounts. Transfers do not count as income or expense.
- Credit card payments are Transfers that reduce the linked Liability and should not be counted as new expenses.
- Loan payments for non-credit-card Liabilities are expense Transactions in the MVP; the Liability balance is maintained separately.
- Subscriptions forecast recurring spend and renewals, but do not automatically create Transactions.
- Expected monthly income is a planning value only. Actual monthly income comes from income Transactions.
- Historical net worth charts use Net Worth Snapshots. Current net worth is calculated from current records.
- Savings rate is based on actual income minus actual expenses, divided by actual income. Transfers are excluded.
- Cash balance includes positive cash-like Financial Account balances only. It excludes available credit and Investment Holdings.
- Monthly expenses include actual expense Transactions only. Forecasted Subscription spend is shown separately.
- Monthly subscription spend is the normalized monthly equivalent of active Subscriptions.
- Demo data belongs to each User once loaded. New Users start with Demo Data by default and may clear it.
- The MVP supports one Preferred Currency per User. Demo Data uses USD by default.
- Insights are generated fresh from current records and are not persisted, dismissed, or tracked as read.
- Notification preferences, connected accounts, and data export are non-functional settings placeholders in the MVP.

## 9. MVP Scope

### 9.1 Public Landing Page

The landing page should sell the product clearly and visually.

Required sections:

- Hero section with clear product promise and primary call to action.
- Product value proposition.
- Dashboard preview or visual product mockup.
- Feature sections for dashboard, transactions, subscriptions, net worth, investments, and insights.
- Trust/security-oriented section that explains privacy and manual-first tracking.
- Pricing or plan section with one free tier.
- FAQ section.
- Final call to action.

Landing page copy should make Finance Hub feel premium, trustworthy, and easy to understand.

Pricing requirement:

- Finance Hub should be presented as free for the MVP.
- The pricing section should render one tier only: Free.
- The Free tier should include the core MVP capabilities: dashboard, transactions, subscriptions, assets and liabilities, investments, insights, settings, and demo data.
- The app should not show paid tiers, checkout buttons, payment forms, upgrade flows, or "coming soon" paid plans in the MVP.

### 9.2 Authentication

Required capabilities:

- Sign up.
- Log in.
- Log out.
- Protect app routes from logged-out users.
- Associate user-created records with the authenticated user.

MVP auth does not need advanced account management, MFA, email verification, or enterprise security features.

### 9.3 Dashboard

The dashboard is the primary app screen.

Required metrics:

- Total net worth.
- Cash balance.
- Monthly income.
- Monthly expenses.
- Monthly cash flow.
- Savings rate.
- Monthly subscription spend.
- Investment value.
- Total debt.

Required visualizations:

- Net worth over time.
- Income vs expenses.
- Spending by category.
- Asset allocation.

Required summaries:

- Recent transactions.
- Upcoming subscription renewals.
- Top spending categories.
- Financial insights.
- Investment summary.

Metric definitions:

- **Monthly income:** sum of income Transactions in the selected/current month. Expected monthly income from settings does not count as actual income.
- **Monthly expenses:** sum of actual expense Transactions in the selected/current month. Forecasted Subscription spend does not count unless the charge is recorded as an expense Transaction.
- **Monthly cash flow:** monthly income minus monthly expenses.
- **Savings rate:** monthly cash flow divided by monthly income, shown as a percentage when income is greater than zero. Transfers do not affect savings rate.
- **Monthly subscription spend:** normalized monthly equivalent of active Subscriptions.
- **Investment value:** sum of current value across Investment Holdings.
- **Cash balance:** sum of positive cash-like Financial Account balances, excluding credit card available credit and Investment Holdings.
- **Total assets:** sum of positive Financial Account balances, Assets, and Investment Holdings.
- **Total liabilities:** sum of active Liabilities.
- **Net worth:** total assets minus total liabilities.

### 9.4 Transactions

Users should be able to manage income and expense records, plus transfers between Financial Accounts.

Required capabilities:

- View transactions in a table or list.
- Add transaction.
- Edit transaction.
- Delete transaction.
- Add transfer.
- Edit transfer.
- Delete transfer.
- Search transactions.
- Filter by type, category, Financial Account, and date range.
- Categorize transactions.

Fields:

- Description.
- Amount.
- Type: income or expense.
- Category.
- Financial Account.
- Date.
- Notes.

Transfer fields:

- Description.
- Amount.
- From Financial Account.
- To Financial Account.
- Date.
- Notes.

Suggested categories:

- Salary.
- Rent.
- Groceries.
- Restaurants.
- Transport.
- Shopping.
- Subscriptions.
- Investments.
- Travel.
- Health.
- Utilities.
- Insurance.
- Loan Payment.

Transactions should power dashboard cash flow metrics, recent transactions, income vs expenses charts, and spending category charts. Transfers may appear in account activity or recent activity, but they should not affect income, expenses, cash flow, savings rate, or spending category charts.

### 9.5 Subscriptions

Users should be able to understand and manage recurring spending.

Required capabilities:

- View subscriptions.
- Add subscription.
- Edit subscription.
- Delete subscription.
- Filter by status or category.
- See upcoming renewals.

Fields:

- Name.
- Cost.
- Billing cycle: monthly, yearly, weekly, quarterly.
- Category.
- Status: active, paused, canceled.
- Next renewal date.
- Payment Financial Account.

Calculated values:

- Monthly subscription spend as the normalized monthly equivalent of active Subscriptions.
- Annualized subscription spend.
- Number of active subscriptions.
- Upcoming renewals using actual renewal amounts and dates.
- Most expensive subscriptions.

Subscriptions should not automatically create expense Transactions when they renew.

### 9.6 Financial Accounts, Assets, Liabilities, and Net Worth

Users should be able to track what they own and owe.

Required capabilities:

- View financial accounts.
- Add financial account.
- Edit financial account.
- Delete financial account.
- View assets and liabilities.
- Add asset.
- Edit asset.
- Delete asset.
- Add liability.
- Edit liability.
- Delete liability.
- See total assets, total liabilities, total debt as user-facing copy, and net worth.

Financial Account types:

- Checking account.
- Savings account.
- Cash.
- Credit card.

Asset types:

- Retirement account.
- Property.
- Other asset.

Liability types:

- Credit card debt.
- Car loan.
- Student loan.
- Mortgage.
- Personal loan.
- Other debt.

Net worth formula:

```text
net worth = positive financial account balances + assets + investment holdings - liabilities
```

Historical net worth charts should use Net Worth Snapshots. Current net worth should be calculated from current Financial Accounts, Assets, Liabilities, and Investment Holdings.

### 9.7 Investments

Users should be able to view a simple manually managed portfolio.

Required capabilities:

- View portfolio summary.
- View holdings table.
- Add holding.
- Edit holding.
- Delete holding.
- See allocation by asset type.
- See gain/loss.
- Optional watchlist placeholder.

Fields:

- Asset name.
- Ticker.
- Asset type: stock, ETF, crypto, other.
- Quantity.
- Average cost.
- Current price.
- Current value.
- Gain/loss.
- Gain/loss percentage.

Calculations:

- Current value = quantity multiplied by current price.
- Cost basis = quantity multiplied by average cost.
- Gain/loss = current value minus cost basis.
- Gain/loss percentage = gain/loss divided by cost basis.

Investment Holdings are manually maintained and should not be duplicated as Assets. Recording an investment-related Transaction should not automatically update holding quantity, average cost, current price, or gain/loss.

Live market data is optional and out of scope. Realistic mock prices are acceptable.

### 9.8 Insights

Insights should provide useful rule-based observations based on user data.

Required examples:

- Spending is higher or lower than last month.
- Savings rate is positive or negative this month.
- A large subscription renewal is coming up.
- One category is the largest expense category.
- Net worth increased or decreased over time.
- Subscription spending is high relative to income.
- Investment allocation is concentrated in one asset type.

Insights do not need AI. They should be explainable, generated fresh from current app data, and not persisted, dismissed, or tracked as read/unread in the MVP.

### 9.9 Settings

Settings should make the app feel complete without adding heavy account infrastructure.

Required fields and controls:

- Name.
- Email.
- Preferred currency.
- Expected monthly income.
- Savings target.
- Notification preferences.
- Connected accounts placeholder.
- Data export placeholder.

Settings should influence display where practical, especially preferred currency and savings target. Notification preferences, connected accounts, and data export should be visible placeholders only; they should not send messages, start bank-linking flows, or export files.

## 10. Demo Data Requirements

The app should include seed data so the product is useful immediately after setup.

Demo Data should belong to a specific User once loaded. New Users should start with Demo Data by default and should have a clear action to remove it and start fresh.

Demo data should include:

- 6 months of transactions.
- Salary income.
- Rent.
- Groceries.
- Restaurants.
- Transport.
- Utilities.
- Subscriptions.
- Health expenses.
- Travel expenses.
- Checking Financial Account.
- Savings Financial Account.
- Credit Card with a linked Liability.
- Stock holdings.
- ETF holdings.
- Crypto holdings.
- Credit card debt.
- Car loan.
- 6 months of net worth history.

Demo data should create realistic variation over time so charts do not look flat or fake.

The app should still support real user-created data through CRUD flows.

Demo Data should use USD as the default currency.

## 11. Suggested Data Model

This is a suggested MVP model, not a required implementation contract.

### User

- id.
- name.
- email.
- preferredCurrency.
- expectedMonthlyIncome.
- savingsTarget.
- notificationPreferences.
- hasLoadedDemoData.
- createdAt.
- updatedAt.

### Financial Account

- id.
- userId.
- name.
- type.
- balance.
- currency.
- institution.
- linkedLiabilityId.
- notes.
- createdAt.
- updatedAt.

### Transaction

- id.
- userId.
- description.
- amount.
- type: income or expense.
- category.
- financialAccountId.
- date.
- notes.
- createdAt.
- updatedAt.

### Transfer

- id.
- userId.
- description.
- amount.
- fromFinancialAccountId.
- toFinancialAccountId.
- date.
- notes.
- createdAt.
- updatedAt.

### Asset

- id.
- userId.
- name.
- type.
- value.
- currency.
- institution.
- notes.
- createdAt.
- updatedAt.

### Liability

- id.
- userId.
- name.
- type.
- balance.
- interestRate.
- minimumPayment.
- dueDate.
- notes.
- createdAt.
- updatedAt.

### Subscription

- id.
- userId.
- name.
- cost.
- billingCycle.
- category.
- status.
- nextRenewalDate.
- paymentFinancialAccountId.
- createdAt.
- updatedAt.

### Investment Holding

- id.
- userId.
- name.
- ticker.
- assetType.
- quantity.
- averageCost.
- currentPrice.
- currency.
- createdAt.
- updatedAt.

### Net Worth Snapshot

- id.
- userId.
- date.
- totalAssets.
- totalLiabilities.
- netWorth.
- createdAt.

## 12. Navigation

Primary app navigation:

- Dashboard.
- Transactions.
- Subscriptions.
- Financial Accounts.
- Assets and Liabilities.
- Net Worth.
- Investments.
- Insights.
- Settings.

The app should use a persistent navigation pattern on desktop and a mobile-appropriate collapsed navigation on smaller screens.

## 13. UX Requirements

- The first app screen after login should be the dashboard.
- New users should start with Demo Data by default.
- CRUD flows should use clear forms with validation.
- Destructive actions should require confirmation.
- Empty states should explain what to add next.
- Demo data should avoid empty first impressions.
- Tables should remain usable on smaller screens through responsive layout or card-style mobile rows.
- Charts should have readable labels and tooltips.
- Currency formatting should respect the user's preferred currency.
- Dates should be formatted consistently.

## 14. Visual Direction

Finance Hub should feel:

- Premium.
- Trustworthy.
- Calm.
- Clean.
- Modern.
- Clear.
- Finance-appropriate.

Design guidance:

- Use restrained color, strong spacing, and clear hierarchy.
- Avoid overwhelming users with too many competing charts.
- Prefer dense but readable dashboard panels over marketing-heavy app screens.
- Make key metrics scannable at a glance.
- Use visual status indicators sparingly and consistently.
- Ensure charts and tables are legible on desktop, tablet, and mobile.

## 15. Functional Acceptance Criteria

### Landing Page

- Logged-out users can view the public landing page.
- Primary call to action routes users to sign up or login.
- The landing page communicates what Finance Hub does without needing app access.
- The pricing section shows exactly one Free tier and does not imply payment or upgrades.

### Auth

- Logged-out users cannot access protected app routes.
- Logged-in users can access dashboard and app sections.
- Users can log out and return to the public experience.

### Dashboard

- Dashboard shows all required metrics.
- Dashboard metrics are calculated from user or seed data.
- Dashboard charts render with realistic data.
- Dashboard recent transactions match transaction records.
- Dashboard upcoming renewals match active subscription records.
- Transfers do not affect income, expenses, cash flow, savings rate, or spending by category.
- Subscription spend and monthly expenses remain separate metrics.

### Transactions

- Users can add, edit, and delete transactions.
- Users can add, edit, and delete transfers.
- Search and filters update the transaction list.
- Transaction changes update dashboard metrics and charts.
- Transfer changes update Financial Account balances or account activity where implemented, but do not affect income or expense metrics.

### Subscriptions

- Users can add, edit, and delete subscriptions.
- Active subscriptions affect monthly and annual subscription spend.
- Upcoming renewals are calculated from renewal dates.
- Subscriptions do not automatically create Transactions.

### Financial Accounts, Assets, Liabilities, and Net Worth

- Users can add, edit, and delete Financial Accounts.
- Users can add, edit, and delete assets and liabilities.
- Total assets, total liabilities, and net worth update after changes.
- Credit Cards can have linked Liabilities.
- Net worth history is visible as a chart using Net Worth Snapshots.

### Investments

- Users can add, edit, and delete holdings.
- Current value and gain/loss are calculated from quantity, average cost, and current price.
- Portfolio allocation is visible.
- Investment Holdings contribute to net worth and are not duplicated as Assets.

### Insights

- Insights are generated from current app data.
- Insights change when meaningful underlying data changes.
- Insights remain rule-based and explainable.
- Insights are not persisted, dismissed, or tracked as read/unread.

### Settings

- Users can edit basic profile and finance preferences.
- Preferred currency affects displayed financial values where implemented.
- Preferred currency is single-currency only; the MVP does not support exchange rates or mixed-currency totals.
- Notification preferences, connected accounts, and data export are placeholders only.

## 16. Build Phases

### Phase 1: Foundation

- App shell, routing, layout, responsive navigation.
- Landing page.
- Basic authentication and route protection.
- Database/schema setup.
- Per-user Demo Data seeded by default.

### Phase 2: Core Data Workflows

- Transactions CRUD.
- Transfers CRUD.
- Financial Accounts CRUD.
- Subscriptions CRUD.
- Assets and liabilities CRUD.
- Investment holdings CRUD.
- Settings form.

### Phase 3: Calculations and Dashboard

- Dashboard metric calculation layer.
- Cash flow charts.
- Spending category charts.
- Net worth chart.
- Asset allocation chart.
- Recent transactions and upcoming renewals.

### Phase 4: Insights and Polish

- Rule-based insights.
- Empty states.
- Form validation.
- Mobile/tablet polish.
- Demo walkthrough readiness.

## 17. Key Open Decisions

- Which stack should be used? Suggested default: Next.js, TypeScript, Tailwind, a component library, Prisma, and a local or hosted SQL database.
- What level of test coverage is expected for the MVP?
- Should data persistence be local-only for the demo or database-backed for real user-created records?
- Should auth be implemented with a full auth provider or a lightweight persisted MVP auth flow?

## 18. Recommended Defaults

To keep scope tight, the recommended MVP defaults are:

- Use one preferred currency per user.
- Use USD for Demo Data.
- Seed realistic Demo Data for each new User by default.
- Allow every User to clear Demo Data and start fresh.
- Store net worth snapshots for demo history and update current net worth from current records.
- Use manually entered current prices for investments.
- Use rule-based insights only.
- Keep account connection and export features as visible placeholders.
- Present one Free pricing tier only.

## 19. PR/FAQ Draft

### Press Release

Finance Hub gives everyday users a clear view of their financial life in one modern dashboard. Instead of jumping between bank apps, spreadsheets, investment accounts, and subscription lists, users can track their income, spending, assets, debts, subscriptions, investments, and net worth in one place.

With Finance Hub, users can answer simple but important questions quickly: how much money they have, where it is going, what recurring costs they are paying for, what they own, what they owe, and whether their financial situation is improving.

The MVP is manual-first and demo-ready. Users can create and manage their own data, while realistic seed data makes the product easy to understand immediately.

### FAQ

**Does Finance Hub connect to bank accounts?**

No. Bank integrations are out of scope for the MVP. The MVP focuses on manual tracking and realistic demo data.

**Does Finance Hub provide financial advice?**

No. Insights are rule-based observations, not regulated advice.

**Are dashboard numbers real?**

Dashboard numbers are calculated from user-created or seed data. They should not be static mockup values.

**Does Finance Hub need live stock prices?**

No. Users can enter realistic current prices manually for the MVP.

**What makes this more than a static dashboard?**

Users can add, edit, and delete records across core finance areas, and the dashboard updates based on those records.

## 20. Questions for the Product Owner

These decisions would sharpen the implementation plan:

- What tech stack do you want to use, or should the builder choose?
- Is the MVP primarily for a video demo, personal use, or as a portfolio product?
- Should the app start with demo data automatically after signup?
- Should authentication be real persisted auth or a lightweight MVP auth flow?
- Which currency should be the default?
- Is there a preferred visual style or existing brand direction?
- Should data persistence be local-first, database-backed, or hosted?
- Do you want tests included in the initial build scope?
