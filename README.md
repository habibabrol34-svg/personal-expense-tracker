# Personal Expense Tracker (Option A)

## Project Choice
I chose **Option A: Personal Expense Tracker** — a command-line application combining Python fundamentals, Object-Oriented Programming (OOP), and SQLite database persistence (`sqlite3`) to record income and expenses, filter transactions, edit or delete entries, and generate financial summaries.

## Features Implemented
- **Add Record (`INSERT`):** Log new income or expense records with title, amount, category, type, and date into SQLite.
- **View & Filter (`SELECT`):** View all records in a formatted table or filter by category or type.
- **Edit & Delete (`UPDATE` / `DELETE`):** Update the amount or category of an existing entry by ID, or permanently delete a record.
- **Financial Summary:** Calculate and display total income, total expenses, net balance, and spending per category.
- **SQLite Persistence:** Automatically initializes required tables using `CREATE TABLE IF NOT EXISTS` and uses parameterized queries (`?`).

## How to Run
1. Open `expense_tracker.ipynb` in Google Colab, Jupyter Notebook, or VS Code.
2. Run all cells in order (`Run all`).
3. Use the interactive CLI menu in the output cell to add, view, edit, delete, or summarize records.
