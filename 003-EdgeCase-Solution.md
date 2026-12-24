
# Edge Case Solutions

## BR-17: Insufficient Account Balance Validation

**Business Rule:** Users cannot record an expense that exceeds the available balance of the selected financial account.

**Description:**

The system shall prevent users from recording expense transactions when the transaction amount exceeds the current balance of the associated financial account. Financial account balances must never become negative as a result of an expense transaction.

**Business Logic:**

- The expense amount must be less than or equal to the current balance of the selected financial account.
- The system shall validate the available account balance before recording an expense transaction.
- If the expense amount exceeds the available balance, the system shall reject the transaction.
- An expense transaction equal to the available balance shall be allowed, resulting in a zero account balance.
- The system shall not allow negative account balances.

**Implementation Logic:**

- A PostgreSQL Database Trigger shall be used to validate the expense amount against the current balance stored in `USER_FINANCIAL_ACCOUNT`.
- The trigger shall retrieve the associated account balance using the transaction's `Account_ID`.
- The account record shall be locked during the validation and balance update using `SELECT ... FOR UPDATE` to prevent concurrent transactions from causing an inconsistent balance.
- The validation and balance update shall execute within the same database transaction.
- If the expense amount exceeds the available balance, the database operation shall be rejected.

**Database Constraints:**

- `CHECK (Amount > 0)` shall ensure that transaction amounts are positive.
- `CHECK (Current_Balance >= 0)` shall prevent negative account balances.
- A database trigger shall enforce the cross-table balance validation.

**Expected Result:**

The account balance shall always remain zero or positive after an expense transaction is successfully recorded.

---

## BR-18: Transfer Between Different Financial Accounts

**Business Rule:** Users cannot transfer money from a financial account to the same account.

**Description:**

The system shall prevent users from creating a transfer transaction where the source account and destination account are the same financial account.

**Business Logic:**

- Each transfer must involve two different financial accounts.
- The `Source_Account_ID` must not be equal to the `Destination_Account_ID`.
- The system shall reject any transfer transaction where both account IDs refer to the same financial account.

**Database Constraint:**

A `CHECK` constraint shall enforce that the source and destination account IDs are different.

```sql
CHECK (Source_Account_ID <> Destination_Account_ID)
```

**Expected Result:**

A transfer shall only be accepted when the source and destination accounts are different.

---

## BR-19: Account Deletion With Historical Transactions

**Business Rule:** Financial accounts with historical transactions cannot be permanently deleted.

**Description:**

The system shall prevent the permanent deletion of financial accounts that have associated historical financial transactions. Instead, the system shall use a soft delete mechanism to preserve the account and its financial history.

**Business Logic:**

- The system shall not permanently delete a financial account that has associated historical transactions.
- When a user requests to delete an account, the system shall change its `Account_Status` to `INACTIVE`.
- The account record and all associated historical transactions and transfers shall remain stored in the database.
- Inactive accounts shall not be available for creating new financial transactions or transfers.
- Historical financial records shall remain accessible for viewing and reporting.

**Implementation Logic:**

- Soft deletion shall be implemented by updating `Account_Status` rather than physically deleting the account record.
- Foreign key relationships shall preserve references to the account's historical financial records.

**Expected Result:**

The account shall be deactivated without losing its historical financial data or breaking database relationships.

---

## BR-20: Category Deletion With Historical Transactions

**Business Rule:** Categories associated with historical transactions cannot be permanently deleted.

**Description:**

The system shall prevent the permanent deletion of categories that are associated with historical financial transactions. Instead, the system shall use a soft delete mechanism to preserve the category and its historical transaction records.

**Business Logic:**

- The system shall not permanently delete a category that has associated historical transactions.
- When a user requests to delete a category, the system shall change its `Category_Status` to `INACTIVE`.
- The category record and all associated historical transactions shall remain stored in the database.
- Inactive categories shall not be available for new financial transactions.
- Historical transactions shall retain their original category references.
- Historical financial records and reports shall remain unaffected by category deactivation.

**Implementation Logic:**

- Soft deletion shall be implemented by updating `Category_Status` rather than physically deleting the category record.
- Foreign key relationships shall preserve references between categories and historical transactions.

**Expected Result:**

The category shall be deactivated without losing historical transaction data or affecting existing financial records.

---

## BR-15: Balance Consistency After Transaction Modification or Deletion

**Business Rule:** Modifying or deleting a transaction must not cause balance inconsistencies.

**Description:**

The system shall ensure that financial account balances remain accurate whenever an existing income or expense transaction is modified or deleted.

**Business Logic:**

- When a user modifies an existing transaction, the system shall reverse the previous financial effect of that transaction before applying the updated transaction effect.
- The updated transaction shall affect the associated account balance according to its transaction type and amount.
- When a user deletes a transaction, the system shall reverse its original financial effect on the associated account balance.
- All transaction modifications or deletions and their corresponding balance adjustments shall be performed atomically.
- If any operation fails, the system shall roll back all related changes to maintain data consistency.
- Deleted transactions shall no longer contribute to financial calculations or reports.

**Implementation Logic:**

- The system shall retrieve the original transaction details before applying any modification or deletion.
- The previous balance impact shall be reversed.
- The new financial impact shall be applied when modifying a transaction.
- Database transactions shall ensure that changes to transaction records and account balances are committed or rolled back together.

**Expected Result:**

Financial account balances shall always reflect the actual effects of all eligible transactions, even after transactions are modified or deleted.

---

## BR-21: Transaction Soft Deletion and Balance Adjustment

**Business Rule:** Deleting a financial transaction shall not permanently remove its record or leave its financial effect in the account balance.

**Description:**

The system shall use a soft delete mechanism when a user deletes an existing financial transaction. The transaction record shall remain stored in the database, while its financial effect shall be reversed to maintain account balance accuracy.

**Business Logic:**

- The system shall not permanently delete financial transaction records.
- When a user deletes a transaction, its status shall be updated to indicate that it has been deleted.
- The system shall reverse the original financial effect of the deleted transaction on the associated account balance.
- Deleted transactions shall be excluded from financial calculations and reports.
- The original transaction details shall remain stored for historical and audit purposes.
- The deletion and corresponding balance adjustment shall be performed atomically.
- If any operation fails, the system shall roll back all related changes.

**Implementation Logic:**

- Soft deletion shall be implemented by updating `Transaction_Status` rather than physically deleting the transaction record.
- The system shall retrieve the original transaction details to determine the financial effect that must be reversed.
- For deleted income transactions, the original income amount shall be deducted from the account balance.
- For deleted expense transactions, the original expense amount shall be added back to the account balance.
- Database transactions shall ensure that the status update and balance adjustment are committed or rolled back together.

**Expected Result:**

The transaction record shall remain preserved in the database with a deleted status, while the account balance shall accurately reflect the removal of its financial effect.

---

## BR-22: Same-Currency Transfer Validation

**Business Rule:** Transfers are only allowed between financial accounts that use the same currency.

**Description:**

The system shall prevent users from transferring money between financial accounts with different currencies. Transfers shall only be permitted when both the source and destination accounts use the same currency.

**Business Logic:**

- The source and destination accounts must have the same `Currency_ID`.
- The system shall reject transfers between accounts with different currencies.
- Currency conversion shall not be supported in Version 1.0.
- The transfer amount shall be deducted from the source account and added to the destination account using the same currency.
- Both balance updates shall be performed atomically.
- The total balance across the two accounts shall remain unchanged after a successful transfer.
- Transfers shall not be recorded or classified as income or expenses.

**Implementation Logic:**

- A PostgreSQL Database Trigger shall validate that the source and destination accounts have matching `Currency_ID` values.
- The trigger shall retrieve the currency information of both accounts using their respective account IDs.
- The transfer shall be rejected if the currency IDs do not match.
- The source and destination account balances shall be updated within the same database transaction.
- If either balance update fails, the entire transfer operation shall be rolled back.

**Expected Result:**

A transfer shall only be completed between two different financial accounts belonging to the same user and using the same currency. The money shall move from the source account to the destination account without changing the user's total funds or affecting income and expense calculations.

---

## BR-23: Concurrent Transactions on the Same Financial Account

**Business Rule:** Simultaneous financial transactions against the same account must not cause balance inconsistencies.

**Description:**

The system shall ensure that multiple financial transactions executed simultaneously against the same financial account do not result in incorrect account balances or violate financial business rules.

**Business Logic:**

- The system shall prevent concurrent financial operations from incorrectly modifying the same account balance.
- Each financial operation shall validate the account balance using the latest available balance.
- When multiple transactions attempt to modify the same account simultaneously, they shall be processed in a controlled manner.
- The system shall ensure that account balances remain accurate after all successful operations.
- Transactions that violate financial rules, such as attempting to create an expense exceeding the available balance, shall be rejected.

**Implementation Logic:**

- PostgreSQL Database Triggers shall be used to enforce financial validation and balance updates.
- Row-level locking shall be implemented using `SELECT ... FOR UPDATE` on the affected financial account records.
- A transaction shall acquire the required account lock before validating and updating the account balance.
- Concurrent operations targeting the same account shall wait until the previous operation releases its lock.
- Balance validation and updates shall execute within the same database transaction.
- If any operation fails, the database transaction shall be rolled back to prevent inconsistent financial data.

**Expected Result:**

All financial transactions shall be processed safely, even when multiple operations occur simultaneously against the same financial account. Account balances shall remain accurate and shall not violate the defined financial business rules.

---

## BR-24: Duplicate Monthly Budget Prevention

**Business Rule:** A user cannot create more than one budget for the same category within the same month.

**Description:**

The system shall prevent users from creating multiple budgets for the same expense category during the same month. Each user shall be allowed to create only one budget per category for a specific month.

**Business Logic:**

- A user can create only one budget for a specific category within a given month.
- Creating another budget for the same category and month shall be rejected.
- The same category can have different budgets across different months.
- Different categories can have separate budgets within the same month.
- Users can modify an existing budget instead of creating a duplicate one.

**Database Constraint:**

A composite `UNIQUE` constraint shall enforce uniqueness across `User_ID`, `Category_ID`, and `Budget_Month`.

```sql
UNIQUE (User_ID, Category_ID, Budget_Month)
```

**Expected Result:**

The system shall reject duplicate budgets for the same user, category, and month while allowing budgets for different categories or different months.

---

## BR-25: Recording Transactions With Previous Dates

**Business Rule:** Users are allowed to record financial transactions with dates belonging to previous months.

**Description:**

The system shall allow users to record income and expense transactions using a transaction date that belongs to a previous month. The transaction date shall represent the actual date on which the financial event occurred, regardless of when the transaction is entered into the system.

**Business Logic:**

- Users shall be allowed to enter past dates when recording financial transactions.
- `Transaction_Date` shall represent the actual date of the financial transaction.
- `Created_At` shall represent the date and time when the transaction record was created in the system.
- `Transaction_Date` does not have to match `Created_At`.
- Financial reports shall classify transactions according to their `Transaction_Date`, not their `Created_At`.
- Monthly budget calculations shall include eligible expenses based on their actual `Transaction_Date`.
- Recording a transaction with a previous date shall not change the actual record creation timestamp.

**Expected Result:**

A transaction recorded today with a previous month's date shall be included in the financial reports and monthly budget calculations of the month in which the transaction actually occurred.

---

## BR-26: Deactivated Financial Account Usage Prevention

**Business Rule:** Users cannot use deactivated financial accounts for new financial operations.

**Description:**

The system shall prevent users from using financial accounts with an `INACTIVE` status when creating new financial transactions or transfers. Deactivated accounts shall retain their historical financial records without allowing further financial operations.

**Business Logic:**

- Inactive accounts shall not be available for new income transactions.
- Inactive accounts shall not be available for new expense transactions.
- Inactive accounts shall not be used as source accounts in transfers.
- Inactive accounts shall not be used as destination accounts in transfers.
- The system shall reject any financial operation involving an inactive account.
- Existing financial transactions and transfers associated with inactive accounts shall remain stored and accessible.
- Deactivation shall not affect historical financial records or account balances.

**Implementation Logic:**

- The system shall validate `Account_Status` before creating a financial transaction or transfer.
- The account status shall be checked for both source and destination accounts in transfer operations.
- Any operation involving an inactive account shall be rejected.

**Expected Result:**

Inactive financial accounts shall remain available for historical record access but shall not be used in any new financial operations.

---

## BR-27: Deactivated Category Usage Prevention

**Business Rule:** Users cannot use deactivated categories when recording new financial transactions.

**Description:**

The system shall prevent users from selecting or using categories with an `INACTIVE` status when creating new income or expense transactions. Deactivated categories shall remain associated with their historical transactions without allowing their use in new transactions.

**Business Logic:**

- Inactive categories shall not be available for new income transactions.
- Inactive categories shall not be available for new expense transactions.
- The system shall reject any new transaction that references an inactive category.
- Historical transactions shall retain their original category references.
- Deactivating a category shall not modify or delete existing financial transactions.
- Historical reports shall remain unaffected by category deactivation.

**Implementation Logic:**

- The system shall validate `Category_Status` before creating a financial transaction.
- The category status shall be checked against the category referenced by `Category_ID`.
- Any new transaction referencing an inactive category shall be rejected.

**Expected Result:**

Inactive categories shall remain available for historical records and reports but shall not be used in new financial transactions.
