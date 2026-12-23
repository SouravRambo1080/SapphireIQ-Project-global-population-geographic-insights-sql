# Global Population & Geographic Insights Using SQL

![MySQL](https://img.shields.io/badge/Database-MySQL%208.0-4479A1?logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

End-to-end SQL analytics project completed for **Sapphire IQ** using the official **MySQL `world` Sample Database** (`country`, `city`, and `countrylanguage`). It covers exploratory analysis, multi-table joins, continent-level aggregations, advanced window functions, reusable stored procedures, and an automated audit table with an `AFTER UPDATE` trigger.

## Project Context
* **Organization:** Sapphire IQ
* **Role:** SQL Analyst / Data Analyst / Business Analyst
* **Database:** MySQL `world` sample database (`city`, `country`, `countrylanguage`)
* **Scope:** **6 Objectives • 24 SQL Tasks**

## Objectives Covered
| Objective | Focus Area | Key SQL Concepts |
| :--- | :--- | :--- |
| **01** | Explore Country & City Information | `SELECT`, `WHERE`, `IN`, `ORDER BY`, `LIMIT` |
| **02** | Connect Information from Multiple Tables | `INNER JOIN`, `LEFT JOIN`, `DISTINCT`, `IS NULL` |
| **03** | Analyse Population & Prepare Reports | `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING` |
| **04** | Perform Advanced Data Analysis | CTEs (`WITH`), `DENSE_RANK()`, `SUM() OVER`, `AVG() OVER` |
| **05** | Automate Regular Business Reports | Stored Procedures (`CREATE PROCEDURE`, `IN` parameters) |
| **06** | Maintain & Track Changes in Data | Audit Table DDL, `AFTER UPDATE` Trigger, History Reporting |

## Repository Structure
* `sql/world_population_analysis.sql` — Complete, runnable MySQL 8.0 script containing all 24 tasks across Objectives 1–6.
* `docs/Sapphire_IQ_Global_Population_Geographic_Insights_SQL_3.pdf` — Original project brief.
* `screenshots/` — MySQL Workbench execution results and audit verification captures.

## How to Run Locally
1. Install **MySQL 8.0+** and **MySQL Workbench** (or CLI).
2. Load the full official MySQL `world` sample database (`city`, `country`, `countrylanguage`).
3. Open `sql/world_population_analysis.sql`.
4. Run the full script (**Execute All** / `Ctrl+Shift+Enter` or `Cmd+Shift+Enter` in Workbench) so `DELIMITER //` blocks in Objectives 5 and 6 execute cleanly.
5. Verify automation and auditing:
   ```sql
   CALL sp_countries_by_continent('Asia');
   CALL sp_top5_cities_by_country('IND');
   CALL sp_official_languages_by_country();
   CALL sp_continent_population_summary('Europe');

   SELECT * FROM city_population_audit ORDER BY Audit_ID DESC;