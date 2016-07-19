#### SQL Server Reports Queries




##### Birth Count by Sex and Quarter

```SQL
SELECT
	'Qtr ' + o1.value + ' ' + o2.value AS quarter,
	o3.value AS sex, COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'birth_qtr'
	AND o2.concept = 'birth_yr' AND o2.value = '2015'
	AND o3.concept = 'Sex'
GROUP BY o1.value, o2.value, o3.value
```


##### Event Count by Facility

```SQL
SELECT
	CASE WHEN (GROUPING(value) = 1) THEN 'Total'
		ELSE ISNULL(value, 'Name If Null')
	END AS gest_wks, COUNT(*) AS count
FROM dbo.observations
WHERE concept = 'gest_wks'
GROUP BY value
ORDER BY CAST(value AS INT) 
```

##### Event Count by Facility

```SQL
SELECT facility, event, count FROM (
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
) asdf
ORDER BY count DESC
```

##### Birth Count by APGAR 5 Score

```SQL
SELECT 
	CASE WHEN (GROUPING(value) = 1) THEN 'Total'
		ELSE ISNULL(value, 'Name If Null')
	END AS value, COUNT(*) AS count
FROM dbo.observations
WHERE concept = 'apgar_5'
	AND chirp_id IN (
		SELECT chirp_id FROM dbo.observations 
		WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value
ORDER BY CAST(value AS INT)
```

##### Birth Count by 500 gram Weight Grouping

```SQL
SELECT
	CASE WHEN (GROUPING(weight_group) = 1) THEN 'Total'
		ELSE ISNULL(weight_group, 'Name If Null')
	END AS weight_group, COUNT(*) AS count
FROM (
	SELECT CASE
			WHEN CAST(value AS FLOAT) > 6000 THEN '> 6000 g'
			WHEN CAST(value AS FLOAT) > 5500 THEN '5501 - 6000 g'
			WHEN CAST(value AS FLOAT) > 5000 THEN '5001 - 5500 g'
			WHEN CAST(value AS FLOAT) > 4500 THEN '4501 - 5000 g'
			WHEN CAST(value AS FLOAT) > 4000 THEN '4001 - 4500 g'
			WHEN CAST(value AS FLOAT) > 3500 THEN '3501 - 4000 g'
			WHEN CAST(value AS FLOAT) > 3000 THEN '3001 - 3500 g'
			WHEN CAST(value AS FLOAT) > 2500 THEN '2501 - 3000 g'
			WHEN CAST(value AS FLOAT) > 2000 THEN '2001 - 2500 g'
			WHEN CAST(value AS FLOAT) > 1500 THEN '1501 - 2000 g'
			WHEN CAST(value AS FLOAT) > 1000 THEN '1001 - 1500 g'
			WHEN CAST(value AS FLOAT) >  500 THEN '501 - 1000 g'
			WHEN CAST(value AS FLOAT) <= 500 THEN '0 - 500 g'
			ELSE 'UNKNOWN'
		END AS weight_group
	FROM dbo.observations o1
	WHERE concept = 'DEM:Weight'
		AND source_schema = 'vital'
		AND source_table = 'births'
		AND source_table = 'births'
		AND units = 'grams'
	) temp
GROUP BY weight_group
```

##### Birth Count by 1000 gram Weight Grouping

```SQL
SELECT
	CASE WHEN (GROUPING(weight_group) = 1) THEN 'Total'
		ELSE ISNULL(weight_group, 'Name If Null')
	END AS weight_group, COUNT(*) AS count
FROM (
	SELECT CASE
			WHEN CAST(value AS FLOAT) > 6000 THEN '6000 - .... g'
			WHEN CAST(value AS FLOAT) > 5000 THEN '5001 - 6000 g'
			WHEN CAST(value AS FLOAT) > 4000 THEN '4001 - 5000 g'
			WHEN CAST(value AS FLOAT) > 3000 THEN '3001 - 4000 g'
			WHEN CAST(value AS FLOAT) > 2000 THEN '2001 - 3000 g'
			WHEN CAST(value AS FLOAT) > 1000 THEN '1001 - 2000 g'
			WHEN CAST(value AS FLOAT)<= 1000 THEN '0 - 1000 g'
			ELSE 'UNKNOWN'
		END AS weight_group
	FROM dbo.observations o1
	WHERE concept = 'DEM:Weight'
		AND source_schema = 'vital'
		AND source_table = 'births'
		AND source_table = 'births'
		AND units = 'grams'
	) temp
GROUP BY weight_group
```

