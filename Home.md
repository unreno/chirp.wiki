The [Children's Health Information and Registry Program, or CHIRP](http://chirp.unr.edu), is a collaboration between northern Nevada's Child Health Institute (CHI) and the University of Nevada, Reno to improve the health of children born in Washoe County. CHIRP is developing a patient registry-based health intelligence platform that receives, stores and organizes the health information of Washoe County children. The platform will serve CHI and the pediatric community by providing comprehensive, longitudinal data for tailored patient care and research.

This health intelligence platform will store all of its data securely at the University of Nevada School of Medicine, Reno campus. The platform is comprised of three components:

1. An observational registry that collects medical and public health data from providers and the State of Nevada, such as birth and immunization records, newborn screenings and hospital discharge records on children born in Washoe County until their 18th birthday.
2. A data warehouse that compiles and organizes aggregated, de-identified health data to inform public health reporting, research and interventions in Washoe County.
3. A digital product that sends secure, encrypted alerts to a child's healthcare provider, updating them on their patient's health progress.


### Table of Contents
* [SAS-to-SQL-Server-Demonstration](01-SAS-to-SQL-Server-Demonstration)
    * [Database Preparation](01-SAS-to-SQL-Server-Demonstration#database-preparation)
    * [Check SAS' Ability to Use ODBC Connection](01-SAS-to-SQL-Server-Demonstration#check-sas-ability-to-use-odbc-connection)
    * [Prepare an ODBC Database Connection](01-SAS-to-SQL-Server-Demonstration#prepare-an-odbc-database-connection)
    * [Database Connection](01-SAS-to-SQL-Server-Demonstration#database-connection)
    * [Reading a Table Into SAS](01-SAS-to-SQL-Server-Demonstration#reading-a-table-into-sas)
    * [Combining Data From Multiple Tables](01-SAS-to-SQL-Server-Demonstration#combining-data-from-multiple-tables)
    * [The VIEW](01-SAS-to-SQL-Server-Demonstration#the-view)
* [CHIRP-Production](10-CHIRP-Production)
    * [General IT Requirements to This Project for Production](10-CHIRP-Production#general-it-requirements-to-this-project-for-production)
      * [Production Server Setup](10-CHIRP-Production#production-server-setup)
    * [SQL Schemas / Namespaces](10-CHIRP-Production#sql-schemas--namespaces)
    * [Data Storage](10-CHIRP-Production#data-storage)
    * [Database Design](10-CHIRP-Production#database-design)
    * [Data Quality](10-CHIRP-Production#data-quality)
    * [Data Importing](10-CHIRP-Production#data-importing)
    * [Data Linking and De-Identification](10-CHIRP-Production#data-linking-and-de-identification)
      * [birth certificates table](10-CHIRP-Production#birth-certificates-table)
      * [identifiers table](10-CHIRP-Production#identifiers-table)
      * [renown emr table](10-CHIRP-Production#renown-emr-table)
      * [identifiers table](10-CHIRP-Production#identifiers-table)
      * [stmary emr table](10-CHIRP-Production#stmary-emr-table)
      * [identifiers table](10-CHIRP-Production#identifiers-table)
    * [Data Linking Algorithms and Techniques](10-CHIRP-Production#data-linking-algorithms-and-techniques)
    * [Data Use](10-CHIRP-Production#data-use)
    * [Data Warehouse](10-CHIRP-Production#data-warehouse)
      * [Initial Proposed CHIRP Observation Fact Table](10-CHIRP-Production#initial-proposed-chirp-observation-fact-table)
      * [Initial Example Observations](10-CHIRP-Production#initial-example-observations)
      * [Conclusions](10-CHIRP-Production#conclusions)
      * [Updated Proposed CHIRP Observation Fact Table](10-CHIRP-Production#updated-proposed-chirp-observation-fact-table)
      * [Updated Example Observations](10-CHIRP-Production#updated-example-observations)
    * [Anticipated Problems](10-CHIRP-Production#anticipated-problems)
* [Miscellaneous](97-Miscellaneous)
    * [Future Testing](97-Miscellaneous#future-testing)
    * [Other Random Thoughts](97-Miscellaneous#other-random-thoughts)
    * [SQL Indexes](97-Miscellaneous#sql-indexes)
    * [SQL Server Notes](97-Miscellaneous#sql-server-notes)
* [Concept-Code-Sources](Concept-Code-Sources)
* [References-and-Resources](References-and-Resources)

