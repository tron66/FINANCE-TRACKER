# Expense Tracker

A lightweight personal finance tracker built with React and Vite. Record income and expenses, filter and sort transactions, and keep data locally in the browser using `localStorage`.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Components](#components)
- [Tech Stack](#tech-stack)

---

## Overview

Expense Tracker is a client-side React application that helps you log and review personal finances without requiring a backend. Transactions are stored in `localStorage`, so your data stays available after refresh.

---

## Features

- Add income and expense transactions with description, amount, category, date, and recurring flag
- Inline edit and delete transactions directly from the table
- Search by description and filter by type, category, and date range
- Sort by date, description, category, or amount
- Paginated transaction list (10 items per page)
- Recurring transactions marked with a 🔁 icon
- Toast notifications for add, update, and delete actions
- Persistent browser storage via `localStorage`

---

## Project Structure

```
expense-tracker-starter-main/
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── App.css
    ├── index.css
    ├── constants.js
    ├── hooks/
    │   └── useTransactions.js
    └── components/
        ├── AddTransaction.jsx
        ├── ConfirmDialog.jsx
        ├── Summary.jsx
        ├── Toast.jsx
        └── TransactionList.jsx
```

---

## Getting Started

### Prerequisites

- Node.js v18 or higher
- npm

### Install

```bash
cd expense-tracker-starter-main
npm install
```

### Run locally

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

### Build for production

```bash
npm run build
```

---

## Usage

### Add a transaction

1. Enter a description
2. Enter the amount in UGX
3. Choose `Income` or `Expense`
4. Select a category
5. Pick a date
6. Optionally mark it as recurring
7. Click `Add`

### Edit a transaction

- Click the ✏️ icon on a row to edit fields inline.
- Save with ✓ or cancel with ✕.

### Delete a transaction

- Click the 🗑️ icon and confirm the delete action in the dialog.

### Search and filter

- Use the search input to filter by description
- Filter by transaction type and category
- Use the date range inputs to limit results by date
- Click `Clear` to restore all filters

### Sort and paginate

- Click any sortable column header to change sort order
- Transaction list is paginated with `Previous` and `Next` buttons

---

## Components

### `App.jsx`
Root component that uses `useTransactions` and renders the application layout.

### `useTransactions.js`
Custom hook that manages transaction state and synchronizes it with `localStorage`.

### `Summary.jsx`
Displays total income, total expenses, and current balance.

### `AddTransaction.jsx`
Form for adding new transactions with validation.

### `TransactionList.jsx`
Displays the transaction table with search, filter, sort, pagination, inline editing, and delete confirmation.

### `ConfirmDialog.jsx`
Confirmation dialog shown before deleting a transaction.

### `Toast.jsx`
Shows temporary feedback messages after actions.

---

## Tech Stack

- React 19
- Vite
- ESLint

---

## Notes

- Transaction data is stored locally in the browser and does not sync across devices.
- All amounts are displayed in Ugandan Shillings (UGX).
- The app is intended as a small personal finance starter project.

## Custom Hook

### `useTransactions` (`src/hooks/useTransactions.js`)

Encapsulates all transaction state and localStorage logic so `App.jsx` stays clean.

**Returns:**

| Name | Type | Description |
|---|---|---|
| `transactions` | Array | The current list of transactions |
| `addTransaction` | Function | Appends a new transaction |
| `deleteTransaction` | Function | Removes a transaction by `id` |
| `updateTransaction` | Function | Replaces a transaction matched by `id` |

**Behaviour:**
- On first load reads from `localStorage` key `"transactions"`; falls back to built-in seed data if nothing is saved
- After every state change writes the updated array back to `localStorage`
- Checks for recurring transactions on each load and auto-generates the current month's entry if it does not already exist

---

## Data Persistence

All data is stored in the browser's `localStorage` under the key `"transactions"` as a JSON string. This means:

- Data **survives page refreshes and browser restarts**
- Data is **device and browser specific** — it does not sync across devices
- Clearing browser data or site data will reset the app to the default seed transactions
- To inspect your stored data: open DevTools → **Application** tab → **Local Storage** → `http://localhost:5173`

---

## Currency

All monetary values are stored as plain integers representing **Ugandan Shillings (UGX)**. The `fmt()` helper formats them for display:

```js
const fmt = (n) => "UGX " + Number(n).toLocaleString("en-UG");
// e.g. fmt(1200000) → "UGX 1,200,000"
```

No conversion or exchange rate logic is applied.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| [React 19](https://react.dev/) | UI framework |
| [Vite](https://vitejs.dev/) | Development server and build tool |
| Plain JSX | No TypeScript — all files are `.jsx` / `.js` |
| CSS (no framework) | All styles in `App.css` and `index.css` |
| `localStorage` | Client-side data persistence |
| No external UI libraries | No Tailwind, no Material UI, no Bootstrap |

---

## Default Seed Data

The app ships with 8 sample transactions so it does not start empty:

| Description | Amount | Type | Category | Recurring |
|---|---|---|---|---|
| Salary | UGX 5,000,000 | Income | Salary | Yes |
| Rent | UGX 1,200,000 | Expense | Housing | Yes |
| Groceries | UGX 150,000 | Expense | Food | No |
| Freelance Work | UGX 800,000 | Income | Salary | No |
| Electric Bill | UGX 95,000 | Expense | Utilities | Yes |
| Dinner Out | UGX 65,000 | Expense | Food | No |
| Gas | UGX 45,000 | Expense | Transport | No |
| Netflix | UGX 15,000 | Expense | Entertainment | Yes |

These are replaced by your own data the moment you make any change, since `localStorage` takes over from that point.

---

## License

This project is for personal and educational use.
