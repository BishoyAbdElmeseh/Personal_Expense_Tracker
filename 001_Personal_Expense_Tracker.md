# Personal Expense Tracker

## Business Requirements Specification (BRS)

**Project Type:** Personal Finance Management System
**Project Scope:** Small
**Document Version:** 1.0
**Status:** Requirements Definition

---

# 1. Business Overview

We want to build a Personal Expense Tracker that allows individuals to manage their personal finances.

The system enables users to record income and expenses, manage multiple financial accounts, transfer money between their accounts, create monthly budgets, and monitor their financial activity through basic reports.

The primary business objective is to provide users with an accurate overview of their financial situation.

Users should be able to answer questions such as:

- How much money do I currently have?
- How much income did I receive?
- How much money did I spend?
- Where does my money go?
- Which categories consume most of my money?
- Am I staying within my monthly budgets?
- How does my financial activity change over time?

The system is not a banking application and does not integrate with external banks or payment providers.

# 2. Business Scope

## BR-01: User Management

1. A user can create a personal account.
2. Each user has basic identification information.
3. A user can update their personal information.
4. Each user's financial data must remain isolated from other users.
5. A user cannot access or modify another user's financial data.

## BR-02: Financial Accounts

1. A user can create multiple financial accounts.
2. A financial account represents a source where the user's money is held.
3. A user can assign a name to each account.
4. A user can specify the account type.
5. A user can specify the currency used by the account.
6. A user can monitor the current balance of each account.
7. A user can deactivate an account that is no longer in use.
8. An account with historical financial transactions must retain its financial history.

Examples:

- Cash Wallet
- Bank Account
- Savings Account

## BR-03: Categories

1. A user can create income categories.
2. A user can create expense categories.
3. A user can update category names.
4. A user can deactivate categories that are no longer used.
5. An income category cannot be used for an expense transaction, and vice versa.
6. Categories belong to the user who created them.

Examples of expense categories:

- Food
- Transportation
- Shopping
- Entertainment
- Healthcare
- Bills

Examples of income categories:

- Salary
- Freelance
- Investments
- Gifts

## BR-04: Financial Transactions

Users can record their financial transactions.

The system supports two primary transaction types:

### Income

1. Record money received by the user.
2. Specify the transaction amount.
3. Specify the transaction date.
4. Specify the income source or category.
5. Specify the account receiving the money.
6. Add an optional description.

### Expense

1. Record money spent by the user.
2. Specify the transaction amount.
3. Specify the transaction date.
4. Specify the expense category.
5. Specify the account from which the money was spent.
6. Add an optional description.

### Transaction Business Rules

1. Transaction amounts must be greater than zero.
2. Every transaction belongs to one user.
3. Every transaction must have a date.
4. Every transaction must have a defined type.
5. A transaction cannot use a category incompatible with its type.
6. Every transaction affects the balance of its associated account.
7. Users can modify existing transactions.
8. Users can delete existing transactions.
9. Transaction modifications and deletions must be reflected correctly in account balances.

## BR-05: Transfers Between Accounts

Users can transfer money between their own financial accounts.

Example:

A user has:

- Cash Wallet: 5,000 EGP
- Bank Account: 10,000 EGP

The user transfers 2,000 EGP from Cash Wallet to Bank Account.

Expected balances:

- Cash Wallet: 3,000 EGP
- Bank Account: 12,000 EGP

### Transfer Business Rules

1. A transfer must have a source account.
2. A transfer must have a destination account.
3. Both accounts must belong to the same user.
4. A user cannot transfer money from an account to itself.
5. Transfer amounts must be greater than zero.
6. Account balances must remain accurate after a transfer.
7. Transfers must not be counted as income or expenses in financial reports.

## BR-06: Monthly Budgets

Users can establish monthly spending budgets.

Example:

A user creates a monthly budget of 5,000 EGP for the Food category.

The system must allow users to:

1. Create a budget for a specific month.
2. Specify the budget amount.
3. Associate the budget with an expense category.
4. Monitor total expenses against the budget.
5. View the remaining budget amount.
6. Identify whether the budget has been exceeded.
7. Modify an existing budget.

## BR-07: Financial Reports

Users can generate basic financial reports.

Required reports:

1. Total income during a specified period.
2. Total expenses during a specified period.
3. Net financial flow (Income - Expenses).
4. Total expenses grouped by category.
5. Total income grouped by category.
6. Current balance of each account.
7. Comparison between actual expenses and monthly budgets.

Users must be able to specify the reporting period.

# 3. General Business Rules

| ID    | Business Rule                                                                |
| ----- | ---------------------------------------------------------------------------- |
| BR-08 | Transaction amounts cannot be zero or negative.                              |
| BR-09 | Users cannot use financial accounts belonging to other users.                |
| BR-10 | Transactions cannot use categories incompatible with their transaction type. |
| BR-11 | Transfers are not considered income or expenses.                             |
| BR-12 | Account balances must remain accurate after financial operations.            |
| BR-13 | Deactivating an account must not remove its financial history.               |
| BR-14 | Deactivating a category must not affect historical transactions.             |
| BR-15 | Modifying or deleting a transaction must not cause balance inconsistencies.  |
| BR-16 | Transfers must not be included in income and expense reports.                |

# 4. Edge Cases and Business Scenarios

The system must be able to handle the following scenarios.

No technical implementation is prescribed.

1. A user attempts to record an expense greater than the available account balance.
2. A user attempts to transfer money from an account to itself.
3. A user attempts to delete an account with historical transactions.
4. A user attempts to delete a category used by historical transactions.
5. A user modifies a previously recorded financial transaction.
6. A user deletes a transaction that was already included in account balance calculations.
7. A user records a transfer between accounts with different currencies.
8. Two transactions are recorded simultaneously against the same account.
9. A user creates two budgets for the same category and month.
10. A user records an expense with a date belonging to a previous month.
11. A user attempts to use a deactivated account.
12. A user attempts to record a transaction using a deactivated category.

# 5. Out of Scope

The following features are explicitly excluded from version 1.0:

- Bank API Integration.
- Credit Card Management.
- Loan Management.
- Investment Portfolio Management.
- Cryptocurrency.
- Automatic Currency Conversion.
- Recurring Transactions.
- Notifications.
- Receipt Image Upload.
- Advanced Financial Analytics.
- Multi-currency Transfers with automatic conversion.

The system may support different currencies across accounts, but automatic currency conversion is not supported.

# 6. Definition of Done

The project is considered functionally complete when:

1. Users can manage their financial accounts.
2. Users can record income and expenses.
3. Users can transfer money between their accounts.
4. Account balances remain accurate after additions, modifications, and deletions.
5. Users can manage financial categories.
6. Users can establish monthly budgets.
7. Financial reports produce accurate results.
8. All defined business rules can be tested.
9. The system handles the documented edge cases according to agreed business decisions.

# 7. Requirements Clarification Policy

Some scenarios may require additional business decisions.

Examples include:

- Whether accounts are allowed to have negative balances.
- Whether transfers between different currencies are permitted.
- Whether deactivated categories can be used for new transactions.
- Whether users can modify transactions from previous months.
- How simultaneous financial operations should behave.

These decisions must be clarified before finalizing the database design.

No technical implementation should be assumed from an unresolved business requirement.

# 8. Project Constraints

1. Keep the project small and focused.
2. Do not introduce features outside the defined scope.
3. Avoid unnecessary business complexity.
4. All financial data must remain accurate and consistent.
5. The project focuses on relational database design and data integrity.

---
