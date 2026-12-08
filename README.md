# Bank Reconciliation Tool

A simple browser-based tool that compares transactions from two banks (or an internal ledger and a bank statement) and highlights what does not match.

**Live demo:** https://adityabhilwande07-ai.github.io/bank-reconciliation-tool/Bank_Reconciliation_Tool.html
> Everything runs locally in your browser. No data is uploaded and no internet connection is needed.

## The Problem

Finance teams often reconcile transactions between two sources by hand in Excel. This is slow and error-prone, and issues like duplicates or small amount differences are easy to miss. This tool automates the comparison and shows the exceptions instantly.

## Features

- Paste transactions for Bank A (internal records) and Bank B (external records)
- Paste two columns straight from Excel, or type `ID, amount` per line
- Ignores header rows and lines without a valid number
- Detects five types of issues, each color-coded
- Summary cards with the count of each issue type
- Total discrepancy value in ₹
- Filter results by issue type
- Download results as CSV
- Responsive layout with automatic dark mode
- One self-contained HTML file, no libraries needed

## Issue Types

| Issue | Meaning |
|---|---|
| Matched | ID exists in both banks with the same amount |
| Amount Mismatch | ID exists in both banks but the amounts differ |
| Missing in Bank B | ID exists only in Bank A |
| Missing in Bank A | ID exists only in Bank B |
| Duplicate | ID appears more than once in either bank |
| Duplicate + Amt Mismatch | Duplicate ID whose amounts also differ |

## How the Discrepancy Value Is Calculated

- Missing item: its full amount
- Amount mismatch: the absolute difference between the two amounts
- Duplicate: the value of the extra copies

## How to Use

1. Open the live demo or open `index.html` in any modern browser.
2. Paste Bank A transactions on the left and Bank B transactions on the right:

   ```
   TXN001, 5000
   TXN002, 12500.50
   ```

3. Click **Compare banks**.
4. Review the summary cards and the results table.
5. Click **Download CSV** to export.

Click **Load sample data** to see every issue type in action.

## How It Works

1. **Parse:** each line is split into an ID and an amount.
2. **Group:** transactions are grouped by ID, with a count and total for each bank.
3. **Compare:** each ID is checked for missing records, duplicates and amount differences.
4. **Display:** results appear as summary cards and a filterable table.

## Tech Stack

HTML5, CSS3 and vanilla JavaScript, with no frameworks or libraries.

## Privacy

All processing happens in your browser. Transaction data is never sent to a server.

## Possible Improvements

- Upload CSV/Excel files directly
- Match on date and amount when IDs are missing
- Tolerance setting for small rounding differences
- Multi-currency support
