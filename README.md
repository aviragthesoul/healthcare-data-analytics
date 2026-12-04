Healthcare Data Analytics Project

An end-to-end analytics project for AarogyaCare Hospital Network, a network of 10 hospital branches across India. It takes raw data through a full pipeline: inspection, database design, SQL analysis, dashboards, and deeper statistical analysis.

Tools: Excel · SQL Server · Power BI · Python (pandas, seaborn, matplotlib)




## Dashboard Preview

### Power BI Dashboard
<img src="Power_Bi_file/Screenshot (586).png" width="800" alt="Power BI Dashboard">

An interactive 5-page dashboard built on a 7-table data model with 12 relationships and a shared date table. It uses 20 DAX measures to track patients, appointments, admissions, revenue, length of stay, and treatment success rate. Pages are linked with navigation buttons, and a date slicer filters every visual at once.

**Pages:** Overview · Patient Analytics · Hospital & Department Performance · Diagnosis & Treatment · Detailed Reports

### Excel Dashboard
<img src="Excel_file/Screenshot (592).png" width="800" alt="Power BI Dashboard">


The same analysis rebuilt in Excel with Power Pivot. It has KPI cards, PivotCharts for departments, regions, diagnoses and appointment trends, and Year, Region and Month slicers that filter the whole dashboard.


### SQL Server: Database and Analysis

This folder holds everything for the SQL phase of the Healthcare Data Analytics project: the database design, the data load, and 33 analysis queries that go from basic to advanced.

Database: HealthcareAnalyticsDB (SQL Server)


Database Design

Seven tables linked by primary and foreign keys:

Table	Primary Key	Linked To
Hospitals	Hospital_ID	-
Departments	Department_ID	-
Doctors	Doctor_ID	Hospitals, Departments
Patients	Patient_ID	-
Appointments	Appointment_ID	Patients, Doctors, Hospitals, Departments
Admissions	Admission_ID	Patients, Hospitals, Departments, Doctors
Treatments	Treatment_ID	Admissions, Patients

ID columns (such as H001 or P00001) are stored as VARCHAR, because the source data uses alphanumeric IDs.

Files
File	Purpose
01_create_schema.sql	Creates the database and all 7 tables with keys
02_bulk_insert.sql	Loads the 7 CSV files into the tables
03_phaseA_basic_queries.sql	Q1 to Q10
04_phaseB_medium_queries.sql	Q11 to Q23
05_phaseC_advanced_queries.sql	Q24 to Q33

Adjust the file names above to match the files in this folder.

How to Run
Open SQL Server Management Studio (SSMS) and connect to your server.
Run 01_create_schema.sql to create the database and tables.
Open 02_bulk_insert.sql and replace the file path in each FROM '...' line with the folder where your CSVs are saved.
Run it. Load order matters because of the foreign keys: Hospitals, Departments, Doctors, Patients, Appointments, Admissions, Treatments.
Check the row counts: 10, 8, 100, 5,000, 20,000, 6,000, 6,000.
Run the query files in any order.

Why BULK INSERT and not the Import Wizard? The wizard only creates new tables. It can't load data into tables that already exist with relationships defined.

