### CHIRP Proof of Concept Metrics 20160518

#### Raw Data Import and General Analysis

##### Raw file analysis and import

2 raw text csv files containing all of 2015 and a few weeks of 2016 were made available for analysis.

```
> ls -l *.csv.psv
5557555 Washoe_2015.csv.psv
 249022 Washoe_2016a.csv.psv

> wc -l *.csv.psv
   5433 Washoe_2015.csv.psv
    239 Washoe_2016a.csv.psv
   5672 total
```

This raw data set is only for Washoe County and the 2 files contain a total of 5670 records. The number above includes the 2 header rows and thus shows 5672.

Ultimately, I was forced to convert these files to Pipe Separated Values as the content contained commas and BULK INSERT does not discriminate. A comma is a comma, regardless of whether it is in or in between the data. My attempts to use SSIS were just as fruitless as it continually attempted to force conflicting types on the incoming and outgoing data, even though it chose both!

```SQL
DECLARE @bulk_cmd VARCHAR(1000) = 'BULK INSERT vital.bulk_insert_births
FROM ''C:\Users\gwendt\Desktop\Data\NSBR\Washoe_2015.csv.psv''
WITH (
  FIELDTERMINATOR = ''|'',
  ROWTERMINATOR = '''+CHAR(10)+''',
  FIRSTROW = 2,
  TABLOCK
)';
EXEC(@bulk_cmd);

SET @bulk_cmd = 'BULK INSERT vital.bulk_insert_births
FROM ''C:\Users\gwendt\Desktop\Data\NSBR\Washoe_2016a.csv.psv''
WITH (
  FIELDTERMINATOR = ''|'',
  ROWTERMINATOR = '''+CHAR(10)+''',
  FIRSTROW = 2,
  TABLOCK
)';
EXEC(@bulk_cmd);
```


##### Raw Imported Records Analysis

Total number of records matches that expected number.

```SQL
SELECT COUNT(*) FROM vital.births

=> 5670
```


This table with these records takes up about 11MB of disk space.

```SQL
CREATE TABLE #Result(
	name VARCHAR(255), rows INT, reserved VARCHAR(255),
	data VARCHAR(255), index_size VARCHAR(255), unused VARCHAR(255) )
INSERT #Result EXEC sp_spaceused 'vital.births'
SELECT data FROM #Result
DROP TABLE #Result

=> 10856 KB
```


The data set spans January 1, 2015 to January 20, 2016, as expected.

```SQL
SELECT TOP 1 bth_date FROM vital.births
ORDER BY bth_date ASC

=> 1/1/2015
```

```SQL
SELECT TOP 1 bth_date FROM vital.births
ORDER BY bth_date DESC

=> 1/20/2016
```



##### Possible Unique Identifiers

In addition to the fields received, and the computed cert_year_num field, I have created two additional fields. The imported_at field to birth table to record when it was imported into our table. It defaults to the record creation time and will be imported to the observations table as downloaded_at. And the imported_to_dw boolean field to flag if the record has been imported to the warehouse. It defaults to FALSE. I manually set it to TRUE after import.
Create a CHIRP_ID for each

```SQL
INSERT INTO private.identifiers ( chirp_id, source_schema,
		source_table, source_column, source_id )
	SELECT private.create_unique_chirp_id(), 'vital', 'births',
		'cert_year_num', cert_year_num
	FROM vital.births b WHERE b.imported_to_dw = 'FALSE';

SELECT COUNT(*) FROM private.identifiers

=> 5670
```

##### Import all records to Observations Fact Table

```SQL
INSERT INTO dbo.observations
	(chirp_id, provider_id, started_at, concept, value, units,
		source_schema, source_table, downloaded_at)
	SELECT chirp_id, provider_id, started_at,
		cav.concept, cav.value, cav.units,
		source_schema, source_table, downloaded_at
	FROM (
		SELECT i.chirp_id, bth_date AS started_at,
			0 AS provider_id,
			'vital' AS source_schema,
			'births' AS source_table,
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
		( 'DEM:DOB',
			CAST(CAST(bth_date AS DATE) AS VARCHAR), NULL ),
		( 'DEM:Sex', bin.decode('vital','births','sex',sex), NULL ),
		( 'inf_liv',
			bin.decode('vital','births', 'inf_liv',inf_liv), NULL ),
		( 'gest_wks', CAST(gest_wks AS VARCHAR), NULL ),
		( 'apgar_5',  CAST(apgar_5 AS VARCHAR), NULL ),
		( 'apgar_10', CAST(apgar_10 AS VARCHAR), NULL ),
	-- Most of the 383 fields are imported like these examples above
	-- Nothing identifiable
	-- Plus some computed values
		('birth_qtr', CAST(DATEPART(q,bth_date) AS VARCHAR(255)),NULL),
		('DEM:Weight', CAST(
			bin.weight_from_lbs_and_oz( lbs, oz ) AS VARCHAR(255)), 'lbs')
	) cav ( concept, value, units )
WHERE cav.value IS NOT NULL
```

This particular import yielded over 1.5 million records.

```SQL
SELECT COUNT(*) FROM dbo.observations

=> -------
```

Then they are marked as imported so they are ignored during future imports.

```SQL
UPDATE b
  SET imported_to_dw = 'TRUE'
  FROM vital.births b
  JOIN private.identifiers i
    ON  i.source_id     = b.cert_year_num
    AND i.source_column = 'cert_year_num'
    AND i.source_table  = 'births'
    AND i.source_schema = 'vital'
  WHERE imported_to_dw = 'FALSE'
    AND i.id IS NOT NULL
```

The import code above is done with a single call and takes about 4 minutes for this sample.

```SQL
EXEC bin.import_into_data_warehouse
```


#### Metrics





Births Per Quarter Per Facility

```SQL
SELECT
	CASE WHEN (GROUPING(o1.value) = 1) THEN 'total'
		ELSE o1.value
	END AS living,
	CASE WHEN (GROUPING(o2.value) = 1) THEN 'total'
		ELSE o2.value
	END AS quarter,
	CASE WHEN (GROUPING(o3.value) = 1) THEN 'total'
		ELSE o3.value
	END AS year,
	CASE WHEN (GROUPING(o4.value) = 1) THEN 'total'
		ELSE o4.value
	END AS facility,
	COUNT(*) AS count,
	( 5 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
WHERE o1.concept = 'inf_liv'
	AND o2.concept = 'birth_qtr'
	AND o3.concept = 'birth_yr' AND o3.value = '2015'
	AND o4.concept = 'facility'
GROUP BY o1.value, o2.value, o3.value, o4.value
WITH ROLLUP
```





Births in Washoe County ( All, Live, Still per Quarter ) Complicated

Deliveries by Facility ( Number of Deliveries by facility per quarter )

```SQL
SELECT
	'Qtr ' + o1.value + ' ' + o2.value AS quarter,
	o3.value AS facility,
	COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'birth_qtr'
	AND o2.concept = 'birth_yr' AND o2.value = '2015'
	AND o3.concept = 'facility'
GROUP BY o1.value, o2.value, o3.value
ORDER BY o3.value, o1.value, o2.value
```








These "percents" are of the whole. When intending it as percentages of partials
like per-quarter here, they are wrong.

Number of Births by Sex ( Births per quarter )

```SQL
SELECT
	'Qtr ' + o1.value + ' ' + o2.value AS quarter,
	o3.value AS sex,
	COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'birth_qtr'
	AND o2.concept = 'birth_yr' AND o2.value = '2015'
	AND o3.concept = 'Sex'
GROUP BY o1.value, o2.value, o3.value
ORDER BY o3.value, o1.value, o2.value
```






Distribution of Birth Weights by Weight Group for Year ( Percent per weight group )

Rate of low birth weight per quarter ( Percent Births per Quarter )

Number of newborns transferred in ??????

Admissions to NICU ( Number of Admissions per Quarter )

Number of Adverse Events per time period ( Top 8 Events: anomalies, abnormal conditions (antibiotics, surfactants, birth injury, mecvo,hyaline, fetal alcohol syndrome, anemia, seizure) and by facility


