# Datasets

This folder contains the source datasets used by the ETL pipeline.

## Files

- **`credit_card_transactions_sample.csv`**: A 5,000-row sample of credit card transactions including card details, merchant names, amounts, categories, customer details, and fraud flags (`is_fraud`).
- **`location.txt`**: Tab-separated US geographical dataset containing cities, states, geographic coordinates, and populations used to populate `DimLocation`.
- **`completion_updates.csv`**: Batch file containing updated transaction completion timestamps (`accm_txn_complete_time`) used to test incremental fact updates.

## Full Dataset Note

GitHub restricts files larger than 100 MB. The complete raw transaction file (`credit_card_transactions.csv`) is approximately 354 MB (over 1.2 million records). 

To execute the SSIS pipeline using the complete dataset:
1. Place the full `credit_card_transactions.csv` into this `DataSets/` folder.
2. In Visual Studio, verify that the SSIS Flat File Connection Manager points to the full file.
