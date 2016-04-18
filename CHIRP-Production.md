### General IT Requirements to This Project for Production

As of February 26, 2016, a full server has been dedicated to this project.
It is my understanding that I will have much more control over it so
some of the features that were not permitted in the test server
will be available here.


#### Production Server Setup

* [x] Basic Server setup RESEARCHSQL with Admin privileges
* [x] SQL Server Installed
* [x] SQL Server Business Intelligence Development Studio (BIDS/SSIS) installed
* [x] SQL Server Database setup - Ongoing
* [x] Create new DB
* [x] Map Shared Drive for easy file transfer
* [x] ODBC Connection setup
  * name: myodbc
  * server: RESEARCHSQL
  * database: chirp
* [x] SAS and license installed (for my testing, not researchers use.)
* [x] Demonstrated connection between SAS and SQL Server
```SAS
		* All the observations for an individual chirp_id
		LIBNAME mydb ODBC DATASRC=myodbc;
		PROC PRINT DATA=mydb.observations (WHERE=(chirp_id=1392428006));
		RUN;

		* Chirp ids for the females
		LIBNAME mydb ODBC DATASRC=myodbc;
		DATA female_chirp_ids;
			KEEP chirp_id;
			SET mydb.observations;
			WHERE (concept='DEM:Sex' and s_value='F');
		RUN;
		PROC PRINT DATA=female_chirp_ids; RUN;

		* Chirp Ids for males born in June 2013
		LIBNAME mydb ODBC DATASRC=myodbc;
		DATA male_obs;
			KEEP chirp_id;
			SET mydb.observations;
			WHERE (concept='DEM:Sex' and s_value='M');
		RUN;
		DATA june_obs;
			KEEP chirp_id;
			SET mydb.observations;
			WHERE (concept='DEM:DOB' and t_value between '01Jun2013'd and '30Jun2013'd);
		RUN;
		PROC SORT DATA=male_obs; BY chirp_id; RUN;
		PROC SORT DATA=june_obs; BY chirp_id; RUN;
		DATA merged_males_born_in_june_2013;
			MERGE male_obs (in=a) june_obs (in=b);
			BY chirp_id;
			IF a and b;
		RUN;
		PROC PRINT DATA=merged_males_born_in_june_2013; RUN;
```
* [x] Demonstrated local import of simple csv from SSIS - Worked in dev
  * New Project -> Business Intelligence Projects -> Integration Services Project
  * Control Flow
    * Data Flow
      * Flat File Source
      * OLE DB Destination
* [x] Demonstrated local import of simple xml from SSIS - Worked in dev
  * New Project -> Business Intelligence Projects -> Integration Services Project
  * Control Flow
    * Data Flow
      * XML Source
      * OLE DB Destination
* [ ] Demonstrated NONlocal import of simple csv from SSIS - WAITING ON PORT OPENING
* [ ] Import HCPCS csv codes from csv file (as demo as would be simpler at command line)
  * New Project -> Business Intelligence Projects -> Integration Services Project
  * Control Flow
    * Data Flow
      * Flat File Connection
        * Add a " as the text qualifier as the codes are wrapped in "" (NO, do this in DC)
        * output description as text stream (No, DC won't work with text. Use STR 8000)
      * Flat File Source (csv file)
        * select and rename 2 columns
      * Data Conversion
        * Convert version to numeric (not needed if import correctly)
        * Strip " from code with REPLACE(code,"\"","")
        * Strip " from description with REPLACE(description,"\"","")
      * Redirected truncated to file.  There were 6 very long descriptions.
      * Aggregate (group by code and description as are duplicates and max on version copy) - stupid
      * Derived Column Transformation
        * Replace code with "HCPCS:" + code
      * OLE DB Destination (db concepts table)
      * This is a royal pain. I'd be done right now if left to use simple scripting.
* [x] Take your file and sort, filter, convert, aggregate, and derive on a unix box into a simple sql script and be done with it.
* [x] Add Fake data - Adding 4 fields in birth table
  * weight in lbs
  * weight in ozs
  * date of birth
  * sex
* [x] Extract Fake data into observation table
  * Using 3 UNPIVOT calls. 1 for each value type.
* [x] Import all of the 299,354 codes from the HCPC, ICD9, ICD10 and NDC lists
  * converted and combined the contents of each of these lists into a csv
  * create a SSIS project to import this clean list
  * successfully imported them! Microsoft sucks.
* [x] Is this being backed up? The database? The project files?
  * Entire UNSOM network is backed up offsite.
* [x] Link Fake data (perfect matches of first name, last name, sex and dob only)

Still to do ...

* [ ] Unit testing - going to use tSQLt
* [ ] Internet connection (for occasional web access to files, SSIS testing, etc.)
* [ ] SQL Server Agent installed for scheduling tasks
* [ ] Data Quality Services in SSIS?
  * for data cleaning
  * for data deduplication
  * not sure if exists for 2008
* [ ] Demonstrated local import of complex csv from SSIS
  * csv with commas, quotes and/or "Text Delimiter" in field? - epic failure
    * Some MS product called UnDouble?
    * Don't understand why Excel can, but SSIS can't?!?!
    * May need to try "Bulk Insert"
    * May have been fixed in SQL Server 2012
    * https://connect.microsoft.com/SQLServer/feedback/details/312164
  * csv import with quoted header names
* [ ] Try to install and use the "Delimited File Reader" custom task for complex CSVs?
* [ ] Try to install and use the "RegEx Flat File Source" custom task for complex CSVs?
* [ ] Database Diagram support could be an interesting feature, but it isn't installed in dev
* [ ] Permissions to open "Integration Services" on TSTLIBRA to import SSIS packages
* [x] Permissions to add databases, like MS's AdventureWorks so can run tutorials
* [ ] Permissions to run SQL Server Profiler
* [ ] Permissions to run Activity Monitor inside SQL Server Management Studio
* [ ] Permissions to run SQL Server Agent
* [ ] User administration?
* [ ] Accessibility to the database from researchers
* [ ] Permissions to give/remove permissions for researcher to access a view and just that view!
* [ ] Birthing Hospital EMR data will arrive first.  Use it to trigger chirp id creation.
  * Based on? Some CPT code?
* [ ] Create a "Consented" Database with RedCap or Access as another external data source.



### SQL Schemas / Namespaces

There does not appear to be a way via the SQL Server GUI to change the schema for a given table. I believe that we would be best served by keeping each data source's tables within their own schema for clarity. It also eliminates the chances of naming collisions. Each table can be created within the appropriate schema, transferred to a different schema if necessary,

```SQL
CREATE SCHEMA Renown
GO
ALTER SCHEMA Renown TRANSFER dbo.renown_emrs
```

or the entire table could just be copied into the other schema.

```SQL
SELECT *
INTO [Renown].[renown_emrs]
FROM [dbo].[renown_emrs];
```

### Data Storage

A database, currently expected to be SQL Server 2008 R2, will be created on a secure machine on a secure network as part of UNSOM. Only select portions of this database will only be accessible from other password-protected computers on this secure network by approved users. All data will be kept indefinitely for research purposes.

The entire UNSOM network is behind a number of secure firewalls and is HITECH, HIPAA, NIH and FDA compliant and all data is backed up offsite nightly.

### Database Design

Each source will have its own schema and all tables from that source will be stored "under" it. Additionally, a CHIRP identifiers table to be used as a rich join table containing unique record identifiers from each source, e.g. birth certificate number, renown medical record number, saint mary's record number, once they have been determined. This identifiers table will also include the CHIRP identifier (chirp\_id) which will be used when exporting de-identified data.

### Data Quality

CHIRP will not have control over the quality of the data we get from our suppliers. The project will ensure that the technology transfer process is intact. Common validation procedures, such as hash algorithms, will be employed to confirm integrity/consistency of the data.

### Data Importing

All data sources will prepare data sets on a regular basis in some digital format and place them in a location accessible to us. These data sets will then be imported and the contents appended to the appropriate existing tables containing previously imported data. These raw data files will then be archived so that our entire data repository could be reproduced, excluding the randomly generated chirp\_id, if necessary. All data sources, in addition to the requested study data, should provide other identifiers useful for linking such as SSN, address, phone, patient and parent names.

There exists a software package called SQL Server Integration Services (SSIS) which, I understand, is very effective at performing the anticipated tasks associated with importing this external data. SSIS offers the infrastructure that can be used to securely transfer these files and append their contents to the appropriate tables and archive the imported file.

An Execute Process Task that calls WinSCP can be used to securely copy these files as described in  http://winscp.net/eng/docs/guide\_ssis.

An XML Source or Flat File Source can be used in the Data Flow to import the contents of the XML or CSV file and an OLE DB Destination task can be used to direct this data into an existing database table. The same can even be done for an Excel file, should the need arise.

Once imported, a File System Task can be used to move this file into an archive.

Each of these steps has logging capabilities that can be used to raise alerts on errors should they occur.

Using SQL Server Agent, these processes can be automated and scheduled to occur on any regular basis.





### Data Linking and De-Identification


UPDATE. We will now be using the EMR data to trigger the creation of the identifier as this data will likely be received prior to the birth certificate data. We will need to determine what codes or content can be used here that are unique to a birth. I need to update the following text to represent this. Also, the identifiers table has a couple additional columns for clarification. And long text and date value types will probably not be used.



When a birth certificate record is imported, a random CHIRP identifier (chirp\_id) will be generated and a new record will be created in the identifiers table with this birth certificate number and chirp id. By using the birth certificate data as the backbone, children without one in our system will never be linked. In the future when de-identified data is shared, the CHIRP identifier (chirp\_id) will be used to link records and all identifiable information will be filtered out.

When new data (not birth certificate data) is imported for a child that does not already have its associated identifier in the identifiers table, an attempt will be made to link it to a birth certificate record without this associated identifier by comparing names, addresses, phone numbers, birth dates, etc. Once this link has been made, all future data regarding this patient from this source will already be linked.

For example, a birth certificate record is imported into the birth certificates table.

#### birth certificates table

birth certificate number | date of birth | first name | last name | mother maiden name | ...
------------------------ | ------------- | ---------- | --------- | ------------------ | ---
0123456789 | 12/5/1971 | George | Gone | Chamberlain



A random, unique 10-digit numeric chirp\_id, roughly between 1e9 and 2.1e9, is generated. And new record will then be created in the identifiers table with the given birth certificate number and chirp\_id.

#### identifiers table

chirp\_id | source\_schema | source\_table | source\_column | source\_id
--------- | -------------- | ------------- | ---------------| ----------
1987654321 | vital\_records | birth | state\_file\_number | 0123456789

At some point we receive a few Renown records which are added to this oversimplified table, two of which are shown below.

#### renown emr table

renown mrn | first name | last name | date of birth | icd10 | ...
---------- | ---------- | --------- | ------------- | ----- | ---
9876543210 | George | Gone | 12/5/1971 | 1234
9876543210 | George | Gone | 12/5/1971 | 3456

This Renown Medical Record Number (mrn) does not exist in any of the Renown identifiers so we attempt to link it with one of the existing records in the identifiers table without a Renown MRN. Our matching algorithms recognize the names and birth date match an existing record so we link the Renown EMR to a BCR by creating the appropriate record in the identifiers table.

#### identifiers table

chirp\_id | source\_schema | source\_table | source\_column | source\_id
--------- | -------------- | ------------- | ---------------| ----------
1987654321 | vital\_records | birth | state\_file\_number | 0123456789
1987654321 | renown | emr | medical\_record\_number | 9876543210

At some point in the future we receive a few St Mary's records which are added to this other oversimplified table.

#### stmary emr table

stmary mrn | first name | last name | date of birth | icd10 | ...
---------- | ---------- | --------- | ------------- | ----- | ---
7654321098 | George | Gone | 12/5/1971 | 5678
7654321098 | George | Gone | 12/5/1971 | 7890


Again, this St Mary's Medical Record Number does not exist in the St Mary's MRN identifiers so we attempt to link it with one of the existing records in the identifiers table without a St Mary's MRN. Again, we recognize the names and birth date match an existing record so we link St Mary's EMR to BCR.

#### identifiers table

chirp\_id | source\_schema | source\_table | source\_column | source\_id
--------- | -------------- | ------------- | ---------------| ----------
1987654321 | vital\_records | birth | state\_file\_number | 0123456789
1987654321 | renown | emr | medical\_record\_number | 9876543210
1987654321 | stmary | emr | medical\_record\_number | 7654321098

This concept continues for all data sources as data are imported. Each data source will have its own matching logic due to have different fields of differing qualities.

After import, the data files are archived and saved for potential future use.






### Data Linking Algorithms and Techniques

This will be a challenging task. There are a few third-party packages out there, Link King and Febrl to name two, that claim to be able to do this well. However, in principle, comparison of records from different sources will be done by comparing the identifying fields within those records. Names, birth dates, addresses, phone numbers,  social security numbers, etc. It would be great if this could be automated, but it will likely require some moderation.

### Data Use

It is my initial plan to create a SQL VIEW composed of explicit, de-identifiable field selections from these data sources. Access to this VIEW can be controlled via SQL user permissions. Using a simple view will be very limiting as it would require a very clear structure and by definition a VIEW is really just a subset of a SELECT. This will only work for a limited time until the database loses consistency. Basically once multiple records are available from single sources for the same patient, a one-to-many relationship will overcomplicate the simplicity of a view.

The idea of using a VIEW is unlikely. The observation fact table described in the following sections will be the path likely followed.

### Data Warehouse

Ultimately, sharing de-identified data will require the creation of a more accurately described data warehouse, or quite simply a very large polymorphic table, organized in the same or similar fashion as described in the i2b2 Clinical Research Chart (CRC) Design Document. This design is centered around the "observation\_fact" table which is surrounded by 4 dimension tables, patient\_dimension, concept\_dimension, visit\_dimension, and provider\_dimension. In addition, there are code\_lookup, encounter\_mapping and patient\_mapping tables. We are under no obligation to strictly follow this, but as some research and experience have gone into its creation, we may want to stay close. Of course, it really depends on the user.

The data warehouse will not include any identifiable information so we will not be including the patient\_mapping table as its structure was the basis for the creation of our identifiers table. Comparing the i2b2 patient\_mapping table to our identifiers table, patient\_num = chirp\_id, patient\_ide = source\_id, and patient\_ide\_source = source\_name. The "e" in "ide", they say, stands for encrypted, although I have seen no evidence that any of these data are actually encrypted.

I don't understand the need to have the suffixes "\_fact" and "\_dimension" and I will probably not include them in my version. I'm also not a fan of case inconsistencies in field names or any time of inconsistencies really. All lowercase letters, words separated by underscores, and no abbreviations. The field suffix of "\_cd", which appears to represent "code" is unnecessary. "valType\_cd" should just be "value\_type". "valFlag\_cd" should just be "value\_flag". "quantity\_num" should just be "quantity". Of course it's a number. "stateCityZip\_Path"? Seriously? Why is this not just 3 separate fields? What's the point of concatenating them? Field names should be predictable and follow clean conventions. "age\_in\_years\_num"? Again, why? Is there also a "age\_in\_years\_words"? Perhaps an "age\_in\_months"? I suppose as a baby, age in weeks or months is perhaps valid. However, even just having "age" is bad as it changes all on its own! All the patient has to do to change their age is not die! Seems that these "\_cd" values are actually foreign keys to another table. Why? That defeats a bit of the purpose of that data warehouse by requiring another join for a query and thus slow down data extraction. These dimension tables are computer generated from extracted data and should really include the actual values, albeit repetitive.

I don't understand the purpose of the modifier\_dimension, modifier\_cd or the encounter\_mapping at all. Yet? As it is very unlikely that we would use the whole i2b2 package, we are free to follow or not follow this design. As I continue to investigate how these fields and tables are used in the demo, I can better understand what to use and what not to use. This table only contains 75 rows, most of which are descriptive of tumors.  It does also contain a number of things which I believe could be incorporated into the concepts table, like MED:DOSE, MED:FREQ, SEV:Mild, SEV:Fatal, etc.

In addition, our data sources will likely include ICD-9, ICD-10 and CPT codes. i2b2 only includes the ICD-10 codes so we will need to find the others to include here. I have found many compilations of ICD-9 (both diagnostic and procedural) and ICD-10 codes, but none of CPT codes. However, I have found many references to HCPCS codes and according to many of them including wikipedia, "CPT is currently identified by the Centers for Medicare and Medicaid Services (CMS) as Level 1 of the Healthcare Common Procedure Coding System". It should be noted that only the ICD-10 CM (Clinical Modification) diagnostic codes are listed in a table. The procedural PCS (Procedure Coding System) codes are more or less compiled as needed. Each position or group of positions references different things. Of course there are other coding systems like LOINC (Logical Observation Identifiers Names and Codes) and NDC (National Drug Code), but it remains to be seen which coding systems are used here.

If or when an actual data mart or warehouse is constructed, it can be populated by looping over each identifier record number and inserting every relevant piece of unidentifiable information.


( Numeric ranges like "5-10"? Convert it to a string? Create upper and lower values fields in observation? Or multiple observations with < upper and > lower values? I prefer the latter. )














#### Initial Proposed CHIRP Observation Fact Table

Name | Type | Description
---- | ---- | -----------
chirp\_id | INTEGER, VARCHAR(10) | Our generated chirp\_id
encounter\_id | INTEGER | Foreign Key to Encounters Table
provider\_id | | Descriptive, actual, or foreign key?
location\_id | | Descriptive, actual, or foreign key?
concept | VARCHAR(50) ?? | ICD, CPT, HCPCS, NDC, LOINC, DEM Codes
 | | with prefixes ( ICD10CM:H44.521 )
started\_at | DATETIME |
ended\_at | DATETIME |
value\_type | VARCHAR(1) ?? | N = Numeric
 | | S = Short text (<=250 chars)
 | | L = Long text (>250 chars)(unlikely)
 | | D = Date (unlikely)
 | | T = DateTime (Example???? )
n\_value | DECIMAL(18,5) | Concept's value if value type = N
s\_value | VARCHAR(255) | Concept's value if value type = S
 | | ( Normal, Negative, Positive, ... )
 | |
 | | When value type = N (numeric prefix)
 | | E = Equals
 | | NE = Not equal
 | | L = Less than
 | | LE = Less than or Equal to
 | | G = Greater than
 | | GE = Greater than or Equal to
 | | ( Why not =, !=, <, <=, >, <=.? )
l\_value | VARCHAR(MAX) | Concept's value if value type = L
d\_value | DATE | Concept's value if value type = D
t\_value | DATETIME | Concept's value if value type = T
units | VARCHAR(20) ?? | mm Hg, lb, inch, %, etc. (numeric suffix)
downloaded\_at | DATETIME |
downloaded\_from | VARCHAR(50) ?? |
imported\_at | DATETIME |




i2b2 just uses a string field for dates and only birth and death is stored as a date / datetime.

Concept | Value
------- | -----
DEM\|DATE:birth | 1997-03-24 00:00
DEM\|DATE:death | 2010-05-10 02:44

Is it worth it to have the DATE and DATETIME fields?
What's the harm in having it?
Why have both? Just DATETIME should suffice.

I don't believe that we will have enough date related field to
justify having both date and datetime, so drop d\_value.
I also don't think that we want to have long text values
so we should drop l\_value.
I also think that the fields should be more descriptive so
n\_value should be changed to numeric\_value,
s\_value should be changed to string\_value, and
t\_value should be changed to datetime\_value.




#### Initial Example Observations
field | 1 | 2 | 3 | 4 | 5
----- | --- | --- | --- | --- | ---
chirp\_id | 456 | 456 | 456 | 456 | 456
encounter\_id | 123 | 123 | 123 | 123 | 123
provider\_id | 789 | 789 | 789 | 789 | 789 |
concept | DEM:Sex | DEM:Race | LOINC:8302-2 | LOINC:3141-9 | NDC:1234567 |
started\_at |
ended\_at |
value\_type | S | S | N | N
n\_value | | | 59.4 | 125.7
s\_value | Male | Asian | E | E
l\_value |
d\_value |
t\_value |
units | | | inch | lb
downloaded\_at |
downloaded\_from |
imported\_at |



Rotated.  Easier to read? It is a bit more readable, but is too wide to fit in the github confined region.


chirp\_id | encounter\_id | provider\_id | concept | started\_at | ended\_at | value\_type | n\_value | s\_value | t\_value | units | downloaded\_at | downloaded\_from | imported\_at
--------- | ------------- | ------------ | ------- | ----------- | --------- | ----------- | -------- | -------- | -------- | ----- | -------------- | ---------------- | ------------
456 | 123 | 789 | DEM:Sex | | | S | | Male |
456 | 123 | 789 | DEM:Race | | | S | | Asian |
456 | 123 | 789 | LOINC:8302-2 | | | N | 59.4 | E | | inch |
456 | 123 | 789 | LOINC:3141-9 | | | N | 125.7 | E | | lbs |
456 | 123 | 789 | NDC:1234567 | | | | | | | |








```SQL
CREATE TABLE observations (
	id INT IDENTITY(1,1) PRIMARY KEY,
	encounter_id    INT NOT NULL,
	chirp_id        INT NOT NULL,
	provider_id     INT NOT NULL,
	location_id     INT NOT NULL,
	concept         VARCHAR(50) NOT NULL,
	started_at      DATETIME NOT NULL,
	ended_at        DATETIME NULL,
	value_type      VARCHAR(1) NOT NULL,
	n_value         DECIMAL(18,5) NULL,
	s_value         VARCHAR(255) NULL,
	l_value         VARCHAR(MAX) NULL,
	d_value         DATE NULL,
	t_value         DATETIME NULL,
	units           VARCHAR(20) NULL,
	downloaded_at   DATETIME NULL,
	downloaded_from VARCHAR(50) NULL,
	imported_at     DATETIME
		CONSTRAINT dbo_observations_imported_at_default
		DEFAULT CURRENT_TIMESTAMP NOT NULL,
	CONSTRAINT fk_encounter_id
		FOREIGN KEY (encounter_id) REFERENCES encounters(id),
	CONSTRAINT fk_provider_od
		FOREIGN KEY (provider_id) REFERENCES providers(id),
	CONSTRAINT fk_location_id
		FOREIGN KEY (location_id) REFERENCES locations(id),
	CONSTRAINT fk_concept_code
		FOREIGN KEY (concept) REFERENCES concepts(code)
);
```

A collection of constraints will be created to keep the contents clean.

```SQL
-- These could have been included in the CREATE
ALTER TABLE observations ADD CONSTRAINT ck_value_type CHECK (
	value_type IN ('N','D','T','S','L')
);
ALTER TABLE observations ADD CONSTRAINT ck_n_value CHECK (
	( value_type <> 'N' AND n_value IS NULL ) OR
	( value_type = 'N' AND n_value IS NOT NULL )
);
ALTER TABLE observations ADD CONSTRAINT ck_d_value CHECK (
	( value_type <> 'D' AND d_value IS NULL ) OR
	( value_type = 'D' AND d_value IS NOT NULL )
);
ALTER TABLE observations ADD CONSTRAINT ck_t_value CHECK (
	( value_type <> 'T' AND t_value IS NULL ) OR
	( value_type = 'T' AND t_value IS NOT NULL )
);
-- The s_value can contain data when not Short Text type.
ALTER TABLE observations ADD CONSTRAINT ck_s_value CHECK (
	( value_type <> 'S' ) OR
	( value_type = 'S' AND s_value IS NOT NULL )
);
-- Can the l_value contain data when not Long Text type?
ALTER TABLE observations ADD CONSTRAINT ck_l_value CHECK (
	( value_type <> 'L' AND l_value IS NULL ) OR
	( value_type = 'L' AND l_value IS NOT NULL )
);
```

```SQL
CREATE TABLE identifiers (
	id INT IDENTITY(1,1) PRIMARY KEY,
	chirp_id    INT NOT NULL,
	source_name VARCHAR(255) NOT NULL,
	source_id   VARCHAR(255) NOT NULL,
	created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT unique_source_name_and_id
		UNIQUE (source_name,source_id)
);
```

```SQL
CREATE TABLE concepts (
	id INT IDENTITY(1,1),           -- this column is perhaps unnecessary
	code VARCHAR(50) PRIMARY KEY,
	path VARCHAR(255),
	description VARCHAR(MAX),
	CONSTRAINT unique_code
		UNIQUE (code)
);
-- Examples:
-- code: ICD10CM:M71.432, description: Calcium deposit in bursa, left wrist
-- code: HCPC:0356T, description: INSERTION OF DRUG-ELUTING IMPLANT ....
-- code: LOINC:8302-2, description: Body Height (LOINC:8302-2)
-- code: LOINC:3141-9, description: Body Weight (LOINC:3141-9)
-- code: DEM:Race, description: Race
-- code: DEM:Language, description: Language
```

Directory from the Washoe County Medical Society.

```SQL
CREATE TABLE providers (
	id INT IDENTITY(1,1) PRIMARY KEY,


);
```


```SQL
CREATE TABLE encounters (
	id INT IDENTITY(1,1) PRIMARY KEY,


);
```


```SQL
CREATE TABLE locations (
	id INT IDENTITY(1,1) PRIMARY KEY,


);
```


#### Conclusions

The encounter dimension does not seem to hold any value.

The location dimension could certainly have some value, but it isn't exactly clear what.

The provider dimension would be an extension of the provider's id in the fact table. It would hold value in the future when feedback is provided.

After some meddling with this observation fact table, the possibility of storing these values in a single character text string rather than in specific fields appears very desirable. This would remove the "value\_type" field and combine all of the "?\_value" fields into a single "value" field. Using this style would effectively force the researcher to cast the data into its appropriate type as needed. Ranges could be imported as a single record rather than required to be parsed and split, which could be problematic.

This refinement would leave us with the following fields in the observation table: chirp\_id, provider\_id, concept, started\_at, ended\_at, value, units, downloaded\_at, downloaded\_from, and imported\_at. And the provider dimension.

#### Updated Proposed CHIRP Observation Fact Table

Name | Type | Description
---- | ---- | -----------
chirp\_id | INTEGER, VARCHAR(10) | Our generated chirp\_id
provider\_id | | Descriptive, actual, or foreign key?
concept | VARCHAR(50) ?? | ICD, CPT, HCPCS, NDC, LOINC, DEM Codes with prefixes ( ICD10CM:H44.521 )
started\_at | DATETIME |
ended\_at | DATETIME |
value | VARCHAR(255) | Concept's value
units | VARCHAR(20) ?? | mm Hg, lb, inch, %, etc. (numeric suffix)
downloaded\_at | DATETIME |
downloaded\_from | VARCHAR(50) ?? | Vital Records, Renown, Health Lab, ...
imported\_at | DATETIME |

#### Updated Example Observations

field |  1  |  2  |  3  |  4  |  5  |  6
----- | --- | --- | --- | --- | --- | ---
chirp\_id | 456 | 456 | 456 | 456 | 456 | 456
provider\_id | 789 | 789 | 789 | 789 | 789 | 789
concept | DEM:DOB | DEM:Sex | DEM:Race | LOINC:8302-2 | LOINC:3141-9 | NDC:1234567 |
started\_at |
ended\_at |
value | 2016-02-15 | Male | Asian | 59.4 | 125.7
units | | | | inch | lb
downloaded\_at |
downloaded\_from |
imported\_at |

Of course, these "conclusions" come after still have not seen or touched any real data.

If done, query selection will be a bit more complex. The fields will need to be type cast in the query.

A date query would change from something like ...

```SQL
SELECT t_value FROM dbo.observations
	WHERE concept = 'DEM:DOB'
	AND t_value BETWEEN '2013-06-01' AND '2013-06-30';
```
... to something like ...

```SQL
SELECT value FROM dbo.observations
	WHERE concept = 'DEM:DOB'
	AND CAST(value AS DATE) BETWEEN '2013-06-01' AND '2013-06-30';
```

... and SAS would need to use the input statement to format like so ...

```SAS
LIBNAME mydb ODBC DATASRC=myodbc;
DATA june_obs;
	KEEP chirp_id value;
	SET mydb.observations;
	WHERE (concept='DEM:DOB' AND INPUT(value,ANYDTDTE.) BETWEEN '01Jun2013'd AND '30Jun2013'd);
RUN;
```

ANYDTDTE will work when it is just a date (2013-06-15).
ANYDTDTE30 is needed when database value is a full datetime string (2013-06-15 09:23:19.533). 



### Anticipated Problems

A patient's Primary Care Physician is not a standardized concept. When we get to the point of referring data back to the patient's PCP, it will be difficult to determine who that actually is.


