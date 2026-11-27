# Google Pay Expense Sharing App

A lightweight, matrix-based expense sharing system in Python, modeled on the split feature in Google Pay. Groups of friends log shared expenses, split costs equally or by custom amounts, and see who owes whom.

## Features
- **Matrix-based tracking:** a 2D matrix stores exactly how much each person has paid for every other person.
- **Equal splits:** divide an expense among a chosen list of beneficiaries.
- **Custom splits:** assign specific amounts to individual members.
- **Readable tables:** transaction history, matrices and balance sheets shown as ASCII tables.
- **Net balances:** shows who should receive money and who needs to pay.
- **Interactive menu:** a terminal-style loop to add expenses and view reports.

## Technologies Used
- Python
- NumPy: matrix operations
- PrettyTable: formatted table output
- Jupyter Notebook

## Core Functions
| Function | Purpose |
|---|---|
| `add_expense(payer, beneficiaries, amount)` | Split an amount equally among beneficiaries |
| `add_custom_expense(payer, custom_shares)` | Record an expense with custom amounts per person |
| `display_matrix()` | Show the spending matrix |
| `show_history()` | List all recorded transactions |
| `show_balances()` | Show each person's net balance |

## How It Works
Each expense updates a matrix where row *i*, column *j* holds the amount person *i* paid on behalf of person *j*. Net balance for a person is the total others owe them minus the total they owe others.

## Sample Output
```
Settlement Summary
+---------+---------+
| Friend  | Balance |
+---------+---------+
| Alice   |  650.0  |
| Bob     |  150.0  |
| Carol   |  150.0  |
| David   | -950.0  |
+---------+---------+

Alice should receive ₹650.00
Bob should receive ₹150.00
Carol should receive ₹150.00
David owes ₹950.00
```

## Project Structure
```
GooglePay-Expense-Sharing-App/
├── Expense_Sharing_App.ipynb
├── requirements.txt
└── README.md
```

## Setup Instructions
```bash
git clone https://github.com/sahanasruthirs-dotcom/GooglePay-Expense-Sharing-App.git
cd GooglePay-Expense-Sharing-App
pip install -r requirements.txt
```

## Usage
1. Open the notebook in Jupyter Notebook or VS Code.
2. Run the setup cells to load libraries and functions.
3. Run the interactive menu cell at the bottom to add expenses and view balances.

## Future Improvements
- Store groups and transactions in a database
- Simplify debts to minimize the number of payments
- A web or mobile interface

## Author
**Sahana Sruthi R.S.** · B.Tech CSE (AI & Data Analytics)
[LinkedIn](https://www.linkedin.com/in/sahana-sruthi-r-s-4612b4315) · [Portfolio](https://sahanasruthirs-dotcom.github.io)
