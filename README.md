<img src="media/logo.png" alt="Cashflow Hub logo" width="96" align="left">

# Cashflow Hub

**A private, offline-first personal finance app.** Import your bank statements, see where your money goes, keep a monthly budget and follow your investments and net worth, all in one place. Your data stays encrypted on your own device.

> **Status:** v0.8, in progress. A personal project that I use every day.
> **Source code is private.** This repository is only a showcase: README and screenshots.

![Home: market summary, net worth and accounts (dark theme)](media/desktop-dark-home.png)

## Who it is for

People who want a clear picture of their money without handing bank logins or transaction history to a third-party service. You download the statements from your bank and Cashflow Hub does the rest, privately.

The interface is available in **English and Spanish**. By default it follows your browser's language, and you can switch it in Settings. Numbers and dates follow the language you choose.

## Features

- **Import bank statements (CSV and XLSX).** Built-in templates for several banks are detected automatically. For any other bank, it guesses the columns from their names and shows a preview before anything is saved. Duplicates are skipped, and the last import can be undone.
- **Category rules.** Transactions are categorised automatically using your own rules plus sensible defaults. Transfers between your own accounts are detected, so they don't count as income or spending.
- **Monthly budget.** Set a limit per category, see what is left and get a projection of where the month will end at the current pace.
- **Accounts.** Balance, money in and money out for each account, with a small trend chart.
- **Portfolio.** Positions at market price: what you put in versus what it has earned, and how the portfolio is split. Informational only, never advice.
- **Net worth.** Banks and investments together in one figure.
- **Charts** throughout: trends, breakdowns and month-by-month comparisons.
- **Market overview.** Indices, currencies and an economic calendar, using public delayed data.
- **Keyboard first.** Use `Ctrl+K` to search and jump anywhere.
- **Light and dark themes**, and a "reduce motion" setting.
- **English and Spanish** interface, switchable in Settings.
- **Export to CSV**, ready for Excel.
- **Installable (PWA).** It works offline on desktop and mobile.

![Importing a statement: preview, import, and the result](media/import-demo.gif)

| Budget (light) | Accounts (light) |
| --- | --- |
| ![Budget per category](media/desktop-light-budget.png) | ![Accounts overview](media/desktop-light-accounts.png) |

| Portfolio (dark) | Mobile |
| --- | --- |
| ![Portfolio: contributed vs. generated](media/desktop-dark-portfolio.png) | ![Mobile home (light)](media/mobile-light-home.png) ![Mobile transactions (dark)](media/mobile-dark-transactions.png) |

*All screenshots use built-in **sample data**. Every bank, merchant and amount shown is made up.*

## Privacy by design

- **Encrypted on your device.** Your financial data is encrypted in the browser with a key that only your password can unlock, using the browser's standard cryptography. The password itself is never stored or sent anywhere.
- **Statements are read locally.** Imported files are processed on your device and never uploaded.
- **End-to-end encrypted sync (optional).** To use the app on more than one device, your data is uploaded already encrypted. The server only ever stores data it cannot read.
- **Locked down.** There are no third-party scripts, analytics or trackers, and a strict Content Security Policy is in place. The only server endpoints are for public market data, logos and encrypted sync.

## Tech stack

- **Front end:** plain JavaScript (ES modules), HTML and CSS, with no frameworks and no runtime dependencies. Charts are hand-made SVG.
- **Browser APIs:** Web Crypto, IndexedDB, a Service Worker (offline use and updates) and a Web App Manifest.
- **Back end:** small Node.js serverless functions on Vercel, plus encrypted blob storage for sync.
- **Tests:** the built-in Node test runner (`node:test`). Parsing, categorisation, budgeting and encryption logic live apart from the UI and are tested.

## Roadmap

- A live demo that uses only sample data.
- Face ID / passkey unlock on mobile.
- More bank templates.

---

Built by Ignacio Martínez López.
