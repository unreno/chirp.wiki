### CHIRP Proof of Concept Metrics 2 (20160517)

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



##### Additional Fields

In addition to the fields received, and the computed cert_year_num field, I have created two additional fields. The imported_at field to birth table to record when it was imported into our table. It defaults to the record creation time and will be imported to the observations table as downloaded_at. And the imported_to_dw boolean field to flag if the record has been imported to the warehouse. It defaults to FALSE. I manually set it to TRUE after import.


##### Identify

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

=> 1702586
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


##### Births in Washoe County per Quarter per Living

```SQL
SELECT inf_liv,
	ISNULL([Qtr 1 2015],0) AS [Qtr 1 2015], 
	ISNULL([Qtr 2 2015],0) AS [Qtr 2 2015], 
	ISNULL([Qtr 3 2015],0) AS [Qtr 3 2015], 
	ISNULL([Qtr 4 2015],0) AS [Qtr 4 2015]
FROM ( SELECT
		'Qtr ' + o1.value + ' ' + o2.value AS quarter,
		CASE WHEN (GROUPING(o3.value) = 1) THEN 'All Births'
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
) up
PIVOT ( SUM(count) FOR quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt
ORDER BY inf_liv
```

![Births](https://github.com/unreno/chirp/wiki/metrics-images/20160518-births.png)

inf_liv | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
------- | ---------- | ---------- | ---------- | ----------
All Births | 1307 | 1335 | 1433 | 1357
Live Births | 1299 | 1332 | 1428 | 1355
Stillbirths | 8 | 2 | 5 | 2
Unknown | 0 | 1 | 0 | 0


```SQL
SELECT inf_liv,
	ISNULL([Qtr 1 2015],0) AS [Qtr 1 2015], 
	ISNULL([Qtr 2 2015],0) AS [Qtr 2 2015], 
	ISNULL([Qtr 3 2015],0) AS [Qtr 3 2015], 
	ISNULL([Qtr 4 2015],0) AS [Qtr 4 2015]
FROM ( SELECT
		'Qtr ' + o1.value + ' ' + o2.value AS quarter,
		CASE WHEN (GROUPING(o3.value) = 1) THEN 'All Births'
			WHEN o3.value = 'Yes' THEN 'Live Births'
			WHEN o3.value = 'No' THEN 'Stillbirths'
			ELSE o3.value
		END AS inf_liv,
		2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER(PARTITION BY o1.value, o2.value) AS [percent]
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_qtr'
		AND o2.concept = 'birth_yr' AND o2.value = '2015'
		AND o3.concept = 'inf_liv'
	GROUP BY o1.value, o2.value, o3.value WITH ROLLUP
) up
PIVOT ( SUM([percent]) FOR quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt
ORDER BY inf_liv
```

inf_liv | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
------- | ---------- | ---------- | ---------- | ----------
All Births | 100.00000000000 | 100.00000000000 | 100.00000000000 | 100.00000000000
Live Births | 99.38791124713 | 99.77528089887 | 99.65108164689 | 99.85261606484
Stillbirths | 0.61208875286 | 0.14981273408 | 0.34891835310 | 0.14738393515
Unknown | 0.00000000000 | 0.07490636704 | 0.00000000000 | 0.00000000000









##### Deliveries by Facility ( Number of Deliveries by facility per quarter )

```SQL
SELECT facility,
	ISNULL([Qtr 1 2015],0) AS [Qtr 1 2015], 
	ISNULL([Qtr 2 2015],0) AS [Qtr 2 2015], 
	ISNULL([Qtr 3 2015],0) AS [Qtr 3 2015], 
	ISNULL([Qtr 4 2015],0) AS [Qtr 4 2015]
FROM ( SELECT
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
) up
PIVOT ( SUM(count) FOR quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt
ORDER BY facility
```

![Deliveries by Facility](https://github.com/unreno/chirp/wiki/metrics-images/20160518-by-facility.png)

facility | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
-------- | ---------- | ---------- | ---------- | ----------
Banner Churchill Community Hospital | 0 | 1 | 0 | 1
Carson Tahoe Regional Medical Center | 10 | 22 | 11 | 13
Centennial Hills Hospital Medical Center | 1 | 0 | 0 | 0
Home | 14 | 16 | 18 | 19
Humboldt General Hospital | 1 | 0 | 0 | 0
Other | 2 | 1 | 0 | 0
Renown Regional Medical Center | 833 | 820 | 912 | 867
St. Mary's Regional Medical Center | 446 | 474 | 489 | 454
Summerlin Hospital Medical Center | 0 | 0 | 1 | 0
Sunrise Hospital Medical Center | 0 | 1 | 2 | 2
University Medical Center | 0 | 0 | 0 | 1









##### Number of Births by Sex ( Births per quarter )

```SQL
SELECT sex, [Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]
FROM ( SELECT
		'Qtr ' + o1.value + ' ' + o2.value AS quarter,
		o3.value AS sex, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_qtr'
		AND o2.concept = 'birth_yr' AND o2.value = '2015'
		AND o3.concept = 'Sex'
	GROUP BY o1.value, o2.value, o3.value
) up
PIVOT ( SUM(count) FOR quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt
ORDER BY sex
```

![Births by Sex](https://github.com/unreno/chirp/wiki/metrics-images/20160518-births-by-sex.png)

sex | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
--- | ---------- | ---------- | ---------- | ----------
Female | 650 | 636 | 710 | 669
Male | 657 | 699 | 723 | 688

```SQL
SELECT sex, [Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]
FROM ( SELECT
		'Qtr ' + o1.value + ' ' + o2.value AS quarter,
		o3.value AS sex,
		COUNT(*) * 100. / SUM(COUNT(*)) OVER(PARTITION BY o1.value, o2.value) AS [percent]
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_qtr'
		AND o2.concept = 'birth_yr' AND o2.value = '2015'
		AND o3.concept = 'Sex'
	GROUP BY o1.value, o2.value, o3.value
) up
PIVOT ( SUM([percent]) for quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt
ORDER BY sex
```

sex | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
--- | ---------- | ---------- | ---------- | ----------
Female | 49.73221117061 | 47.64044943820 | 49.54640614096 | 49.29992630803
Male | 50.26778882938 | 52.35955056179 | 50.45359385903 | 50.70007369196



##### Distribution of Birth Weights by Weight Group for Year ( Percent per weight group )

This requested data is more specific than the bwt_grp field so must calculate.

```SQL
SELECT
	CASE WHEN (GROUPING(weight_group) = 1) THEN 'Total'
		ELSE ISNULL(weight_group, 'Name If Null')
	END AS weight_group, COUNT(*) AS count, 
	( COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
	FROM (
		SELECT CASE
			WHEN CAST(value AS FLOAT) > 12.12 THEN '> 5500 g'
			WHEN CAST(value AS FLOAT) <= 12.12 
				AND CAST(value AS FLOAT) > 9.92 THEN '4500 - 5500 g'
			WHEN CAST(value AS FLOAT) <= 9.92
				AND CAST(value AS FLOAT) > 7.72 THEN '3500 - 4499 g'
			WHEN CAST(value AS FLOAT) <= 7.72
				AND CAST(value AS FLOAT) > 5.51 THEN '2500 - 3499 g'
			WHEN CAST(value AS FLOAT) <= 5.51
				AND CAST(value AS FLOAT) >= 3.3 THEN '1500 - 2499 g'
			WHEN CAST(value AS FLOAT) < 3.3 THEN '< 1499 g'
			ELSE 'Low'
		END AS weight_group
		FROM dbo.observations o1
		WHERE concept = 'DEM:Weight'
			AND source_schema = 'vital'
			AND source_table = 'births'
	) temp
GROUP BY weight_group
```

The additional conditions of source_schema and source_table potentially required as the concept of DEM:Weight is not unique to birth data. Not needed now, but in future would be.

weight_group | count | percent
------------ | ----- | -------
< 1499 g | 72 | 1.26984127
1500 - 2499 g | 404 | 7.125220459
2500 - 3499 g | 3545 | 62.52204586
3500 - 4499 g | 1605 | 28.30687831
4500 - 5500 g | 42 | 0.7407407407
> 5500 g | 2 | 0.0352733686

    
![Birth Weight Distribution](https://github.com/unreno/chirp/wiki/metrics-images/20160518-birth-weight-distribution.png)












##### Rate of low birth weight per quarter ( Percent Births per Quarter )

```SQL
SELECT weight_group, [Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]
FROM ( 
	SELECT quarter, weight_group, [percent]
	FROM (
		SELECT quarter, weight_group, 
			COUNT(*) * 100. / SUM(COUNT(*)) OVER(PARTITION BY quarter) AS [percent]
		FROM (
			SELECT 'Qtr ' + o1.value + ' ' + o2.value AS quarter,
				CASE WHEN o3.value = 'Very Low Birth Weight (<1.500g)'
						OR o3.value = 'Low Birth Weight (>=1,500g, <2,500g)'
					THEN 'Low / Very Low Birth Weight (<2,500g)'
				ELSE o3.value
				END AS weight_group
			FROM dbo.observations o1
			JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			WHERE o1.concept = 'birth_qtr'
				AND o2.concept = 'birth_yr' AND o2.value = '2015'
				AND o3.concept = 'bwt_grp'
		) temp1
		GROUP BY quarter, weight_group
		UNION
		SELECT 'Qtr ' + o1.value + ' ' + o2.value AS quarter,
			o3.value AS weight_group, 
			COUNT(*) * 100. / SUM(COUNT(*)) OVER(PARTITION BY o1.value, o2.value) AS [percent]
		FROM dbo.observations o1
		JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
		JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
		WHERE o1.concept = 'birth_qtr'
			AND o2.concept = 'birth_yr' AND o2.value = '2015'
			AND o3.concept = 'bwt_grp'
		GROUP BY o1.value, o2.value, o3.value
	) temp3
	WHERE weight_group NOT LIKE 'Normal%'
) base
PIVOT ( SUM( [percent] ) for quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt
```

![Low Birth Weights](https://github.com/unreno/chirp/wiki/metrics-images/20160518-low-birth-weights.png)

weight_group | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
------------ | ---------- | ---------- | ---------- | ----------
Low / Very Low Birth Weight (<2,500g) | 8.951798011 | 8.838951311 | 8.094905792 | 7.369196758
Low Birth Weight (>=1,500g, <2,500g) | 7.498087223 | 7.715355805 | 6.420097697 | 6.632277082
Very Low Birth Weight (<1.500g) | 1.453710788 | 1.123595506 | 1.674808095 | 0.7369196758










##### Number of Newborns Transferred In

inf_trans doesn't specify if transferred in or out. How to determine?

Regardless, if this is the correct field, only 1 record is 'Yes'.
Not the most exciting graph.
If the correct field is mom_trans, only 5 records are 'Yes'.
That's a bit more worthy, but not really.

```SQL
SELECT facility, 
	ISNULL([Qtr 1 2015],0) AS [Qtr 1 2015], 
	ISNULL([Qtr 2 2015],0) AS [Qtr 2 2015], 
	ISNULL([Qtr 3 2015],0) AS [Qtr 3 2015], 
	ISNULL([Qtr 4 2015],0) AS [Qtr 4 2015]
FROM ( SELECT
		'Qtr ' + o1.value + ' ' + o2.value AS quarter,
		o3.value AS facility, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
	WHERE o1.concept = 'birth_qtr'
		AND o2.concept = 'birth_yr' AND o2.value = '2015'
		AND o3.concept = 'facility'
		AND o4.concept = 'inf_trans' AND o4.value = 'Yes'
	GROUP BY o1.value, o2.value, o3.value
) base
PIVOT ( SUM( count ) FOR quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt 
```

facility | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
-------- | ---------- | ---------- | ---------- | ----------
Home | 1 | 0 | 0 | 0

Only 1. Not a worthy graph. This doesn't feel right.







##### Admissions to NICU ( Number of Admissions per Quarter per Facility )

```SQL
SELECT facility, 
	ISNULL([Qtr 1 2015],0) AS [Qtr 1 2015], 
	ISNULL([Qtr 2 2015],0) AS [Qtr 2 2015], 
	ISNULL([Qtr 3 2015],0) AS [Qtr 3 2015], 
	ISNULL([Qtr 4 2015],0) AS [Qtr 4 2015]
FROM ( SELECT
		'Qtr ' + o1.value + ' ' + o2.value AS quarter,
		o3.value AS facility, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
	WHERE o1.concept = 'birth_qtr'
		AND o2.concept = 'birth_yr' AND o2.value = '2015'
		AND o3.concept = 'facility'
		AND o4.concept = 'ac_nicu' AND o4.value = 'Yes'
	GROUP BY o1.value, o2.value, o3.value
) base
PIVOT ( SUM( count ) FOR quarter IN (
	[Qtr 1 2015], [Qtr 2 2015], [Qtr 3 2015], [Qtr 4 2015]) ) AS pvt 
```

![Births by NICU](https://github.com/unreno/chirp/wiki/metrics-images/20160518-births-by-nicu.png)

facility | Qtr 1 2015 | Qtr 2 2015 | Qtr 3 2015 | Qtr 4 2015
-------- | ---------- | ---------- | ---------- | ----------
Home | 1 | 3 | 0 | 1
Renown Regional Medical Center | 60 | 46 | 63 | 61
St. Mary's Regional Medical Center | 41 | 52 | 47 | 38
Sunrise Hospital Medical Center | 0 | 1 | 1 | 2



##### Number of Adverse Events per time period 

( Top 8 Events: anomalies, abnormal conditions (antibiotics, surfactants, birth injury, meco, hyaline, fetal alcohol syndrome, anemia, seizure) and by facility


```SQL
SELECT facility, 
	ISNULL(Seizure,0) AS Seizure,
	ISNULL(Anemia,0) AS Anemia, 
	ISNULL([Fetal Alcohol],0) AS [Fetal Alcohol], 
	ISNULL(Hyaline,0) AS Hyaline, 
	ISNULL(Meconium,0) AS Meconium, 
	ISNULL([Birth Injury],0) AS [Birth Injury], 
	ISNULL(Surfactant,0) AS Surfactant,
	ISNULL(Antisepis,0) AS Antisepis
FROM ( 

SELECT
		o2.value AS facility, 'Antisepis' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_antisepis' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Surfactant' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_surf' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Birth Injury' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_bthinjury' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Meconium' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_mecon' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Hyaline' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_hyaline' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Fetal Alcohol' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_fas' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Anemia' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_anemia' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
UNION
SELECT
		o2.value AS facility, 'Seizure' AS event, COUNT(*) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'birth_yr' AND o1.value = '2015'
		AND o2.concept = 'facility'
		AND o3.concept = 'ac_seizures' AND o3.value = 'Yes'
	GROUP BY o1.value, o2.value
) base
PIVOT ( SUM( count ) FOR event IN ( 
	Antisepis, Surfactant, [Birth Injury], Meconium, 
	Hyaline, [Fetal Alcohol], Anemia, Seizure ) ) AS pvt 
```

![Births by NICU](https://github.com/unreno/chirp/wiki/metrics-images/20160518-adverse-events.png)

facility | Seizure | Anemia | Fetal Alcohol | Hyaline | Meconium | Birth Injury | Surfactant | Antisepis
-------- | ------- | ------ | ------------- | ------- | -------- | ------------ | ---------- | ---------
Carson Tahoe Regional Medical Center | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1
Home | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1
Renown Regional Medical Center | 0 | 9 | 0 | 65 | 6 | 1 | 0 | 44
St. Mary's Regional Medical Center | 0 | 3 | 0 | 64 | 2 | 2 | 24 | 9

