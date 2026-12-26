# Requirement Analysis – BR-01

**Source Requirement:**

> A user can create a personal account.

## Identified Entity: USER_ACCOUNT

### 1. Business Purpose

The `USER_ACCOUNT` entity is responsible for storing the personal information and account credentials of individuals who register to use the system.

### 2. Why Do We Need This Entity?

The system allows multiple individuals to register and use the application.

Therefore, we need a central entity to represent each registered user and store their information.

### 3. Main Responsibilities

The `USER_ACCOUNT` entity will:

- Store the user's full name.
- Store the user's email address.
- Store the user's password securely.
- Store the account creation date and time.
- Provide a unique identity for each registered user.

### 4. Business Importance

The `USER_ACCOUNT` entity is a fundamental and central entity in the system.

A person must have a registered account to become a registered user of the application and use its features.

It provides the identity through which the system recognizes each user and distinguishes their data from other users.

### 5. Conclusion

The `USER_ACCOUNT` entity represents the registered individuals within the system. It serves as the central reference for user identity and is the foundation for associating system data with its respective owner.

### Requirement Clarification: Personal Account Information

**Question:**

What personal information should the system collect when a user creates a personal account?

**Answer:**

The system should collect the minimum information required to identify the user and allow them to access their personal account.

The proposed information includes:

1. **Full Name:** The user's full name.
2. **Email Address:** Used to identify the user's account and communicate with them.
3. **Password:** Used to authenticate the user and protect account access.

**Optional Information:**

- Phone Number: Only if phone-based communication or verification is required.
- Date of Birth: Only if the system has a specific business need for it.

**Business Decision:**

Full Name, Email Address, and Password are proposed as the initial account registration information. Optional information should not be collected unless a clear business requirement justifies it.

### Question: Should Gender, Account Creation Date, and Date of Birth be included in the User's personal information?تما

**Business Analyst Answer:**

1. **Gender:** Not required. The current business scope does not contain any functionality that depends on the user's gender.

2. **Account Creation Date:** Required. The system should record the date and time when a user account is created for account tracking and administrative purposes. This information should be generated automatically by the system.

3. **Date of Birth:** Not required. The current system does not need the user's age or date of birth to perform its core financial operations.

**Final Decision:**

The User account information will include Full Name, Email Address, Password, and Account Creation Date. Gender and Date of Birth will be excluded from Version 1.0.

----

# Requirement Analysis – BR-01

## Requirement 2: Basic User Identification Information

**Source Requirement:**

> Each user has basic identification information.

## 1. Requirement Understanding

Each registered user must have basic identification information that allows the system to identify and distinguish them from other users.

This information is associated with the `USER_ACCOUNT` entity established under Requirement 1.

## 2. Requirement Clarification: Email Address

### Question 1: Can a user have more than one email address?

**Business Decision:**

For Version 1.0, each `USER_ACCOUNT` must have exactly one primary email address.

Supporting multiple email addresses is outside the current scope.

### Question 2: Is Email Verification required?

**Business Decision:**

Yes. Email verification is required.

The system must maintain whether the user's email address has been verified.

### Question 3: Can any email address be accepted?

**Business Decision:**

The email address must have a valid email format and its ownership must be verified.

### Question 4: Should the email address be unique?

**Business Decision:**

Yes. Each email address must be unique across all user accounts in the system.

The same email address cannot be associated with multiple `USER_ACCOUNT` records.

## 3. Email Verification – Responsibility Separation

Email verification involves both Backend and Database responsibilities. However, implementing the verification workflow is a Backend responsibility.

### Database Responsibilities

From the Database perspective, the database must support the verification requirement by:

- Storing the email verification status for each user account.
- Ensuring that email addresses are unique across user accounts.
- Providing the necessary data structure and constraints to maintain data integrity.

The Database Engineer is not responsible for implementing email delivery or verification token processing.

**Entity:** `USER_ACCOUNT`

**Source:** BR-01 – Requirement 2

----

# Requirement Analysis – BR-01

## Requirement 3: Update Personal Information

**Source Requirement:**

> A user can update their personal information.

## 1. Requirement Understanding

The system must allow users to update their personal information after creating their accounts.

Any accepted changes must be reflected in the user's current account information.

This functionality is associated with the `USER_ACCOUNT` entity.

## 2. Requirement Clarification: Personal Information Updates

### Question: Should the system maintain a history of changes made to personal information?

**Business Analyst Decision:**

No. The system will not maintain a history of personal information changes in Version 1.0.

When a user updates their information, the existing value will be replaced with the new value.

### Example

If a user changes their full name:

| Field | Previous Value | Updated Value |
|---|---|---|
| Full Name | Ahmed Mohamed | Ahmed Ali |

The database will retain only the updated value:

`Ahmed Ali`

The previous value will not be stored as part of a change history.

## 3. Business Justification

The current business scope does not require tracking historical changes to user information.

Maintaining a change history would introduce additional database complexity and storage requirements without providing a necessary business benefit for the current version.

Therefore, keeping only the latest personal information is sufficient for Version 1.0.

## 4. Confirmed Business Decisions

| Item | Decision |
|---|---|
| Update personal information | Allowed |
| Apply changes | Update the existing account information |
| Retain previous values | No |
| Maintain change history | Not required |
| Audit Trail for personal information updates | Out of scope for Version 1.0 |

## 5. Conclusion

The `USER_ACCOUNT` entity must support updating the user's personal information.

The database will maintain only the latest values. Previous values will be overwritten and no historical record of personal information changes will be maintained in Version 1.0.

**Status:** Requirement analyzed and business decisions established.

**Entity:** `USER_ACCOUNT`

**Source:** BR-01 – Requirement 3

----

# Requirement Analysis – BR-01

## Requirement 4: Financial Data Isolation

**Source Requirement:**

> Each user's financial data must remain isolated from other users.

## 1. Requirement Understanding

The system must ensure that each user's financial data remains private and isolated from all other users.

Every user must be able to access and manage their own financial information without being able to access, view, modify, or delete another user's financial data.

## 2. What Does Financial Data Include?

Within the Personal Expense Tracker system, financial data includes all information related to a user's financial activities and financial position.

This includes:

1. **Income Data:** All income transactions recorded by the user.
2. **Expense Data:** All expense transactions recorded by the user.
3. **Financial Accounts:** The user's financial accounts and their recorded balances.
4. **Transfer Data:** All transfers recorded between the user's own financial accounts.
5. **Budget Data:** The user's monthly budgets and spending information.
6. **Categories:** The income and expense categories created and managed by the user.
7. **Financial Reports:** Reports and calculated financial results generated from the user's financial data.

## 3. Data Isolation Rules

The system must enforce complete logical isolation between users.

Each user must only be able to perform operations on their own financial data.

The isolation requirement applies to all major data operations:

| Operation | Business Rule |
|---|---|
| Read | A user can only view their own financial data. |
| Insert | A user can only create financial records belonging to their own account. |
| Update | A user can only modify their own financial records. |
| Delete | A user can only delete their own financial records. |

## 4. Business Decision: Data Isolation Approach

For Version 1.0, all users will share the same application and database environment.

However, their data must remain logically separated.

Physical separation into different databases is not required.

The system must guarantee that one user's financial information cannot be accessed or manipulated by another user.

## 5. Business Importance

Data isolation is a fundamental security and privacy requirement.

Financial information is private by nature, and unauthorized access to another user's financial records would violate the core purpose of a personal financial management system.

Therefore, data ownership and isolation must be maintained throughout the system.

## 6. Confirmed Business Decisions

- Every user's financial data belongs exclusively to that user.
- All financial data must remain isolated from other users.
- Isolation applies to reading, inserting, updating, and deleting records.
- Financial reports and calculated results must also respect user ownership.
- All users may share the same database environment without sharing access to each other's data.
- Administrative access and additional user roles are outside the current Version 1.0 scope.

## 7. Conclusion

The system must provide complete logical data isolation between users.

Every user's financial information and financial activities must remain private and accessible only to the respective owner.

This requirement applies to all financial entities, transactions, budgets, categories, accounts, transfers, and financial reports within the Personal Expense Tracker system.

**Status:** Requirement analyzed and business decisions established.

**Source:** BR-01 – Requirement 4

----

# Requirement Analysis – BR-01

## Requirement 5: Prevent Unauthorized Access to Other Users' Financial Data

**Source Requirement:**

> A user cannot access or modify another user's financial data.

## 1. Requirement Understanding

The system must prevent any user from accessing or modifying financial data that belongs to another user.

Each user is restricted to their own financial information and must not be able to interact with another user's financial records.

## 2. Relationship with Requirement 4

This requirement reinforces the data isolation rule established in Requirement 4.

While Requirement 4 establishes that each user's financial data must remain isolated, Requirement 5 explicitly prohibits users from accessing or modifying another user's financial information.

Therefore, both requirements support the same business rule.

## 3. Confirmed Business Rules

- A user cannot view another user's financial data.
- A user cannot retrieve another user's financial records.
- A user cannot create or insert records on behalf of another user.
- A user cannot update another user's financial records.
- A user cannot delete another user's financial records.
- All financial operations must respect the ownership of the respective user.

## 4. Business Importance

Preventing unauthorized access and modification is essential to protecting users' financial privacy and maintaining the integrity of their financial records.

A failure to enforce this rule could expose private financial information or allow unauthorized changes to another user's financial data.

## 5. Conclusion

The system must strictly enforce ownership restrictions across all users.

No user can access, create, modify, or delete financial data belonging to another user.

This requirement reinforces the data isolation principle established in Requirement 4 and does not introduce a new entity or additional business functionality.

**Status:** Requirement analyzed and business rules confirmed.

**Source:** BR-01 – Requirement 5

**Related Requirement:** BR-01 – Requirement 4

----



# Entity Discovery #02 — USER_FINANCIAL_ACCOUNT

## 1. Source Requirement

**BR-02 — Financial Accounts**

Requirement 1:

> A user can create multiple financial accounts.

## 2. Business Purpose

Represent the places or financial means where a user holds their money, allowing the user to create and manage multiple financial accounts and track the balance held in each account independently.

## 3. Why This Entity Is Needed

The system needs an entity to represent each place where a user keeps their money, enabling the user to identify where their money is held, organize it, and track the balance of each account independently.

Without this entity, the system would not be able to distinguish between money held in different places or associate financial transactions with the account from which money was spent or into which money was received.

## 4. Main Responsibilities

- Represent each financial account owned by a user.
- Allow the user to create multiple financial accounts.
- Allow the user to define the account name.
- Allow the user to define the account type.
- Identify where the user's money is held.
- Support independent balance tracking for each financial account.
- Provide a financial account reference for linking income, expense, and transfer operations to the appropriate account.
- Support calculating the user's total recorded money across their financial accounts.

## 5. Business Importance

This entity is a fundamental component of personal financial management because it enables users to organize their money based on where it is held, identify the balance available in each place, and track the movement of money between different accounts.

It also helps separate the location of money from its source, preventing confusion between the financial account holding the money and the financial transaction through which the money was earned.

## 6. Business Decisions & Requirement Clarifications

### 6.1 User-Defined Financial Accounts

- A user can create one or multiple financial accounts.
- The system does not impose a mandatory number of financial accounts.
- Each user can create the accounts that suit their personal needs.

### 6.2 User-Defined Account Name

- The user defines the name of each financial account.
- Account names may include examples such as:
  - My Cash
  - Pocket Wallet
  - Home Savings
  - Bank Account
  - Money Box

### 6.3 User-Defined Account Type

- The user defines the type of each financial account.
- The system does not enforce a predefined list of account types.
- Users may define different account types according to their needs, such as Cash, Wallet, Bank, Savings, or Money Box.
- The purpose is to provide flexibility and allow users to represent their money-holding methods in a way that suits them.

### 6.4 Financial Account Ownership

- Each financial account belongs to one user.
- A user cannot access financial accounts owned by another user.
- This entity is subject to the financial data isolation rules defined in BR-01.

### 6.5 Financial Account Purpose

- A financial account represents a place or means of holding money.
- It does not represent the source from which the money was earned.
- The source of money is recorded through the relevant financial transactions, not through the financial account itself.

### 6.6 Independent Balance Tracking

- Each financial account must have its own independent balance.
- The system can identify the amount of money held in each account separately.
- The system can calculate the user's total recorded money by aggregating the balances of their financial accounts.

## 7. Scope Boundaries

This entity is responsible for representing financial accounts and the places where money is held.

It does not independently handle:

- Income transaction recording.
- Expense transaction recording.
- Identification of the source of earned money.
- Transfers between financial accounts.

These functionalities are handled through their respective financial entities and operations.

## 8. Conceptual Example

A user may create the following financial accounts:

| Account Name | Account Type |
|---|---|
| Pocket Wallet | Wallet |
| Home Money Box | Money Box |
| CIB Account | Bank |
| Personal Savings | Savings |

Each account represents a separate place where the user holds money and tracks its balance independently.

## 9. Discovery Status

**Entity Identified: `USER_FINANCIAL_ACCOUNT`**

This entity has been identified based on BR-02 Requirement 1, with additional business decisions clarifying the flexibility of financial accounts, their names, and their types.

The final attributes, relationships, and constraints of this entity have not yet been defined or approved at this stage.

----

# BR-02 — Financial Accounts
## Requirement 4: A user can specify the account type.

### 1. Requirement Understanding
The user can specify the type of each financial account during account creation.

### 2. Account Type
- Account Type is a required attribute of `USER_FINANCIAL_ACCOUNT`.
- The user defines the account type manually.
- The system does not enforce a predefined list of account types in Version 1.0.
- The user can enter account types using any suitable name or wording.

### 3. User-Defined Account Types
Examples of possible account types include:
- Bank
- Cash
- Wallet
- Savings
- بنك
- محفظة

The system stores the account type as provided by the user.

### 4. Business Decision
Account Type will be user-defined rather than restricted to a predefined list of values.

This provides flexibility for users to represent their financial accounts according to their own needs.

### 5. Entity Impact
This requirement does not introduce a new entity.

The `USER_FINANCIAL_ACCOUNT` entity remains responsible for representing the financial account and storing its account type.

### 6. Discovery Status
The requirement has been analyzed and clarified.

The final attribute definition, data type, and constraints will be determined during the database design phase.

----

# BR-02 — Financial Accounts
## Requirement 5: A user can specify the currency used by the account.

### 1. Original Business Requirement
A user can specify the currency used by the account.

### 2. Requirement Understanding
Each financial account must have a specific currency that defines the monetary unit used by that account.

The user selects the currency when creating a financial account.

Different financial accounts belonging to the same user may use different currencies.

### 3. Business Analysis Discussion

#### 3.1 Currency Conversion
**Question:**
Does the system automatically convert currencies when a user transfers money between accounts with different currencies?

**Answer:**
No. Currency conversion is not supported in Version 1.0.

For example, if a user has an EGP account and a USD account, the system will store and display the balances using their respective currencies.

The system will not automatically convert Egyptian Pounds into US Dollars or calculate exchange rates.

#### 3.2 Currency Purpose
**Question:**
What is the business purpose of specifying the currency for each financial account?

**Answer:**
The currency identifies the monetary unit in which the account balance and financial transactions are recorded and displayed.

It prevents the system from incorrectly treating different currencies as equivalent monetary values.

For example:

| Account Name | Currency | Balance |
|---|---|---:|
| Cash Wallet | EGP | 5,000 |
| Dollar Account | USD | 200 |
| Euro Savings | EUR | 100 |

These balances represent different currencies and cannot be directly added together as a single monetary amount without currency conversion.

### 4. Business Decision: Supported Currencies

The system will support recognized currencies using the ISO 4217 currency standard.

The user must select a currency from the currencies supported and registered in the system.

The system will not allow users to enter arbitrary or invalid currency values.

Examples of supported currencies may include:

- EGP — Egyptian Pound
- USD — US Dollar
- EUR — Euro
- GBP — British Pound
- SAR — Saudi Riyal
- AED — UAE Dirham

The supported currency list can be expanded in the future.

### 5. Entity Discovery

#### Entity Name: `CURRENCY`

**Business Purpose:**

Represent the currencies supported and available for selection within the system.

**Why Needed:**

The system requires a centralized and structured list of supported currencies to ensure that users select valid currency values instead of entering arbitrary currency names or codes.

**Main Responsibilities:**

- Store the supported currencies.
- Provide standardized currency information.
- Identify each currency uniquely.
- Maintain valid currency codes and standardized currency numbers.
- Provide currency information for financial accounts.

### 6. Proposed Attributes

| Attribute | Description |
|---|---|
| Currency ID | Internal unique identifier for each currency |
| Currency Code | Standardized currency code, such as EGP or USD |
| Currency Number | Standardized numeric currency code based on ISO 4217 |
| Currency Name | Official currency name, such as Egyptian Pound |
| Currency Description | Optional descriptive information about the currency |

### 7. Business Rules

- Each financial account must have one assigned currency.
- The currency must be selected from the supported currencies registered in the system.
- The system must not accept arbitrary currency values.
- Different financial accounts may use different currencies.
- Currency conversion is not supported in Version 1.0.
- The internal Currency ID is different from the standardized ISO numeric currency code.

### 8. Entity Impact

This requirement introduces a new business entity:

`CURRENCY`

The `USER_FINANCIAL_ACCOUNT` entity will reference the selected currency.

The `CURRENCY` entity will maintain the centralized list of currencies supported by the system.

### 9. Discovery Status

The requirement has been analyzed and clarified.

The `CURRENCY` entity has been identified as a new entity.

Its final attributes, data types, constraints, and relationship with `USER_FINANCIAL_ACCOUNT` will be determined during the database design phase.

----

# BR-02 — Financial Accounts

## Requirement 6: A user can monitor the current balance of each account.

### 1. Original Business Requirement

A user can monitor the current balance of each account.

### 2. Requirement Understanding

Each financial account must have a current balance that allows the user to monitor the amount of money currently held in that account.

The system is responsible for maintaining and updating the current balance based on the financial operations recorded against the account.

### 3. Current Balance Management

The current balance will be stored directly within the `USER_FINANCIAL_ACCOUNT` entity.

The system will automatically update this value whenever a financial operation affects the account.

The user does not need to manually calculate or update the balance.

### 4. Automatic Balance Updates

The system must update the current balance immediately after a financial operation is successfully recorded.

Examples:

- When an income transaction is recorded, the account balance increases.
- When an expense transaction is recorded, the account balance decreases.
- When a transfer is recorded, the source account balance decreases and the destination account balance increases.

### 5. Conceptual Example

Assume a financial account has an initial balance of 10,000 EGP.

| Financial Operation    |     Amount | Current Balance |
| ---------------------- | ---------: | --------------: |
| Initial Balance        |          — |      10,000 EGP |
| Income                 | +2,000 EGP |      12,000 EGP |
| Food Expense           |   -500 EGP |      11,500 EGP |
| Transportation Expense |   -300 EGP |      11,200 EGP |
| Additional Income      | +1,000 EGP |      12,200 EGP |

The current balance is updated automatically after each successfully recorded operation.

### 6. Financial Operation Records

Every financial operation must be stored as an independent record in the system.

This includes:

- Income transactions.
- Expense transactions.
- Transfer transactions.

Updating the current balance must not replace, overwrite, or delete the historical financial operation records.

The system must preserve the complete financial transaction history.

### 7. Business Decision: Stored Current Balance

The `Current Balance` will be stored as an attribute within `USER_FINANCIAL_ACCOUNT`.

The system will update this stored value instead of recalculating the balance from all historical financial operations every time the current balance is requested.

This approach provides:

- Faster balance retrieval.
- Reduced need for repeated calculations.
- Better performance when the number of financial operations increases.
- Immediate visibility of the latest account balance.

### 8. Data Consistency

The system must ensure that recording a financial operation and updating the affected account balance are handled consistently.

If an operation is modified or deleted, the corresponding balance must also be adjusted correctly.

For transfers, both affected account balances must be updated consistently.

These requirements will be addressed during database design and implementation.

### 9. Entity Impact

This requirement does not introduce a new entity.

The `USER_FINANCIAL_ACCOUNT` entity remains responsible for storing and maintaining the current balance of each financial account.

The current balance is a stored attribute that is automatically maintained by the system.

### 10. Discovery Status

The requirement has been analyzed and clarified.

The decision to store and automatically update the current balance has been established.

The final attribute definition, data type, constraints, and balance update mechanisms will be determined during the database design phase.

----

# BR-02 — Financial Accounts
## Requirement 7: A user can deactivate an account that is no longer in use.

### 1. Original Business Requirement

A user can deactivate an account that is no longer in use.

### 2. Requirement Understanding

The user can deactivate a financial account that is no longer needed or actively used.

Deactivating an account does not mean permanently deleting it from the system.

The account must remain stored with its financial information and historical records.

### 3. Account Status

An `Account Status` attribute will be added to the `USER_FINANCIAL_ACCOUNT` entity.

This attribute indicates whether the financial account is currently active or inactive.

The account will have two possible statuses:

- **Active:** The account is currently active and can be used for financial operations.
- **Inactive:** The account has been deactivated and cannot be used for new financial operations.

### 4. Account Deactivation Behavior

When a user deactivates a financial account:

- The account record remains stored in the database.
- The account information remains unchanged.
- The current balance remains preserved.
- All historical financial transactions remain available.
- The account is no longer available for new financial operations.

### 5. Business Decision: Deactivation Instead of Soft Delete

The system will use an `Account Status` attribute to manage account deactivation instead of implementing Soft Delete for this requirement.

This approach ensures that deactivated accounts remain part of the user's financial history without being treated as deleted records.

### 6. Entity Impact

This requirement does not introduce a new entity.

The `USER_FINANCIAL_ACCOUNT` entity will be extended with one additional attribute:

`Account Status`

### 7. Discovery Status

The requirement has been analyzed and clarified.

The decision to manage account deactivation through an `Account Status` attribute has been established.

The final attribute definition, data type, and constraints will be determined during the database design phase.

----

# Entity Discovery #04: `AUDIT_LOG`

## 1. Source and Background

Identified during the analysis of BR-02 — Financial Accounts, Requirement 8.

The requirement focuses on preserving financial history when an account is no longer in use.

During the business analysis discussion, the need to track changes made to system data was identified as an additional business requirement and design decision.

## 2. Business Purpose

The `AUDIT_LOG` entity is responsible for recording important changes made to data across the entire system.

It provides a centralized history of data modifications, allowing the system to track what was changed, when the change occurred, and which record was affected.

## 3. Why Needed

A centralized audit log helps maintain a history of important changes without creating a separate audit mechanism for every entity.

It also provides traceability and supports investigating previous changes when needed.

## 4. Main Responsibilities

The `AUDIT_LOG` entity is responsible for recording:

- New records created in the system.
- Existing records that have been updated.
- Records that have been deleted.
- The affected entity and record.
- Previous values before an update or deletion.
- New values after an update or insertion.
- The date and time when the action occurred.

## 5. Proposed Attributes

| Attribute | Description |
|---|---|
| Audit ID | Unique identifier for each audit record |
| User ID | Identifies the user associated with the change |
| Entity Name | Identifies the entity in which the change occurred |
| Record ID | Identifies the affected record |
| Action Type | Identifies the action: INSERT, UPDATE, or DELETE |
| Old Values | Stores the previous values before a change |
| New Values | Stores the new values after a change |
| Changed At | Records the date and time of the change |

## 6. Scope and Coverage

The `AUDIT_LOG` entity will be designed as a centralized audit mechanism for the entire system.

It will not be limited to `USER_FINANCIAL_ACCOUNT`.

It may track important changes involving entities such as:

- `USER_ACCOUNT`
- `USER_FINANCIAL_ACCOUNT`
- `CURRENCY`
- Financial transaction records.
- Categories.
- Budgets.
- Other entities introduced in the future.

## 7. Business Rules and Decisions

- The audit log is centralized across the system.
- Each audit record represents a recorded action on a specific system record.
- Previous audit records must remain preserved.
- Updating or deleting an existing record must not erase its audit history.
- The audit log must record the action type and the date and time of the change.
- The audit log is separate from financial transaction history.
- The audit log provides change traceability but does not automatically restore previous data.

## 8. Important Distinction: Audit History vs. Financial History

**Financial Transaction History:**

Stores the actual financial operations performed by the user, including income, expenses, and transfers.

**Audit History:**

Stores changes made to system records, including creation, updates, and deletion.

These are two separate responsibilities and must not be treated as the same type of history.

## 9. Entity Impact

This decision introduces a new entity:

`AUDIT_LOG`

It will serve as a centralized record of important data changes across the entire system.

## 10. Discovery Status

The business concept and its centralized scope have been established.

The final attribute definitions, data types, relationships, constraints, and audit implementation details will be determined during the database design phase.

----

# INCOME_CATEGORY — Entity Discovery

## 1. Source Requirement

**BR-03 — Requirement 1:**

"A user can create income categories."

## 2. Business Purpose

The `INCOME_CATEGORY` entity stores income categories created and managed by individual users.

Income categories help users classify and group similar income transactions under reusable categories.

Examples include:
- Salary
- Commission
- Gifts
- Business Income
- Bonuses

## 3. Category vs. Transaction Description

These concepts have different purposes:

### Income Category
- Represents a general type of income.
- Can be reused across multiple income transactions.
- Helps organize and group similar transactions.
- Is created and managed by the user.

### Transaction Description
- Provides additional details about one specific income transaction.
- Is associated with an individual transaction.
- Does not replace the income category.

### Example

| Income Category | Transaction Description |
|---|---|
| Salary | March Salary |
| Gift | Gift from Ahmed |
| Gift | Birthday Gift |
| Commission | Commission from Client A |
| Commission | Commission from Client B |

## 4. Category Ownership and Scope

**Decision: User-Owned Categories**

1. Each user can create multiple income categories.
2. Each income category belongs to one specific user.
3. Users can create category names according to their personal financial needs.
4. Categories are not shared between users.
5. Users can manage their own categories independently.
6. A user cannot access or manage another user's categories.

### Business Justification

Users have different income sources and financial circumstances. A fixed system-wide category list would not provide enough flexibility for a personal expense tracking application.

Therefore, each user should be able to define their own income categories.

## 5. Proposed Attributes

| # | Attribute | Purpose |
|---|---|---|
| 1 | Category ID | Uniquely identifies each income category. |
| 2 | User ID | Identifies the user who owns the category. |
| 3 | Category Name | Stores the category name, such as Salary, Gift, or Commission. |
| 4 | Category Type | Identifies the category as an Income category. |
| 5 | Category Description | Optional details describing the category itself. |
| 6 | Category Status | Indicates whether the category is Active or Inactive. |
| 7 | Created At | Records the date and time when the category was created. |

## 6. Confirmed Business Decisions

- Users can create multiple income categories.
- Income categories are reusable across multiple income transactions.
- Each user owns and manages their own categories.
- Categories are not shared between users.
- Category names are user-defined.
- Transaction descriptions are separate from income categories.
- Categories are used to classify income transactions, while descriptions provide transaction-specific details.

## 7. Pending Decisions

The following points still require clarification:

1. Should Category ID be generated automatically by the system?
2. Can one user create multiple categories with the same name?
3. Is Category Type necessary, given that this entity represents income categories only?
4. Should Category Description be optional?
5. Can users deactivate their income categories?
6. Should Created At be generated automatically by the system?

## 8. Discovery Status

**Business Purpose:** Clarified.

**Category Ownership:** Decided — User-Owned Categories.

**Category vs. Transaction Description:** Clarified.

**Attributes:** Proposed, pending final review.

**Remaining Business Rules:** Pending clarification.

----

# CATEGORY — Entity Discovery

## 1. Source Requirements

**BR-03 — Requirement 1:**

"A user can create income categories."

**BR-03 — Requirement 2:**

"A user can create expense categories."

## 2. Business Purpose

The `CATEGORY` entity stores categories created and managed by individual users to classify their income and expense transactions.

Instead of creating two separate entities for income categories and expense categories, the system uses one unified entity.

The `Category Type` attribute distinguishes between Income and Expense categories.

## 3. Category Types

Each category must have one of the following types:

- `Income`
- `Expense`

### Examples

| Category Name | Category Type |
|---|---|
| Salary | Income |
| Commission | Income |
| Gifts | Income |
| Food | Expense |
| Transportation | Expense |
| Rent | Expense |

## 4. Category vs. Transaction Description

These concepts serve different purposes.

### Category
- Represents a general type of income or expense.
- Can be reused across multiple transactions.
- Helps organize and group similar transactions.
- Is created and managed by the user.

### Transaction Description
- Provides additional details about one specific transaction.
- Is associated with an individual transaction.
- Does not replace the category.

### Example

| Category | Type | Transaction Description |
|---|---|---|
| Salary | Income | March Salary |
| Gifts | Income | Gift from Ahmed |
| Gifts | Income | Birthday Gift |
| Food | Expense | Weekly groceries |
| Transportation | Expense | Taxi to work |

## 5. Category Ownership and Scope

**Decision: User-Owned Categories**

1. Each user can create multiple categories.
2. Each category belongs to one specific user.
3. Users can define category names according to their personal financial needs.
4. Categories are not shared between users.
5. Users can manage their own categories independently.
6. A user cannot access or manage another user's categories.

## 6. Category Usage Rules

1. When recording an Income transaction, the system must display Income categories only.
2. When recording an Expense transaction, the system must display Expense categories only.
3. An Income category cannot be assigned to an Expense transaction.
4. An Expense category cannot be assigned to an Income transaction.
5. Each category must have exactly one category type: Income or Expense.

## 7. Proposed Attributes

| # | Attribute | Purpose |
|---|---|---|
| 1 | Category ID | Uniquely identifies each category. |
| 2 | User ID | Identifies the user who owns the category. |
| 3 | Category Name | Stores the category name, such as Salary, Gifts, Food, or Rent. |
| 4 | Category Type | Identifies whether the category is Income or Expense. |
| 5 | Category Description | Optional details describing the category itself. |
| 6 | Category Status | Indicates whether the category is Active or Inactive. |
| 7 | Created At | Records the date and time when the category was created. |

## 8. Confirmed Business Decisions

- One unified `CATEGORY` entity will handle both Income and Expense categories.
- Separate Income Category and Expense Category entities will not be created.
- `Category Type` distinguishes between Income and Expense.
- Users can create multiple categories.
- Each user owns and manages their own categories.
- Categories are not shared between users.
- Category names are user-defined.
- Categories are reusable across multiple transactions.
- Transaction descriptions remain separate from categories.
- Income transactions can use Income categories only.
- Expense transactions can use Expense categories only.

## 9. Pending Decisions

The following points still require clarification:

1. Should Category ID be generated automatically by the system?
2. Can one user create multiple categories with the same name?
3. Should Category Description be optional?
4. Can users deactivate their categories?
5. Should Created At be generated automatically by the system?

## 10. Discovery Status

**Business Purpose:** Clarified.

**Entity Structure:** Decided — One unified `CATEGORY` entity.

**Category Types:** Decided — Income and Expense.

**Category Ownership:** Decided — User-Owned Categories.

**Category Usage Rules:** Clarified.

**Attributes:** Proposed, pending final review.

**Remaining Business Rules:** Pending clarification.

----

# CATEGORY — Entity Discovery

## 1. Source Requirements

**BR-03 — Requirement 1:**

"A user can create income categories."

**BR-03 — Requirement 2:**

"A user can create expense categories."

**BR-03 — Requirement 3:**

"A user can update category names."

## 2. Business Purpose

The `CATEGORY` entity stores categories created and managed by individual users to classify their income and expense transactions.

Instead of creating two separate entities for income categories and expense categories, the system uses one unified entity.

The `Category Type` attribute distinguishes between Income and Expense categories.

## 3. Category Types

Each category must have one of the following types:

- `Income`
- `Expense`

| Category Name | Category Type |
|---|---|
| Salary | Income |
| Commission | Income |
| Gifts | Income |
| Food | Expense |
| Transportation | Expense |
| Rent | Expense |

## 4. Category vs. Transaction Description

### Category
- Represents a general type of income or expense.
- Can be reused across multiple transactions.
- Helps organize and group similar transactions.
- Is created and managed by the user.

### Transaction Description
- Provides additional details about one specific transaction.
- Is associated with an individual transaction.
- Does not replace the category.

| Category | Type | Transaction Description |
|---|---|---|
| Salary | Income | March Salary |
| Gifts | Income | Gift from Ahmed |
| Food | Expense | Weekly groceries |

## 5. Category Ownership and Scope

**Decision: User-Owned Categories**

1. Each user can create multiple categories.
2. Each category belongs to one specific user.
3. Users can define category names according to their personal financial needs.
4. Categories are not shared between users.
5. Users can manage their own categories independently.
6. A user cannot access or manage another user's categories.

## 6. Category Usage Rules

1. When recording an Income transaction, the system must display Income categories only.
2. When recording an Expense transaction, the system must display Expense categories only.
3. An Income category cannot be assigned to an Expense transaction.
4. An Expense category cannot be assigned to an Income transaction.
5. Each category must have exactly one category type: Income or Expense.

## 7. Category Name Updates

Users can update the names of their existing categories.

### Business Rules

1. A user can update the name of a category they own.
2. The new name replaces the current name in the `CATEGORY` entity.
3. The previous name is not retained as the current category name.
4. Every category name update must be recorded in the centralized `AUDIT_LOG` entity.
5. The audit record must preserve the previous value and the new value.
6. The audit record must identify the user who performed the update.
7. The date and time of the update must be recorded.
8. Previous audit records must remain preserved when further updates occur.

### Example

A user changes a category name from `Food` to `Groceries`.

**CATEGORY — Current Record**

| Category ID | Category Name |
|---|---|
| 15 | Groceries |

**AUDIT_LOG — Recorded Change**

| Attribute | Value |
|---|---|
| Entity Name | CATEGORY |
| Record ID | 15 |
| Action Type | UPDATE |
| Old Values | Food |
| New Values | Groceries |
| User ID | Category Owner |
| Changed At | Update Date and Time |

### Audit History vs. Current Category Data

The `CATEGORY` entity stores the current category information.

The `AUDIT_LOG` entity preserves the history of recorded changes.

The audit history does not create a separate copy of the category for every update.

## 8. Proposed Attributes

| # | Attribute | Purpose |
|---|---|---|
| 1 | Category ID | Uniquely identifies each category. |
| 2 | User ID | Identifies the user who owns the category. |
| 3 | Category Name | Stores the current category name. |
| 4 | Category Type | Identifies whether the category is Income or Expense. |
| 5 | Category Description | Optional details describing the category itself. |
| 6 | Category Status | Indicates whether the category is Active or Inactive. |
| 7 | Created At | Records the date and time when the category was created. |

## 9. Confirmed Business Decisions

- One unified `CATEGORY` entity handles both Income and Expense categories.
- Separate Income Category and Expense Category entities will not be created.
- `Category Type` distinguishes between Income and Expense.
- Users can create multiple categories.
- Each user owns and manages their own categories.
- Categories are not shared between users.
- Category names are user-defined.
- Categories are reusable across multiple transactions.
- Transaction descriptions remain separate from categories.
- Income transactions can use Income categories only.
- Expense transactions can use Expense categories only.
- Users can update their category names.
- The current category name is updated in `CATEGORY`.
- Category name changes are recorded in the centralized `AUDIT_LOG`.
- Old and new values are preserved in the audit history.
- Audit records are retained when further updates occur.

## 10. Pending Decisions

The following points still require clarification:

1. Should Category ID be generated automatically by the system?
2. Can one user create multiple categories with the same name?
3. Should Category Description be optional?
4. Can users deactivate their categories?
5. Should Created At be generated automatically by the system?

## 11. Discovery Status

**Business Purpose:** Clarified.

**Entity Structure:** Decided — One unified `CATEGORY` entity.

**Category Types:** Decided — Income and Expense.

**Category Ownership:** Decided — User-Owned Categories.

**Category Usage Rules:** Clarified.

**Category Name Updates:** Decided.

**Audit Logging:** Decided — Category name updates are recorded in the centralized `AUDIT_LOG`.

**Attributes:** Proposed, pending final review.

**Remaining Business Rules:** Pending clarification.

----

# BR-03 — Requirement 4: Category Deactivation

**Source Requirement:**

"A user can deactivate categories that are no longer used."

## 1. Business Understanding

Users can deactivate categories that they no longer need or use.

The category must remain stored in the system to preserve its historical financial records and transaction associations.

## 2. Business Rules

1. Each category has a `Category Status` attribute.
2. A category can have one of two statuses:
   - `Active`
   - `Inactive`
3. Users can deactivate their own categories.
4. Inactive categories cannot be selected when recording new financial transactions.
5. Existing financial transactions remain linked to their original categories.
6. Deactivating a category must not affect historical financial transactions.
7. Deactivating a category must not affect account balances or historical financial calculations.
8. Categories associated with financial transaction history must not be physically deleted.
9. If category deletion is supported, it must use Soft Delete rather than Hard Delete, preserving historical records and their references.

## 3. Business Justification

Categories are used to organize financial transactions and support financial calculations and reports.

Physically deleting a category could damage historical transaction records and affect the accuracy of historical reports.

Therefore, category deactivation is preferred over physical deletion.

## 4. Entity Impact

No new entity is required.

The existing `CATEGORY` entity already includes:

- `Category Status`

## 5. Confirmed Business Decisions

- Category deactivation is supported.
- `Category Status` distinguishes between Active and Inactive.
- Inactive categories cannot be used for new transactions.
- Historical transactions retain their category references.
- Historical financial data must be preserved.
- Hard deletion is not allowed when historical financial transactions depend on the category.
- Soft Delete is used if category deletion is supported.

## 6. Pending Decision

Should category deactivation and any supported deletion operation also be recorded in the centralized `AUDIT_LOG`?

## 7. Discovery Status

**Category Deactivation:** Decided.

**Category Status:** Confirmed.

**Historical Data Preservation:** Decided.

**Deletion Policy:** Soft Delete where deletion is supported; no destructive physical deletion of categories associated with financial history.

**Audit Logging for Status Changes:** Pending confirmation.

----

# BR-03 — Requirement 5: Category Type Compatibility

**Source Requirement:**

"An income category cannot be used for an expense transaction, and vice versa."

## 1. Business Understanding

The system must ensure that each financial transaction uses a category compatible with its transaction type.

Since the system uses one unified `CATEGORY` entity for both Income and Expense categories, the `Category Type` attribute determines which transactions can use each category.

## 2. Business Rules

1. Each category must have exactly one type:
   - `Income`
   - `Expense`
2. When recording an Income transaction, the system displays Income categories only.
3. When recording an Expense transaction, the system displays Expense categories only.
4. An Income category cannot be assigned to an Expense transaction.
5. An Expense category cannot be assigned to an Income transaction.
6. The system must prevent assigning an incompatible category to a transaction.

## 3. Examples

| Category Name | Category Type |
|---|---|
| Salary | Income |
| Commission | Income |
| Gifts | Income |
| Food | Expense |
| Rent | Expense |
| Transportation | Expense |

### Income Transaction

The user can select:
- Salary
- Commission
- Gifts

Expense categories are not displayed.

### Expense Transaction

The user can select:
- Food
- Rent
- Transportation

Income categories are not displayed.

## 4. Entity Impact

No new entity or attribute is required.

The existing `CATEGORY` entity already includes:

- `Category Type`

## 5. Confirmed Business Decisions

- One unified `CATEGORY` entity handles both Income and Expense categories.
- `Category Type` distinguishes between Income and Expense.
- The system displays only categories compatible with the transaction type.
- Incompatible categories cannot be assigned to transactions.

## 6. Discovery Status

**Category Type:** Confirmed.

**Income and Expense Compatibility:** Clarified.

**Entity Impact:** No additional entity or attribute required.

**Business Rules:** Decided.

----

# BR-03 — Requirement 6: Category Ownership

**Original Requirement:**

"Categories belong to the user who created them."

## Analysis and Agreed Decisions

- Each category belongs to exactly one user.
- Users can create and manage their own categories.
- Categories are not shared between different users.
- A user can only access and manage categories they own.
- A user cannot access, modify, or use categories belonging to another user.

## Relationship to Previous Requirements

This requirement confirms a decision already established during the analysis of BR-03 Requirements 1 and 2.

It is also consistent with the logical data isolation rule established in BR-01.

## Impact on Entity Discovery

- No new entity is required.
- No new attribute is required.
- The existing `User ID` attribute in `CATEGORY` represents category ownership.

**Status:** Decided — Confirmation of a previously established rule.

----

# BR-04: Financial Transactions
## Income — Currency Determination

### Business Analysis Decision

The currency of an income transaction is determined by the currency assigned to its associated financial account.

### Agreed Rules

- Each income transaction is associated with a specific financial account.
- Each financial account has one assigned currency through the existing `Currency ID` attribute in `USER_FINANCIAL_ACCOUNT`.
- The income transaction amount is interpreted using the currency of its associated financial account.
- The user does not need to specify the currency separately for each income transaction.
- No additional `Currency ID` attribute is required in `INCOME_TRANSACTION` for Version 1.0.

### Example

| Financial Account | Account Currency | Income Amount |
|---|---|---:|
| My Bank | EGP | 15,000 |
| My Wallet | USD | 200 |

The currency of each income transaction is determined by its associated financial account.

### Status

**Decided — Currency is inherited conceptually from the associated financial account.**

----

# BR-04: Financial Transactions
## Income — Requirement 3: Transaction Date

**Original Requirement:**

"Specify the transaction date."

## Business Analysis

The system must allow the user to specify the actual date on which the income was received.

The income date represents the date of the financial event, not the date on which the user records it in the system.

## Identified Attributes

| Attribute | Purpose | Value Source |
|---|---|---|
| Income Date | Records the actual date the income was received | User-defined |
| Created At | Records the date and time when the income record was created in the system | System-generated |

## Agreed Rules

- The user can record income received on a previous date.
- `Income Date` represents when the income actually occurred.
- `Created At` represents when the transaction record was created in the system.
- These two dates may differ.
- `Created At` is automatically generated by the system.

## Example

A user receives income on December 21, 2026, but records it in the system on December 22, 2026.

| Attribute | Value |
|---|---|
| Income Date | 2026-12-21 |
| Created At | 2026-12-22, with the actual recording time |

## Status

**Decided — Income Date and Created At are separate attributes with distinct purposes.**

----

# BR-04: Financial Transactions
## Income — Requirement 4: Income Source or Category

**Original Requirement:**

"Specify the income source or category."

## 1. Business Analysis

An income transaction must identify both the source of the received money and its category.

Income Source and Income Category represent two different business concepts and must not be treated as the same attribute.

The associated financial account is also a separate concept.

## 2. Identified Concepts

| Concept | Attribute / Reference | Purpose | Example |
|---|---|---|---|
| Financial Account | Account ID | Identifies where the received money is kept | My Bank, My Wallet |
| Income Source | Income Source | Identifies where the money came from | Company X, Ahmed, Freelance Work |
| Income Category | Category ID | Classifies the income | Salary, Gifts, Commission |

## 3. Agreed Rules

- Every income transaction is associated with a financial account.
- The financial account identifies where the money is received and kept.
- Income Source identifies where the money came from.
- Category ID references the existing `CATEGORY` entity.
- The assigned category must have the `Income` category type.
- Income Source and Income Category are separate concepts.
- The financial account must not be treated as the income source.

## 4. Impact on INCOME_TRANSACTION

The following attributes are identified:

| Attribute | Purpose |
|---|---|
| Income ID | Unique identifier |
| User ID | Identifies the transaction owner |
| Account ID | References the receiving financial account |
| Category ID | References the income category |
| Income Source | Identifies where the money came from |
| Amount | Represents the received amount |
| Income Date | Records when the income occurred |
| Created At | Records when the transaction was created in the system |

## 5. Pending Clarification

The storage method for `Income Source` has not yet been finalized.

It may be stored as user-entered text or managed through a separate structure. This decision requires further analysis.

## Status

**Partially Decided — The distinction between Financial Account, Income Source, and Income Category is established. The storage method for Income Source remains pending.**

----

# BR-04: Financial Transactions
## Income — Requirement 5: Receiving Financial Account

**Original Requirement:**

"Specify the account receiving the money."

## Business Analysis

Each income transaction must be associated with the financial account that receives the money.

The receiving financial account is identified through the existing `Account ID` attribute in `USER_FINANCIAL_ACCOUNT`.

## Agreed Rules

- Every income transaction must reference a receiving financial account.
- The receiving account must belong to the same user who owns the income transaction.
- The account determines the currency of the income amount.
- The income amount will be added to the receiving account's current balance.
- The account reference identifies where the money is kept, not where it originated.

## Impact on Entity Discovery

- `Account ID` already exists as a potential attribute in `INCOME_TRANSACTION`.
- No new entity is required.
- No new attribute is required.
- The relationship is between `INCOME_TRANSACTION` and `USER_FINANCIAL_ACCOUNT`.

## Status

**Decided — Confirmed from the previous financial account and currency analysis.**

----

# BR-04: Financial Transactions
## Income — Requirement 6: Optional Description

**Original Requirement:**

"Add an optional description."

## Business Analysis

The system allows users to add an optional description to an income transaction.

The description provides additional details about a specific income transaction.

Examples:
- March Salary
- Birthday Gift from Ahmed
- Freelance Project Payment

## Identified Attribute

| Attribute | Purpose | Requirement |
|---|---|---|
| Income Description | Provides additional details about the income transaction | Optional |

## Agreed Rules

- The user may enter a description when recording income.
- The description is not mandatory.
- The description belongs to the individual income transaction.
- The description is different from Income Source and Income Category.

## Impact on Entity Discovery

Add the following attribute to `INCOME_TRANSACTION`:

`Income Description` — Optional.

No new entity is required.

## Status

**Decided — Income Description is an optional attribute.**

----

# Financial Transaction – Requirement 1: Positive Transaction Amount

## Business Requirement
Transaction amounts must be greater than zero.

## Business Analysis

Every financial transaction must have a positive amount. The amount must be greater than zero and cannot be equal to zero or a negative value.

This rule applies to both Income and Expense transactions.

### Attribute
- **Amount:** Represents the monetary value of the financial transaction.

### Business Rules
- The transaction amount must be greater than zero.
- Zero and negative amounts are not allowed.
- The system must validate the amount when creating or modifying a transaction.
- The transaction amount is interpreted using the currency of the associated financial account.
- The transaction type determines whether the amount increases or decreases the account balance.

## Decision
The `Amount` attribute already exists in the `FINANCIAL_TRANSACTION` entity.

This requirement introduces a validation rule and does not require a new entity or attribute.

**Validation Constraint:** `Amount > 0`

----

# Financial Transaction – Requirement 2: Transaction Ownership

## Business Requirement
Every transaction belongs to one user.

## Business Analysis

Each financial transaction must be associated with exactly one user who owns the transaction.

This requirement ensures that financial transactions are linked to their respective users and that transaction ownership is maintained consistently.

### Existing Attribute
- **User ID:** Identifies the user who owns the financial transaction.

## Decision
Transaction ownership has already been identified through the existing `User ID` attribute in the preliminary `FINANCIAL_TRANSACTION` entity.

The relationship between `USER_ACCOUNT` and `FINANCIAL_TRANSACTION`, along with the required database constraints, will be defined during the Database Design phase.

This requirement does not introduce a new entity or attribute.

**Status:** Covered by the existing ownership concept. Relationship and constraint implementation deferred to Database Design.

----

# Financial Transaction – Requirements 3 & 4: Mandatory Transaction Date and Type

## Requirement 3: Every transaction must have a date

### Business Analysis
Every financial transaction must have a defined transaction date representing the actual date on which the financial event occurred.

The `Transaction Date` attribute has already been identified and analyzed.

- Transaction Date is mandatory.
- It represents the actual date of the income or expense.
- It may differ from `Created At`, which represents the date and time when the transaction record was created.

### Decision
This requirement is already covered by the existing `Transaction Date` attribute and previously established business rules.

No new entity or attribute is required.

---

## Requirement 4: Every transaction must have a defined type

### Business Analysis
Every financial transaction must have a defined type to identify its financial nature and determine its effect on the associated account balance.

The existing `Transaction Type` attribute distinguishes between:

- `INCOME`
- `EXPENSE`

The transaction type determines whether the transaction increases or decreases the associated account balance.

### Decision
This requirement is already covered by the existing `Transaction Type` attribute and the previously established Unified Transaction Entity decision.

No new entity or attribute is required.

---

## Overall Decision
Both requirements are covered by existing attributes and previously established business rules within the `FINANCIAL_TRANSACTION` entity.

No additional entities or attributes are introduced.

----

# Financial Transaction – Requirement 5: Category Type Compatibility

## Business Requirement
A transaction cannot use a category incompatible with its type.

## Business Analysis

Every financial transaction must use a category whose type matches the transaction type.

The system must validate the compatibility between `Transaction Type` and `Category Type` before creating or modifying a transaction.

### Existing Attributes
- **Transaction Type:** Identifies whether the transaction is an Income or Expense.
- **Category ID:** Identifies the category assigned to the transaction.
- **Category Type:** Defines whether the category is intended for Income or Expense transactions.

### Business Rules
- Income transactions must use Income categories.
- Expense transactions must use Expense categories.
- A transaction cannot be assigned a category with an incompatible type.
- The system must reject any transaction that violates this compatibility rule.
- Inactive categories cannot be assigned to new transactions.

## Decision
This requirement is already covered by the existing `Transaction Type` attribute in `FINANCIAL_TRANSACTION`, the `Category Type` attribute in `CATEGORY`, and the previously established category compatibility business rule.

No new entity or attribute is required.

**Validation Rule:** `Transaction Type` must match `Category Type`.

----

# Financial Transaction – Requirement 6: Account Balance Impact

## Business Requirement
Every transaction affects the balance of its associated account.

## Business Analysis

Every financial transaction must affect the current balance of the financial account associated with that transaction.

The direction of the balance adjustment depends on the transaction type:

- **Income:** Increases the associated account's current balance.
- **Expense:** Decreases the associated account's current balance.

### Existing Attributes
- **Account ID:** Identifies the financial account associated with the transaction.
- **Transaction Type:** Determines whether the transaction increases or decreases the account balance.
- **Amount:** Represents the monetary value used to adjust the account balance.
- **Current Balance:** Stores the current balance of the financial account.

### Business Rules
- Every transaction must affect the balance of its associated account.
- Income transactions increase the account balance by the transaction amount.
- Expense transactions decrease the account balance by the transaction amount.
- The system must update the account balance automatically when a transaction is recorded.
- The balance adjustment must be consistent with the transaction operation.

## Decision
This requirement is already covered by the existing attributes and previously established business rules in `FINANCIAL_TRANSACTION` and `USER_FINANCIAL_ACCOUNT`.

No new entity or attribute is required.

**Balance Impact Rule:**
- `INCOME`: Current Balance + Amount
- `EXPENSE`: Current Balance - Amount

----

# Financial Transaction – Requirements 7 & 8: Transaction Modification and Deletion

## Requirement 7: Users can modify existing transactions

### Business Analysis

Users must be able to modify their existing financial transactions.

When a transaction is modified, the system must update the existing transaction record while maintaining its ownership and data consistency.

### Existing Attributes
- **Transaction ID:** Identifies the transaction to be modified.
- **User ID:** Identifies the owner of the transaction.
- **Audit Log:** Records changes made to the transaction.

### Business Rules
- Users can modify their own existing transactions.
- Users cannot modify transactions belonging to other users.
- The system must validate the modified transaction data against the applicable business rules.
- Every modification must be recorded in `AUDIT_LOG`.
- The audit record must capture the relevant old and new values, along with the action type and change timestamp.

### Decision
Transaction modification is supported as an operation on the existing `FINANCIAL_TRANSACTION` entity.

The existing `AUDIT_LOG` entity will be used to maintain a record of transaction modifications.

No new entity or attribute is required.

---

## Requirement 8: Users can delete existing transactions

### Business Analysis

Users must be able to delete their existing financial transactions.

When a transaction is deleted, the system must record the deletion operation in the audit log to preserve traceability.

### Existing Attributes
- **Transaction ID:** Identifies the transaction to be deleted.
- **User ID:** Identifies the owner of the transaction.
- **Audit Log:** Records deletion operations.

### Business Rules
- Users can delete their own existing transactions.
- Users cannot delete transactions belonging to other users.
- Every deletion must be recorded in `AUDIT_LOG`.
- The audit record must capture the relevant transaction information, action type, and deletion timestamp.
- The audit record must remain available after the original transaction is deleted.

### Decision
Transaction deletion is supported as an operation on the existing `FINANCIAL_TRANSACTION` entity.

The existing `AUDIT_LOG` entity will be used to maintain a record of transaction deletions.

No new entity or attribute is required.

---

## Overall Decision

Both modification and deletion are supported operations on the existing `FINANCIAL_TRANSACTION` entity.

The existing `AUDIT_LOG` entity provides traceability by recording these operations and their relevant details.

No additional entity or attribute is introduced by these requirements.

----

# Financial Transaction – Requirement 9: Balance Adjustment After Transaction Modification and Deletion

## Business Requirement
Transaction modifications and deletions must be reflected correctly in account balances.

## Business Analysis

Whenever an existing financial transaction is modified or deleted, the system must adjust the current balance of the associated financial account to reflect the correct financial state.

This requirement applies to both Income and Expense transactions.

### 1. Transaction Modification

When a user modifies an existing transaction, the system must:

- Reverse the financial impact of the original transaction.
- Apply the financial impact of the updated transaction.
- Update the associated account's current balance accordingly.

For example:

If an Income transaction is changed from 1,000 to 1,500, the system must reverse the original amount and apply the updated amount.

The resulting balance adjustment must reflect the difference correctly.

The same principle applies when modifying an Expense transaction.

If the associated account or transaction type changes, the system must reverse the original impact from the previous account and apply the updated impact to the new account as appropriate.

### 2. Transaction Deletion (Soft Delete)

When a user deletes an existing transaction, the system will use Soft Delete rather than permanently removing the transaction record.

The system must:

- Retain the original transaction record in the database.
- Mark the transaction as deleted using an appropriate status or deletion indicator.
- Reverse the financial impact of the deleted transaction from its associated account balance.
- Preserve the transaction's audit history.

A deleted transaction must not affect the account's current balance.

### 3. Database Trigger

A database trigger is proposed to handle the required balance adjustments when relevant transaction data or transaction status changes.

The trigger logic must:

- Detect modifications to relevant transaction attributes.
- Reverse the old financial impact before applying the new financial impact.
- Reverse the financial impact when a transaction is marked as deleted.
- Prevent the same financial impact from being reversed more than once.
- Handle changes to the associated account correctly.

### 4. Data Consistency

Transaction changes and their corresponding account balance adjustments must be performed consistently.

The transaction modification or deletion and the related balance adjustment must succeed or fail together to prevent inconsistent financial data.

### Existing Attributes and Entities

- **FINANCIAL_TRANSACTION:** Stores the transaction details and its current state.
- **USER_FINANCIAL_ACCOUNT:** Stores the current account balance.
- **AUDIT_LOG:** Records transaction modifications and deletion operations.

## Decision

This requirement does not introduce a new business entity.

The existing `FINANCIAL_TRANSACTION`, `USER_FINANCIAL_ACCOUNT`, and `AUDIT_LOG` entities will support this functionality.

Soft Delete will be used for transaction deletion.

Database triggers are proposed to automate the required balance adjustments. Their exact implementation and handling of different update scenarios will be defined during the Database Design phase.

**Core Rule:** The current account balance must always reflect the net financial impact of all active transactions associated with that account.

# BR-05 — Internal Transfers

## BR5-1: A transfer must have a source account.

### Requirement Analysis
Every internal transfer must identify the financial account from which the money will be deducted.

### Entity
`TRANSFER_TRANSACTION`

### Attribute
- `Source_Account_ID`

### Business Rules
- The source account must exist.
- The source account must belong to the user initiating the transfer.
- The source account must be Active.
- The transfer amount must be greater than zero.
- The source account balance must be sufficient to complete the transfer.

### BA Decision
`Source_Account_ID` is a mandatory foreign key referencing `USER_FINANCIAL_ACCOUNT`.

---

## BR5-2: A transfer must have a destination account.

### Requirement Analysis
Every internal transfer must identify the financial account that will receive the transferred money.

### Entity
`TRANSFER_TRANSACTION`

### Attribute
- `Destination_Account_ID`

### Business Rules
- The destination account must exist.
- The destination account must belong to the same user who owns the source account.
- The destination account must be Active.
- The source and destination accounts must be different.
- Both accounts must use the same currency in V1.0.

### BA Decision
`Destination_Account_ID` is a mandatory foreign key referencing `USER_FINANCIAL_ACCOUNT`.

---

## BR5-3: Internal transfers must use the same currency.

### Requirement Analysis
An internal transfer between two financial accounts is permitted only when both accounts use the same currency.

### Entity
`TRANSFER_TRANSACTION`

### Existing Attributes Used
- `Source_Account_ID`
- `Destination_Account_ID`
- `Amount`

### Business Rules
- The source and destination accounts must have the same currency.
- Cross-currency transfers are not supported in V1.0.
- The system must reject a transfer if the two accounts have different currencies.
- No automatic currency conversion is performed.

### BA Decision
No `Currency_ID` attribute is required in `TRANSFER_TRANSACTION` because the currency is determined by the associated financial accounts.

The same-currency rule must be validated before completing the transfer.

### Future Scope
Cross-currency transfers may be considered in a future version. This would require additional business rules for exchange rates, conversion calculations, and potentially conversion fees.

---

## Transfer Classification Decision

### Internal Transfer
A transfer between two financial accounts owned by the same user is recorded in `TRANSFER_TRANSACTION`.

It is not classified as Income or Expense because the money remains within the user's own financial accounts.

### External Transfer
A payment or transfer to another person, such as sending money to a cousin, is recorded as an `EXPENSE` in `FINANCIAL_TRANSACTION`.

- `Transaction_Type`: EXPENSE
- `Category`: A suitable Expense category, such as Gifts or Family Support.
- `Transaction_Description`: May identify the recipient or explain the payment.

External payments do not require a separate transfer entity.

---

## Transfer Balance Rules

When an internal transfer is completed:

1. The transfer amount is deducted from the source account.
2. The same amount is added to the destination account.
3. Both balance updates must be completed consistently as one operation.
4. The transfer must not be counted as Income or Expense in financial reports.

----

# BR-05 — Internal Transfers

## BR5-1: A transfer must have a source account.

### Requirement Analysis
Every internal transfer must identify the financial account from which the money will be deducted.

### Entity
`TRANSFER_TRANSACTION`

### Attribute
- `Source_Account_ID`

### Business Rules
- The source account must exist.
- The source account must belong to the user initiating the transfer.
- The source account must be Active.
- The transfer amount must be greater than zero.
- The source account balance must be sufficient to complete the transfer.

### BA Decision
`Source_Account_ID` is a mandatory foreign key referencing `USER_FINANCIAL_ACCOUNT`.

---

## BR5-2: A transfer must have a destination account.

### Requirement Analysis
Every internal transfer must identify the financial account that will receive the transferred money.

### Entity
`TRANSFER_TRANSACTION`

### Attribute
- `Destination_Account_ID`

### Business Rules
- The destination account must exist.
- The destination account must belong to the same user who owns the source account.
- The destination account must be Active.
- The source and destination accounts must be different.
- Both accounts must use the same currency in V1.0.

### BA Decision
`Destination_Account_ID` is a mandatory foreign key referencing `USER_FINANCIAL_ACCOUNT`.

---

## BR5-3: Internal transfers must use the same currency.

### Requirement Analysis
An internal transfer between two financial accounts is permitted only when both accounts use the same currency.

### Entity
`TRANSFER_TRANSACTION`

### Existing Attributes Used
- `Source_Account_ID`
- `Destination_Account_ID`
- `Amount`

### Business Rules
- The source and destination accounts must have the same currency.
- Cross-currency transfers are not supported in V1.0.
- The system must reject a transfer if the two accounts have different currencies.
- No automatic currency conversion is performed.

### BA Decision
No `Currency_ID` attribute is required in `TRANSFER_TRANSACTION` because the currency is determined by the associated financial accounts.

The same-currency rule must be validated before completing the transfer.

### Future Scope
Cross-currency transfers may be considered in a future version. This would require additional business rules for exchange rates, conversion calculations, and potentially conversion fees.

---

## Transfer Classification Decision

### Internal Transfer
A transfer between two financial accounts owned by the same user is recorded in `TRANSFER_TRANSACTION`.

It is not classified as Income or Expense because the money remains within the user's own financial accounts.

### External Transfer
A payment or transfer to another person, such as sending money to a cousin, is recorded as an `EXPENSE` in `FINANCIAL_TRANSACTION`.

- `Transaction_Type`: EXPENSE
- `Category`: A suitable Expense category, such as Gifts or Family Support.
- `Transaction_Description`: May identify the recipient or explain the payment.

External payments do not require a separate transfer entity.

---

## Transfer Balance Rules

When an internal transfer is completed:

1. The transfer amount is deducted from the source account.
2. The same amount is added to the destination account.
3. Both balance updates must be completed consistently as one operation.
4. The transfer must not be counted as Income or Expense in financial reports.

----

# BR-05 — Transfer Classification and Business Rules

## 1. Purpose

The system must distinguish between two different financial operations:

1. Personal Transfers: Moving money between financial accounts owned by the same user.
2. External Payments: Sending money from the user's account to another person or external party.

Although both operations involve money leaving an account, they have different business meanings and must be recorded differently.

---

## 2. Personal Transfer Transaction

### Definition

A Personal Transfer occurs when a user moves money from one of their own financial accounts to another financial account owned by the same user.

### Example

A user transfers 500 EGP from:

- Source Account: My Wallet
- Destination Account: My Bank

Both accounts belong to the same user.

### Entity

`TRANSFER_TRANSACTION`

### Required Attributes

- `Transfer_ID`
- `User_ID`
- `Source_Account_ID`
- `Destination_Account_ID`
- `Amount`
- `Transfer_Date`
- `Transfer_Description` (Optional)
- `Created_At`

### Business Rules

1. Every personal transfer must have a source account.
2. Every personal transfer must have a destination account.
3. Both accounts must belong to the same user.
4. The source and destination accounts must be different.
5. Both accounts must be Active.
6. The transfer amount must be greater than zero.
7. The source account must have sufficient balance.
8. Both accounts must use the same currency in V1.0.
9. The transferred amount must be deducted from the source account and added to the destination account.
10. A personal transfer must not be counted as Income or Expense.

### Currency Rule

Cross-currency personal transfers are not supported in V1.0.

The source and destination accounts must have the same currency.

The system must reject a transfer between accounts with different currencies. No automatic currency conversion is performed.

---

## 3. External Payment / Transfer

### Definition

An External Payment occurs when a user sends money from one of their financial accounts to another person or external party that is not represented by the user's own financial accounts in the system.

### Example

A user sends 500 EGP to their cousin.

- Source Account: My Wallet
- Recipient: My Cousin
- Amount: 500 EGP
- Category: Family Support
- Transaction Type: EXPENSE

### Entity

`FINANCIAL_TRANSACTION`

### Existing Attributes Used

- `Transaction_ID`
- `User_ID`
- `Account_ID`
- `Category_ID`
- `Transaction_Type`
- `Amount`
- `Transaction_Date`
- `Transaction_Description`
- `Created_At`

### Business Rules

1. The external payment must be recorded as an Expense.
2. The source account must belong to the user recording the payment.
3. The selected category must be an Expense category.
4. The amount must be greater than zero.
5. The amount must be deducted from the source account balance.
6. The recipient may be identified in the transaction description.
7. An external recipient does not need to have a financial account in the system.
8. No destination account is required for an external payment.

### BA Decision

External payments do not require a separate transfer entity.

They are recorded using the existing `FINANCIAL_TRANSACTION` entity with `Transaction_Type = EXPENSE`.

The existing `Transaction_Description` can identify the recipient and provide additional details.

---

## 4. Comparison Between Personal Transfers and External Payments

| Business Aspect | Personal Transfer | External Payment |
|---|---|---|
| Money leaves user's account | Yes | Yes |
| Money enters another user's own account | Yes | No |
| Recipient is represented by user's financial account | Yes | No |
| Database Entity | TRANSFER_TRANSACTION | FINANCIAL_TRANSACTION |
| Transaction Type | Transfer operation | EXPENSE |
| Source Account | Required | Required |
| Destination Account | Required | Not required |
| Expense Category | Not required | Required |
| Affects source balance | Yes, decreases | Yes, decreases |
| Affects destination balance | Yes, increases | No |
| Included in Expense Reports | No | Yes |

---

## 5. Important Classification Rule

The system must not treat every movement of money as an Expense.

The classification depends on where the money goes:

- If money moves between two financial accounts owned by the same user, it is a Personal Transfer.
- If money leaves the user's financial accounts and goes to an external person or party, it is an Expense.

This distinction prevents internal transfers from being incorrectly included in the user's expense reports.

---

## 6. Impact on Existing Database Entities

### Existing Entity: `FINANCIAL_TRANSACTION`

No new entity or mandatory attribute is required for external payments.

The existing attributes are sufficient to record an external payment as an Expense.

### New Entity: `TRANSFER_TRANSACTION`

A separate entity is required to record personal transfers between the user's own financial accounts.

It must store both the source and destination account references.

### Final BA Decision

The system will maintain two separate transaction-recording mechanisms:

1. `FINANCIAL_TRANSACTION`: Used for Income and Expense, including external payments.
2. `TRANSFER_TRANSACTION`: Used exclusively for personal transfers between financial accounts owned by the same user.

These two entities represent different business operations and must not be mixed.

----

# BR-05 — Requirement 3

## Requirement
Both accounts must belong to the same user.

### Requirement Analysis
A personal transfer must take place only between two financial accounts owned by the same user.

The source account and destination account must belong to the user who initiated the transfer.

### Entity
`TRANSFER_TRANSACTION`

### Existing Attributes
- `User_ID`
- `Source_Account_ID`
- `Destination_Account_ID`

No new entity or attribute is required.

### Business Rules
1. The source account must belong to the user initiating the transfer.
2. The destination account must belong to the same user.
3. Transfers between financial accounts owned by different users are not allowed.
4. The system must reject any transfer that violates this ownership rule.

### BA Decision
Both the source account and destination account must belong to the same user who owns the transfer.

This confirms the previously established user data ownership and isolation rules.

No additional entity or attribute is required.

----

# BR-05 — Requirement 4

## Requirement
A user cannot transfer money from an account to itself.

### Requirement Analysis
A personal transfer must involve two different financial accounts.

The source account and destination account cannot be the same account.

### Entity
`TRANSFER_TRANSACTION`

### Existing Attributes
- `Source_Account_ID`
- `Destination_Account_ID`

### Business Rules
1. The source account must be different from the destination account.
2. The system must reject a transfer if both account references identify the same financial account.
3. The source and destination accounts must use the same currency in V1.0.
4. The system must reject transfers between accounts with different currencies.
5. Currency conversion is not supported in V1.0.

### BA Decision
A personal transfer must always occur between two different financial accounts owned by the same user.

Both accounts must have the same currency.

Cross-currency transfers and currency conversion are outside the scope of V1.0.

No new entity or attribute is required. These conditions are validation rules applied to the existing account references and their associated currencies.

### Examples

| Source Account | Destination Account | Result |
|---|---|---|
| Wallet (EGP) | Bank (EGP) | Allowed |
| Wallet (EGP) | Savings (USD) | Rejected |
| Wallet (EGP) | Wallet (EGP) | Rejected |

----

# BR-05 — Requirement 5

## Requirement
Transfer amounts must be greater than zero.

### Requirement Analysis
Every personal transfer must have a positive amount greater than zero.

### Entity
`TRANSFER_TRANSACTION`

### Existing Attribute
- `Amount`

### Business Rule
The transfer amount must always be greater than zero.

### Database Constraint
`CHECK (Amount > 0)`

### BA Decision
This requirement confirms the previously established business rule for financial transaction amounts.

The same validation rule applies to personal transfers.

No new entity or attribute is required. A CHECK constraint will ensure that the transfer amount cannot be zero or negative.

----

# BR-05 — Requirement 6

## Requirement
Account balances must remain accurate after a transfer.

### Requirement Analysis
Every completed personal transfer must update the balances of both the source account and the destination account correctly.

The transferred amount must be deducted from the source account and added to the destination account.

### Existing Entities
- `TRANSFER_TRANSACTION`
- `USER_FINANCIAL_ACCOUNT`

### Existing Attributes
From `TRANSFER_TRANSACTION`:
- `Source_Account_ID`
- `Destination_Account_ID`
- `Amount`

From `USER_FINANCIAL_ACCOUNT`:
- `Current_Balance`

### Business Rules

1. The transfer amount must be deducted from the source account balance.
2. The same transfer amount must be added to the destination account balance.
3. Both balance updates must be completed successfully as one operation.
4. If either balance update fails, the entire transfer operation must be rolled back.
5. The system must prevent incomplete transfers that update only one account balance.

### BA Decision
The system must maintain accurate account balances after every completed personal transfer.

A transfer must decrease the source account balance and increase the destination account balance by exactly the same amount.

Both balance updates must be handled atomically to maintain financial data consistency.

No new entity or attribute is required.

This requirement uses the existing `Current_Balance` attribute in `USER_FINANCIAL_ACCOUNT` and the existing transfer attributes.

### Example

A user transfers 200 EGP from Wallet to Bank.

| Account | Balance Before | Transfer Effect | Balance After |
|---|---:|---:|---:|
| Wallet | 1,000 EGP | -200 EGP | 800 EGP |
| Bank | 500 EGP | +200 EGP | 700 EGP |

The total balance remains 1,500 EGP.

----

# BR-05 — Requirement 7

## Requirement
Transfers must not be counted as income or expenses in financial reports.

### Requirement Analysis
Personal transfers between financial accounts owned by the same user represent internal movements of money.

They do not represent newly earned income or money spent externally.

Therefore, personal transfers must be excluded from Income and Expense calculations in financial reports.

### Existing Entities
- `TRANSFER_TRANSACTION`
- `FINANCIAL_TRANSACTION`

### Existing Attributes
No additional attributes are required.

### Business Rules

1. Personal transfers must not be classified as Income.
2. Personal transfers must not be classified as Expenses.
3. Personal transfers must not be included in total income calculations.
4. Personal transfers must not be included in total expense calculations.
5. External payments remain recorded as Expenses in `FINANCIAL_TRANSACTION`.

### BA Decision
This requirement confirms the previously established distinction between personal transfers and external payments.

- `TRANSFER_TRANSACTION` records internal transfers between the user's own financial accounts.
- `FINANCIAL_TRANSACTION` records Income and Expense transactions, including external payments.

Personal transfers must be excluded from Income and Expense financial reports.

No new entity or attribute is required.

----

# BR-06: Monthly Spending Budgets

## Requirement 1: Create a budget for a specific month

**Business Analysis:**

The system must allow users to create a monthly budget for a specific Expense Category and calendar month.

**Entity:** `MONTHLY_BUDGET`

**Attributes:**
- `Budget_ID`
- `User_ID`
- `Category_ID`
- `Budget_Amount`
- `Budget_Month`
- `Created_At`

**Business Rules:**
- A user can create multiple budgets for different Expense Categories within the same month.
- A user can have only one budget for the same Expense Category in the same month.
- The same Expense Category can have separate budgets across different months.
- If a user wants to change a budget within the same month, the existing budget record must be updated instead of creating a duplicate.

**Database Constraints:**

`UNIQUE (User_ID, Category_ID, Budget_Month)`

`Budget_Month` will use the PostgreSQL `DATE` data type, storing the first day of the selected month (e.g., `2027-01-01` represents January 2027).

`CHECK (EXTRACT(DAY FROM Budget_Month) = 1)`

---

## Requirement 2: Specify the budget amount

**Business Analysis:**

The system must allow users to specify the planned spending limit for each monthly budget.

**Existing Attribute:** `Budget_Amount`

**Business Rules:**
- `Budget_Amount` is mandatory.
- The budget amount must be greater than zero.
- The amount represents the planned spending limit, not the actual expenses.

**Database Constraints:**

`Budget_Amount NOT NULL`

`CHECK (Budget_Amount > 0)`

Actual spending will be determined using existing records in `FINANCIAL_TRANSACTION`.

---

## Requirement 3: Associate the budget with an expense category

**Business Analysis:**

Each monthly budget must be associated with one Expense Category.

**Existing Attribute:** `Category_ID`

**Relationship:**
- `MONTHLY_BUDGET.Category_ID` references `CATEGORY.Category_ID`.

**Business Rules:**
- A budget can only be associated with a category whose `Category_Type` is `EXPENSE`.
- Income Categories cannot be used for budgets.
- The category must belong to the same user who owns the budget.
- Inactive categories cannot be selected when creating a new budget.
- Existing budgets retain their category reference if that category is later deactivated.

No new entity or attribute is required.

---

## Requirement 4: Monitor total expenses against the budget

**Business Analysis:**

The system must calculate the total expenses associated with a specific monthly budget.

**Calculation Source:** `FINANCIAL_TRANSACTION`

The system calculates actual expenses by retrieving transactions that match:

- The same `User_ID` as the budget owner.
- The same `Category_ID` as the budget.
- `Transaction_Type = EXPENSE`.
- `Transaction_Date` falls within the budget month.
- Transactions that have not been deleted or otherwise excluded from financial calculations.

**Business Rules:**
- Total expenses must be calculated dynamically from existing financial transactions.
- `Created_At` must not be used to determine the budget month; `Transaction_Date` must be used.
- Creating, modifying, or deleting an expense transaction must be reflected in the calculated total.
- Expenses in different currencies must not be added together without a defined currency conversion approach.

No `Total_Expense` attribute or additional entity is required.

---

## Requirement 5: View the remaining budget amount

**Business Analysis:**

The system must allow users to view how much of their monthly budget remains available for spending.

**Calculation:**

`Remaining_Budget = Budget_Amount - Total_Expenses`

Where:
- `Budget_Amount` is the planned spending limit.
- `Total_Expenses` is calculated dynamically from eligible Expense transactions associated with the budget.

**Business Rules:**
- The remaining amount must be calculated dynamically whenever requested.
- If actual expenses exceed the budget, the remaining amount can be negative.
- Changes to eligible expense transactions must be reflected in the remaining amount.
- `Total_Expense` and `Remaining_Budget` will not be stored as physical attributes in `MONTHLY_BUDGET` for V1.0.

No new entity or attribute is required.

---

## Requirement 6: Identify whether the budget has been exceeded

**Business Analysis:**

The system must determine whether the actual expenses associated with a monthly budget have exceeded the specified budget amount.

**Calculation:**

`Total_Expenses > Budget_Amount`

**Budget Status Rules:**
- If `Total_Expenses` is less than `Budget_Amount`, the budget has not been exceeded.
- If `Total_Expenses` equals `Budget_Amount`, the budget limit has been reached but not exceeded.
- If `Total_Expenses` is greater than `Budget_Amount`, the budget has been exceeded.

**Business Rules:**
- The system must determine the budget status dynamically using the calculated `Total_Expenses`.
- The status must reflect changes whenever eligible expense transactions are created, modified, or deleted.
- The system may display the budget status to the user as part of the budget information.
- No separate status attribute is required in `MONTHLY_BUDGET` for V1.0.

**Notifications and Alerts:**

Automatic notifications or alerts when the budget approaches or exceeds its limit are outside the scope of this requirement and are not included in V1.0.

No new entity or attribute is required.

---

## Requirement 7: Modify an existing budget

**Business Analysis:**

The system must allow users to modify an existing monthly budget.

**Existing Entity:** `MONTHLY_BUDGET`

**Modifiable Attributes:**
- `Budget_Amount`
- `Category_ID`
- `Budget_Month`

**Business Rules:**
- A user can only modify budgets that belong to them.
- The updated `Budget_Amount` must be greater than zero.
- If `Category_ID` is modified, the new category must be an active Expense Category belonging to the same user.
- If `Budget_Month` is modified, it must represent a valid calendar month using the first day of that month.
- The system must enforce the existing uniqueness constraint after modification:
  `UNIQUE (User_ID, Category_ID, Budget_Month)`.
- The modification must update the existing budget record rather than create a new one.
- Modifying a budget must not modify, delete, or otherwise change any associated financial transactions.
- The remaining budget and exceeded-budget status must be recalculated using the updated budget information and existing eligible expense transactions.

**Database Considerations:**
- The existing `Budget_ID` remains unchanged.
- The existing `Created_At` remains unchanged.
- No new entity or attribute is required.

---

## Current Entity: MONTHLY_BUDGET

| Attribute | Description |
|---|---|
| `Budget_ID` | Unique identifier for each budget |
| `User_ID` | Owner of the budget |
| `Category_ID` | Associated Expense Category |
| `Budget_Amount` | Planned spending limit |
| `Budget_Month` | Calendar month and year of the budget |
| `Created_At` | System-generated budget creation timestamp |

**Important Open Design Decision: Currency Handling**

Because financial accounts can have different currencies, the system must define how monthly budgets handle expenses recorded in different currencies before the budget calculation design can be finalized. Amounts in different currencies must not be summed directly.

----

# BR-07: Financial Reports

## Requirement 2: Total expenses during a specified period

**Business Analysis:**

The system must allow users to view the total expenses incurred during a user-specified period.

**Calculation Source:** `FINANCIAL_TRANSACTION`

The system calculates total expenses by retrieving eligible transactions that match:

- The same `User_ID` as the requesting user.
- `Transaction_Type = EXPENSE`.
- `Transaction_Date` falls within the specified date range.
- Transactions that have not been deleted or otherwise excluded from financial calculations.

**Calculation:**

`Total_Expenses = SUM(Amount)`

For all eligible expense transactions within the selected period.

**Business Rules:**
- The user must be able to specify the start date and end date of the reporting period.
- The start date must not be later than the end date.
- The calculation must use `Transaction_Date`, representing the actual date of the expense transaction.
- `Created_At` must not be used to determine whether a transaction belongs to the selected reporting period.
- Expense transactions recorded later in the system must still be included if their `Transaction_Date` falls within the selected period.
- Only expense transactions belonging to the requesting user may be included.
- Deleted or otherwise excluded transactions must not contribute to the total.
- The result must be calculated dynamically from existing financial transaction records.

**Example:**

If the user selects January 1 through January 31, the system must calculate the sum of all eligible expense transactions whose `Transaction_Date` falls within that period, regardless of when those transactions were entered into the system.

**Currency Consideration:**

Since financial accounts may use different currencies, expense amounts in different currencies must not be added together directly.

The system must define how expense reports handle multiple currencies before displaying a single combined total.

**Database Considerations:**
- The existing `FINANCIAL_TRANSACTION` entity provides all required transaction data.
- `Transaction_Date`, `Transaction_Type`, `Amount`, and `User_ID` are existing attributes.
- No new entity or attribute is required.

----

## Requirement 3: Net Financial Flow (Income - Expenses)

**Business Analysis:**

The system must allow users to view their net financial flow during a user-specified period by calculating the difference between total income and total expenses.

**Calculation Source:** `FINANCIAL_TRANSACTION`

**Calculation:**

`Net_Financial_Flow = Total_Income - Total_Expenses`

Where:
- `Total_Income` is the sum of eligible income transactions within the selected period.
- `Total_Expenses` is the sum of eligible expense transactions within the selected period.

**Business Rules:**
- The user must be able to specify the start date and end date of the reporting period.
- The start date must not be later than the end date.
- The calculation must use `Transaction_Date`.
- Only transactions belonging to the requesting user may be included.
- Deleted or otherwise excluded transactions must not contribute to the calculation.
- The result must be calculated dynamically using existing financial transaction records.
- A positive result indicates that income exceeds expenses.
- A negative result indicates that expenses exceed income.
- A zero result indicates that income and expenses are equal.
- Transactions recorded in different currencies must not be combined without a defined currency conversion approach.

**Database Considerations:**
- The existing `FINANCIAL_TRANSACTION` entity provides all required data.
- No new entity or attribute is required.

----

## Requirement 4: Total expenses grouped by category

**Business Analysis:**

The system must allow users to view total expenses grouped by Expense Category within a user-specified period.

**Calculation Source:** `FINANCIAL_TRANSACTION`

**Business Rules:**
- The user must be able to specify the start date and end date of the reporting period.
- Only transactions belonging to the requesting user may be included.
- Only eligible transactions with `Transaction_Type = EXPENSE` must be included.
- Transactions must be grouped according to `Category_ID`.
- The calculation must use `Transaction_Date`.
- Deleted or otherwise excluded transactions must not contribute to the calculation.
- Each category's total must be calculated dynamically.
- Expenses in different currencies must not be summed together without a defined currency conversion approach.

**Database Considerations:**
- Existing attributes `Category_ID`, `Amount`, `Transaction_Type`, `Transaction_Date`, and `User_ID` provide all required data.
- No new entity or attribute is required.

---

## Requirement 5: Total income grouped by category

**Business Analysis:**

The system must allow users to view total income grouped by Income Category within a user-specified period.

**Calculation Source:** `FINANCIAL_TRANSACTION`

**Business Rules:**
- The user must be able to specify the start date and end date of the reporting period.
- Only transactions belonging to the requesting user may be included.
- Only eligible transactions with `Transaction_Type = INCOME` must be included.
- Transactions must be grouped according to `Category_ID`.
- The calculation must use `Transaction_Date`.
- Deleted or otherwise excluded transactions must not contribute to the calculation.
- Each category's total must be calculated dynamically.
- Income in different currencies must not be summed together without a defined currency conversion approach.

**Database Considerations:**
- Existing attributes `Category_ID`, `Amount`, `Transaction_Type`, `Transaction_Date`, and `User_ID` provide all required data.
- No new entity or attribute is required.

---

## Requirement 6: Current balance of each account

**Business Analysis:**

The system must allow users to view the current balance of each financial account they own.

**Data Source:** `USER_FINANCIAL_ACCOUNT`

**Business Rules:**
- The system must retrieve each account's current balance using the existing `Current_Balance` attribute.
- Only accounts belonging to the requesting user may be displayed.
- Each account's balance must be displayed separately.
- Account balances must be displayed in their respective account currencies.
- Balances of accounts with different currencies must not be combined into a single total.
- Inactive accounts must retain their balances and financial history.
- The system must not recalculate the current balance every time it is displayed, since the balance is maintained and updated when financial transactions occur.

**Database Considerations:**
- The existing `USER_FINANCIAL_ACCOUNT` entity and `Current_Balance` attribute provide the required data.
- No new entity or attribute is required.

---

## Requirement 7: Comparison between actual expenses and monthly budgets

**Business Analysis:**

The system must allow users to compare actual expenses against their monthly budget limits for the corresponding Expense Categories.

**Calculation Sources:**
- `MONTHLY_BUDGET`
- `FINANCIAL_TRANSACTION`

**Business Rules:**
- The comparison must be performed for the corresponding budget month and Expense Category.
- Actual expenses must be calculated dynamically from eligible expense transactions.
- The calculation must use `Transaction_Date`.
- Only transactions belonging to the budget owner and matching the budget's Expense Category may be included.
- Deleted or otherwise excluded transactions must not contribute to actual expenses.
- The system must display the budget amount and actual expenses for comparison.
- The system must determine whether actual expenses are below, equal to, or above the budget limit.
- The remaining budget must be calculated as:

`Remaining_Budget = Budget_Amount - Total_Expenses`

- Expenses in different currencies must not be summed together without a defined currency conversion approach.

**Database Considerations:**
- Existing entities `MONTHLY_BUDGET` and `FINANCIAL_TRANSACTION` provide all required data.
- No new entity or attribute is required.

----


# Business Rules Documentation

## BR-08: Transaction Amount Validation

**Business Rule:** Transaction amounts cannot be zero or negative.

**Description:**
The system shall ensure that the amount entered for any income, expense, or transfer transaction is greater than zero.

**Business Logic:**
- The transaction amount must be a positive numeric value.
- Transactions with an amount equal to zero or less than zero shall be rejected.
- The validation shall be applied during transaction creation and modification.

**Database Constraint:**
- `CHECK (Amount > 0)`

---

## BR-09: Financial Account Ownership Validation

**Business Rule:** Users cannot use financial accounts belonging to other users.

**Description:**
The system shall ensure that users can only create or modify financial transactions using financial accounts that belong to their own user account.

**Business Logic:**
- Each financial account shall belong to a specific user.
- The system shall validate account ownership before creating or modifying a transaction.
- Transactions referencing accounts owned by other users shall be rejected.
- The same ownership validation shall apply to both source and destination accounts in transfers.

---

## BR-10: Transaction Category Compatibility

**Business Rule:** Transactions cannot use categories incompatible with their transaction type.

**Description:**
The system shall ensure that each financial transaction uses a category whose type matches the transaction type.

**Business Logic:**
- Income transactions shall use categories classified as `INCOME`.
- Expense transactions shall use categories classified as `EXPENSE`.
- The system shall reject transactions that use incompatible categories.
- Inactive categories shall not be available for new transactions.
- Historical transactions shall retain their previously assigned categories.

---

## BR-11: Transfers Classification

**Business Rule:** Transfers are not considered income or expenses.

**Description:**
The system shall treat transfers between a user's own financial accounts as internal financial movements rather than income or expense transactions.

**Business Logic:**
- Transfers shall be recorded separately from income and expense transactions.
- A transfer shall decrease the source account balance and increase the destination account balance by the same amount.
- Transfers shall not be classified as income or expenses.
- Transfers shall not affect income or expense totals.

---

## BR-12: Account Balance Accuracy

**Business Rule:** Account balances must remain accurate after financial operations.

**Description:**
The system shall maintain accurate financial account balances after creating, modifying, or deleting financial transactions and transfers.

**Business Logic:**
- Income transactions shall increase the associated account balance.
- Expense transactions shall decrease the associated account balance.
- Transfers shall decrease the source account balance and increase the destination account balance.
- Financial operations and their corresponding balance updates shall be performed atomically.
- If any required operation fails, the system shall roll back the entire operation to prevent inconsistent balances.

---

## BR-13: Financial History Retention After Account Deactivation

**Business Rule:** Deactivating an account must not remove its financial history.

**Description:**
The system shall preserve all financial transactions and historical records associated with a financial account when the account is deactivated.

**Business Logic:**
- Deactivation shall change the account status without physically deleting the account record.
- Inactive accounts shall not be available for new financial transactions.
- Existing transactions and transfers associated with the account shall remain stored and accessible.
- Deactivation shall not modify historical transaction amounts or dates.

---

## BR-14: Historical Transaction Preservation After Category Deactivation

**Business Rule:** Deactivating a category must not affect historical transactions.

**Description:**
The system shall preserve historical financial transactions associated with a category when that category is deactivated.

**Business Logic:**
- Deactivation shall change the category status without physically deleting the category record.
- Inactive categories shall not be available for new transactions.
- Existing transactions shall retain their assigned category.
- Category deactivation shall not modify historical transaction records or financial balances.

---

## BR-15: Balance Consistency After Transaction Modification or Deletion

**Business Rule:** Modifying or deleting a transaction must not cause balance inconsistencies.

**Description:**
The system shall ensure that account balances remain accurate when an existing income or expense transaction is modified or deleted.

**Business Logic:**
- When a transaction is modified, the system shall reverse its previous financial effect before applying the updated effect.
- When a transaction is deleted, the system shall reverse its original financial effect on the associated account balance.
- Transaction changes and corresponding balance adjustments shall be performed atomically.
- If any operation fails, the system shall roll back the changes to maintain data consistency.
- Deleted transactions shall no longer contribute to financial calculations and reports.

---

## BR-16: Transfer Exclusion From Financial Reports

**Business Rule:** Transfers must not be included in income and expense reports.

**Description:**
The system shall exclude internal account transfers from all income and expense report calculations.

**Business Logic:**
- Income reports shall calculate totals using eligible income transactions only.
- Expense reports shall calculate totals using eligible expense transactions only.
- Transfer records shall not contribute to income totals, expense totals, or net financial flow calculations.
- Transfers shall remain available for account history and transfer-related views.

----

# 7. Requirements Clarification Policy

**Purpose:**

This policy ensures that all business requirements are clearly understood and all necessary business decisions are confirmed before finalizing the database design.

**Policy Description:**

Some business scenarios may require additional clarification to determine the expected system behavior. These decisions must be explicitly defined and approved before translating them into database constraints, triggers, or other technical implementations.

**Examples of Business Decisions:**

1. **Negative Account Balances:** Determine whether financial accounts are allowed to have negative balances.

2. **Cross-Currency Transfers:** Determine whether transfers between financial accounts with different currencies are permitted.

3. **Deactivated Category Usage:** Determine whether inactive categories can be used when recording new financial transactions.

4. **Previous-Month Transaction Modification:** Determine whether users are allowed to modify financial transactions belonging to previous months.

5. **Concurrent Financial Operations:** Define how the system should handle simultaneous financial operations targeting the same financial account to prevent balance inconsistencies.

**Clarification Requirements:**

- All unclear or incomplete business requirements must be identified.
- The expected system behavior must be clarified before implementation.
- Business decisions must be documented and confirmed.
- Database constraints, triggers, and other technical solutions shall be designed according to the confirmed business rules.
- No technical behavior shall be assumed when its underlying business requirement remains unresolved.

**Expected Outcome:**

All business requirements and related decisions shall be clearly defined before finalizing the database design, ensuring that the technical implementation accurately reflects the intended business behavior.

----

![Entity_And_Attribute_Discovery](/Images/Entity_And_Attribute_Discovery.svg)
