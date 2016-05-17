The [Children's Health Information and Registry Program, or CHIRP](http://chirp.unr.edu), is a collaboration between northern Nevada's Child Health Institute (CHI) and the University of Nevada, Reno to improve the health of children born in Washoe County. CHIRP is developing a patient registry-based health intelligence platform that receives, stores and organizes the health information of Washoe County children. The platform will serve CHI and the pediatric community by providing comprehensive, longitudinal data for tailored patient care and research.

This health intelligence platform will store all of its data securely at the University of Nevada School of Medicine, Reno campus. The platform is comprised of three components:

1. An observational registry that collects medical and public health data from providers and the State of Nevada, such as birth and immunization records, newborn screenings and hospital discharge records on children born in Washoe County until their 18th birthday.
2. A data warehouse that compiles and organizes aggregated, de-identified health data to inform public health reporting, research and interventions in Washoe County.
3. A digital product that sends secure, encrypted alerts to a child's healthcare provider, updating them on their patient's health progress.


### Table of Contents
* [[SAS-to-SQL-Server-Demonstration]]
    * [Database Preparation](SAS-to-SQL-Server-Demonstration#database-preparation)
    * [Check SAS' Ability to Use ODBC Connection](SAS-to-SQL-Server-Demonstration#check-sas-ability-to-use-odbc-connection)
    * [Prepare an ODBC Database Connection](SAS-to-SQL-Server-Demonstration#prepare-an-odbc-database-connection)
    * [Database Connection](SAS-to-SQL-Server-Demonstration#database-connection)
    * [Reading a Table Into SAS](SAS-to-SQL-Server-Demonstration#reading-a-table-into-sas)
    * [Combining Data From Multiple Tables](SAS-to-SQL-Server-Demonstration#combining-data-from-multiple-tables)
    * [The VIEW](SAS-to-SQL-Server-Demonstration#the-view)
* [[CHIRP-Production]]
    * [General IT Requirements to This Project for Production](CHIRP-Production#general-it-requirements-to-this-project-for-production)
      * [Production Server Setup](CHIRP-Production#production-server-setup)
    * [SQL Schemas / Namespaces](CHIRP-Production#sql-schemas--namespaces)
    * [Data Storage](CHIRP-Production#data-storage)
    * [Database Design](CHIRP-Production#database-design)
    * [Data Quality](CHIRP-Production#data-quality)
    * [Data Importing](CHIRP-Production#data-importing)
    * [Data Linking and De-Identification](CHIRP-Production#data-linking-and-de-identification)
      * [birth certificates table](CHIRP-Production#birth-certificates-table)
      * [identifiers table](CHIRP-Production#identifiers-table)
      * [renown emr table](CHIRP-Production#renown-emr-table)
      * [identifiers table](CHIRP-Production#identifiers-table)
      * [stmary emr table](CHIRP-Production#stmary-emr-table)
      * [identifiers table](CHIRP-Production#identifiers-table)
    * [Data Linking Algorithms and Techniques](CHIRP-Production#data-linking-algorithms-and-techniques)
    * [Data Use](CHIRP-Production#data-use)
    * [Data Warehouse](CHIRP-Production#data-warehouse)
      * [Initial Proposed CHIRP Observation Fact Table](CHIRP-Production#initial-proposed-chirp-observation-fact-table)
      * [Initial Example Observations](CHIRP-Production#initial-example-observations)
      * [Conclusions](CHIRP-Production#conclusions)
      * [Updated Proposed CHIRP Observation Fact Table](CHIRP-Production#updated-proposed-chirp-observation-fact-table)
      * [Updated Example Observations](CHIRP-Production#updated-example-observations)
    * [Anticipated Problems](CHIRP-Production#anticipated-problems)
* [[CHIRP-Development]]
    * [General IT Requirements to This Project for Development and Testing](CHIRP-Development#general-it-requirements-to-this-project-for-development-and-testing)
      * [Development Server Setup](CHIRP-Development#development-server-setup)
    * [SQL Schemas / Namespaces](CHIRP-Development#sql-schemas--namespaces)
    * [Data Storage](CHIRP-Development#data-storage)
    * [Database Design](CHIRP-Development#database-design)
    * [Data Quality](CHIRP-Development#data-quality)
    * [Data Importing](CHIRP-Development#data-importing)
    * [Data Linking and De-Identification](CHIRP-Development#data-linking-and-de-identification)
      * [birth certificates table](CHIRP-Development#birth-certificates-table)
      * [identifiers table](CHIRP-Development#identifiers-table)
      * [renown emr table](CHIRP-Development#renown-emr-table)
      * [identifiers table](CHIRP-Development#identifiers-table)
      * [stmary emr table](CHIRP-Development#stmary-emr-table)
      * [identifiers table](CHIRP-Development#identifiers-table)
    * [Data Linking Algorithms and Techniques](CHIRP-Development#data-linking-algorithms-and-techniques)
    * [Data Use](CHIRP-Development#data-use)
    * [Data Warehouse](CHIRP-Development#data-warehouse)
      * [Proposed CHIRP Observation Fact Table](CHIRP-Development#proposed-chirp-observation-fact-table)
      * [Example Observations](CHIRP-Development#example-observations)
    * [Anticipated Problems](CHIRP-Development#anticipated-problems)
* [[Miscellaneous]]
    * [Future Testing](Miscellaneous#future-testing)
    * [Other Random Thoughts](Miscellaneous#other-random-thoughts)
    * [SQL Indexes](Miscellaneous#sql-indexes)
    * [SQL Server Notes](Miscellaneous#sql-server-notes)
* [[References-and-Resources]]
* [[Concept-Code-Sources]]


![alt text testing](https://github.com/unreno/chirp/wiki/logo-sprites.png "Logo Title Test")

