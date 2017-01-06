### SQL Server Reports Queries

SQL Server Reports don't seem to work on Chrome. Using this [bookmarklet](javascript:document.styleSheets[0].addRule("div","overflow: visible !important;",1);) will fix this issue, but needs to be run each time which is a pain. Thanks MS. Trying to convince the System Administration to add this code to the server stylesheet.


Sorting! Sometimes SSRS likes to sort by itself and ignore your ORDER BY.
Double click the full chart.
This will open a little menu to the right, sometimes BEHIND the property menu.
Click the Down Arrow to the right of the variable in the Category Group to go to Category Group Properties.
Click on Sorting on the left, then delete whatever column it has added.
Sometimes, you'll delete it then when you come back, its there again.
Pain.

Report Server ... http://wolfcloud1076:80/ReportServer
That's irrelevant as "Publishing" this way doesn't work well.
Just visit http://wolfcloud1076/Reports and upload the .rdl file(s).
Boom!

This even seems to work on Chrome!



*	[Birth Count by Sex and Quarter](#birth-count-by-sex-and-quarter)
*	[Gestation Weeks](#gestation-weeks)
*	[Event Count by Facility](#event-count-by-facility)
*	[Birth Count by APGAR 5 Score](#birth-count-by-apgar-5-score)
*	[Birth Count by 500 gram Weight Grouping](#birth-count-by-500-gram-weight-grouping)
*	[Birth Count by 1000 gram Weight Grouping](#birth-count-by-1000-gram-weight-grouping)
*	[Birth Count by Zip](#birth-count-by-zip)
*	[Birth Count by SourcePay](#birth-count-by-sourcepay)
*	[Birth Count by Birth Route](#birth-count-by-birth-route)
*	[Average Birth Weight Grouped by Tobacco Use](#average-birth-weight-grouped-by-tobacco-use)
*	[Average Birth Weight Grouped by Tobacco, Alcohol and Drug Use](#average-birth-weight-grouped-by-tobacco-alcohol-and-drug-use)
*	[Birth Weight to Weeks Gestation](#birth-weight-to-weeks-gestation)
*	[Birth Weight to Days Gestation](#birth-weight-to-days-gestation)
*	[Birth Count by Condition Status](#birth-count-by-condition-status)
*	[Birth Count By Anomalie](#birth-count-by-anomalie)
*	[Birth Count By Abnormal Condition](#birth-count-by-abnormal-condition)
*	[Birth Count By Condition](#birth-count-by-condition)
*	[Birth Count by Sex and Month](#birth-count-by-sex-and-month)
*	[Birth Weight to Drinks per Week](#birth-weight-to-drinks-per-week)
*	[Birth Weight to Cigarettes Smoked](#birth-weight-to-cigarettes-smoked)
*	[Birth Count By Event and Facility](#birth-count-by-event-and-facility)
*	[Preliminary WebIZ Immunization Counts](#preliminary-webiz-immunization-counts)
*	[Pre-imported WebIZ Immunization Counts](#pre-imported-webiz-immunization-counts)
*	[Imported WebIZ Immunization Counts](#imported-webiz-immunization-counts)

##### Table of Contents Creation

```BASH
awk '(/^#### /){gsub(/^#### /,"",$0);l=$0;gsub(/\s/,"-",l);gsub(/,/,"",l);print "*\t["$0"](#"tolower(l)")"}' SSRS-Queries.md
```



#### Birth Count by Sex and Quarter

This first query is no longer valid as is as birth_qtr and birth_yr
are not included. Would need to extract these from DEM:DOB

```SQL
SELECT
	'Qtr ' + o1.value + ' ' + o2.value AS quarter,
	o3.value AS sex, COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'birth_qtr'
	AND o2.concept = 'birth_yr'
	AND o3.concept = 'Sex'
GROUP BY o1.value, o2.value, o3.value
ORDER BY o2.value ASC, o1.value ASC
```

Uglier, but only 1 JOIN.

```SQL
SELECT
	'Qtr ' + CAST(DATEPART(qq,o1.value) AS VARCHAR(1)) + ' ' +
		CAST(DATEPART(yy,o1.value) AS VARCHAR(4)) AS quarter,
	o2.value AS sex, COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB'
	AND o2.concept = 'Sex'
GROUP BY DATEPART(qq,o1.value), DATEPART(yy,o1.value), o2.value
ORDER BY DATEPART(yy,o1.value), DATEPART(qq,o1.value)
```


#### Gestation Weeks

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

#### Event Count by Facility

This is no longer valid as birth_yr is not its own field.
Could do this by changing WHERE conditions to ....
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(yy,o1.value) = '2015'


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

#### Birth Count by APGAR 5 Score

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

#### Birth Count by 500 gram Weight Grouping

```SQL
SELECT
	CASE WHEN (GROUPING(weight_group) = 1) THEN 'Total'
		ELSE ISNULL(weight_group, 'Name If Null')
	END AS weight_group, COUNT(*) AS count
FROM (
	SELECT CASE
			WHEN CAST(value AS INT) > 6000 THEN '> 6000 g'
			WHEN CAST(value AS INT) > 5500 THEN '5501 - 6000 g'
			WHEN CAST(value AS INT) > 5000 THEN '5001 - 5500 g'
			WHEN CAST(value AS INT) > 4500 THEN '4501 - 5000 g'
			WHEN CAST(value AS INT) > 4000 THEN '4001 - 4500 g'
			WHEN CAST(value AS INT) > 3500 THEN '3501 - 4000 g'
			WHEN CAST(value AS INT) > 3000 THEN '3001 - 3500 g'
			WHEN CAST(value AS INT) > 2500 THEN '2501 - 3000 g'
			WHEN CAST(value AS INT) > 2000 THEN '2001 - 2500 g'
			WHEN CAST(value AS INT) > 1500 THEN '1501 - 2000 g'
			WHEN CAST(value AS INT) > 1000 THEN '1001 - 1500 g'
			WHEN CAST(value AS INT) >  500 THEN '501 - 1000 g'
			WHEN CAST(value AS INT) <= 500 THEN '0 - 500 g'
			ELSE 'UNKNOWN'
		END AS weight_group
	FROM dbo.observations o1
	WHERE concept = 'DEM:Weight'
		AND source_schema = 'vital'
		AND source_table = 'births'
		AND units = 'grams'
	) temp
GROUP BY weight_group
```

#### Birth Count by 1000 gram Weight Grouping

```SQL
SELECT
	CASE WHEN (GROUPING(weight_group) = 1) THEN 'Total'
		ELSE ISNULL(weight_group, 'Name If Null')
	END AS weight_group, COUNT(*) AS count
FROM (
	SELECT CASE
			WHEN CAST(value AS INT) > 6000 THEN '> 6000 g'
			WHEN CAST(value AS INT) > 5000 THEN '5001 - 6000 g'
			WHEN CAST(value AS INT) > 4000 THEN '4001 - 5000 g'
			WHEN CAST(value AS INT) > 3000 THEN '3001 - 4000 g'
			WHEN CAST(value AS INT) > 2000 THEN '2001 - 3000 g'
			WHEN CAST(value AS INT) > 1000 THEN '1001 - 2000 g'
			WHEN CAST(value AS INT)<= 1000 THEN '<= 1000 g'
			ELSE 'UNKNOWN'
		END AS weight_group
	FROM dbo.observations o1
	WHERE concept = 'DEM:Weight'
		AND source_schema = 'vital'
		AND source_table = 'births'
		AND units = 'grams'
	) temp
GROUP BY weight_group
ORDER BY CASE
	WHEN weight_group = '> 6000 g' THEN 7
	WHEN weight_group = '5001 - 6000 g' THEN 6
	WHEN weight_group = '4001 - 5000 g' THEN 5
	WHEN weight_group = '3001 - 4000 g' THEN 4
	WHEN weight_group = '2001 - 3000 g' THEN 3
	WHEN weight_group = '1001 - 2000 g' THEN 2
	WHEN weight_group = '<= 1000 g' THEN 1
	ELSE 8
END
```

The manual sort at the end is needed as Microsoft tries to help by sorting alphabetically.




#### Birth Count by Zip

```SQL
SELECT
	CASE WHEN (GROUPING(value) = 1) THEN 'Total'
		ELSE ISNULL(value, 'Name If Null')
	END AS value, COUNT(*) AS count
FROM dbo.observations
WHERE concept = 'DEM:ZIP'
	AND source_schema = 'vital'
	AND source_table = 'births'
GROUP BY value
ORDER BY CAST(value AS INT)
```

There are enough zip codes that this is icky.




#### Birth Count by SourcePay

```SQL
SELECT
	CASE WHEN (GROUPING(value) = 1) THEN 'Total'
		ELSE ISNULL(value, 'Name If Null')
	END AS value, COUNT(*) AS count
FROM dbo.observations
WHERE concept = 'source_pay'
	AND source_schema = 'vital'
	AND source_table = 'births'
GROUP BY value
ORDER BY count DESC
```





#### Birth Count by Birth Route

```SQL
SELECT
	CASE WHEN (GROUPING(value) = 1) THEN 'Total'
		ELSE ISNULL(value, 'Name If Null')
	END AS value, COUNT(*) AS count
FROM dbo.observations
WHERE concept = 'bth_route'
	AND source_schema = 'vital'
	AND source_table = 'births'
GROUP BY value
ORDER BY count DESC
```


#### Average Birth Weight Grouped by Tobacco Use

```SQL
SELECT
	AVG(CAST(o1.value AS INT)) AS birth_weight,
	o2.value AS tobacco_use
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
		AND o1.source_schema = 'vital'
		AND o1.source_table = 'births'
		AND o1.units = 'grams'
	AND o2.concept = 'tobacco'
		AND o2.source_schema = 'vital'
		AND o2.source_table = 'births'
GROUP BY o2.value
ORDER BY CASE
	WHEN o1.value = 'Yes' THEN 1
	WHEN o1.value = 'No'  THEN 2
	WHEN o1.value = 'Unknown' THEN 3
	ELSE 4
END
```

#### Average Birth Weight Grouped by Tobacco, Alcohol and Drug Use

```SQL
SELECT * FROM (
SELECT
	o2.value AS usage,
	'tobacco' AS substance,
	AVG(CAST(o1.value AS INT)) AS birth_weight
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
		AND o1.source_schema = 'vital'
		AND o1.source_table = 'births'
		AND o1.units = 'grams'
	AND o2.concept = 'tobacco'
		AND o2.source_schema = 'vital'
		AND o2.source_table = 'births'
GROUP BY o2.value
	UNION
SELECT
	o2.value AS usage,
	'alcohol' AS substance,
	AVG(CAST(o1.value AS INT)) AS birth_weight
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
		AND o1.source_schema = 'vital'
		AND o1.source_table = 'births'
		AND o1.units = 'grams'
	AND o2.concept = 'alcohol'
		AND o2.source_schema = 'vital'
		AND o2.source_table = 'births'
GROUP BY o2.value
	UNION
SELECT
	o2.value AS usage,
	'drugs' AS substance,
	AVG(CAST(o1.value AS INT)) AS birth_weight
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
		AND o1.source_schema = 'vital'
		AND o1.source_table = 'births'
		AND o1.units = 'grams'
	AND o2.concept = 'drug_use'
		AND o2.source_schema = 'vital'
		AND o2.source_table = 'births'
GROUP BY o2.value

) a
ORDER BY CASE
	WHEN usage = 'Yes' THEN 1
	WHEN usage = 'No'  THEN 2
	WHEN usage = 'Unknown' THEN 3
	ELSE 4
END
```




#### Birth Weight to Weeks Gestation

Put chirp_id as the category and Sum(Weight) as the data field.
Then Right Click Sum(Weight), choose Series Properties and add Weeks as the Category Field.

https://blogs.msdn.microsoft.com/seanboon/2009/06/03/working-with-xy-scatter-charts-in-reporting-services-2008/


```SQL
SELECT o1.chirp_id, CAST(o1.value AS INT) AS weight, CAST(o2.value AS INT) AS weeks
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
	AND o1.source_schema = 'vital'
	AND o1.source_table = 'births'
	AND o1.units = 'grams'
	AND o2.source_schema = 'vital'
	AND o2.source_table = 'births'
	AND o2.concept = 'gest_wks'
	AND o2.value <> 99
ORDER BY CAST(o2.value AS INTEGER) ASC
```




#### Birth Weight to Days Gestation

Put chirp_id as the category and Sum(Weight) as the data field.
Then Right Click Sum(Weight), choose Series Properties and add Days as the Category Field.

https://blogs.msdn.microsoft.com/seanboon/2009/06/03/working-with-xy-scatter-charts-in-reporting-services-2008/


```SQL
SELECT o1.chirp_id, CAST(o1.value AS INT) AS weight, CAST(o2.value AS INT) AS days
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
	AND o1.source_schema = 'vital'
	AND o1.source_table = 'births'
	AND o1.units = 'grams'
	AND o2.source_schema = 'vital'
	AND o2.source_table = 'births'
	AND o2.concept = 'gest_days'
ORDER BY CAST(o2.value AS INTEGER) ASC
```






#### Birth Count by Condition Status

This one uses a user changeable parameter.


```SQL
SELECT value, COUNT(*) AS count
FROM dbo.observations
WHERE concept = @condition
	AND source_schema = 'vital'
	AND source_table = 'births'
GROUP BY value
ORDER BY count DESC
```

```SQL
SELECT DISTINCT o.concept, d.label
FROM observations o
JOIN dbo.dictionary d
	ON  o.concept = d.field
	AND d._schema = o.source_schema
	AND d._table = o.source_table
WHERE ( o.concept LIKE 'ac_%'
		OR o.concept LIKE 'acn_%'
		OR o.concept LIKE 'cld_%'
		OR o.concept LIKE 'inf_%'
		OR o.concept LIKE 'mm_%'
		OR o.concept LIKE 'mrf_%' )
	AND o.concept NOT LIKE '%lit'
	AND o.concept NOT LIKE '%_none'
ORDER BY d.label
```


#### Birth Count By Anomalie



```SQL
SELECT d.label AS concept, COUNT(*) AS count
FROM dbo.observations o
JOIN dbo.dictionary d
	ON  o.concept = d.field
	AND d._schema = o.source_schema
	AND d._table = o.source_table
WHERE o.value = 'Yes'
	AND o.concept NOT LIKE '%lit'
	AND o.concept NOT LIKE '%_none'
	AND o.concept LIKE 'acn_%'
GROUP BY d.label
ORDER BY COUNT(*) DESC
```


#### Birth Count By Abnormal Condition

```SQL
SELECT d.label AS concept, COUNT(*) AS count
FROM dbo.observations o
JOIN dbo.dictionary d
	ON  o.concept = d.field
	AND d._schema = o.source_schema
	AND d._table = o.source_table
WHERE o.value = 'Yes'
	AND o.concept NOT LIKE '%lit'
	AND o.concept NOT LIKE '%_none'
	AND o.concept LIKE 'ac_%'
GROUP BY d.label
ORDER BY COUNT(*) DESC
```


#### Birth Count By Condition



```SQL
SELECT d.label AS concept, COUNT(*) AS count
FROM dbo.observations o
JOIN dbo.dictionary d
	ON  o.concept = d.field
	AND d._schema = o.source_schema
	AND d._table = o.source_table
WHERE o.value = 'Yes'
	AND o.concept NOT LIKE '%lit'
	AND o.concept NOT LIKE '%_none'
	AND o.concept <> 'inf_liv'
	AND ( o.concept LIKE 'ac_%'
		OR o.concept LIKE 'acn_%'
		OR o.concept LIKE 'cld_%'
		OR o.concept LIKE 'inf_%'
		OR o.concept LIKE 'mm_%'
		OR o.concept LIKE 'mrf_%'
) GROUP BY d.label
ORDER BY COUNT(*) DESC
```



#### Birth Count by Sex and Month

```SQL
SELECT
	SUBSTRING('Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec ', (DATEPART(mm,o1.value) * 4) - 3, 4)
		+ CAST(DATEPART(yy,o1.value) AS VARCHAR(4)) AS month,
	o2.value AS sex, COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB'
	AND o2.concept = 'Sex'
GROUP BY DATEPART(mm,o1.value), DATEPART(yy,o1.value), o2.value
ORDER BY DATEPART(yy,o1.value), DATEPART(mm,o1.value)
```







#### Birth Weight to Drinks per Week

Put chirp_id as the category and Sum(Weight) as the values field.
Then Right Click Sum(Weight), choose Series Properties and add Count as the Category Field.

https://blogs.msdn.microsoft.com/seanboon/2009/06/03/working-with-xy-scatter-charts-in-reporting-services-2008/


```SQL
SELECT o1.chirp_id, CAST(o1.value AS INT) AS weight, CAST(o2.value AS INT) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:Weight'
	AND o1.source_schema = 'vital'
	AND o1.source_table = 'births'
	AND o1.units = 'grams'
	AND o2.source_schema = 'vital'
	AND o2.source_table = 'births'
	AND o2.concept = 'drink_wk'	
ORDER BY CAST(o2.value AS INTEGER) ASC
```


#### Birth Weight to Cigarettes Smoked

Put chirp_id as the category and Sum(Weight) as the values field.
Then Right Click Sum(Weight), choose Series Properties and add Count as the Category Field.

https://blogs.msdn.microsoft.com/seanboon/2009/06/03/working-with-xy-scatter-charts-in-reporting-services-2008/




Gotta deal with those stupid 99's!


```SQL
SELECT o1.chirp_id, CAST(o1.value AS INT) AS weight, 
	(CAST(o2.value AS INT) + CAST(o3.value AS INT) + CAST(o4.value AS INT) + CAST(o5.value AS INT))/4. AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
JOIN dbo.observations o5 ON o1.chirp_id = o5.chirp_id
WHERE o1.concept = 'DEM:Weight'
	AND o1.source_schema = 'vital'
	AND o1.source_table = 'births'
	AND o1.units = 'grams'
	AND o2.source_schema = 'vital'
	AND o2.source_table = 'births'
	AND o2.concept = 'prepreg_cig'	
	AND o2.value <> '99'
	AND o3.source_schema = 'vital'
	AND o3.source_table = 'births'
	AND o3.concept = 'first_cig'	
	AND o3.value <> '99'
	AND o4.source_schema = 'vital'
	AND o4.source_table = 'births'
	AND o4.concept = 'sec_cig'	
	AND o4.value <> '99'
	AND o5.source_schema = 'vital'
	AND o5.source_table = 'births'
	AND o5.concept = 'last_cig'	
	AND o5.value <> '99'
AND   CAST(o2.value AS INT) + CAST(o3.value AS INT) + CAST(o4.value AS INT) + CAST(o5.value AS INT) > 0
ORDER BY CAST(o2.value AS INT) + CAST(o3.value AS INT) + CAST(o4.value AS INT) + CAST(o5.value AS INT) ASC
```

#### Birth Count By Event and Facility



```SQL
SELECT o1.value AS facility, d.label AS event, COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.dictionary d
	ON  o2.concept = d.field
	AND d._schema = o2.source_schema
	AND d._table = o2.source_table
WHERE o1.concept = 'facility'
	AND o2.value = 'Yes'
	AND o2.concept NOT LIKE '%lit'
	AND o2.concept NOT LIKE '%_none'
	AND o2.concept <> 'inf_liv'
	AND ( o2.concept LIKE 'ac_%'
		OR o2.concept LIKE 'acn_%'
		OR o2.concept LIKE 'cld_%'
		OR o2.concept LIKE 'inf_%'
		OR o2.concept LIKE 'mm_%'
		OR o2.concept LIKE 'mrf_%'
) GROUP BY d.label, o1.value
ORDER BY count DESC
```



#### Preliminary WebIZ Immunization Counts

Will soon be inaccurate.

```SQL
SELECT g, count FROM (
	SELECT 'Distinct Patient IDs' AS g, COUNT( DISTINCT patient_id ) AS count
	FROM vital.webizs
UNION
	SELECT 'Grouped Hep B' AS g, COUNT( DISTINCT patient_id ) AS count
	FROM vital.webizs
	WHERE vaccination_desc LIKE '%hepatitis B%'
UNION
	SELECT 'Grouped DTaP' AS g, COUNT( DISTINCT patient_id ) AS count
	FROM vital.webizs
	WHERE vaccination_desc LIKE '%diphtheria%'
		OR vaccination_desc LIKE '%DTaP%'
UNION
	SELECT vaccination_desc AS g, COUNT( DISTINCT patient_id ) AS count
	FROM vital.webizs
	GROUP BY vaccination_desc
) all_groups
ORDER BY count ASC
```

#### Pre-imported WebIZ Immunization Counts

```SQL
SELECT g, count FROM (
	SELECT 'Distinct Patients' AS g, COUNT( DISTINCT patient_id ) AS count
	FROM webiz.immunizations
UNION
	SELECT 'Grouped Hep B' AS g, COUNT( DISTINCT patient_id ) AS count
	FROM webiz.immunizations
	WHERE vaccination_desc LIKE '%hepatitis B%'
UNION
	SELECT 'Grouped DTaP' AS g, COUNT( DISTINCT patient_id ) AS count
	FROM webiz.immunizations
	WHERE vaccination_desc LIKE '%diphtheria%'
		OR vaccination_desc LIKE '%DTaP%'
UNION
	SELECT vaccination_desc AS g, COUNT( DISTINCT patient_id ) AS count
	FROM webiz.immunizations
	GROUP BY vaccination_desc
) all_groups
ORDER BY count ASC
```


#### Imported WebIZ Immunization Counts

```SQL
SELECT g, count FROM (
	SELECT 'Total Distinct CHIRP IDs' AS g, COUNT( DISTINCT chirp_id ) AS count
	FROM dbo.observations
	WHERE concept = 'DEM:DOB' AND value BETWEEN '2015-01-01' AND '2015-12-31'
UNION
	SELECT 'CHIRP IDs with WebIZ Match' AS g, COUNT( DISTINCT o1.chirp_id ) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND o1.value BETWEEN '2015-01-01' AND '2015-12-31'
		AND o2.concept = 'vaccination_desc'
UNION
	SELECT o2.value AS g, COUNT( DISTINCT o2.chirp_id ) AS count
	FROM dbo.observations o1
	JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND o1.value BETWEEN '2015-01-01' AND '2015-12-31'
		AND o2.concept = 'vaccination_desc'
	GROUP BY o2.value
) all_groups
ORDER BY count ASC
```


