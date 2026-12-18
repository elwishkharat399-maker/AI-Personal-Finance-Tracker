# SmartFinTracker

### A personal finance tracker for logging income and expenses, setting a budget and visualising spending

SmartFinTracker is a React web app that helps you record daily income and expenses, track spending against a budget and see where your money goes through charts. It was built as a B.Tech project at UnitedWorld Institute of Technology, Karnavati University, under the Code Unnati Program (Edunet Foundation).

> **Project status:** The working prototype in this repository is a **front-end application** that stores data in the browser (`localStorage`). The AI/ML, backend, database and authentication features described in the project report are **planned future work** and are not implemented yet. See [Roadmap](#roadmap).

---

## Screenshots

| Home | Analytics |
|---|---|
| ![Home page](screenshots/home.png) | ![Analytics page](screenshots/analytics.png) |

## Features (implemented)

- **Add expenses** with cost, description, date and category (General, Fuel, Grocery, Transport, Fun, Shopping, Travel, Food)
- **Add income / budget** from the sidebar budget card, which shows the remaining budget out of the total
- **Recent transactions** list showing amount, relative date ("Yesterday", "3 Weeks ago") and category
- **Category chart** (doughnut) summarising spending by category
- **Analytics page** with a month-by-month expenses bar chart and a paginated table of all transactions
- **Form validation** with friendly alerts (SweetAlert2)
- **Persistent data** in the browser via `localStorage`, so entries survive a refresh
- **Collapsible sidebar** and a clean, Tailwind-styled interface

## Tech Stack

| Area | Technology |
|---|---|
| UI | React 18, React Router v6, Context API + `useReducer` |
| Styling | Tailwind CSS, PostCSS |
| Charts | Chart.js, react-chartjs-2 |
| Alerts / UX | SweetAlert2, react-tooltip, react-flip-move |
| Storage | Browser `localStorage` |
| Tooling | Create React App (`react-scripts`) |

## Getting Started

### Prerequisites

- Node.js 16+ and npm

### Run locally

```bash
git clone https://github.com/elwishkharat399-maker/SmartFinTracker.git
cd SmartFinTracker
npm install
npm start
```

The app opens at `http://localhost:3000`.

### Other scripts

```bash
npm run build         # production build
npm run build:css     # rebuild Tailwind CSS
npm run watch:css     # rebuild Tailwind CSS on change
npm test              # run tests
```

## Project Structure

```
.
├── public/                    # index.html, logo
├── src/
│   ├── App.js                 # Routes and layout
│   ├── Context/AppContext.js  # Global state (budget, incomes, expenses) + localStorage sync
│   ├── components/
│   │   ├── Home/              # ExpenseForm, Transactions, Chart, Badge
│   │   ├── Analytics/         # Analytics, Table, Pagination
│   │   └── Sidebar/           # Sidebar, Nav, Logo, Budget
│   └── styles/                # Tailwind helpers and custom CSS
├── screenshots/
├── docs/                      # Project report and presentation
├── package.json
└── tailwind.config.js
```

## Roadmap

The project report and presentation describe a fuller system. These parts are **planned**, not yet built:

- **AI-powered expense categorisation** using Python and scikit-learn (target ~90% accuracy), plus anomaly detection and spending prediction
- **Smart suggestions** such as tips to cut spending and monthly goals
- **Backend** with Node.js and Express, and a **MySQL** database for persistent storage
- **User accounts and security**: sign-up/login, JWT sessions, hashed passwords, optional two-factor authentication
- **CSV / PDF export** of reports and an emailed monthly summary
- **Delete and edit** for transactions
- **Mobile app** (React Native) with bill reminders
- **Bank integration** for automatic transaction sync

## Documentation

The full project report and presentation are in the [`docs`](docs) folder.

## Team

**Kushal Vyas** and **Elwis Kharat**
B.Tech Computer Science Engineering, UnitedWorld Institute of Technology, Karnavati University, Gandhinagar

**Supervisor / Guide:** Mr. Palwinder Singh, Master AI Trainer, Code Unnati Program, Edunet Foundation

## Acknowledgements

This application is built on top of the open-source **[Budgie](https://github.com/YusufLisawi/Budgie)** expense tracker by Yusuf Lisawi, which provides the React, Tailwind and Chart.js foundation. It was customised and extended for the SmartFinTracker project. Full credit for the original work goes to its author.

---

*Academic project for learning purposes. Not financial advice.*
