# Personal Expense Tracker — Entity Attributes

## 1. USER_ACCOUNT

| Attribute | Purpose | Attribute Type |
|---|---|---|
| User_ID | Uniquely identifies each registered user. | Simple |
| Full_Name | Stores the user's full name. | Simple |
| Email_Address | Stores the user's email address and is used for account identification and communication. | Simple |
| Password | Stores the user's securely hashed password. | Simple |
| Email_Verified | Indicates whether the user's email address has been verified. | Simple |
| Created_At | Records the date and time when the user account was created. | Simple |

## 2. USER_FINANCIAL_ACCOUNT

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Account_ID | Uniquely identifies each financial account. | Simple |
| User_ID | Identifies the user who owns the financial account. | Simple |
| Account_Name | Stores the name assigned to the financial account by the user. | Simple |
| Account_Type | Stores the type of financial account, such as Bank, Cash, Wallet, or Savings. | Simple |
| Currency_ID | Identifies the currency assigned to the financial account. | Simple |
| Current_Balance | Stores the current balance of the financial account. | Simple |
| Account_Status | Indicates whether the financial account is Active or Inactive. | Simple |
| Account_Description | Stores optional additional information about the financial account. | Simple |
| Created_At | Records the date and time when the financial account was created. | Simple |

## 3. CURRENCY

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Currency_ID | Uniquely identifies each supported currency within the system. | Simple |
| Currency_Code | Stores the standardized ISO 4217 currency code, such as EGP, USD, or EUR. | Simple |
| Currency_Name | Stores the official name of the currency, such as Egyptian Pound or US Dollar. | Simple |

## 4. AUDIT_LOG

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Audit_ID | Uniquely identifies each audit record. | Simple |
| User_ID | Identifies the user associated with the recorded action. | Simple |
| Entity_Name | Identifies the entity in which the change occurred. | Simple |
| Record_ID | Identifies the affected record. | Simple |
| Action_Type | Identifies the recorded action: INSERT, UPDATE, or DELETE. | Simple |
| Old_Values | Stores the previous values of the affected record before an update or deletion. | Simple |
| New_Values | Stores the new values of the affected record after an insertion or update. | Simple |
| Changed_At | Records the date and time when the action occurred. | Simple |

**Note:** Old_Values and New_Values may contain multiple field values inside a structured JSON document. However, each is stored as one structured value for the audit record, so it is not classified as a Multi-valued Attribute in the ER model.

## 5. CATEGORY

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Category_ID | Uniquely identifies each category. | Simple |
| User_ID | Identifies the user who owns the category. | Simple |
| Category_Name | Stores the name of the category, such as Salary, Food, or Transportation. | Simple |
| Category_Type | Identifies whether the category is INCOME or EXPENSE. | Simple |
| Category_Description | Stores optional additional information about the category. | Simple |
| Category_Status | Indicates whether the category is ACTIVE or INACTIVE. | Simple |
| Created_At | Records the date and time when the category was created. | Simple |

## 6. FINANCIAL_TRANSACTION

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Transaction_ID | Uniquely identifies each financial transaction. | Simple |
| User_ID | Identifies the user who owns the transaction. | Simple |
| Account_ID | Identifies the financial account affected by the transaction. | Simple |
| Category_ID | Identifies the category assigned to the transaction. | Simple |
| Transaction_Type | Identifies whether the transaction is INCOME or EXPENSE. | Simple |
| Amount | Stores the monetary amount of the transaction. | Simple |
| Transaction_Date | Records the actual date on which the financial transaction occurred. | Simple |
| Income_Source | Identifies where the money came from, such as a company, person, or freelance work. Applicable to income transactions. | Simple |
| Transaction_Description | Stores optional additional information about the specific transaction. | Simple |
| Created_At | Records the date and time when the transaction record was created. | Simple |
| Transaction_Status | Indicates the current transaction state, including whether it has been soft-deleted. | Simple |

## 7. TRANSFER_TRANSACTION

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Transfer_ID | Uniquely identifies each personal transfer. | Simple |
| User_ID | Identifies the user who owns and initiated the transfer. | Simple |
| Source_Account_ID | Identifies the financial account from which the money is transferred. | Simple |
| Destination_Account_ID | Identifies the financial account receiving the transferred money. | Simple |
| Amount | Stores the amount of money transferred between the two accounts. | Simple |
| Transfer_Date | Records the date on which the transfer occurred. | Simple |
| Transfer_Description | Stores optional additional information about the transfer. | Simple |
| Created_At | Records the date and time when the transfer record was created. | Simple |

## 8. MONTHLY_BUDGET

| Attribute | Purpose | Attribute Type |
|---|---|---|
| Budget_ID | Uniquely identifies each monthly budget. | Simple |
| User_ID | Identifies the user who owns the budget. | Simple |
| Category_ID | Identifies the Expense Category associated with the budget. | Simple |
| Budget_Amount | Stores the planned spending limit for the selected category and month. | Simple |
| Budget_Month | Stores the calendar month and year to which the budget applies. | Simple |
| Created_At | Records the date and time when the budget was created. | Simple |

---

## Attribute Classification Summary

| Entity | Number of Attributes | Simple | Multi-valued |
|---|---:|---:|---:|
| USER_ACCOUNT | 6 | 6 | 0 |
| USER_FINANCIAL_ACCOUNT | 9 | 9 | 0 |
| CURRENCY | 3 | 3 | 0 |
| AUDIT_LOG | 8 | 8 | 0 |
| CATEGORY | 7 | 7 | 0 |
| FINANCIAL_TRANSACTION | 11 | 11 | 0 |
| TRANSFER_TRANSACTION | 8 | 8 | 0 |
| MONTHLY_BUDGET | 6 | 6 | 0 |
| **Total** | **58** | **58** | **0** |

## Final Classification Decision

All 58 attributes are classified as Simple Attributes because each attribute stores one value for each record.

No Multi-valued Attributes have been identified in the current Version 1.0 scope.

Calculated values such as Total_Expenses, Remaining_Budget, Net_Financial_Flow, and budget status are not included as stored attributes because they are calculated dynamically from existing data.

![Entity_And_Attribute_Discovery](/Images/Entity_And_Attribute_Discovery.svg)
