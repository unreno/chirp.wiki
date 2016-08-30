The [Children's Health Information and Registry Program, or CHIRP](http://chirp.unr.edu), WAS a collaboration between northern Nevada's Child Health Institute (CHI) and the University of Nevada, Reno, but is now solely UNR, to improve the health of children born in Washoe County. CHIRP is developing a patient registry-based health intelligence platform that receives, stores and organizes the health information of Washoe County children. The platform will serve CHI and the pediatric community by providing comprehensive, longitudinal data for tailored patient care and research.

This health intelligence platform will store all of its data securely at the University of Nevada School of Medicine, Reno campus. The platform is comprised of three components:

1. An observational registry that collects medical and public health data from providers and the State of Nevada, such as birth and immunization records, newborn screenings and hospital discharge records on children born in Washoe County until their 18th birthday.
2. A data warehouse that compiles and organizes aggregated, de-identified health data to inform public health reporting, research and interventions in Washoe County.
3. A digital product that sends secure, encrypted alerts to a child's healthcare provider, updating them on their patient's health progress.


### Table of Contents
* [SAS to SQL Server Demonstration](SAS-to-SQL-Server-Demonstration)
    * [Database Preparation](SAS-to-SQL-Server-Demonstration#database-preparation)
    * [Check SAS' Ability to Use ODBC Connection](SAS-to-SQL-Server-Demonstration#check-sas-ability-to-use-odbc-connection)
    * [Prepare an ODBC Database Connection](SAS-to-SQL-Server-Demonstration#prepare-an-odbc-database-connection)
    * [Database Connection](SAS-to-SQL-Server-Demonstration#database-connection)
    * [Reading a Table Into SAS](SAS-to-SQL-Server-Demonstration#reading-a-table-into-sas)
    * [Combining Data From Multiple Tables](SAS-to-SQL-Server-Demonstration#combining-data-from-multiple-tables)
    * [The VIEW](SAS-to-SQL-Server-Demonstration#the-view)
* [Production Notes](Production-Notes)
    * [General IT Requirements to This Project for Production](Production-Notes#general-it-requirements-to-this-project-for-production)
      * [Production Server Setup](Production-Notes#production-server-setup)
    * [SQL Schemas / Namespaces](Production-Notes#sql-schemas--namespaces)
    * [Data Storage](Production-Notes#data-storage)
    * [Database Design](Production-Notes#database-design)
    * [Data Quality](Production-Notes#data-quality)
    * [Data Importing](Production-Notes#data-importing)
    * [Data Linking and De-Identification](Production-Notes#data-linking-and-de-identification)
      * [birth certificates table](Production-Notes#birth-certificates-table)
      * [identifiers table](Production-Notes#identifiers-table)
      * [renown emr table](Production-Notes#renown-emr-table)
      * [identifiers table](Production-Notes#identifiers-table)
      * [stmary emr table](Production-Notes#stmary-emr-table)
      * [identifiers table](Production-Notes#identifiers-table)
    * [Data Linking Algorithms and Techniques](Production-Notes#data-linking-algorithms-and-techniques)
    * [Data Use](Production-Notes#data-use)
    * [Data Warehouse](Production-Notes#data-warehouse)
      * [Initial Proposed CHIRP Observation Fact Table](Production-Notes#initial-proposed-chirp-observation-fact-table)
      * [Initial Example Observations](Production-Notes#initial-example-observations)
      * [Conclusions](Production-Notes#conclusions)
      * [Updated Proposed CHIRP Observation Fact Table](Production-Notes#updated-proposed-chirp-observation-fact-table)
      * [Updated Example Observations](Production-Notes#updated-example-observations)
    * [Anticipated Problems](Production-Notes#anticipated-problems)
* [[Miscellaneous]]
    * [Future Testing](Miscellaneous#future-testing)
    * [Other Random Thoughts](Miscellaneous#other-random-thoughts)
    * [SQL Indexes](Miscellaneous#sql-indexes)
    * [SQL Server Notes](Miscellaneous#sql-server-notes)
* [Concept Code Sources](Concept-Code-Sources)
* [References and Resources](References-and-Resources)

