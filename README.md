# Clinic Appointment & Healthcare Management System (PL/SQL)

## Project Overview
This project features a robust backend database system designed to manage a medical clinic's daily operations. It covers the full development lifecycle, from relational database design and normalization to the implementation of complex server-side business logic using **Oracle PL/SQL**.

## Collaborative Work
This project was a collaborative effort. Together with my teammate, we:
* Defined the business requirements and system architecture.
* Designed the database schema to ensure data integrity and 3NF compliance.
* Implemented cross-functional PL/SQL modules.

## Data & Design Tools
* **Database Design:** The entity-relationship diagram (ERD) was meticulously designed to handle relationships between patients, doctors, appointments, and payments.
* **Data Generation:** Used **Mockaroo** to generate realistic, high-volume synthetic datasets to stress-test our triggers, procedures, and validation logic.

## Key Technical Features
* **Advanced Scheduling:** Implemented custom functions and triggers to prevent double-booking of doctors and rooms.
* **Automated Business Logic:** Developed PL/SQL Packages (`reminder_scheduler`, `payments_billing`) to handle notifications and financial transactions.
* **Data Auditing:** Integrated a logging system to track deleted medical records for security and traceability.
* **Analytics & Reporting:** Created complex cursors and reporting functions to evaluate doctor performance and patient loyalty.

## Database Schema (ERD)
![ER Diagram](./erd.png)

## Tech Stack
* **Database:** Oracle Database
* **Languages:** SQL, PL/SQL
* **Tools:** Mockaroo (Data Gen), Oracle APEX / SQL Developer
