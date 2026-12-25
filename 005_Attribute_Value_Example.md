# Personal Expense Tracker
## Attributes, Value Types, and Examples

# 1. USER_ACCOUNT

### 1. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 2. Full_Name
- **Value Type:** Text / String
- **Example:** `Ahmed Mohamed`

### 3. Email_Address
- **Value Type:** Text / String
- **Example:** `ahmed@gmail.com`

### 4. Password
- **Value Type:** Text / String (Hashed Password)
- **Example:** `$2b$12$K8f...xP91`

### 5. Email_Verified
- **Value Type:** Boolean
- **Example:** `TRUE`

### 6. Created_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 18:30:00`

---

# 2. USER_FINANCIAL_ACCOUNT

### 1. Account_ID
- **Value Type:** Integer / ID
- **Example:** `2001`

### 2. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 3. Account_Name
- **Value Type:** Text / String
- **Example:** `My Main Wallet`

### 4. Account_Type
- **Value Type:** Text / String
- **Example:** `Wallet`

### 5. Currency_ID
- **Value Type:** Integer / ID
- **Example:** `1`

### 6. Current_Balance
- **Value Type:** Decimal / Numeric
- **Example:** `15000.50`

### 7. Account_Status
- **Value Type:** Text / String
- **Example:** `ACTIVE`

### 8. Account_Description
- **Value Type:** Text / String
- **Example:** `My personal daily spending account`

### 9. Created_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 18:30:00`

---

# 3. CURRENCY

### 1. Currency_ID
- **Value Type:** Integer / ID
- **Example:** `1`

### 2. Currency_Code
- **Value Type:** Text / String
- **Example:** `EGP`

### 3. Currency_Name
- **Value Type:** Text / String
- **Example:** `Egyptian Pound`

---

# 4. AUDIT_LOG

### 1. Audit_ID
- **Value Type:** Integer / ID
- **Example:** `5001`

### 2. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 3. Entity_Name
- **Value Type:** Text / String
- **Example:** `CATEGORY`

### 4. Record_ID
- **Value Type:** Integer / ID
- **Example:** `3001`

### 5. Action_Type
- **Value Type:** Text / String
- **Example:** `UPDATE`

### 6. Old_Values
- **Value Type:** JSON / Structured Text
- **Example:** `{"Category_Name":"Food"}`

### 7. New_Values
- **Value Type:** JSON / Structured Text
- **Example:** `{"Category_Name":"Groceries"}`

### 8. Changed_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 19:00:00`

---

# 5. CATEGORY

### 1. Category_ID
- **Value Type:** Integer / ID
- **Example:** `3001`

### 2. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 3. Category_Name
- **Value Type:** Text / String
- **Example:** `Food`

### 4. Category_Type
- **Value Type:** Text / String
- **Example:** `EXPENSE`

### 5. Category_Description
- **Value Type:** Text / String
- **Example:** `Expenses related to food and groceries`

### 6. Category_Status
- **Value Type:** Text / String
- **Example:** `ACTIVE`

### 7. Created_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 18:45:00`

---

# 6. FINANCIAL_TRANSACTION

### 1. Transaction_ID
- **Value Type:** Integer / ID
- **Example:** `4001`

### 2. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 3. Account_ID
- **Value Type:** Integer / ID
- **Example:** `2001`

### 4. Category_ID
- **Value Type:** Integer / ID
- **Example:** `3001`

### 5. Transaction_Type
- **Value Type:** Text / String
- **Example:** `EXPENSE`

### 6. Amount
- **Value Type:** Decimal / Numeric
- **Example:** `250.75`

### 7. Transaction_Date
- **Value Type:** Date
- **Example:** `2026-12-20`

### 8. Income_Source
- **Value Type:** Text / String
- **Example:** `ABC Company`

### 9. Transaction_Description
- **Value Type:** Text / String
- **Example:** `Bought groceries for the week`

### 10. Created_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 19:10:00`

### 11. Transaction_Status
- **Value Type:** Text / String
- **Example:** `ACTIVE`

---

# 7. TRANSFER_TRANSACTION

### 1. Transfer_ID
- **Value Type:** Integer / ID
- **Example:** `6001`

### 2. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 3. Source_Account_ID
- **Value Type:** Integer / ID
- **Example:** `2001`

### 4. Destination_Account_ID
- **Value Type:** Integer / ID
- **Example:** `2002`

### 5. Amount
- **Value Type:** Decimal / Numeric
- **Example:** `1000.00`

### 6. Transfer_Date
- **Value Type:** Date
- **Example:** `2026-12-22`

### 7. Transfer_Description
- **Value Type:** Text / String
- **Example:** `Transfer from wallet to savings account`

### 8. Created_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 19:20:00`

---

# 8. MONTHLY_BUDGET

### 1. Budget_ID
- **Value Type:** Integer / ID
- **Example:** `7001`

### 2. User_ID
- **Value Type:** Integer / ID
- **Example:** `1001`

### 3. Category_ID
- **Value Type:** Integer / ID
- **Example:** `3001`

### 4. Budget_Amount
- **Value Type:** Decimal / Numeric
- **Example:** `5000.00`

### 5. Budget_Month
- **Value Type:** Date
- **Example:** `2027-01-01`

### 6. Created_At
- **Value Type:** Timestamp
- **Example:** `2026-12-25 19:30:00`

---

## Value Type Summary

- **Integer / ID:** Numeric identifier values.
- **Text / String:** Textual values such as names, descriptions, and statuses.
- **Boolean:** True or False values.
- **Decimal / Numeric:** Values containing decimal numbers, such as amounts and balances.
- **Date:** Date values without a time component.
- **Timestamp:** Date and time values.
- **JSON / Structured Text:** Structured data containing field names and values.

