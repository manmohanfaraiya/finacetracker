# Personal Finance Tracker

A web-based application for tracking personal income and expenses, reviewing transaction history, and understanding spending patterns.

## Features

- User registration, login, and logout
- Add and manage income and expense records
- View transaction history
- Visualize financial activity with charts
- Review expense trends over time

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, Flask
- **Database:** SQLite / MySQL (depending on configuration)
- **Data and charts:** Pandas, Matplotlib / Chart.js

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/manmohanfaraiya/finacetracker.git
cd finacetracker
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

Windows PowerShell:
```powershell
.\venv\Scripts\Activate.ps1
```

macOS / Linux:
```bash
source venv/bin/activate
```

### 3. Install dependencies

If the repository contains a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

### 4. Configure and run

Set the required environment variables and database configuration for your local setup, then start the Flask application using the entry point provided in the repository.

> Never commit passwords, API keys, database credentials, or your local `.env` file. Keep secrets in environment variables.

## Project Status

A learning project focused on backend development, database operations, and presenting financial data through a web interface.
