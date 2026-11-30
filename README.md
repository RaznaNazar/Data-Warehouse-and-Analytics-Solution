# Credit Card Data Warehouse and Analytics Solution

An end-to-end Data Warehousing and Business Intelligence (DWBI) solution for analyzing credit card transactions, identifying fraud patterns, and reporting multi-dimensional insights using SQL Server, SSIS, SSAS, and Power BI.

---

## Architecture Overview

The system processes transaction data from source files and databases into a staging environment, transforms and models the data into a Kimball Star Schema data warehouse, deploys a multi-dimensional OLAP cube, and visualizes KPIs in Power BI.

```mermaid
flowchart LR
    subgraph Sources [Data Sources]
        A1[credit_card_transactions.csv]
        A2[location.txt]
        A3[completion_updates.csv]
    end

    subgraph Staging [Staging Layer]
        B1[(CreditCard_Staging)]
    end

    subgraph DW [Data Warehouse]
        C1[(CreditCard_DW\nStar Schema)]
    end

    subgraph Analytics [OLAP & Reporting]
        D1[SSAS Multidimensional Cube]
        D2[Power BI Dashboards]
    end

    Sources --> B1
    B1 --> C1
    C1 --> D1
    D1 --> D2
    C1 --> D2
```

---

## Dimensional Data Model (Star Schema)

The core data warehouse schema (`CreditCard_DW`) consists of a centralized fact table connected to four dimension tables:

```mermaid
erDiagram
    DimCustomer ||--o{ FactTransactions : has
    DimMerchant ||--o{ FactTransactions : processes
    DimLocation ||--o{ FactTransactions : located_at
    DimDate ||--o{ FactTransactions : occurs_on

    FactTransactions {
        bigint TxnSK PK
        bigint TxnID
        int CustomerSK FK
        int MerchantSK FK
        int LocationSK FK
        int DateSK FK
        decimal Amount
        datetime TransDateTransTime
        int UnixTime
        bit IsFraud
        datetime AccmTxnCompleteTime
        datetime InsertDate
        datetime ModifiedDate
    }

    DimCustomer {
        int CustomerSK PK
        bigint CCNum
        varchar FirstName
        varchar LastName
        char Gender
        varchar Street
        varchar Job
        date DateOfBirth
        int InsertDate
    }

    DimMerchant {
        int MerchantSK PK
        varchar MerchantName
        varchar Category
        float MerchLat
        float MerchLong
        varchar MerchZipcode
    }

    DimLocation {
        int LocationSK PK
        varchar City
        varchar State
        float Latitude
        float Longitude
        int CityPop
    }

    DimDate {
        int DateSK PK
        date FullDate
        int Year
        int Quarter
        int Month
        varchar MonthName
        int DayOfMonth
        varchar DayOfWeekName
    }
```

---

## Project Structure

- **ArchitectureDiagrams/**: Data warehouse architecture, ER diagram, and source-to-target data mapping diagrams (Draw.io format).
- **CubeProject/**: SSAS Multidimensional project (`CubeProject_IT23710856.sln`) containing cube definitions, dimension hierarchies, and calculated measures.
- **DatabaseScripts/**: SQL Server DDL scripts for setting up `CreditCard_SourceDB`, `CreditCard_Staging`, and `CreditCard_DW`.
- **DataSets/**: Input files including `credit_card_transactions_sample.csv`, `location.txt`, and `completion_updates.csv`.
- **DataWarehouse/**: SSIS ETL project (`CreditCard_ETL_Project`) containing data profiling, staging loads, dimensional loading, and fact update packages.
- **PowerBIReports/**: Interactive Power BI report file (`PowerBIReports_IT23710856.pbix`).

---

## Setup and Execution Guide

### 1. Database Setup
Open SQL Server Management Studio (SSMS) and run the scripts in `DatabaseScripts/` in numerical order:
1. `01_CreditCard_SourceDB.sql`
2. `02_CreditCard_Staging.sql`
3. `03_CreditCard_DW.sql`

### 2. ETL Processing (SSIS)
1. Open `DataWarehouse/CreditCard_ETL_Project/CreditCard_ETL_Project.slnx` in Visual Studio (with SSIS extension).
2. Configure the Connection Managers to your local SQL Server instance.
3. Verify that flat file source paths in the packages reference your local files in the `DataSets/` folder.
4. Run the packages:
   - `Load_Staging.dtsx` (loads raw data into staging tables)
   - `CreditCard_Load_DW.dtsx` (populates dimensions and fact table)
   - `Update_FactTransactions.dtsx` (handles incremental transaction status updates)

### 3. OLAP Cube Deployment (SSAS)
1. Open `CubeProject/CubeProject_IT23710856.sln` in Visual Studio (with SSAS extension).
2. In `Credit Card DW.ds`, verify the data source connection string points to `CreditCard_DW`.
3. Right-click the project and select **Deploy**.
4. Once deployed, process the cube (`Credit Card DW.cube`) using **Process Full**.

### 4. Power BI Dashboard
1. Open `PowerBIReports/PowerBIReports_IT23710856.pbix` in Microsoft Power BI Desktop.
2. If needed, refresh data sources to point to your local SQL Server or SSAS cube instance.
3. Review the analytics pages covering transaction trends, customer segmentation, fraud patterns, and merchant breakdown.
