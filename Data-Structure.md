On a daily, weekly or monthly basis, data contributors will create data sets and make them accessible to us. Other data sources may provide HL7 feeds, but that is a different story. Each of these data sets will be securely copied onto our local server and its contents appended to an existing table or tables in our database. Medical records for children born since last import will trigger the creation of a random unique identifier, the "chirp_id". This value will be stored in the identifiers table, which contains only three columns: chirp_id, source_name, source_column and source_id, along with the medical record source and record number. 

CHIRP’s identifiers table

chirp_id | source_name | source_column | source_id
-------- | ----------- | ------------- | ---------
1987654321 | birth | state_file_number | 0123456789
1987654321 | renown | record_number | 9876543210
1987654321 | stmary | emr_number | 7654321098

An attempt will be made to link all records from all of the differing sources by comparing a collection of identifiable information including social security numbers, names, birthdates and addresses from the children as well as the parents. Newly linked data will have their record source and number added to the identifiers table along with its linked chirp_id. 

All of this newly available chirp data will have its non-identifiable data fields extracted and appended to a narrow, polymorphic, observational fact table similar to that in the i2b2 data warehouse design. This table will contain columns for the chirp_id, provider, location, some dates and the observation name and value. Basically the whos, whats, whens, wheres and perhaps hows and whys of every child's interaction. This simplicity allows it the flexibility to contain all types of data without having to change its structure. By itself, this table is de-identified and can be used for research. However, the initial identifiers table created during import can easily be used to reidentify the child and, if permitted by the "consented" table, for providing feedback to the appropriate physician. 



Proposed CHIRP Observation Fact Table (bold are required)

CHIRP ID | INTEGER, VARCHAR(10) | Our generated chirp_id
-------- | -------------------- | ----------------------
Encounter ID | INTEGER | Foreign Key to Encounters Table (to group observations)
Provider ID | VARCHAR | Descriptive, actual
Location ID | VARCHAR | Descriptive, actual
Concept | VARCHAR(50) | ICD, CPT, HCPCS, NDC, LOINC, DEM Codes with prefixes ( ICD10CM:H44.521 )
Started at | DATETIME | 
Ended at | DATETIME | 
Value | VARCHAR(255) | Concept’s Value
Units | VARCHAR(20) | mm Hg, lb, inch, %, etc.
Downloaded at | DATETIME | 
Downloaded from | VARCHAR(50) | Source schema, table, id ?
Imported at | DATETIME |




Possibly add for source record specific data, like source_schema, source_table, and source_id, so that observations could be removed or updated if the source record was updated.



Example Observations (table rotated for fit and readability)

chirp_id | 1987654321 | 1987654321 | 1987654321 | 1987654321 | 1987654321 | 
encounter_id | 123 | 123 | 123 | 123 | 123 | 
provider_id | 789 | 789 | 789 | 789 | 789 | 
location_id | ABC | ABC | ABC | ABC | ABC | 
concept | DEM:Sex | DEM:Race | LOINC:8302-2 | LOINC:3141-9 | NDC:1234567 | 
started_at | 2/1/2016 | 2/1/2016 | 2/1/2016 | 2/1/2016 | 2/1/2016 | 
ended_at | 2/1/2016 | 2/1/2016 | 2/1/2016 | 2/1/2016 | 2/1/2016 | 
value | Male | Asian | 59.4 | 125.7 | 
units | | | | | inch | lbs | 
downloaded at | 2/5/2016 | 2/5/2016 | 2/5/2016 | 2/5/2016 | 2/5/2016 | 
downloaded from | Renown | Renown | Renown | Renown | Renown | 
imported at | 2/10/2016 | 2/10/2016 | 2/10/2016 | 2/10/2016 | 2/10/2016 | 


Rotated and truncated for readability

chirp_id | encounter | provider | location | concept | value | units
-------- | --------- | -------- | -------- | ------- | ----- | -----
1987654321 | 123 | 789 | ABC | DEM:Sex | Male | | 
1987654321 | 123 | 789 | ABC | DEM:Race | Asian | | 
1987654321 | 123 | 789 | ABC | LOINC:8302-2 | 59.4 | inch
1987654321 | 123 | 789 | ABC | LOINC:3141-9 | 125.7 | lbs
1987654321 | 123 | 789 | ABC | NDC:1234567 |

