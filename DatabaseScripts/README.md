# Database Scripts

This folder contains SQL Server DDL scripts to create the source, staging, and data warehouse databases.

## Execution Order

Run the scripts in SQL Server Management Studio (SSMS) in this sequence:

1. `01_CreditCard_SourceDB.sql`: Creates `CreditCard_SourceDB` representing the source operational system.
2. `02_CreditCard_Staging.sql`: Creates `CreditCard_Staging` tables used by SSIS during data staging.
3. `03_CreditCard_DW.sql`: Creates `CreditCard_DW` containing dimension tables (`DimCustomer`, `DimDate`, `DimLocation`, `DimMerchant`) and the fact table (`FactTransactions`).
