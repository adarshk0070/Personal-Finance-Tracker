# Personal Finance Tracker

A single-page web app to track income and expenses locally in your browser. No backend required. Data persists using localStorage.

## Features

- Clean UI with summary cards (Total Balance, Income, Expenses, This Month)
- Add, edit (inline), and delete transactions
- Search, filters (type, category, date range), and sorting
- Undo toast for add, edit, delete, and clear-all actions
- Monthly budgets per expense category with progress bars and alerts
- Expense breakdown chart (Chart.js) with category drill-down
- Export/Import
  - Export JSON (transactions + budgets)
  - Export CSV (transactions only)
  - Import JSON and merge into existing data
- Keyboard shortcuts
  - / to focus search
  - N to start a new transaction
  - Ctrl+Enter to submit the form
  - D to toggle dark mode
- Dark mode with persistence (localStorage)

## Getting Started

1. Open `todo.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Start adding transactions via the form.
3. Use the Transactions card to search, filter, sort, edit inline, and export/import.
4. Set monthly budgets in the Budgets card, then click Save Budgets.
5. Use the doughnut chart to drill down by clicking on a category slice.

## Data Persistence

- Transactions are stored in `localStorage` under the key `transactions`.
- Budgets are stored in `localStorage` under the key `budgets`.
- Theme is stored under the key `theme` (light/dark).

## File Structure

- `todo.html` — All UI, styles, and logic in a single file
- `README.md` — This documentation

## Import/Export Details

- JSON export filename: `finance-data.json`, containing `{ transactions: [...], budgets: {...}, version: 1 }`.
- CSV export filename: `transactions.csv` with columns: `id,description,amount,type,category,date`.
- Import accepts:
  - Full JSON object with `transactions` and optional `budgets`.
  - A plain JSON array of transactions (will merge by `id`).

## Keyboard Shortcuts

- /: focus search
- N: focus description to add new entry
- Ctrl+Enter (Cmd+Enter on Mac): submit form
- D: toggle dark mode

## Notes

- Everything runs client-side; no server needed.
- localStorage can be cleared by your browser or if you use private mode.
- Use Export regularly to back up your data.

## Roadmap Ideas

- Monthly trends line/bar charts
- Savings goals and forecasts
- Multi-account support and transfers
- Attachments (receipt images)
- PWA (installable, offline-first with caching)
