# SpendWise

SpendWise is a responsive personal finance dashboard for tracking income, expenses, and monthly savings. Transactions are stored in the browser with LocalStorage.

## Run locally

1. Install Node.js (20 or later).
2. From the project folder, install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000).

The dashboard seeds a small set of demo transactions the first time it is opened. Add, edit, or delete entries to try it out; changes persist in that browser. Clear the `spendwise.transactions.v1` and `spendwise.theme.v1` entries in LocalStorage to reset the demo.

## Features

- Balance, all-time income and expenses, and current-month savings summaries.
- Income and expense entry with title, amount, category, date, and description.
- Transaction search, category selection, and Today / This week / This month / All time date filters.
- Category pie chart and six-month income-versus-expenses bar chart.
- Dark and light themes, responsive navigation, and add/edit/delete notifications.

The interactive dashboard is in `components/SpendWiseDashboard.tsx`, its styles are in `components/SpendWiseDashboard.css`, and the page is mounted at `app/page.tsx`. Chart.js is loaded from the free jsDelivr CDN, so an internet connection is needed to display the charts. No paid APIs are used.
