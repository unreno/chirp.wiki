#### CHIRP Data Structure Summary

On a daily, weekly or monthly basis, data contributors will create data sets and make them accessible to us.
Other data sources may provide near real-time HL7 feeds.
Each of these data sets will be securely copied or fed onto our local server and its contents appended to an existing table or tables in our database in its raw form.
No modifications or transformations will be made.
However, there will be 3 or 5 additional columns added: the source file name, the source file row number, a record number, a timestamp at the time of creation and a flag denoting that the record has been parsed and data extracted into the de-identified data warehouse.
Obviously, an HL7 feed will not have a source file name or source file row numbers.
Each data source will be maintained in its own schema to ensure that there are no table naming collisions.
In addition, each source may have computed columns created to assist in uniquely identifying, matching and linking with other sources.

New records for children born since last import in a yet-to-be-determined table, preferably the birth records, will trigger the creation of a new record in the identifiers table, shown below, along with our random unique identifier, the "chirp_id", currently a 10-digit number between 1e9 and ~2.1e9.
This table will contain this chirp_id along with identifiers used to select data from the previously mentioned raw data tables as well as text describing how the match was made.

##### CHIRP's identifiers table

chirp_id   | source_schema | source_name | source_column | source_id  | match method
---------- | ------------- | ----------- | ------------- | ---------- | ------------
1987654321 | vital         | birth       | cert_year_num | 2015-12345 | 
1987654321 | renown        | emr         | record_number | 9876543210 | 
1987654321 | stmary        | emr         | emr_number    | 7654321098 | 

An attempt will be made to link all records from all of the differing sources by comparing a collection of identifiable information including social security numbers, names, birthdates and addresses from the children as well as the parents.
Newly linked data will have their record source and number added to the identifiers table along with its linked chirp_id.

All of this newly available chirp data will have its non-identifiable data fields extracted and appended to the observations table, which is similar to that in the [i2b2](http://www.i2b2.org) data warehouse [design](http://www.i2b2.org/software/files/PDF/current/CRC_Design.pdf).
If any particular field is encoded, like 1 for Male and 2 for Female, a data dictionary will have been created, and its contents will be used to decode these values during import.
This table will contain columns for the chirp_id, provider, some dates and the observation name, value and units.
Basically the whos, whats, whens, wheres and perhaps hows and whys of every child's interaction.
This simplicity allows it the flexibility to contain all types of data without having to change its structure.
By itself, this table is de-identified and can be used for research.
However, the identifiers table created during import can easily be used to reidentify the child and, if permitted by a "consented" table, for providing feedback to the appropriate physician.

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

Once a raw record has been imported to the observations table, the imported flag is set to true so that its contents will be ignored during future imports.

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


##### Sample Code and Data Extraction

Approximately 340 fields from the birth records are imported as follows in "single" SQL command.

```SQL
INSERT INTO dbo.observations
	(chirp_id, provider_id, started_at, concept, value, units,
		source_schema, source_table, source_id, downloaded_at)
	SELECT chirp_id, provider_id, started_at,
		cav.concept, cav.value, cav.units,
		source_schema, source_table, source_id, downloaded_at
	FROM (
		SELECT i.chirp_id, bth_date AS started_at,
			0 AS provider_id,
			'vital' AS source_schema,
			'births' AS source_table,
			b.id AS source_id,
			b.*,
			imported_at AS downloaded_at
		FROM vital.births b
		JOIN private.identifiers i
			ON i.source_id = b.cert_year_num
			AND i.source_column = 'cert_year_num'
			AND i.source_table  = 'births'
			AND i.source_schema = 'vital'
			WHERE b.imported_to_dw = 'FALSE'
	) unimported_birth_record_data
	CROSS APPLY ( VALUES
		( 'DEM:DOB', CAST(CAST(bth_date AS DATE) AS VARCHAR(255)), NULL ),
		( 'DEM:Sex', bin.decode('vital','births','sex',sex), NULL ),
		( 'inf_liv', bin.decode('vital','births', 'inf_liv',inf_liv), NULL ),
		( 'gest_wks', CAST(gest_wks AS VARCHAR(255)), NULL ),
		( 'apgar_5',  CAST(apgar_5 AS VARCHAR(255)), NULL ),
		( 'apgar_10', CAST(apgar_10 AS VARCHAR(255)), NULL ),
	-- Most of the 382 fields are imported like these examples above
	-- Nothing identifiable
	-- Plus some computed values
		('birth_qtr', CAST(DATEPART(q,bth_date) AS VARCHAR(255)),NULL),
		('DEM:Weight', CAST( grams AS VARCHAR(255)), 'grams'),
		('DEM:Weight', CAST( bin.weight_from_lbs_and_oz( lbs, oz ) AS VARCHAR(255)), 'lbs')
	) cav ( concept, value, units )
WHERE cav.value IS NOT NULL
```


Below is an example of a proven method for linking birth record data to newborn screening data.
Many computed columns were created from the names and the address to normalize them by splitting, unpunctuating, abbreviating, unduplicating, etc.
These columns or groups of columns are compared, scored and ranked.
In this example, only those with scores greater than or equal to 4 and not tied with another are inserted into the actual identifiers table.


```SQL
SELECT DISTINCT chirp_id, 'health_lab' AS ss, 'newborn_screenings' AS st,
	'accession_kit_number' AS sc, accession_kit_number,
	'Matched to birth record with score of ' + CAST(score AS VARCHAR(10)) AS mm
INTO #temp_identifiers_link
FROM (

	SELECT chirp_id, accession_kit_number,
		birth_score + mom_birth_score + zip_score + address_score + num_score +
			last_name_score + first_name_score + mom_first_name_score AS score,
		RANK() OVER( PARTITION BY accession_kit_number ORDER BY
			birth_score + mom_birth_score + zip_score + address_score + num_score +
				last_name_score + first_name_score + mom_first_name_score DESC ) AS rank
	FROM (

		SELECT i.chirp_id, s.accession_kit_number,
			CASE WHEN b.bth_date = s.birth_date    THEN 1.0
				WHEN b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) THEN 0.5
				ELSE 0.0 END AS birth_score,
			CASE WHEN b.mom_dob = s.mom_birth_date THEN 1.0
				WHEN (b.mom_dob_year = s.mom_birth_date_year AND b.mom_dob_month = s.mom_birth_date_month) THEN 0.5
				WHEN (b.mom_dob_day  = s.mom_birth_date_day  AND b.mom_dob_month = s.mom_birth_date_month) THEN 0.5
				WHEN (b.mom_dob_year = s.mom_birth_date_year AND b.mom_dob_day   = s.mom_birth_date_day)   THEN 0.5
				ELSE 0.0 END AS mom_birth_score,
			CASE WHEN b._mom_rzip = s.zip_code     THEN 1.0 ELSE 0.0 END AS zip_score,
			CASE WHEN b._mom_address = s._address  THEN 1.0
				WHEN b._mom_address_pre = s._address_pre THEN 0.5
				WHEN b._mom_address_suf = s._address_suf THEN 0.5
				ELSE 0.0 END AS address_score,
			CASE WHEN b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf, s.patient_id_prex,
					s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi ) THEN 1.0
				WHEN s.patient_id LIKE '%' + b.inf_hospnum + '%' THEN 0.5
				WHEN b.inf_hospnum LIKE '%' + s.patient_id + '%' THEN 0.5
				ELSE 0.0 END AS num_score,
			CASE WHEN ( s._mom_surname IN ( b._mom_snam, b._mom_snam_pre, b._mom_snam_suf, b._maiden_n,
					b._maiden_n_pre, b._maiden_n_suf, b._name_sur, b._name_sur_pre, b._name_sur_suf )
				OR s._mom_surname_pre IN ( b._mom_snam, b._mom_snam_pre, b._mom_snam_suf, b._maiden_n,
					b._maiden_n_pre, b._maiden_n_suf, b._name_sur, b._name_sur_pre, b._name_sur_suf )
				OR s._mom_surname_suf IN ( b._mom_snam, b._mom_snam_pre, b._mom_snam_suf, b._maiden_n,
					b._maiden_n_pre, b._maiden_n_suf, b._name_sur, b._name_sur_pre, b._name_sur_suf )
				OR s._last_name IN ( b._mom_snam, b._mom_snam_pre, b._mom_snam_suf, b._maiden_n,
					b._maiden_n_pre, b._maiden_n_suf, b._name_sur, b._name_sur_pre, b._name_sur_suf )
				OR s._last_name_pre IN ( b._mom_snam, b._mom_snam_pre, b._mom_snam_suf, b._maiden_n,
					b._maiden_n_pre, b._maiden_n_suf, b._name_sur, b._name_sur_pre, b._name_sur_suf )
				OR s._last_name_suf IN ( b._mom_snam, b._mom_snam_pre, b._mom_snam_suf, b._maiden_n,
					b._maiden_n_pre, b._maiden_n_suf, b._name_sur, b._name_sur_pre, b._name_sur_suf )
				) THEN 1.0 ELSE 0.0 END AS last_name_score,
			CASE WHEN b._name_fir = s._first_name     THEN 0.5 ELSE 0.0 END AS first_name_score,
			CASE WHEN b._mom_fnam = s._mom_first_name THEN 1.0 ELSE 0.0 END AS mom_first_name_score
		FROM private.identifiers i
		JOIN vital.births b
			ON  i.source_id     = b.cert_year_num
			AND i.source_column = 'cert_year_num'
			AND i.source_table  = 'births'
			AND i.source_schema = 'vital'
		CROSS JOIN health_lab.newborn_screenings s
		LEFT JOIN private.identifiers i2
			ON  i2.source_id     = s.accession_kit_number
			AND i2.source_column = 'accession_kit_number'
			AND i2.source_table  = 'newborn_screenings'
			AND i2.source_schema = 'health_lab'
		WHERE b.bth_date_year = @year AND b.bth_date_month = @month
			AND i2.chirp_id IS NULL

	) AS computing_scores
	WHERE birth_score + mom_birth_score + zip_score + address_score + num_score +
		last_name_score + first_name_score + mom_first_name_score >= 4

) AS ranked
WHERE rank = 1;

INSERT INTO private.identifiers (
	chirp_id, source_schema, source_table, source_column, source_id, match_method )
	SELECT * FROM #temp_identifiers_link WHERE accession_kit_number NOT IN (
		SELECT accession_kit_number FROM #temp_identifiers_link
			GROUP BY accession_kit_number HAVING COUNT(1) > 1
	);
```



Extracting birth counts by quarter can be done in a single query with a collection of JOINs.

```SQL
SELECT 'Qtr ' + o1.value + ' ' + o2.value AS quarter,
	CASE WHEN (GROUPING(o2.value) = 0 AND GROUPING(o3.value) = 1) THEN 'All Births'
		WHEN o3.value = 'Yes' THEN 'Live Births'
		WHEN o3.value = 'No' THEN 'Stillbirths'
		ELSE o3.value
	END AS inf_liv,
	COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'birth_qtr'
	AND o2.concept = 'birth_yr' AND o2.value = '2015'
	AND o3.concept = 'inf_liv' 
GROUP BY o1.value, o2.value, o3.value WITH ROLLUP
HAVING o1.value IS NOT NULL AND o2.value IS NOT NULL  
ORDER BY o1.value, o2.value, o3.value 
```

And this will generate the desired table.


quarter | inf_liv | count
------- | ------- | -----
Qtr 1 2015 | All Births | 1307
Qtr 1 2015 | Stillbirths | 8
Qtr 1 2015 | Live Births | 1299
Qtr 2 2015 | All Births | 1335
Qtr 2 2015 | Stillbirths | 2
Qtr 2 2015 | Unknown | 1
Qtr 2 2015 | Live Births | 1332
Qtr 3 2015 | All Births | 1433
Qtr 3 2015 | Stillbirths | 5
Qtr 3 2015 | Live Births | 1428
Qtr 4 2015 | All Births | 1357
Qtr 4 2015 | Stillbirths | 2
Qtr 4 2015 | Live Births | 1355
