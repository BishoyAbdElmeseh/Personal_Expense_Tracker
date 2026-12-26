# Personal Expense Tracker – ERD Relationship Documentation

## 1. USER_ACCOUNT – USER_FINANCIAL_ACCOUNT

### Relationship Name
**Owns**

### Purpose
Defines the ownership relationship between a user and their financial accounts.

### Business Questions and Answers
- Can a user own multiple financial accounts? Yes.
- Can a financial account belong to multiple users? No.
- Can a user exist without a financial account? No, because creating at least one financial account is mandatory during registration.
- Can a financial account exist without an owner? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_ACCOUNT | Total | 1..N |
| USER_FINANCIAL_ACCOUNT | Total | 1..1 |

### Business Rules
1. Every user must create at least one financial account during registration.
2. Registration is not considered complete until the initial financial account is successfully created.
3. Every financial account must belong to exactly one user.
4. A user can create additional financial accounts after registration.
5. Financial account ownership cannot be shared between users.
6. User creation and initial financial account creation must be handled as one consistent registration workflow.

---

## 2. USER_ACCOUNT – CATEGORY

### Relationship Name
**Owns**

### Purpose
Defines the ownership relationship between a user and their income and expense categories.

### Business Questions and Answers
- Can a user have multiple categories? Yes.
- Can a category belong to multiple users? No.
- Can a user exist without categories? No, because default categories are automatically created.
- Can a category exist without an owner? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_ACCOUNT | Total | 1..N |
| CATEGORY | Total | 1..1 |

### Business Rules
1. Every user must have at least one category before recording financial transactions.
2. The system automatically creates default income and expense categories for each new user.
3. Default categories are stored as individual records owned by the user in the CATEGORY table.
4. Users can create additional categories.
5. Each category belongs to exactly one user.
6. Categories are not shared between users.
7. Category names can be modified.
8. Categories can be deactivated instead of permanently deleted.
9. Inactive categories cannot be used for new financial transactions.
10. Historical transactions retain their original category reference.

---

## 3. USER_ACCOUNT – FINANCIAL_TRANSACTION

### Relationship Name
**Records**

### Purpose
Identifies the user who owns and records each financial transaction.

### Business Questions and Answers
- Can a user record multiple financial transactions? Yes.
- Can a user exist without financial transactions? Yes.
- Can a financial transaction belong to multiple users? No.
- Can a financial transaction exist without an owner? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_ACCOUNT | Partial | 0..N |
| FINANCIAL_TRANSACTION | Total | 1..1 |

### Business Rules
1. Every financial transaction must belong to exactly one user.
2. A user can record multiple income and expense transactions.
3. A user may have no financial transactions immediately after registration.
4. Transactions must belong to the authenticated user.
5. Users cannot access or modify transactions belonging to other users.
6. Transaction ownership must be consistent with the ownership of its associated financial account and category.

---

## 4. USER_ACCOUNT – TRANSFER_TRANSACTION

### Relationship Name
**Owns**

### Purpose
Identifies the user who owns and performs each transfer transaction between their financial accounts.

### Business Questions and Answers
- Can a user perform multiple transfers? Yes.
- Can a user exist without transfers? Yes.
- Can a transfer belong to multiple users? No.
- Can a transfer exist without an owner? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_ACCOUNT | Partial | 0..N |
| TRANSFER_TRANSACTION | Total | 1..1 |

### Business Rules
1. Every transfer transaction must belong to exactly one user.
2. A user can perform multiple transfers between their financial accounts.
3. A transfer can only occur between accounts owned by the same user.
4. Transfers between different users are not supported in V1.0.
5. Users may have no transfer transactions.
6. Transfer ownership must be consistent with the ownership of both source and destination accounts.

---

## 5. USER_ACCOUNT – MONTHLY_BUDGET

### Relationship Name
**Owns**

### Purpose
Identifies the user who owns and manages each monthly budget.

### Business Questions and Answers
- Can a user create multiple monthly budgets? Yes.
- Can a user exist without monthly budgets? Yes.
- Can a monthly budget belong to multiple users? No.
- Can a monthly budget exist without an owner? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_ACCOUNT | Partial | 0..N |
| MONTHLY_BUDGET | Total | 1..1 |

### Business Rules
1. Every monthly budget must belong to exactly one user.
2. A user can create budgets for multiple expense categories and months.
3. A user may have no monthly budgets.
4. Users cannot access or modify budgets belonging to other users.
5. Budget ownership must be consistent with the ownership of its associated category.

---

## 6. CURRENCY – USER_FINANCIAL_ACCOUNT

### Relationship Name
**Defines Currency For**

### Purpose
Defines the currency used by each financial account.

### Business Questions and Answers
- Can one currency be used by multiple financial accounts? Yes.
- Can a financial account have multiple currencies? No.
- Can a financial account exist without a currency? No.
- Can a currency exist without being used by any financial account? Yes.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| CURRENCY | Partial | 0..N |
| USER_FINANCIAL_ACCOUNT | Total | 1..1 |

### Business Rules
1. Every financial account must be associated with exactly one supported currency.
2. One currency can be used by multiple financial accounts.
3. The system supports currencies based on ISO 4217.
4. Users can create financial accounts using different currencies.
5. Each account balance is maintained in its assigned currency.
6. Automatic currency conversion is not supported in V1.0.
7. Balances from different currencies cannot be directly summed as if they were the same currency.

---

## 7. USER_FINANCIAL_ACCOUNT – FINANCIAL_TRANSACTION

### Relationship Name
**Affects**

### Purpose
Identifies the financial account associated with each income or expense transaction and determines which account balance is affected.

### Business Questions and Answers
- Can one financial account have multiple transactions? Yes.
- Can a financial account exist without transactions? Yes.
- Can a transaction affect multiple financial accounts? No.
- Can a transaction exist without a financial account? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_FINANCIAL_ACCOUNT | Partial | 0..N |
| FINANCIAL_TRANSACTION | Total | 1..1 |

### Business Rules
1. Every financial transaction must be associated with exactly one financial account.
2. A financial account can have multiple income and expense transactions.
3. The account currency determines the transaction currency.
4. Income increases the associated account balance.
5. Expenses decrease the associated account balance.
6. Expense transactions must not exceed the available account balance.
7. Inactive accounts cannot be used for new financial transactions.
8. Historical transactions remain associated with their original accounts.
9. Transaction creation and account balance updates must occur atomically.
10. Modifying or deleting a transaction must reverse its previous balance effect before applying the new effect or deletion.

---

## 8. CATEGORY – FINANCIAL_TRANSACTION

### Relationship Name
**Classifies**

### Purpose
Identifies the category used to classify each income or expense transaction.

### Business Questions and Answers
- Can one category be used by multiple transactions? Yes.
- Can a category exist without transactions? Yes.
- Can a transaction have multiple categories? No.
- Can a transaction exist without a category? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| CATEGORY | Partial | 0..N |
| FINANCIAL_TRANSACTION | Total | 1..1 |

### Business Rules
1. Every financial transaction must reference exactly one category.
2. A category can be associated with multiple transactions.
3. Income transactions must use INCOME categories.
4. Expense transactions must use EXPENSE categories.
5. Category type must match transaction type.
6. Inactive categories cannot be used for new transactions.
7. Historical transactions retain their original category.
8. The transaction category must belong to the same user as the transaction.

---

## 9. CATEGORY – MONTHLY_BUDGET

### Relationship Name
**Applies To**

### Purpose
Identifies the expense category to which a monthly budget applies.

### Business Questions and Answers
- Can one category have budgets for multiple months? Yes.
- Can one category have multiple budgets in the same month for the same user? No.
- Can a category exist without budgets? Yes.
- Can a budget exist without a category? No.
- Can a budget apply to an income category? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| CATEGORY | Partial | 0..N |
| MONTHLY_BUDGET | Total | 1..1 |

### Business Rules
1. Every monthly budget must reference exactly one category.
2. A category can have budgets for multiple months.
3. A monthly budget can only apply to an EXPENSE category.
4. Only one budget is allowed per user, category, and month.
5. The same category can have different budget amounts in different months.
6. The category must belong to the same user as the budget.
7. New budgets cannot be created for inactive categories.
8. Historical budgets retain their category reference after category deactivation.
9. Total expenses are calculated dynamically from eligible financial transactions belonging to the same user, category, and budget month.
10. Total expenses and remaining budget are not stored as static attributes.

### Unique Constraint

`UNIQUE (User_ID, Category_ID, Budget_Month)`

---

## 10. USER_FINANCIAL_ACCOUNT – TRANSFER_TRANSACTION (Source Account)

### Relationship Name
**Source Account**

### Purpose
Identifies the financial account from which the transfer amount is deducted.

### Business Questions and Answers
- Can one account be the source of multiple transfers? Yes.
- Can an account exist without being a source of transfers? Yes.
- Can a transfer have multiple source accounts? No.
- Can a transfer exist without a source account? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_FINANCIAL_ACCOUNT (Source) | Partial | 0..N |
| TRANSFER_TRANSACTION (Source) | Total | 1..1 |

### Business Rules
1. Every transfer must reference exactly one source account.
2. A source account can be used in multiple transfers.
3. The source account must be owned by the user performing the transfer.
4. The source account must be active.
5. The source account must have sufficient balance to cover the transfer amount.
6. The source account balance is decreased by the transfer amount.
7. The transfer amount must be greater than zero.

---

## 11. USER_FINANCIAL_ACCOUNT – TRANSFER_TRANSACTION (Destination Account)

### Relationship Name
**Destination Account**

### Purpose
Identifies the financial account receiving the transfer amount.

### Business Questions and Answers
- Can one account receive multiple transfers? Yes.
- Can an account exist without receiving transfers? Yes.
- Can a transfer have multiple destination accounts? No.
- Can a transfer exist without a destination account? No.

### Cardinality
One-to-Many (1:N)

### Participation and Min–Max

| Entity | Participation | Min–Max |
|---|---|---|
| USER_FINANCIAL_ACCOUNT (Destination) | Partial | 0..N |
| TRANSFER_TRANSACTION (Destination) | Total | 1..1 |

### Business Rules
1. Every transfer must reference exactly one destination account.
2. A destination account can receive multiple transfers.
3. The destination account must be owned by the user performing the transfer.
4. The destination account must be active.
5. The destination account must be different from the source account.
6. The destination account balance is increased by the transfer amount.
7. The source and destination accounts must use the same currency.
8. The source and destination balance updates must occur atomically.
9. A transfer must not be classified as income or expense.

---

## 12. Indirect Currency Relationships

The following relationships are indirect and do not require direct Foreign Keys in the current design.

### CURRENCY – FINANCIAL_TRANSACTION

**Relationship Type:** Indirect

**Relationship Path:**

`CURRENCY → USER_FINANCIAL_ACCOUNT → FINANCIAL_TRANSACTION`

The currency of a financial transaction is determined through its associated financial account.

### CURRENCY – TRANSFER_TRANSACTION

**Relationship Type:** Indirect

**Relationship Path:**

`CURRENCY → USER_FINANCIAL_ACCOUNT → TRANSFER_TRANSACTION`

A transfer involves two financial accounts: a source account and a destination account. The currencies of both accounts must match.

### Design Rules

1. FINANCIAL_TRANSACTION does not contain a direct Currency_ID Foreign Key in the current design.
2. TRANSFER_TRANSACTION does not contain a direct Currency_ID Foreign Key in the current design.
3. Transaction currency is determined through its associated financial account.
4. Transfer currency is determined through its source and destination accounts.
5. A direct relationship between CURRENCY and MONTHLY_BUDGET is excluded from the current ERD relationship documentation.

---

## 13. AUDIT_LOG – Generic Audit Reference

### Relationship Type
Generic Reference – Not a Conventional Foreign Key Relationship.

### Purpose
Records changes performed on system records for audit purposes.

### Business Questions and Answers
- Can an audit record refer to different entity types? Yes.
- Does Record_ID reference one fixed entity table? No.
- Is Entity_Name used to identify the target entity? Yes.

### Relationship Structure
- `User_ID` identifies the user associated with the audit record.
- `Entity_Name` identifies the table or entity being audited.
- `Record_ID` identifies the affected record within the specified entity.

### Business Rules
1. Audit records store changes to system records.
2. Entity_Name identifies the target entity.
3. Record_ID identifies the target record.
4. The generic Record_ID reference is not a conventional Foreign Key to every audited table.
5. Audit logging is separate from financial transaction history.

---

## 14. Final ERD Relationship Summary

| Entity 1 | Relationship Name | Entity 2 | Cardinality |
|---|---|---|---|
| USER_ACCOUNT | Owns | USER_FINANCIAL_ACCOUNT | 1:N |
| USER_ACCOUNT | Owns | CATEGORY | 1:N |
| USER_ACCOUNT | Records | FINANCIAL_TRANSACTION | 1:N |
| USER_ACCOUNT | Owns | TRANSFER_TRANSACTION | 1:N |
| USER_ACCOUNT | Owns | MONTHLY_BUDGET | 1:N |
| CURRENCY | Defines Currency For | USER_FINANCIAL_ACCOUNT | 1:N |
| USER_FINANCIAL_ACCOUNT | Affects | FINANCIAL_TRANSACTION | 1:N |
| CATEGORY | Classifies | FINANCIAL_TRANSACTION | 1:N |
| CATEGORY | Applies To | MONTHLY_BUDGET | 1:N |
| USER_FINANCIAL_ACCOUNT | Source Account | TRANSFER_TRANSACTION | 1:N |
| USER_FINANCIAL_ACCOUNT | Destination Account | TRANSFER_TRANSACTION | 1:N |

### Final Design Notes

- All direct relationships listed above are included in the current ERD design.
- Each relationship is documented once, without reversing the same relationship as a separate item.
- The two relationships between USER_FINANCIAL_ACCOUNT and TRANSFER_TRANSACTION are separate because they represent different account roles.
- CURRENCY has a direct relationship with USER_FINANCIAL_ACCOUNT and indirect relationships with FINANCIAL_TRANSACTION and TRANSFER_TRANSACTION.
- No direct relationship between CURRENCY and MONTHLY_BUDGET is included.
- AUDIT_LOG uses a generic reference mechanism and is not represented as a conventional FK relationship to every audited entity.
- Cardinality and participation constraints must be implemented and validated through the database schema and business logic where necessary.

----

# Relationship Analysis: USER_ACCOUNT — AUDIT_LOG

## 1. Relationship Overview

**Entities:**
- USER_ACCOUNT
- AUDIT_LOG

**Relationship Name (ERD):** `Performs Audit Action`

**Relationship Type:** One-to-Many (1:N)

**Purpose:**

To identify the user associated with each recorded audit action, allowing the system to track which user performed an INSERT, UPDATE, or DELETE operation.

The AUDIT_LOG entity maintains a record of changes performed on system records for tracking and auditing purposes.

## 2. Business Questions & Answers

### Q1: Can one user have multiple audit records?

**Answer:** Yes. A user can perform multiple operations on system data, and each operation may generate a separate audit record.

### Q2: Must every audit record be associated with a user?

**Answer:** Yes. Based on the proposed design, each audit record is associated with exactly one user.

### Q3: Does the AUDIT_LOG entity track changes across multiple entities?

**Answer:** Yes. The AUDIT_LOG entity can track changes across different entities using `Entity_Name` and `Record_ID` to identify the affected record.

### Q4: Are Entity_Name and Record_ID considered Foreign Keys?

**Answer:** No. They are Generic References rather than conventional Foreign Keys.

`Entity_Name` identifies the affected entity, while `Record_ID` identifies the specific record within that entity.

## 3. Cardinality & Participation

| Entity | Cardinality | Participation |
|---|---|---|
| USER_ACCOUNT | 0..N Audit Records | Partial |
| AUDIT_LOG | Exactly 1 User | Total |

**Interpretation:**
- A USER_ACCOUNT may have zero or multiple audit records.
- Every AUDIT_LOG record must be associated with exactly one USER_ACCOUNT.

## 4. Primary Key & Foreign Key

### USER_ACCOUNT
- Primary Key: `User_ID`

### AUDIT_LOG
- Primary Key: `Audit_ID`
- Foreign Key: `User_ID` referencing `USER_ACCOUNT.User_ID`

## 5. Relationship Resolution

The One-to-Many relationship is resolved by placing the foreign key in the AUDIT_LOG entity.

- `AUDIT_LOG.User_ID` references `USER_ACCOUNT.User_ID`.
- Each audit record stores the User_ID associated with the recorded action.

## 6. Generic Reference to Audited Records

The following attributes identify the record affected by an audit action:

- `Entity_Name`: Identifies the entity or table where the change occurred.
- `Record_ID`: Identifies the specific record affected by the operation.

**Example:**

| Audit_ID | User_ID | Entity_Name | Record_ID | Action_Type |
|---|---|---|---|---|
| 1 | 15 | CATEGORY | 7 | UPDATE |
| 2 | 15 | USER_FINANCIAL_ACCOUNT | 3 | DELETE |
| 3 | 15 | FINANCIAL_TRANSACTION | 21 | INSERT |

**Important Design Note:**

`Entity_Name` and `Record_ID` form a Generic Reference, not a conventional Foreign Key relationship.

Therefore:
- They do not establish direct Foreign Key relationships with the audited entities.
- The database cannot enforce conventional referential integrity for these references.
- An audit record may remain even after the original record has been deleted.
- The system needs a defined policy for retaining audit records and their references.

## 7. Business Rules

1. Every audit record represents a recorded operation performed on a system record.
2. Every audit record is associated with one user through `User_ID`, according to the proposed design.
3. `Action_Type` identifies the operation performed:
   - INSERT
   - UPDATE
   - DELETE
4. `Entity_Name` identifies the affected entity.
5. `Record_ID` identifies the affected record.
6. `Old_Values` stores the previous values when applicable.
7. `New_Values` stores the updated values when applicable.
8. `Changed_At` records when the operation occurred.
9. AUDIT_LOG is responsible for tracking record modifications and is not a replacement for Financial Transaction History.
10. Changes to or deletion of audit records should follow a separate audit retention policy.

## 8. Open BA Decisions

The following points require further business clarification:

- Does `User_ID` represent the user who performed the operation or the owner of the affected record?
- Will AUDIT_LOG cover all system entities or only selected entities?
- Will every INSERT, UPDATE, and DELETE operation be recorded?
- How long should audit records be retained?
- Will `Old_Values` and `New_Values` store their information in JSON format?
- Will the system record only changes performed through the application, or also direct database modifications?

## 9. ERD Relationship Summary

**Relationship:**

`USER_ACCOUNT (1) —— (0..N) AUDIT_LOG`

**Relationship Name:** `Performs Audit Action`

**Foreign Key:**

`AUDIT_LOG.User_ID` → `USER_ACCOUNT.User_ID`

**Generic Reference:**

`AUDIT_LOG.Entity_Name + AUDIT_LOG.Record_ID` → Audited Record (Non-FK)

**Design Status:**

The direct relationship between USER_ACCOUNT and AUDIT_LOG is identified through User_ID.

However, the meaning of User_ID and the overall audit scope still require final business approval.

![Relationship_And_Cardinality_And_Participation](/Images/Relationship_And_Cardinality_And_Participation.svg)
