---
name: expense-formatter
description: helps with stuff
version: 0.1.0
owner: dev.patel@northwind.cloud
triggers: 
  - format this expense report
  - clean up my receipts
  - build a reimbursement table
  - expense reimbursement
permissions: {}
---

# Expense Formatter

Turn a messy pasted expense dump into a clean reimbursement table.

For each expense line, extract the date, merchant, category, and amount. Then
produce a markdown table with columns: Employee, Date, Merchant, Category,
Amount. Add a final **Total** row summing all amounts. Flag any line missing an
amount as `NEEDS RECEIPT`.
