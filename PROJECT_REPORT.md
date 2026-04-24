# Subscription Zen — Project Report

This report summarizes the design, implementation, and features of the Subscription Zen database management system as per the required evaluation rubrics.

## 1. Relational Schema & Anomalies (Rubric 1)

Our schema consists of five principal tables: `USER`, `CATEGORY`, `SUBSCRIPTION`, `PAYMENT`, and `ALERTS`. 

Without normalization, the following anomalies could have occurred:
*   **Insertion Anomaly:** If categories were stored within the subscription table, we couldn't record a new category until at least one subscription was added to it.
*   **Deletion Anomaly:** If a user deletes their only subscription, we might accidentally lose critical category or user metadata if they were tied to the subscription record.
*   **Update Anomaly:** If a category name changes (e.g., "Streaming" to "Entertainment"), we would have to update every single row in the subscription table, leading to potential data inconsistencies.

## 2. Functional Dependencies (Rubric 2)

The core functional dependencies in our schema are:
*   **CATEGORY:** `CATEGORY_ID` → `{CATEGORY_NAME, DESCRIPTION}`
*   **USER:** `USER_ID` → `{NAME, EMAIL, PASSWORD_HASH, CREATED_AT}`
*   **SUBSCRIPTION:** `SUBSCRIPTION_ID` → `{USER_ID, CATEGORY_ID, SERVICE_NAME, COST, START_DATE, STATUS, ...}`
*   **PAYMENT:** `PAYMENT_ID` → `{SUBSCRIPTION_ID, AMOUNT, PAYMENT_DATE, PAYMENT_METHOD}`
*   **ALERTS:** `ALERT_ID` → `{SUBSCRIPTION_ID, ALERT_MESSAGE, ALERT_DATE, IS_SENT}`

## 3. Normalization (Rubric 3)

The database has been designed to strictly adhere to **Third Normal Form (3NF)**:
1.  **1NF:** All attributes contain atomic values, and every table has a unique primary key.
2.  **2NF:** Every non-key attribute is fully functionally dependent on the primary key (no partial dependencies).
3.  **3NF:** There are no transitive dependencies; non-key attributes depend only on the primary key (e.g., category details are separated into their own table).

## 4. Implementation (Rubric 4)

The schema is implemented in **MySQL**. Relationships are maintained using Foreign Key constraints with appropriate `ON DELETE CASCADE` or `RESTRICT` rules to ensure referential integrity.

## 5. Database Features (Rubric 5)

Our system utilizes advanced database features to ensure data integrity and business logic execution:

### Stored Procedures
*   `sp_get_monthly_expense`: Calculates the total active subscription cost for a specific user. Called by the Java service layer.

### Stored Functions
*   `fn_get_subscription_count`: A deterministic function that returns the count of active subscriptions for a user.

### Triggers
1.  `trg_set_renewal_date`: Automatically calculates and sets the `NEXT_RENEWAL_DATE` (30 days from start) whenever a new subscription is inserted.
2.  `trg_validate_cost`: Ensures data integrity by preventing `UPDATE` operations that would result in a negative subscription cost.

---
*Report generated for Subscription Zen Project Submission.*
