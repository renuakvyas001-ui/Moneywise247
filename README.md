# MoneyWise — Pocket Money & Savings Tracker
  live GitHub link https://renuakvyas001-ui.github.io/Moneywise247/



  live preview link https://moneywiseiaibproject.netlify.app/ 


  
MoneyWise is an offline-first browser app that helps students track pocket money, expenses, savings goals and simple budgets. It uses fictional sample data for demonstration and stores user entries in browser LocalStorage only.

## The Kabir journey
Kabir wants to save ₹2,000 for headphones by a chosen date. He records pocket money, snacks and travel. MoneyWise separates everyday spending from goal savings, shows his balance and progress, and estimates a daily saving amount.

## Features

### Mandatory features
- **F1 — Add entry:** local date, Money in / Money out, category, amount validation, optional note, inline errors and success toast.
- **F2 — History:** newest-first records, category icon, date, note and coloured amounts; persists in LocalStorage.
- **F3 — Edit/delete:** edit prefilled records; delete through an in-page confirmation; totals and views rerender immediately.
- **F4 — Filter/search:** note/category search, type/category filters, date range, quick date chips, count and empty result state.
- **F5 — Goal/dashboard:** received, spent, balance, category spending bars, goal progress, saved and remaining amounts.
- **F6 — Smart alerts:** daily goal amount, goal reached/overdue, category share, weekly comparison, budget warnings, no-spend streak and inactivity nudge.

### Extra features
Monthly overall and category budgets, no-spend streak, milestone badges, rule-based Money Coach, savings simulator, 8-question financial quiz with XP, light/dark theme, language preference setting, CSV export, JSON backup/import, sample data and clear-all confirmation.

## How numbers are calculated

| Display | Calculation |
|---|---|
| Money received | Sum of all Money in entries |
| Money spent | Sum of Money out entries except Savings |
| Saved | Sum of Money out entries in the Savings category |
| Balance | Money received − Money spent − Saved |
| Goal progress | Saved ÷ target × 100, capped at 100% |
| Remaining | max(0, target − Saved) |
| Daily saving | Remaining ÷ calendar days left |
| Category share | Category non-savings spending ÷ total non-savings spending in the period |
| This week | Today and the previous six local calendar days |

**Important:** Money out → Savings is treated as goal savings, not spending. This is why it is subtracted separately from the balance and excluded from spending charts.

## Run locally
1. Download or clone the repository.
2. Open `index.html` in a modern browser. No build step or package installation is required.
3. To verify core calculations, open `tests.html`.

## Deploy
- **GitHub Pages:** upload the project files to the repository root. In repository Settings → Pages, deploy from the main branch and root folder.
- **Netlify / Vercel / EdgeOne:** import the repository or upload the project folder as a static site. No build command; publish directory is `/` (root).

## Project structure
```text
moneywise/
├── index.html
├── styles.css
├── app.js
├── tests.html
├── README.md
├── .gitignore
├── LICENSE
└── screenshots/
```

## Tools, libraries, fonts and AI disclosure
ai tools uses to create moneywise claude code and chatgpt and some own coding knowledge 
- Languages: HTML5, CSS3 and vanilla JavaScript (ES6).
- Browser APIs: LocalStorage, FileReader, Blob, URL and Intl.NumberFormat.
- External libraries/frameworks: none.
- Fonts: DM Sans, IBM Plex Mono, Bowlby One and Caveat via Google Fonts import, with system fallbacks. Noto Sans Devanagari is included as a fallback family.
- AI tools: disclose the actual tools used to author or modify this project before submission. Do not claim a tool was used if it was not.
- No chart, animation or UI framework is used; category charts are CSS bars.

## Privacy and limitations
No login, backend, API key or secrets are used. Entries are stored only in this browser's LocalStorage. Clearing browser site data may erase the journal, so use JSON backup periodically. The language preference is stored, but the full interface translation is not yet implemented. The quiz tracks XP locally. Budgets reset naturally by filtering entries to the current calendar month; configured limits remain until edited.

## Screenshots
Add at least eight genuine screenshots with sample data loaded before submission:
1. `screenshots/dashboard.png`
2. `screenshots/add-form.png`
3. `screenshots/history-filters.png`
4. `screenshots/goal.png`
5. `screenshots/alerts.png`
6. `screenshots/budgets.png`
7. `screenshots/coach.png`
8. `screenshots/mobile-drawer.png`

These screenshot slots are intentionally not fabricated. Capture them from the finished app on your own device/browser.

## Test status
The included `tests.html` checks core calculation formulas. The full UI acceptance checklist still needs manual browser testing on physical mobile devices and desktop. See the handoff checklist in the accompanying instructions.
