### CHIRP Proof of Concept Metrics 20160513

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

Attempt to find field(s) that exist and are always unique. Preferably something like a social security number, state file number, registration number, etc.

```SQL
EXEC bin.distinct_value_counts 'vital', 'births', default 
```


There are 5670 records and, sadly, nothing is perfectly unique. 

field | count
------|------
cert_num | 5650
inf_hospnum | 5613
mom_hospnum | 5499
mom_ssn | 5163
ssn_child | 5008
mom_address | 4736
fa_ssn | 4455


Not even the cert_num is unique! 20 were duplicated.

```SQL
SELECT cert_num, COUNT(cert_num) AS count 
FROM vital.births
GROUP BY cert_num 
HAVING COUNT(cert_num) > 1
```

I see that the cert_num is only unique per year.

```SQL
SELECT * FROM vital.births
WHERE cert_num IN (SELECT cert_num FROM vital.births
  GROUP BY cert_num 
  HAVING COUNT(cert_num) > 1 )
ORDER BY cert_num
```


I have created a computed field concatenating the cert_yr and cert_num and will use that as the unique identifier.

```SQL
ALTER TABLE vital.births ADD cert_year_num AS 
  CAST(cert_yr AS VARCHAR) + '-' + CAST(cert_num AS VARCHAR)
```

Bam!

```SQL
SELECT COUNT(DISTINCT cert_year_num) FROM vital.births

=> 5670
```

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
    ( 'DEM:Weight', CAST(
      bin.weight_from_lbs_and_oz( lbs, oz ) AS VARCHAR), 'lbs'),
    ( 'DEM:Sex', bin.decode('vital','births','sex',sex), NULL ),
    ( 'inf_liv',
      bin.decode('vital','births', 'inf_liv',inf_liv), NULL ),
    ( 'gest_wks', CAST(gest_wks AS VARCHAR), NULL ),
    ( 'apgar_5',  CAST(apgar_5 AS VARCHAR), NULL ),
    ( 'apgar_10', CAST(apgar_10 AS VARCHAR), NULL )
-- ALL 383 of the fields are imported like these examples above
  ) cav ( concept, value, units )
  WHERE cav.value IS NOT NULL 
```

This particular import yielded over 1.5 million records.

```SQL
SELECT COUNT(*) FROM dbo.observations

=> 1696916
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

##### C1. Total Number of All Births Registered

```SQL
SELECT COUNT(DISTINCT chirp_id) FROM dbo.observations

=> 5670
```

##### C2. Rate of births where the child is born alive / C3. Rate of births where the child born is not alive

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS infant_living, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'inf_liv'
GROUP BY value WITH ROLLUP 
```


infant_living | count | percent
--------------|-------|---------
Yes | 5651 | 99.664903
No | 18 | 0.3174603175
Unknown | 1 | 0.0176366843
Total | 5670 | 100


##### C5. Graph showing distribution of mother's gestational time in weeks at the time of birth of the child

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS gest_wks, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'gest_wks'
GROUP BY value WITH ROLLUP
ORDER BY CAST(value AS INT) 
```



gest_wks | count | percent
---------|-------|---------
20 | 3 | 0.05291005291
21 | 2 | 0.0352733686
23 | 6 | 0.1058201058
24 | 6 | 0.1058201058
25 | 11 | 0.1940035273
26 | 4 | 0.07054673721
27 | 6 | 0.1058201058
28 | 9 | 0.1587301587
29 | 7 | 0.1234567901
30 | 16 | 0.2821869489
31 | 8 | 0.1410934744
32 | 40 | 0.7054673721
33 | 22 | 0.3880070547
34 | 85 | 1.499118166
35 | 136 | 2.398589065
36 | 210 | 3.703703704
37 | 477 | 8.412698413
38 | 999 | 17.61904762
39 | 2080 | 36.68430335
40 | 1190 | 20.98765432
41 | 337 | 5.94356261
42 | 11 | 0.1940035273
43 | 1 | 0.0176366843
99 | 4 | 0.07054673721
Total | 5670 | 100

![Births per Weeks Gestation](https://github.com/unreno/chirp/wiki/metrics-images/20160513-births-by-gestation-week.png)

In addition, there is also a gestation grouping field.

```SQL
SELECT 
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS gest_grp, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'gest_grp'
GROUP BY value WITH ROLLUP
```


gest_grp | count | percent
---------|-------|---------
Term (37+ weeks) | 5095 | 89.85890653
Preterm (20 to 36 weeks) | 571 | 10.07054674
Unknown | 4 | 0.07054673721
Total | 5670 | 100


##### C6. Rate of children at birth whose weight is less than 1500 grams or 3 pounds 5 ounces / 278. Rate of children at birth whose weight is greater than 1500 grams or 3 pounds 5 ounces but less than 2500 grams or 5 pounds 8 ounces

The ‘Weight Group’ can be obtained multiple ways. We could use the explicit ‘bwt_grp’ flag or we could group them ourselves based on the child’s actual weight. 

```SQL
SELECT 
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS bwt_grp, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'bwt_grp'
    AND chirp_id IN (
      SELECT chirp_id FROM dbo.observations 
      WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


bwt_grp | count | percent
--------|-------|---------
Low Birth Weight (>=1,500g, <2,500g) | 394 | 6.972217307
Normal Birth Weight (>=2,500g, <=8,000g) | 5202 | 92.05450363
Very Low Birth Weight (<1.500g) | 55 | 0.9732790657
Total | 5651 | 100



```SQL
SELECT
  CASE WHEN (GROUPING(weight_group) = 1) THEN 'Total'
    ELSE ISNULL(weight_group, 'Name If Null')
  END AS weight_group, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM (
  SELECT CASE
    WHEN CAST(value AS FLOAT) > 5.5 THEN 'Normal'
    WHEN CAST(value AS FLOAT) < (3 + 5./16) THEN 'Very Low'
    ELSE 'Low'
  END AS weight_group
  FROM dbo.observations
  WHERE concept = 'DEM:Weight'
    AND source_schema = 'vital'
    AND source_table = 'births'
    AND chirp_id IN (
      SELECT chirp_id FROM dbo.observations 
      WHERE concept = 'inf_liv' AND value = 'Yes' )
) temp
GROUP BY weight_group WITH ROLLUP 
```

The additional conditions of source_schema and source_table potentially required as the concept of DEM:Weight is not unique to birth data.


weight_group | count | percent
-------------|-------|---------
Low | 404 | 7.149177137
Normal | 5192 | 91.8775438
Very Low | 55 | 0.9732790657
Total | 5651 | 100 

##### C7. Graph showing dist of the weights of live birth children at the time of birth

```SQL
SELECT
  CASE WHEN (GROUPING(ounces) = 1) THEN 'Total'
    ELSE ISNULL(ounces, 'Name If Null')
  END AS ounces, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM (
  SELECT CAST(CAST(CAST(value AS FLOAT) * 16 AS INTEGER) AS VARCHAR(3)) AS ounces
  FROM dbo.observations
  WHERE concept = 'DEM:Weight'
    AND source_schema = 'vital'
    AND source_table = 'births'
    AND chirp_id IN (
      SELECT chirp_id FROM dbo.observations 
      WHERE concept = 'inf_liv' AND value = 'Yes' )
) temp
GROUP BY ounces WITH ROLLUP ORDER BY CAST( ounces AS INT ) 
```

![Births per Ounces](https://github.com/unreno/chirp/wiki/metrics-images/20160513-births-per-ounces.png)


##### C8. Graph showing distribution of the APGAR score of live birth children at 5 minutes post birth

```SQL
SELECT 
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS value, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'apgar_5'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
ORDER BY CAST(value AS INT)
```

APGAR 5 | count | percent
------|-------|--------
0 | 2 | 0.03539196602
1 | 3 | 0.05308794903
2 | 8 | 0.1415678641
3 | 5 | 0.08847991505
4 | 13 | 0.2300477792
5 | 12 | 0.2123517961
6 | 26 | 0.4600955583
7 | 88 | 1.557246505
8 | 594 | 10.51141391
9 | 4832 | 85.50698991
10 | 58 | 1.026367015
99 | 10 | 0.1769598301
Total Living | 5651 | 100

![Births per APGAR 5](https://github.com/unreno/chirp/wiki/metrics-images/20160513-births-per-apgar5.png)

##### C9. Graph showing distribution of the APGAR score of live birth children at 10 minutes post birth

```SQL
SELECT 
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS  value, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'apgar_10'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
ORDER BY CAST(value AS INT) 
```

![Births per APGAR 10](https://github.com/unreno/chirp/wiki/metrics-images/20160513-births-per-apgar10.png)

Lots of 88s. Is this due to not being performed?

APGAR 10 | count | percent
---------|------|--------
0 | 2 | 0.03539196602
2 | 1 | 0.01769598301
4 | 4 | 0.07078393204
5 | 2 | 0.03539196602
6 | 4 | 0.07078393204
7 | 12 | 0.2123517961
8 | 9 | 0.1592638471
9 | 9 | 0.1592638471
88 | 5598 | 99.0621129
99 | 10 | 0.1769598301
Total | 5651 | 100

##### C11. Rate of Ventilator Assisted Breathing performed on newborn children regardless of time of duration

Guessing that ac_ventless and ac_ventmore correspond to “Assisted Ventilation < 30 Min” and “Assisted Ventilation >= 30 Min”.

```SQL
SELECT 
  CASE WHEN (GROUPING(o1.value + '/' + o2.value) = 1) THEN 'Total'
    ELSE o1.value + '/' + o2.value
  END AS ventilated, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id AND o2.concept = 'ac_ventmore'
WHERE o1.concept = 'ac_ventless'
    AND o1.chirp_id IN (
      SELECT chirp_id FROM dbo.observations 
      WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY (o1.value + '/' + o2.value) WITH ROLLUP
```

Ventilated (\<30, \>30)? | count | percent
-----------------------|-------|---------
No/No | 5118 | 90.56804105
No/Yes | 45 | 0.7963192355
Yes/No | 456 | 8.069368253
Yes/Yes | 32 | 0.5662714564
Total | 5651 | 100

##### C12. Rate of live birth newborns admitted to NICU

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS nicu, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_nicu'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP 
```

nicu | count | percent
-----|-------|---------
No | 5230 | 92.54999115
Yes | 421 | 7.450008848
Total | 5651 | 100


##### C16. Rate of live birth newborns with an abnormal condition(s)

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS ac_none, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_none'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```

ac_none | count | percent
--------|-------|---------
No | 2031 | 35.9405415
Yes | 3620 | 64.0594585
Total | 5651 | 100

##### C17. Rate of live birth newborns who post delivery had a seizure

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS seizures, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_seizures'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


seizures | count | percent
---------|-------|---------
No | 5651 | 100
Total | 5651 | 100

##### C18. Rate of live birth newborns who post delivery have anemia

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS anemia, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_anemia'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```

anemia | count | percent
-------|-------|---------
No | 5641 | 99.82304017
Yes | 10 | 0.1769598301
Total | 5651 | 100


##### C19. Rate of live birth newborns who post delivery exhibit signs of Fetal Alcohol Syndrome

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS fas, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_fas'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


fas | count | percent
----|-------|---------
No | 5651 | 100
Total | 5651 | 100

##### C20. Rate of live birth newborns who post delivery who have Hyaline Membrane Disease or exhibit Respiratory Distress Syndrome

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS hyaline, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_hyaline'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


hyaline | count | percent
--------|-------|---------
No | 5525 | 97.77030614
Yes | 126 | 2.229693859
Total | 5651 | 100

##### C21. Rate of live birth newborns who post delivery were determined to have meconium aspiration syndrome

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS mecon, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_mecon'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


mecon | count | percent
------|-------|---------
No | 5643 | 99.85843214
Yes | 8 | 0.1415678641
Total | 5651 | 100


##### C22. Rate of live birth newborns who post delivery were noted to have sustained a birthing injury

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS birth_injury, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_bthinjury'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


birth_injury | count | percent
-------------|-------|---------
No | 5648 | 99.94691205
Yes | 3 | 0.05308794903
Total | 5651 | 100


##### C24. Rate of live birth newborns who required Surfactant Replacement Therapy

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS surfactant, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'ac_surf'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


surfactant | count | percent
-----------|-------|---------
No | 5625 | 99.53990444
Yes | 26 | 0.4600955583
Total | 5651 | 100


##### C25. Rate of live birth newborns who required Antibiotics for any reason

TODO

This is incorrect. This is for the mother. Should have used acn_antisepis

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS cld_antibiotic, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'cld_antibiotic'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


cld_antibiotic | count | percent
---------------|-------|---------
No | 4653 | 82.33940895
Yes | 998 | 17.66059105
Total | 5651 | 100


##### C26. Rate of live birth newborns who required Phototherapy

TODO

Is Phototherapy the same as Chromotherapy?
Is that what "chromoth" is for here?
Or is "chromo" have something to do with chromosomes?
This is not correct and I don't believe that this info in available.


```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS acn_chromoth, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'acn_chromoth'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```

acn_chromoth | count | percent
-------------|-------|---------
No | 5649 | 99.96460803
Yes | 2 | 0.03539196602
Total | 5651 | 100


##### C31. Rate of mothers who state they will breast feed their newborn

```SQL
SELECT
  CASE WHEN (GROUPING(value) = 1) THEN 'Total'
    ELSE ISNULL(value, 'Name If Null')
  END AS breastfeeding, COUNT(*) AS count, 
  ( 2 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations
WHERE concept = 'breastfeeding'
  AND chirp_id IN (
    SELECT chirp_id FROM dbo.observations 
    WHERE concept = 'inf_liv' AND value = 'Yes' )
GROUP BY value WITH ROLLUP
```


breastfeeding | count | percent
--------------|-------|---------
No | 499 | 8.830295523
Unknown | 42 | 0.7432312865
Yes | 5110 | 90.42647319
Total | 5651 | 100


##### Birth Field Prefixes:

prefix | meaning
-------|--------
mom_ | Mom
fa_ | Father
ac_ | Abnormal Conditions
acn_ | Anomalies
bth_ | Birth?
cer_ | 
cld_ | Complications of Labor
du_ | Drug Use ?
inf_ | Infant or Infection?
lm_ | Last Menses
md_ | 
mm_ | Maternal Complications
mpv_ | 
mres_ | 
mrf_ | Medical Risk Factors
ob_ | Obstetric Procedures
ol_ | Onset of Labor


