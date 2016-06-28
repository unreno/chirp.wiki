#### CHIRP Data Structure Summary

On a daily, weekly or monthly basis, data contributors will create data sets and make them accessible to us.
Other data sources may provide near real-time HL7 feeds.
Each of these data sets will be securely copied or fed onto our local server and its contents appended to an existing table or tables in our database in its raw form.
No modifications or transformations will be made.
However, there will be 3 or 5 additional columns added: the source file name, the source file row number, a record number, a timestamp at the time of creation and a flag denoting that the record has been parsed and data extracted into the de-identified data warehouse.
Obviously, an HL7 feed will not have a source file name or source file row numbers.
Each data source will be maintained in its own schema to ensure that there are no table naming collisions.

New records for children born since last import in a yet-to-be-determined table, preferably the birth records, will trigger the creation of a new record in the identifiers table, shown below, along with our random unique identifier, the "chirp_id", currently a 10-digit number between 1e9 and ~2.1e9.
This table will contain this chirp_id along with identifiers used to select data from the previously mentioned raw data tables.

##### CHIRP's identifiers table

chirp_id   | source_schema | source_name | source_column | source_id
---------- | ------------- | ----------- | ------------- | ----------
1987654321 | vital         | birth       | cert_year_num | 2015-12345
1987654321 | renown        | emr         | record_number | 9876543210
1987654321 | stmary        | emr         | emr_number    | 7654321098

An attempt will be made to link all records from all of the differing sources by comparing a collection of identifiable information including social security numbers, names, birthdates and addresses from the children as well as the parents.
Newly linked data will have their record source and number added to the identifiers table along with its linked chirp_id.

All of this newly available chirp data will have its non-identifiable data fields extracted and appended to the observations table, which is similar to that in the [i2b2](http://www.i2b2.org) data warehouse [design](http://www.i2b2.org/software/files/PDF/current/CRC_Design.pdf).
If any particular field is encoded, like 1 for Male and 2 for Female, a data dictionary will have been created, and its contents will be used to decode these values during import.
This table will contain columns for the chirp_id, provider, some dates and the observation name, value and units.
Basically the whos, whats, whens, wheres and perhaps hows and whys of every child's interaction.
This simplicity allows it the flexibility to contain all types of data without having to change its structure.
By itself, this table is de-identified and can be used for research.
However, the initial identifiers table created during import can easily be used to reidentify the child and, if permitted by a "consented" table, for providing feedback to the appropriate physician.

Once a raw record has been imported to the observations table, the imported flag is set to true so that its contents will be ignored during future imports.


##### CHIRP's observations table

Column        | Data type    | Description
------------- | ------------ | -----------
CHIRP ID      | INTEGER      | Our generated chirp_id
Provider ID   | INTEGER      | Descriptive, actual, foreign key?
Concept       | VARCHAR(255) | ICD, CPT, HCPCS, NDC, LOINC,
              |              | DEM Codes with prefixes ( ICD10CM:H44.521 ), columns, etc.
Started at    | DATETIME     | Time and date of start of observation
Ended at      | DATETIME     | Time and date of end of observation (if extended duration)
Value         | VARCHAR(255) | Concept's Value
Units         | VARCHAR(20)  | mm Hg, lb, inch, %, etc.
Downloaded at | DATETIME     | Time and date the source data was downloaded
Source Schema | VARCHAR(50)  | Source data namespace (Vital,HealthLab,Renown,...)
Source Table  | VARCHAR(50)  | Source table name
Source ID     | INTEGER      | Source table record ID
Imported at   | DATETIME     | Time and date this record was created


In addition to the actual data, an observations record contains the foreign keys to it source: source_schema, source_table, and source_id, so that observations can be removed or updated if the raw source record was removed or updated.



##### Example Observations (select columns)

chirp_id   | provider | concept      | value | units | source schema | source table | source id
---------- | -------- | ------------ | ----- | ----- | ------------- | ------------ | ---------
1987654321 | 789      | DEM:Sex      | Male  |       | renown        | emr          | 345
1987654321 | 789      | DEM:Race     | Asian |       | renown        | emr          | 345
1987654321 | 789      | LOINC:8302-2 | 59.4  | inch  | renown        | emr          | 345
1987654321 | 789      | LOINC:3141-9 | 125.7 | lbs   | renown        | emr          | 345
1987654321 | 789      | NDC:1234567  |       |       | renown        | emr          | 345



##### Redesign and Reimport

Given that the above design keeps all of the raw data and that the observations table is derivative, the contents or layout of the observations table can be redesigned and reimported for the entire data collection relatively easily.
Quite frankly, there's no computational reason why there couldn't be multiple warehouses with different focuses if that makes life simpler for researchers.


