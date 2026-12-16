# Assignment 1 – MongoDB Basics & Data Preparation

**Course:** Big Data Management and Analytics (BDMA)  
**Programme:** MBA  
**Roll Number:** 075068  
**Project:** Bank Customer Churn Analysis

## 1. Objective

To demonstrate MongoDB database creation, document modelling, data preparation, data validation, filtering, projection, sorting, aggregation and relationship-aware querying using MongoDB Compass.

## 2. Dataset

Source: Maven Analytics – Bank Customer Churn.

The publicly available dataset was customised and restructured into two related MongoDB collections. It is not claimed to be a newly generated synthetic dataset.

- Original records: 10,000
- Database: bank_customer_churn
- Collections: 2
- Total MongoDB documents: 20,000
- Derived attributes: AgeBand and BalanceBand

## 3. Database Model

| Collection | Documents | Document Grain |
|---|---:|---|
| customers | 10,000 | One document per customer |
| accounts | 10,000 | One banking profile per customer |

The collections share a logical one-to-one relationship through CustomerId using a referenced document model.

## 4. Data Preparation and Validation

Validation covered duplicate identifiers, missing fields, data types, numerical ranges, categorical values, referential integrity and derived attribute consistency.

No violations were detected by the executed validation queries. No records were removed during preparation.

Date validation was not applicable because the source dataset contains no date fields.

## 5. MongoDB Queries

A total of 18 queries were executed using MongoDB Compass:

- 4 document queries
- 8 aggregation queries
- 6 additional validation queries

The queries demonstrate filtering, projection, sorting, counting, grouping, lookup and relationship-aware analysis.

## 6. Key Findings

- Total customers: 10,000
- Retained customers: 7,963
- Churned customers: 2,037
- Overall churn rate: 20.37%

| Geography | Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| France | 5,014 | 810 | 16.15% |
| Germany | 2,509 | 814 | 32.44% |
| Spain | 2,477 | 413 | 16.67% |

Germany recorded the highest customer churn rate among the three countries.

## 7. Repository Structure

- data/ — MongoDB import-ready JSON datasets.
- documentation/ — Dataset description, relationship model, data dictionary, sample documents, Compass instructions and validation log.
- queries/ — Reproducible MongoDB queries and optional insertion demonstration.
- outputs/ — Compass document-query exports and recorded aggregation and validation results.

## 8. Reproducibility

1. Create the bank_customer_churn database in MongoDB Compass.
2. Create the customers and accounts collections.
3. Import the corresponding JSON datasets.
4. Follow the instructions in documentation/compass_steps.json.
5. Execute the queries provided in the queries folder.
6. Compare the results with the outputs folder.

## 9. Tools Used

- MongoDB Compass
- MongoDB
- JSON
- GitHub

All database operations were performed through MongoDB Compass.
