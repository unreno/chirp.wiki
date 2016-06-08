### Linking Birth Records to Newborn Screening

First off, it should be noted that my newborn screening data set does not include any data.
It is simply kit and accession numbers, potentially a patient id, child and mother birth dates, several name fields, and contact info.
I presume that the actual data sets will include test results.


#### Birth Record Birth Date Range

```SQL
SELECT YEAR(bth_date) AS birth_year, MONTH(bth_date) AS birth_month, COUNT(1) AS count
FROM vital.births
GROUP BY YEAR(bth_date), MONTH(bth_date)
ORDER BY YEAR(bth_date), MONTH(bth_date)
```

birth_year | birth_month | count
---------- | ----------- | -----
2015 | 1 | 479
2015 | 2 | 359
2015 | 3 | 469
2015 | 4 | 428
2015 | 5 | 457
2015 | 6 | 450
2015 | 7 | 481
2015 | 8 | 503
2015 | 9 | 449
2015 | 10 | 459
2015 | 11 | 424
2015 | 12 | 474
2016 | 1 | 238

Our current birth record data contains full month of data for all of 2015.
January of 2016 is only partial.




#### Newborn Screening Birth Date Range

As there is no birth county, I am filtering on a group of zip codes

```SQL
SELECT YEAR(birth_date) AS birth_year, MONTH(birth_date) AS birth_month, COUNT(1) AS count
FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433',
	'89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452',
	'89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509',
	'89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523',
	'89533', '89555', '89557', '89570', '89595', '89599', '89704' )
GROUP BY YEAR(birth_date), MONTH(birth_date)
ORDER BY YEAR(birth_date), MONTH(birth_date)
```

birth_year | birth_month | count
---------- | ----------- | -----
1983 | 5 | 3
1986 | 8 | 72
2010 | 12 | 21
2011 | 10 | 30
2015 | 4 | 3
2015 | 5 | 21
2015 | 6 | 762
2015 | 7 | 2693
2015 | 8 | 2798
2015 | 9 | 2567
2015 | 10 | 2510
2015 | 11 | 2334
2015 | 12 | 2605
2016 | 1 | 2291
2016 | 2 | 2364
2016 | 3 | 1650


The newborn screening data set contains a number of birth dates, all the way back to 10/23/1945 in the full data set, but odd dates back only to 5/1983 for the Washoe County subset.
I'm guessing that 10/23/1945 is more of an "I don't know so 1 2 3 4 5" kinda thing.
Not sure on the others.


Also note, that these counts are the number of newborn screening records.
Most patients have 3.
I presume that 3 is magical as there are 3 spots on a card or something.



#### Targeted Date Range

Given the above results, I'll target the second half of 2015.

```SQL
SELECT COUNT(1) FROM vital.births
WHERE YEAR(bth_date) = 2015 and MONTH(bth_date) >= 7

--> 2790
```

Some of the birth records have NULL for the hospital number.

```SQL
SELECT COUNT(1) FROM vital.births
WHERE YEAR(bth_date) = 2015 and MONTH(bth_date) >= 7
	AND inf_hospnum IS NOT NULL

--> 2760
```




```SQL
SELECT COUNT(1) FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433',
	'89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452',
	'89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509',
	'89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523',
	'89533', '89555', '89557', '89570', '89595', '89599', '89704' )
AND YEAR(birth_date) = 2015 and MONTH(birth_date) >= 7

--> 15507
```


```SQL
SELECT COUNT(DISTINCT kit_number) FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433',
	'89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452',
	'89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509',
	'89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523',
	'89533', '89555', '89557', '89570', '89595', '89599', '89704' )
AND YEAR(birth_date) = 2015 and MONTH(birth_date) >= 7

--> 5165
```

So we've got nearly twice as many kits as birth records.
I believe that this is to be expected as each child is supposed to be screened twice.
Once at birth from the hospital and then once more at the parent's discretion.

#### Matching

As the birth records are all from Washoe County, I don't believe that there is any need to explicitly include the zip code filter.

```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s ON s.patient_id = b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7

--> 1824
```

2/3 match on this alone.


```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s ON s.patient_id = b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date = s.birth_date

--> 1824
```

Let's try to be more specific.

```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s ON s.patient_id = b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date = s.birth_date

--> 1810
```

If we include the birth date, we actually lose 14.

Visual inspection of the results, not legally includable in this document, show that half of these lost are correct and could be recovered by comparing the birth date to a range +/- several days.

```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s ON s.patient_id = b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date BETWEEN DATEADD(day,-9,s.birth_date) AND DATEADD(day,9,s.birth_date)

--> 1813
```

The maximum difference for a correct match was actually 9 days, however, that also include mis-matches.
The one that did not get included was a mis-match, so that was nice.


```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s ON s.patient_id = b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date

--> 1754
```

If we include the mother's birth date, we actually lose many.

Visual inspection of the results, not legally includable in this document, show that most of these lost are correct but couldn't be predictably recovered.
The names look correct, but the mother's birth dates are way off.


Let's try a more flexible join by using LIKE on the patient id.
I noticed that the screening data patient id is usually composed of the birth record's infant hospital number followed or preceded by another string of unknown numbers and separated by a slash, dash or other piece of punctuation.


```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.

--> 2456
```

So 88% of the birth records have an infant's hospnum that is the beginning or ending of the newborn screening record's patient id.

```SQL
SELECT DISTINCT cert_year_num, kit_number
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
ORDER BY cert_year_num

--> 4521 records
```

This suggests that most have 2 kits.


```SQL
SELECT DISTINCT cert_year_num, kit_number, inf_hospnum, patient_id
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
ORDER BY cert_year_num

--> 4522 records ?
```

Visual inspection found that one of the newborn screening records had the patient id as the hospital number and another also had the addition of the unknown suffix. All is well.

```SQL
SELECT DISTINCT cert_year_num, kit_number, inf_hospnum, patient_id,
	b.bth_date AS birth_dob,
	s.birth_date AS screen_dob,
	b.mom_dob AS birth_mom_dob,
	s.mom_birth_date AS screen_mom_dob,
	b.mom_fnam AS birth_mom_first,
	s.mom_first_name AS screen_mom_first,
	b.mom_snam AS birth_mom_last,
	s.mom_surname AS screen_mom_last,
	b.maiden_n AS birth_mom_maiden,
	s.mom_maiden_name AS screen_mom_maiden,
	b.name_sur AS birth_last,
	s.last_name AS screen_last
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
ORDER BY cert_year_num

--> 4524 records?
```

2 more. Both used maiden name as last name once and last name as last name another. Still good.

Let's include the birth dates and see what we get.

```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date = s.birth_date
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.

--> 2438
```

Looks like we lost 18. Let's have a look at those that don't match birth dates.

```SQL
SELECT DISTINCT cert_year_num, kit_number, inf_hospnum, patient_id,
	b.bth_date AS birth_dob,
	s.birth_date AS screen_dob,
	b.mom_dob AS birth_mom_dob,
	s.mom_birth_date AS screen_mom_dob,
	b.mom_fnam AS birth_mom_first,
	s.mom_first_name AS screen_mom_first,
	b.mom_snam AS birth_mom_last,
	s.mom_surname AS screen_mom_last,
	b.maiden_n AS birth_mom_maiden,
	s.mom_maiden_name AS screen_mom_maiden,
	b.name_sur AS birth_last,
	s.last_name AS screen_last
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date <> s.birth_date
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
ORDER BY cert_year_num

--> 39 records
```

Most birth records have 2, however some have 1 and others, 3.

1 birth date off by 8 days, mom's dob same on both.
1 birth date off by 3 days, mom's dob same on both.
2 birth date off by 2 days, mom's dob same on both.
7 birth date off by 1 days, mom's dob same on both.

So if we add mom's dob and a birth date range could get 11 more. Let's see.

```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.

--> 2449
```

2449 of the 2456 maximum possible based on the patient id.
The other 7 do not appear to actually be a match.
Their birth dates, mother's birth dates, first, middle, maiden and last names are different.

```SQL
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
	AND CAST(b.mom_rzip AS VARCHAR) <> s.zip_code

--> 254
```

A quick look at these results and we see records that have zip codes that don't seem to correspond.
Everything else looks correct, though.



#### Linking

All that said, let's actually try to link them by creating an identifier.

```SQL
SELECT DISTINCT i.chirp_id, 'health_lab', 'newborn_screenings', 'kit_number', s.kit_number
	FROM private.identifiers i
	JOIN vital.births b
		ON  i.source_id     = b.cert_year_num
		AND i.source_column = 'cert_year_num'
		AND i.source_table  = 'births'
		AND i.source_schema = 'vital'
	JOIN health_lab.newborn_screenings s
		ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
	WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
		AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
			b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
		AND s.patient_id IS NOT NULL
	AND b.inf_hospnum IS NOT NULL

--> 4501 records
```

```SQL
SELECT COUNT(1) FROM private.identifiers
--> 5670

INSERT INTO private.identifiers ( chirp_id, source_schema, source_table, source_column, source_id )
	SELECT DISTINCT i.chirp_id, 'health_lab', 'newborn_screenings', 'kit_number', s.kit_number
	FROM private.identifiers i
	JOIN vital.births b
		ON  i.source_id     = b.cert_year_num
		AND i.source_column = 'cert_year_num'
		AND i.source_table  = 'births'
		AND i.source_schema = 'vital'
	JOIN health_lab.newborn_screenings s
		ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
	WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
		AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
			b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
		AND s.patient_id IS NOT NULL
	AND b.inf_hospnum IS NOT NULL
	AND s.kit_number <> 'NV##########'
	AND s.kit_number <> 'NV##########'
	AND s.kit_number <> 'NV##########'
	AND s.kit_number <> 'NV##########'

--> Ouch

SELECT COUNT(1) FROM private.identifiers
--> 10163
```

In one case, there were twins that both have the same hospital number!!!!

Another kit number appears to have been assigned to 2 different people on 2 different dobs.
Perhaps, I'm going to have to create another computer field from the kit and accession numbers.

The kit assigned to the other twin above also stopped this.

And another twin, this time the patient id was both twins hospital number separated by a slash!

So, excluding these 4 kit numbers allowed the linking. Need to find a better way. Getting closer.



```SQL
WITH mycte AS (
	-- NEED to assign aliases to all columns here like these fixed value strings.
	SELECT DISTINCT i.chirp_id, 'health_lab' AS sc, 'newborn_screenings' AS st,
		'kit_number' AS si, s.kit_number
	-- Start with an identifier to get an existing chirp_id
	FROM private.identifiers i
	-- that matches a birth record
	JOIN vital.births b
		ON  i.source_id     = b.cert_year_num
		AND i.source_column = 'cert_year_num'
		AND i.source_table  = 'births'
		AND i.source_schema = 'vital'
	-- that has a inf_hospnum that matches the beginning or ending of the screening patient_id
	JOIN health_lab.newborn_screenings s
		ON s.patient_id LIKE b.inf_hospnum + '%'
		OR s.patient_id LIKE '%' + b.inf_hospnum
	-- that MAY (LEFT JOIN) match an identifer with this kit_number
	LEFT JOIN private.identifiers i2
		ON  i2.source_id     = s.kit_number
		AND i2.source_column = 'kit_number'
		AND i2.source_table  = 'newborn_screenings'
		AND i2.source_schema = 'health_lab'
	WHERE
		-- where the kit_number IS NOT ALREADY matched
		i2.chirp_id IS NULL
		-- whose birthdate is the second half of 2015
		AND YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
		-- whose birth record and screening birth date exactly match
		-- OR whose mother's birth dates exact match
		--    AND the child's birth date is within 8 days
		AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
			b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
		-- and have patient_id and inf_hospnum (not sure if needed)
		AND s.patient_id IS NOT NULL
		AND b.inf_hospnum IS NOT NULL
)
INSERT INTO private.identifiers ( chirp_id, source_schema, source_table, source_column, source_id )
SELECT * FROM mycte WHERE kit_number NOT IN (
	SELECT kit_number FROM mycte GROUP BY kit_number HAVING COUNT(1) > 1
)
```

My head is spinning. Whoo! That query took just over 3 minutes and added 4493 rows.
This is exactly as before, but without the failures and intervention.
Using a CTE here, but could have also used a temporary table or table variable.
Needed to filter out those offenders of uniqueness.


Gonna have to optimize this.








#### Better joining by splitting the patient id

I just noticed that some patient id's are of the format
M(inf_hospnum) / (unknown number) or
M##(inf_hospnum) / (unknown number) with or without the spaces.
This appears to be a St Mary's convention.

How to include this in the join, hmm?

```SQL
OR s.patient_id LIKE 'M' + b.inf_hospnum + '[ /]%'
OR s.patient_id LIKE 'M0' + b.inf_hospnum + '[ /]%'
OR s.patient_id LIKE 'M00' + b.inf_hospnum + '[ /]%'
```

This yielded 244 matches to kit numbers.

It should be noted that some hospital numbers do start with an M.  Also D, JS, and oe.

I've also noticed the same, but just with leading zeroes.
Perhaps look for and strip leading characters, then cast as integer to remove leading zeroes?

Or rather, add a couple computed fields to the screening data and then just do an equality join.

```SQL
ON s.patient_id = b.inf_hospnum
OR s.patient_id_1 = b.inf_hospnum
OR s.patient_id_2 = b.inf_hospnum
OR s.patient_id_3 = b.inf_hospnum
```

Perhaps make them "PERSISTED" by adding the keyword PERSISTED to the column declaration.

```SQL
-- Something like this for the first half
-- Then break off the second half
-- Maybe strip out white space REPLACE( @x, ' ', '' )
-- Remove non-numerics
-- Cast as INT to remove any leading zeroes.

-- 1s first half split on / without whitespace
-- 1sn first half split on / without whitespace, numerics only (no leading M)
-- 1sni first half split on / without whitespace, numerics only (no leading M), INT
-- 2s second half split on / without whitespace
-- 2sn second half split on / without whitespace, numerics only
-- 2sni second half split on / without whitespace, numerics only, INT

-- Do the same for those split with -
-- 1d,1dn,1dni,2d,2dn,2dni

-- Too much?

-- This is a start.
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_1') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_1;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_1 AS
	REPLACE(SUBSTRING(patient_id,1,ISNULL(NULLIF(CHARINDEX('/',patient_id)-1,-1),LEN(patient_id))),' ','');
GO
```






Let's begin by investigating the contents of the patient id column.

```SQL
SELECT DISTINCT
	REPLACE( REPLACE( REPLACE( REPLACE( REPLACE( REPLACE(
	REPLACE( REPLACE( REPLACE( REPLACE( REPLACE( patient_id
		,' ','') ,'0','') ,'1','') ,'2','') ,'3','') ,'4','')
		,'5','') ,'6','') ,'7','') ,'8','') ,'9','')
FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433',
	'89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452',
	'89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509',
	'89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523',
	'89533', '89555', '89557', '89570', '89595', '89599', '89704' )
```

Observation of the results yields only a handful of letters, slashes and dashes.
Outside of Washoe County, there is a larger set of non-numeric characters.
However, that it irrelevant to us at this point.

I'm going to create 6 additional computed columns and an equality test on each rather than LIKEs.

I will assume that the patient id is of the regular expression format '\s*[M]?\d+\s*[/-]*\s*M?\d*\s*'.
That is, it may begin with a space, possibly an M, then definitely some numbers.
That may be followed by a space, maybe a slash or dash, and maybe a space.
It may then be followed by an M, maybe some more numbers and a final possible space.
There are a number of exceptions to this format, but we'll need to deal with those later.
Consistancy is not in the cards.
Given the format of the birth record's hospital number, we need to extract the character strings without the white space.
I will split the patient id into 2 pieces based on the non-alphanumerics in the middle.
I will then take each of these and remove any possible alphabetic prefix.
I will then take each of those and remove any leading zeroes.
In the end, it may be better to manipulate the birth record's hospital number.
Let's stick with the screening data for the moment.
To check the viability of using these computed columns, I'm gonna start by simply splitting the patient id.
This should give identical results to using the LIKE comparisons.
Actually, given that the LIKE comparison paid no attention to the central characters, the results will likely be less.

So let's create 2 computed columns containing the results of just splitting the patient id.

##### Computed Columns

```SQL
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_pre') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_pre;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_pre AS
	RTRIM(SUBSTRING(patient_id, 1,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))-1,-1),LEN(patient_id))
	));
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_suf') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_suf;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_suf AS
	LTRIM(SUBSTRING(patient_id,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))+1,1),1),
		LEN(patient_id)
	));

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_pre_p') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_pre_p;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_pre_p AS
	RTRIM(SUBSTRING(patient_id, 1,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))-1,-1),LEN(patient_id))
	)) PERSISTED;
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_suf_p') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_suf_p;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_suf_p AS
	LTRIM(SUBSTRING(patient_id,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))+1,1),1),
		LEN(patient_id)
	)) PERSISTED;
```

Note that the creation of the PERSISTED columns took a few seconds while the non-PERSISTED were instantaneous.
Compare the count and time results on the following two queries.
The counts should be the same, but I'd like to thinkg the time should be very different.

```SQL
SELECT COUNT(1) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%'
	OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 13504 records in 1:11


SELECT COUNT(1) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre
	OR b.inf_hospnum = s.patient_id_suf
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 12594 in 0:47


SELECT COUNT(1) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre_p
	OR b.inf_hospnum = s.patient_id_suf_p
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 12594 in 0:45
```

As expected, there are a few less matches, likely due to leading zeroes.
The computed columns were indeed faster, but PERSISTED didn't make much difference.
Let's trim off the first characters.


```SQL
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prex') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prex;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prex AS
	SUBSTRING(patient_id_pre, 2, LEN(patient_id_pre)-1);
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufx') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufx;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufx AS
	SUBSTRING(patient_id_suf, 2, LEN(patient_id_suf)-1);
```

Oops.

```SQL
Msg 1759, Level 16, State 0, Line 3
Computed column 'patient_id_pre' in table 'newborn_screenings' is not allowed to be used in another computed-column definition.
```

Tried on the PERSISTED computed column with the same results. Bummer.
Seems each computed column must be made from an explicit column which will make this rather complicated.
At this point, I think I'll need to prepare full blown functions to do this.

##### User Defined Functions

```SQL
IF OBJECT_ID ( 'health_lab.patient_id_prefix', 'FN' ) IS NOT NULL
	DROP FUNCTION health_lab.patient_id_prefix;
GO
CREATE FUNCTION health_lab.patient_id_prefix( @patient_id VARCHAR(255) )
	RETURNS VARCHAR(255)
BEGIN
	DECLARE @prefix VARCHAR(255);
	SET @prefix = RTRIM(SUBSTRING(@patient_id, 1,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(@patient_id,'-','/'))-1,-1),LEN(@patient_id))
	));
	RETURN @prefix;
END
GO
IF OBJECT_ID ( 'health_lab.patient_id_suffix', 'FN' ) IS NOT NULL
	DROP FUNCTION health_lab.patient_id_suffix;
GO
CREATE FUNCTION health_lab.patient_id_suffix( @patient_id VARCHAR(255) )
	RETURNS VARCHAR(255)
BEGIN
	DECLARE @suffix VARCHAR(255);
	SET @suffix = LTRIM(SUBSTRING(@patient_id,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(@patient_id,'-','/'))+1,1),1),
		LEN(@patient_id)
	));
	RETURN @suffix;
END
GO
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_pre') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_pre;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_pre AS
	health_lab.patient_id_prefix( patient_id );
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_suf') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_suf;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_suf AS
	health_lab.patient_id_suffix( patient_id );
```

Let's make sure that using a function didn't break anything.
Then we'll add the snipped computed columns.
I have read that using functions rather than direct code is a serious performance hit.
We shall see. Perhaps PERSISTED will make a bigger difference here?

```SQL
SELECT COUNT(1) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre
	OR b.inf_hospnum = s.patient_id_suf
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 12594 in 2:45!!! Wow. Nearly 4x as long.
```


```SQL
IF OBJECT_ID ( 'health_lab.snip', 'FN' ) IS NOT NULL
	DROP FUNCTION health_lab.snip;
GO
CREATE FUNCTION health_lab.snip( @str VARCHAR(255) )
	RETURNS VARCHAR(255)
BEGIN
	-- The purpose of this function is to remove the leading M's
	-- but evenutually converting result to INT, so just REPLACE
	--DECLARE @snipped VARCHAR(255);
	--SET @str = LTRIM(RTRIM(@str));
	SET @str = REPLACE(@str,' ','');
	--SET @snipped = SUBSTRING(@str, 2, LEN(@str)-1);
	SET @str = REPLACE(@str,'M','');
	--RETURN @snipped;
	RETURN @str;
END
GO

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prex') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prex;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prex AS
	health_lab.snip( health_lab.patient_id_prefix( patient_id ) );
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufx') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufx;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufx AS
	health_lab.snip( health_lab.patient_id_suffix( patient_id ) );

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prexi') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prexi;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prexi AS
	CAST(health_lab.snip( health_lab.patient_id_prefix( patient_id ) ) AS INT);
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufxi') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufxi;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufxi AS
	CAST(health_lab.snip( health_lab.patient_id_suffix( patient_id ) ) AS INT);
```

So, while using User Defined Functions, or UDFs, make this more clear,
the are considered "non-deterministic" and cannot be PERSISTED.
They are just too slow to be optimal.
Back to the inline definitions.
I could certainly create actual columns and fill them on record insertion.
As these tables would be populated via BULK INSERT, I think that I'll need to add a special option so that the trigger actually fires.

So, either overly complex LIKE queries,
overly complex computed columns,
very slow, yet clear, UDFs,
or real columns filled via UDFs and triggered during data load.



##### Actual Columns

```SQL
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_pre') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_pre;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_pre VARCHAR(30);
GO

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_suf') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_suf;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_suf VARCHAR(30);
GO

UPDATE health_lab.newborn_screenings
SET patient_id_pre = health_lab.patient_id_prefix( patient_id );

UPDATE health_lab.newborn_screenings
SET patient_id_suf = health_lab.patient_id_suffix( patient_id );

SELECT COUNT(1) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre
	OR b.inf_hospnum = s.patient_id_suf
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 12594 in 0:45
```

This is much clearer. Computed columns are nice, but only for the simple things.
Let's go ahead and add the others and see how that goes.


```SQL
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prex') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prex;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prex VARCHAR(30);
GO

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufx') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufx;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufx VARCHAR(30);
GO

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prexi') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prexi;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prexi VARCHAR(30);
GO

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufxi') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufxi;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufxi VARCHAR(30);
GO

UPDATE health_lab.newborn_screenings
SET patient_id_prex = health_lab.snip( patient_id_pre );

UPDATE health_lab.newborn_screenings
SET patient_id_sufx = health_lab.snip( patient_id_suf );

UPDATE health_lab.newborn_screenings
SET patient_id_prexi = CAST( patient_id_prex AS INT )
WHERE ISNUMERIC( patient_id_prex ) = 1;

UPDATE health_lab.newborn_screenings
SET patient_id_sufxi = CAST( patient_id_sufx AS INT )
WHERE ISNUMERIC( patient_id_sufx ) = 1;
```

Some values are still not numeric so could add the condition `WHERE ISNUMERIC(---) = 1`.

```SQL
Conversion failed when converting the varchar value 'G######' to data type int.
```

Some values are too large to CAST AS INT.

```SQL
The conversion of the varchar value '###########' overflowed an int column.
```

or even BIGINT

```SQL
Error converting data type varchar to bigint.
```

So using a LTRIM trick by converting all zeroes to spaces, calling LTRIM, which removes all leading white space, then converting any spaces back to zeroes.
This only works if the initial string doesn't have any spaces as they will be converted to zeroes in the end and corrupt the string.

```SQL
UPDATE health_lab.newborn_screenings
SET patient_id_prexi = REPLACE(LTRIM(REPLACE(patient_id_prex, '0', ' ')), ' ', '0');

UPDATE health_lab.newborn_screenings
SET patient_id_sufxi = REPLACE(LTRIM(REPLACE(patient_id_sufx, '0', ' ')), ' ', '0');
```

Phew! Observation of all of these generated columns, shows quite a number that serve no purpose.
However, if we query again with these additional computed columns.

```SQL
SELECT COUNT(1) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre
	OR b.inf_hospnum = s.patient_id_suf
	OR b.inf_hospnum = s.patient_id_prex
	OR b.inf_hospnum = s.patient_id_sufx
	OR b.inf_hospnum = s.patient_id_prexi
	OR b.inf_hospnum = s.patient_id_sufxi
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 14287 in 1:08
```

1693 or 13% more record matches!

So where are we now.

```SQL
-- Birth records in this desired range
SELECT COUNT(1) FROM vital.births
WHERE YEAR(bth_date) = 2015 and MONTH(bth_date) >= 7
--> 2790

-- They all have a distinct cert_year_num (computed column concatenating the cert_yr and cert_num)
SELECT COUNT(DISTINCT cert_year_num) FROM vital.births
WHERE YEAR(bth_date) = 2015 and MONTH(bth_date) >= 7
--> 2790

-- with a Hospital Number
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
--> 2760

-- joined with 2 simple LIKEs
SELECT COUNT(DISTINCT cert_year_num)
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%' OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND s.patient_id IS NOT NULL   -- There are about 1% that are NULL.
	AND b.inf_hospnum IS NOT NULL  -- There are about 1% that are NULL here too.
--> 2456

-- comparing child's birth date and mother's birth date
SELECT COUNT(DISTINCT cert_year_num) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON s.patient_id LIKE b.inf_hospnum + '%'
	OR s.patient_id LIKE '%' + b.inf_hospnum
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL
--> 2449

-- OR joining on extracted column values from the patient id
SELECT COUNT(DISTINCT cert_year_num) FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre
	OR b.inf_hospnum = s.patient_id_suf
	OR b.inf_hospnum = s.patient_id_prex
	OR b.inf_hospnum = s.patient_id_sufx
	OR b.inf_hospnum = s.patient_id_prexi
	OR b.inf_hospnum = s.patient_id_sufxi
WHERE
	YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
		b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
	AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL

--> 2564 in 2:03
```

2564 or ~92% of 2790 birth records linked to newborn screening data.


##### Computed Columns Revisited

Having seen where these real column value computations have gone,
let's revisit the computed columns declaration.

```SQL
IF COL_LENGTH('health_lab.newborn_screenings','patient_id_pre') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_pre;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_pre AS
	RTRIM(SUBSTRING(patient_id, 1,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))-1,-1),LEN(patient_id))
	)) PERSISTED;

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_suf') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_suf;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_suf AS
	LTRIM(SUBSTRING(patient_id,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))+1,1),1),
		LEN(patient_id)
	)) PERSISTED;


IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prex') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prex;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prex AS
	REPLACE(REPLACE(REPLACE(REPLACE(SUBSTRING(patient_id, 1,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))-1,-1),LEN(patient_id))
	),' ',''),'M',''),'R',''),'D','') PERSISTED;

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufx') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufx;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufx AS
	REPLACE(REPLACE(REPLACE(REPLACE(SUBSTRING(patient_id,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))+1,1),1),
		LEN(patient_id)
	),' ',''),'M',''),'R',''),'D','') PERSISTED;


IF COL_LENGTH('health_lab.newborn_screenings','patient_id_prexi') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_prexi;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_prexi AS
	REPLACE(LTRIM(REPLACE(
	REPLACE(REPLACE(REPLACE(REPLACE(SUBSTRING(patient_id, 1,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))-1,-1),LEN(patient_id))
	),' ',''),'M',''),'R',''),'D','')
	, '0', ' ')), ' ', '0') PERSISTED;

IF COL_LENGTH('health_lab.newborn_screenings','patient_id_sufxi') IS NOT NULL
	ALTER TABLE health_lab.newborn_screenings DROP COLUMN patient_id_sufxi;
ALTER TABLE health_lab.newborn_screenings ADD patient_id_sufxi AS
	REPLACE(LTRIM(REPLACE(
	REPLACE(REPLACE(REPLACE(REPLACE(SUBSTRING(patient_id,
		ISNULL(NULLIF(CHARINDEX('/',REPLACE(patient_id,'-','/'))+1,1),1),
		LEN(patient_id)
	),' ',''),'M',''),'R',''),'D','')
	, '0', ' ')), ' ', '0') PERSISTED;
```

Same query, same results, but in 11:24 when NOT PERSISTED!
Same query, same results, but only 1:04 when PERSISTED!
I'm rather pleasantly surprised at that performance.
That's twice as fast as using standard columns!
It's not as pretty, but it won't require triggers or stored procedures.
And for some reason its faster. Bonus.


Another method of getting a number without leading zeroes is ...
```SQL
SUBSTRING(str_col, PATINDEX('%[^0]%', str_col+'.'), LEN(str_col))
```
however, this method requires specifying the variable 3 times and when doing as one calculation, this isn't realistically possible.


A quick test of the effectiveness of the computed columns.

```SQL
INSERT INTO health_lab.newborn_screenings (kit_number,patient_id) VALUES
	('test','  M000123456 M000987654  '),
	('test','  M000123456   /  M000987654  '),
	('test','  M000123456 -  M000987654  '),
	('test','  M000123456/M000987654  '),
	('test','  M000123456-M000987654  ');
SELECT patient_id, patient_id_pre, patient_id_prex, patient_id_prexi,
	patient_id_suf, patient_id_sufx, patient_id_sufxi
	FROM health_lab.newborn_screenings
	WHERE kit_number = 'test';
DELETE FROM health_lab.newborn_screenings
	WHERE kit_number = 'test';
```

It should be noted that the above logic does not properly split the patient id if it is separated by just white space.
It needs optimized. But does it matter?

```SQL
SELECT DISTINCT( LTRIM( RTRIM( REPLACE( REPLACE( REPLACE( REPLACE( REPLACE(
	REPLACE( REPLACE( REPLACE( REPLACE( REPLACE( patient_id
		,'0','x') ,'1','x') ,'2','x') ,'3','x') ,'4','x')
		,'5','x') ,'6','x') ,'7','x') ,'8','x') ,'9','x')
	) ) )
FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433',
	'89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452',
	'89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509',
	'89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523',
	'89533', '89555', '89557', '89570', '89595', '89599', '89704' )
AND patient_id LIKE '% %'
```

| patient id format
| -----------------
| M xxxxxxx/ Vxxxxxxx
| MR xxxxxxx
| MR xxxxxxx/Vxxxxxxx
| MR xxxxxxx/xxxxxxx
| MR xxxxxxxxx
| MR xxxxxxxxx/Vxxxxxxx
| Mxxxxxx / xxxxxxx
| Mxxxxxxx / Vxxxxxxx
| Mxxxxxxx / xxxxxxx
| Mxxxxxxxxx / Vxxxxxxx
| Mxxxxxxxxx / xxxxxxx
| Mxxxxxxxxx/ Vxxxxxxx
| xxxxxx / xxxxxxx
| xxxxxx/ xxxxxxx
| xxxxxxx
| xxxxxxx - xxxxxxx
| xxxxxxx / Vxxxxxxx
| xxxxxxx / xxxxxxx
| xxxxxxx / xxxxxxxx
| xxxxxxx/ Dxxxxxxxxx
| xxxxxxx/ M xxxxxxx
| xxxxxxx/ Vxxxxxxx
| xxxxxxx/ xxxxxxx
| xxxxxxx/xxxxxxx
| xxxxxxx/xxxxxxx -xxxxxxxxx
| xxxxxxxx / xxxxxxx
| xxxxxxxxx / xxxxxxx
| xxxxxxxxx / xxxxxxxxxx
| xxxxxxxxx/ xxxxxxx
| xxxxxxxxxx / xxxxxxx

Observation, says No.
All results from the current data set that contain a space also contain a dash or slash.




Let's have a look and see if any of those are multiplicately assigned.
Previously, we found a few issues with these numbers when twins were involved.


```SQL
WITH mycte AS (
	SELECT DISTINCT b.cert_year_num, s.kit_number
	FROM vital.births b
	JOIN health_lab.newborn_screenings s
		ON b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi
	WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
		AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
			b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
		AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL
)
SELECT * FROM mycte WHERE kit_number IN (
	SELECT kit_number FROM mycte GROUP BY kit_number HAVING COUNT(1) > 1
)

--> 8 records in 4:18
```

Still looks like just those 4 kit numbers that have been assigned to 2 children.

I believe that creating another computed field merging the screening data's accession number and kit number would fix 1 of these issues.

Let's check.

```SQL
ALTER TABLE health_lab.newborn_screenings ADD accession_kit_number AS
	accession_number + '-' + kit_number;
GO
WITH mycte AS (
	SELECT DISTINCT b.cert_year_num, s.accession_kit_number
	FROM vital.births b
	JOIN health_lab.newborn_screenings s
		ON b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi
	WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
		AND ( ( b.bth_date = s.birth_date ) OR ( ( b.mom_dob = s.mom_birth_date ) AND
			b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) ) )
		AND s.patient_id IS NOT NULL AND b.inf_hospnum IS NOT NULL -- don't think this is necessary
)
SELECT * FROM mycte WHERE accession_kit_number IN (
	SELECT accession_kit_number FROM mycte GROUP BY accession_kit_number HAVING COUNT(1) > 1
)

--> 6 records
```

Indeed. 2 sets of twins with one set having issues with one accession/kit number and the other having issues with two. This appears to require manual intervention to resolve.



#### Non matches

Let's investigate the other fields and see what else matches on the matches so we can see why some didn't.


```SQL
IF OBJECT_ID('health_lab.linked_records', 'U') IS NOT NULL
	DROP TABLE health_lab.linked_records;
SELECT cert_year_num, b.inf_hospnum, s.patient_id,
	s.accession_number, s.kit_number,
	s.birth_date, b.bth_date,
	s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir,
	s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam,
	s.mom_surname, b.mom_snam,
	s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip,
	s.address, b.mom_address
INTO health_lab.linked_records
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum = s.patient_id
	OR b.inf_hospnum = s.patient_id_pre
	OR b.inf_hospnum = s.patient_id_suf
	OR b.inf_hospnum = s.patient_id_prex
	OR b.inf_hospnum = s.patient_id_sufx
	OR b.inf_hospnum = s.patient_id_prexi
	OR b.inf_hospnum = s.patient_id_sufxi
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7

--> 14335 in 5:00
```

```SQL
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
	WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
		bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
--> 2564

SELECT * FROM health_lab.linked_records
	WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
		bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
```

The contact facility is not always the same for each child.
This makes it not terribly helpful.






















#### Matching without the id numbers

So the other 226 of the 2790 birth records must be matched an other way.

Let's look at those unlinked records.

```SQL
SELECT cert_year_num, b.inf_hospnum,
	b.bth_date, b.mom_dob,
	b.name_fir, b.name_sur,
	b.mom_fnam, b.mom_snam, b.maiden_n,
	b.mom_rzip, b.mom_address
FROM vital.births b WHERE cert_year_num NOT IN (
	SELECT DISTINCT cert_year_num FROM health_lab.linked_records
		WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
			bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
) AND YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7

--> 226
```

The current screening data set only has these fields that could be useful in linking.

screening | birth equivalant
--------- | ----------------
patient_id | inf_hospnum
first_name | name_fir
last_name | name_sur
birth_date | bth_date
address | mom_address
city | mom_rci
zip_code | mom_rzip
mom_first_name | mom_fnam
mom_surname | mom_snam
mom_maiden_name | maiden_n
mom_birth_date | mom_dob
contact_facility | facility

City and facility will likely be unhelpful as they are simply not distinctive.
The child's first name is "BABY" or the like in half, so don't count on it.


```SQL
SELECT cert_year_num, b.inf_hospnum, s.accession_kit_number,
	b.bth_date, s.birth_date,
	b.mom_dob, s.mom_birth_date,
	b.name_fir, s.first_name,
	b.name_sur, s.last_name,
	b.mom_fnam, s.mom_first_name,
	b.mom_snam, s.mom_surname,
	b.maiden_n, s.mom_maiden_name,
	b.mom_rzip, s.zip_code,
	b.mom_address, s.address
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE cert_year_num NOT IN (
	SELECT DISTINCT cert_year_num FROM health_lab.linked_records
		WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
			bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
) AND YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
ORDER BY cert_year_num
```

Quite a few visible matches.

```SQL
SELECT COUNT( DISTINCT cert_year_num )
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE cert_year_num NOT IN (
	SELECT DISTINCT cert_year_num FROM health_lab.linked_records
		WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
			bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
) AND YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
ORDER BY cert_year_num

--> 180
```

```SQL
IF OBJECT_ID('health_lab.linked_records', 'U') IS NOT NULL
	DROP TABLE health_lab.linked_records;
SELECT cert_year_num, b.inf_hospnum, s.patient_id,
	s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date,
	s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir,
	s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam,
	s.mom_surname, b.mom_snam,
	s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip,
	s.address, b.mom_address
INTO health_lab.linked_records
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON ( b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi )
	OR ( b.bth_date = s.birth_date
		AND b.mom_dob = s.mom_birth_date
		AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7

--> 16106 records in 5:29
```

```SQL
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
	WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
		bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
--> 2744
```


```SQL
WITH mycte AS (
	SELECT DISTINCT cert_year_num, accession_kit_number
	FROM health_lab.linked_records
	WHERE ( ( bth_date = birth_date ) OR ( ( mom_dob = mom_birth_date ) AND
		bth_date BETWEEN DATEADD(day,-8,birth_date) AND DATEADD(day,8,birth_date) ) )
)
SELECT * FROM mycte WHERE accession_kit_number IN (
	SELECT accession_kit_number FROM mycte GROUP BY accession_kit_number HAVING COUNT(1) > 1
)
```





#### Anticipated Fuzzy Matching On Names

This will likely be an ugly join based on names.
Comparing last names and maiden names, separate and together, with or without a '-',
and likely with the SQL function DIFFERENCE, which uses SOUNDEX.
I did some previous meddling.
I created a simple function, bin.strip, to remove spaces, dashes, and apostrophes.

```SQL
IF OBJECT_ID ( 'bin.strip', 'FN' ) IS NOT NULL
	DROP FUNCTION bin.strip;
GO
CREATE FUNCTION bin.strip( @str VARCHAR(255) )
	RETURNS VARCHAR(255)
BEGIN
	RETURN REPLACE( REPLACE( REPLACE( REPLACE( REPLACE( REPLACE( @str
		, '-','')
		, ' ','')
		,'''','')
		,'RR','R')
		,'SS','S')
		,'LL','L')
END
GO
```

Something twisted like the following is to be expected.

```SQL
SELECT *
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
	AND ( DIFFERENCE(bin.strip(b.name_sur),bin.strip(s.last_name)) = 4
		OR DIFFERENCE(bin.strip(b.mom_snam),bin.strip(s.mom_surname)) = 4
		OR DIFFERENCE(bin.strip(b.maiden_n),bin.strip(s.mom_surname)) = 4
		OR DIFFERENCE(b.maiden_n+b.mom_snam,s.mom_surname) = 4
		OR bin.strip(b.name_sur) = bin.strip(s.last_name)
		OR bin.strip(b.maiden_n) = bin.strip(s.last_name)
		OR bin.strip(b.mom_snam) = bin.strip(s.mom_surname)
		OR bin.strip(b.maiden_n) = bin.strip(s.mom_surname)
		OR bin.strip(b.name_sur) = bin.strip(s.last_name + s.mom_surname)
		OR bin.strip(b.maiden_n+b.name_sur) = bin.strip(s.last_name)
		OR bin.strip(b.maiden_n+b.name_sur) = bin.strip(s.mom_surname)
		OR bin.strip(b.maiden_n+b.mom_snam) = bin.strip(s.last_name)
		OR bin.strip(b.maiden_n+b.mom_snam) = bin.strip(s.mom_surname)
```











#### Nearing the Final Solution

These complex OR JOINs are resulting in many matches for the same birth records that are muddying the water.
Its surprising how many children are born on the same day to mother's also born on the same day in the same zip code.
While it is only a handful per year, it is not 0.

Ultimately, I think that it may be best to, rather than one large query, do a series of less strict JOINs and exclude any previous matched accession / kit numbers.

Here, I am simply inserting them into a temp table but ultimately these would be modified and inserted into the identifiers table.

1. Match all of ...
	0. hospital number / patient id (sub ids)
	0. birth dates match
	0. mother's birth dates match
	0. zip codes match
2. Match all of ...
	0. hospital number / patient id (sub ids)
	0. birth dates ( within 8 days )
	0. mother's birth dates match
	0. zip codes match
3. Match all of ...
	0. hospital number / patient id (sub ids)
	0. birth dates ( within 8 days )
	0. mother's birth dates match
4. Match all of ...
	0. hospital number / patient id (sub ids)
	0. birth dates ( within 8 days )
	0. zip codes match
5. Match all of ...
	0. hospital number / patient id (sub ids)
	0. birth dates match
6. Match all of ...
	0. birth dates match
	0. mother's birth dates match
	0. zip codes match
7. Match all of ...
	0. mother's birth dates match
	0. birth dates ( within 8 days )
	0. zip codes match


```SQL
IF OBJECT_ID('health_lab.linked_records', 'U') IS NOT NULL
	DROP TABLE health_lab.linked_records;
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	CAST('hospnum, dob, mothers dob, zip' AS VARCHAR(255)) AS match_method
INTO health_lab.linked_records
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON ( b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7

--> 12366 in 0:00 (yes, 0:00)
-- 2223 DISTINCT cert_year_num

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'hospnum, dob+/-8, mothers dob, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON ( b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 53 in 0:30
-- 2233 DISTINCT cert_year_num (10 more)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'hospnum, dob+/-8, mothers dob' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON ( b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 1299 in 0:30
-- 2480 DISTINCT cert_year_num (247 more)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'hospnum, dob+/-8, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON ( b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 458 in 0:14
-- 2554 DISTINCT cert_year_num (174 more)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'hospnum, dob' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON ( b.inf_hospnum = s.patient_id
		OR b.inf_hospnum = s.patient_id_pre
		OR b.inf_hospnum = s.patient_id_suf
		OR b.inf_hospnum = s.patient_id_prex
		OR b.inf_hospnum = s.patient_id_sufx
		OR b.inf_hospnum = s.patient_id_prexi
		OR b.inf_hospnum = s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 108 in 0:10
--  2564 DISTINCT cert_year_num (10 more)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'dob, mothers dob, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 1008 in 0:40
--  2740 DISTINCT cert_year_num (179 more)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'mothers dob, dob+/-8, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.mom_dob = s.mom_birth_date
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND CAST(b.mom_rzip AS VARCHAR) = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 3 in 0:11
--  2741 DISTINCT cert_year_num (1 more)

-- Running this entire section of code takes ... 2:00 linking 2741 of the 2790 birth records.
```


This seems to be progressing nicely.
Next I think that I'll begin to include name comparisons as well as attempt to compare normalized address.







#### Adding address comparison to the mix

The address lines contain a lot of abbreviations for things like North, South, Street, Drive, Court, etc.
To compare, it'd be a good idea to "normalize" both versions by making an array of modification ...
* Replace all punctuation with a space
* Expand all abbreviations
* Remove all road types (Drive, Street, Way, Court, Circle, ...) as both addresses don't include
* Convert 1st to First, 2nd to Second, etc.

I've seen some transpositions, 2500 vs 5200.
I've also seen some extra zeros, 2001 vs 20001.
No real convenient way to compare those.
Perhaps trim off the first "word" in the address line to remove the number and then just compare the street name?



This ~~could~~ will be tricky.



* `address = mom_address` looks like it would include quite a few
* `address LIKE mom_address + '%'` would catch St for Street, Dr for Drive, etc. or those that don't include that part of the line (123 Main). It would miss common abbreviations for Lane, Boulevard, Road, Court, etc. though. mom_address seems to be more verbose containing the full names, not abbreviations.





#### Adding name comparison to the mix


Comparing the stripped (no spaces, dashes, apostrophes or other non-alphanumerics) names.
The screening data's Mom's Maiden Name field is usually NULL, so skipping.

Based on observation of the matches and missed matches, further comparison may consider doing other things to compare the names like ...
* Converting Zs to Ss
* Singling double letters
* Perhaps converting all vowels to a single character
* Using a LIKE regular expression rather than an equality
* Remove trailing Ss





#### All In

Let's have another go at this sequential matching using subsets from the following list.

* hospital / id numbers (in whole and in part)
* birth date
* birth date ( +/- 8 days )
* mother's birth date
* zip code
* address (normalized)
* all last / sur / maiden names, stripped, of course
* mother's first name, stripped
* child's first name. First screening usually doesn't have it, though.


 no. | number/id | dob | dob+-8 | mom dob | zip | address | last | mom first | child's first | notes
:---:|:---------:|:---:|:------:|:-------:|:---:|:-------:|:----:|:---------:|:-------------:|-------
  0  |     x     |  x  |        |    x    |  x  |    x    |  x   |     x     |               |
  1  |     x     |  x  |        |    x    |  x  |    x    |  x   |           |               |
  2  |     x     |  x  |        |    x    |     |    x    |  x   |           |               |
  3  |     x     |  x  |        |    x    |  x  |         |  x   |           |               |
  4  |     x     |  x  |        |    x    |  or |    or   |  or  |           |               |
  5  |     x     |     |    x   |    x    |  x  |    x    |  x   |           |               |
  6  |     x     |     |    x   |    x    |     |    x    |  x   |           |               |
  7  |     x     |     |    x   |    x    |  x  |         |  x   |           |               |
  8  |     x     |     |    x   |    x    |  or |    or   |  or  |           |               |
  9  |           |  x  |        |    x    |  x  |    x    |  x   |           |               |
 10  |           |  x  |        |    x    |     |    x    |  x   |           |               |
 11  |           |  x  |        |    x    |     |         |  x   |     x     |               |
 12  |           |  x  |        |    x    |  x  |         |  or  |     or    |               |
 16  |     x     |  x  |        |         |  x  |    x    |  x   |           |               |
 17  |     x     |  x  |        |         |  x  |         |  x   |           |               |
 18  |     x     |  x  |        |         |  x  |    x    |      |           |               |
 19  |     x     |  x  |        |         |     |         |  x   |     x     |               |
 20  |           |  x  |        |         |  x  |    x    |  x   |           |               |
 21  |     x     |  x  |        |    x    |     |         |      |     x     |               |
 22  |     x     |  x  |        |         |  x  |         |      |     x     |               |
 23  |           |     |    x   |    x    |  x  |    x    |  x   |     x     |               |
 24  |           |  x  |        |         |  or |    or   |  x   |     x     |               |
 25  |           |  x  |        |    x    |  x  |    x    |      |           |               |
 x1  |     x     |  x  |        |         |     |         |  x   |           |       x       |
 x2  |     x     |  x  |        |         |     |   SDX   | SDX  |           |               |
 x3  |     x     |  x  |        |    x    |     |   SDX   | SDX  |    SDX    |               |
 x4  |     x     |  x  |        |    x    |     |         | SDX  |    SDX    |       x       |


I've been copying and pasting so much, I've neglected to optimize some of my JOINing.
I'm changing the syntax of the hospital number to be IN the patient id list.
I'm also going to create some computed columns for the stripping of the name columns.
I'll also change that comparison to be IN a list as well.
As we've seen before, using UDF carry some performance cost.

```SQL
IF OBJECT_ID('health_lab.linked_records', 'U') IS NOT NULL
	DROP TABLE health_lab.linked_records;
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	CAST('0 hospnum, dob, mothers dob, zip, address, last name, mothers first name' AS VARCHAR(255)
		) AS match_method
INTO health_lab.linked_records
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND s._address = b._mom_address
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7

--> 9353 in 0:00 (yes, 0:00)
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 1710 DISTINCT cert_year_num


INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	CAST('1 hospnum, dob, mothers dob, zip, address, last name' AS VARCHAR(255))
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND s._address = b._mom_address
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    0 in 0:26
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 1710 DISTINCT cert_year_num

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'2 hospnum, dob, mothers dob, address, last name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND s._address = b._mom_address
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->  333 in 0:27
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 1771 DISTINCT cert_year_num


INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'3 hospnum, dob, mothers dob, zip, last name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 2067 in 0:09
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2142 DISTINCT cert_year_num


INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'4 hospnum, dob, mothers dob, (last name, address or zip)' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND ( b._mom_rzip = s.zip_code
		OR s._address = b._mom_address
		OR ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
				b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
			OR  s._last_name IN ( b._mom_snam, b._maiden_n,
				b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

--> 1912 in 0:12
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2470 DISTINCT cert_year_num

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'5 hospnum, dob+/-8, mothers dob, last name, address, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND s._address = b._mom_address
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   35 in 0:29
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2477 DISTINCT cert_year_num

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'6 hospnum, dob+/-8, mothers dob, address, name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
	AND s._address = b._mom_address
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    3 in 0:35
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2478 DISTINCT cert_year_num


INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'7 hospnum, dob+/-8, mothers dob, zip, last name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   12 in 0:10
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2480 DISTINCT cert_year_num


INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'8 hospnum, dob, mothers dob, (last name, address or zip)' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
	AND ( b._mom_rzip = s.zip_code
		OR s._address = b._mom_address
		OR ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
				b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
			OR  s._last_name IN ( b._mom_snam, b._maiden_n,
				b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    6 in 0:09
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2481 DISTINCT cert_year_num

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'9 dob, mothers dob, address, zip, last name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND s._address = b._mom_address
	AND b._mom_rzip = s.zip_code
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->  693 in 0:43
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2606 DISTINCT cert_year_num



INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'10 dob, mothers dob, address, last name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND s._address = b._mom_address
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   48 in 0:41
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2612 DISTINCT cert_year_num




INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'11 dob, mothers dob, last name, mothers first name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_fnam = s._mom_first_name
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->  210 in 0:56
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2651 DISTINCT cert_year_num




INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'12 dob, mothers dob, zip, (last name or mothers first name)' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND ( b._mom_fnam = s._mom_first_name
		OR ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
				b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
			OR  s._last_name IN ( b._mom_snam, b._maiden_n,
				b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->  102 in 0:13
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2665 DISTINCT cert_year_num



INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'16 hospnum, dob, last name, address, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND s._address = b._mom_address
	AND b._mom_rzip = s.zip_code
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->  290 in 0:32
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2712 DISTINCT cert_year_num


INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'17 hospnum, dob, last name, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b._mom_rzip = s.zip_code
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->  117 in 0:11
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2732 DISTINCT cert_year_num



INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'18 hospnum, dob, address, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND s._address = b._mom_address
	AND b._mom_rzip = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   45 in 0:32
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2738 DISTINCT cert_year_num






INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'19 hospnum, dob, last name, mothers first name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b._mom_fnam = s._mom_first_name
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   48 in 0:29
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2743 DISTINCT cert_year_num (98.5%)



INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'20 dob, address, zip, last name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND s._address = b._mom_address
	AND b._mom_rzip = s.zip_code
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   15 in 0:51
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2746 DISTINCT cert_year_num




INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'21 hospnum, dob, mothers dob, mothers first name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_fnam = s._mom_first_name
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   60 in 0:30
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2758 DISTINCT cert_year_num (98.85%)





INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'22 hospnum, dob, zip, mothers first name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b._mom_rzip = s.zip_code
	AND b._mom_fnam = s._mom_first_name
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   3 in 0:30
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2758 DISTINCT cert_year_num (98.85%)





INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'23 dob+/-8, mothers dob, last name, mothers first name, address, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date)
	AND b.mom_dob = s.mom_birth_date
	AND b._mom_rzip = s.zip_code
	AND s._address = b._mom_address
	AND b._mom_fnam = s._mom_first_name
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    3 in 0:35
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
--> 2759 DISTINCT cert_year_num (98.88%)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'24 dob, last name, mothers first name, (address or zip)' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b._mom_fnam = s._mom_first_name
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
	AND ( b._mom_rzip = s.zip_code OR s._address = b._mom_address )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   27 in 0:30
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2764 DISTINCT cert_year_num (99.07%)



INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'25 dob, mothers dob, address, zip' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON  b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND s._address = b._mom_address
	AND b._mom_rzip = s.zip_code
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->   12 in 0:31
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2766 DISTINCT cert_year_num (99.14%)






INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'x1 hospnum, dob, last name, childs first name' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b._name_fir = s._first_name
	AND ( s._mom_surname IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam )
		OR  s._last_name IN ( b._mom_snam, b._maiden_n,
			b._name_sur, b._maiden_n_name_sur, b._maiden_n_mom_snam ) )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    9 in 0:18
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2768 DISTINCT cert_year_num (99.21%)








INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'x2 hospnum, dob, zip, soundex last, soundex address)' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b._mom_rzip = s.zip_code
	AND DIFFERENCE(s._address,b._mom_address) = 4
	AND ( DIFFERENCE(s._mom_surname, b._mom_snam) = 4
		OR  DIFFERENCE(s._mom_surname, b._maiden_n) = 4
		OR  DIFFERENCE(s._mom_surname, b._name_sur) = 4
		OR  DIFFERENCE(s._last_name, b._mom_snam) = 4
		OR  DIFFERENCE(s._last_name, b._maiden_n) = 4
		OR  DIFFERENCE(s._last_name, b._name_sur) = 4 )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    3 in 0:18
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2769 DISTINCT cert_year_num (99.24%)

INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'x3 hospnum, dob, mdob, soundex last, soundex mothers first, soundex address)' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND DIFFERENCE(s._address,b._mom_address) = 4
	AND DIFFERENCE(b._mom_fnam,s._mom_first_name) = 4
	AND ( DIFFERENCE(s._mom_surname, b._mom_snam) = 4
		OR  DIFFERENCE(s._mom_surname, b._maiden_n) = 4
		OR  DIFFERENCE(s._mom_surname, b._name_sur) = 4
		OR  DIFFERENCE(s._last_name, b._mom_snam) = 4
		OR  DIFFERENCE(s._last_name, b._maiden_n) = 4
		OR  DIFFERENCE(s._last_name, b._name_sur) = 4 )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    0 in 0:15
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2769 DISTINCT cert_year_num (99.24%)



INSERT INTO health_lab.linked_records
SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'x4 hospnum, dob, mdob, childs first name, soundex mom first, soundex last' AS match_method
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.inf_hospnum IN ( s.patient_id, s.patient_id_pre, s.patient_id_suf,
		s.patient_id_prex, s.patient_id_sufx, s.patient_id_prexi, s.patient_id_sufxi )
	AND b.bth_date = s.birth_date
	AND b.mom_dob = s.mom_birth_date
	AND b._name_fir = s._first_name
	AND DIFFERENCE(b.mom_fnam,s.mom_first_name) = 4	-- NOTE, actual, not normalized
	AND ( DIFFERENCE(s._mom_surname, b._mom_snam) = 4
		OR  DIFFERENCE(s._mom_surname, b._maiden_n) = 4
		OR  DIFFERENCE(s._mom_surname, b._name_sur) = 4
		OR  DIFFERENCE(s._last_name, b._mom_snam) = 4
		OR  DIFFERENCE(s._last_name, b._maiden_n) = 4
		OR  DIFFERENCE(s._last_name, b._name_sur) = 4 )
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)

-->    3 in 0:30
SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records
--> 2770 DISTINCT cert_year_num (99.28%)








-- Try to link linked screening records to unlinked screening records

SELECT DISTINCT l.*,
	s1.birth_date, s1.mom_birth_date, s1.last_name, s1.first_name, s1.mom_surname, s1.address,
	s2.birth_date, s2.mom_birth_date, s2.last_name, s2.first_name, s2.mom_surname, s2.address
FROM health_lab.linked_records l
JOIN health_lab.newborn_screenings s1
ON l.accession_kit_number = s1.accession_kit_number
JOIN health_lab.newborn_screenings s2
ON s1.patient_id = s2.patient_id
	AND s1.birth_date = s2.birth_date
--	AND s1.mom_surname = s2.mom_surname -- for some reason makes MUCH slower
WHERE s2.accession_kit_number NOT IN (SELECT accession_kit_number FROM health_lab.linked_records)
ORDER BY l.cert_year_num

-->   14 rows, 3 seconds
-- It should be noted that, while this is useful, it won't add to the number of children
-- as it only links already linked children to other screening results.


```

Observational recommendation that there be at least 4 join values.
Near the end, the hospital number + birth date join just wasn't enough.

So, who's not linked?

```SQL
SELECT cert_year_num, inf_hospnum, plurality,
	bth_date, mom_dob, name_fir, name_sur, mom_fnam, mom_snam,
	maiden_n, mom_rzip, mom_address
FROM vital.births
WHERE YEAR(bth_date) = 2015 and MONTH(bth_date) >= 7
	AND cert_year_num NOT IN (
		SELECT DISTINCT cert_year_num FROM health_lab.linked_records)

-->   xx in 0:23
-- xx DISTINCT cert_year_num
```

Nothing obvious.




Meddling...

```SQL
SELECT cert_year_num, b.inf_hospnum, s.patient_id,
	s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam,
	s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address
FROM vital.births b
JOIN health_lab.newborn_screenings s
	ON b.bth_date = s.birth_date AND b.mom_dob = s.mom_birth_date
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND accession_kit_number NOT IN (
		SELECT DISTINCT accession_kit_number FROM health_lab.linked_records)
ORDER BY s.accession_kit_number
```




TWINS!
```SQL
SELECT * FROM health_lab.linked_records WHERE accession_kit_number IN (
	SELECT accession_kit_number FROM (
		SELECT DISTINCT cert_year_num, accession_kit_number
		FROM health_lab.linked_records ) blah
	GROUP BY accession_kit_number
	HAVING COUNT(1) > 1 )
```

#### The Making of the Monster

Let's mush all this together into a giant CROSS JOIN and see what happens.
We'll create a bunch of scores based on the matches and wrap that SELECT in a SELECT (or INSERT) on a condition of the sum of said scores.
This is gonna be awesome! Spectacularge!
Or quite possibly a horrific disaster.

```SQL
IF OBJECT_ID('health_lab.linked_records', 'U') IS NOT NULL
	DROP TABLE health_lab.linked_records;

-- Don't NEED this outside wrapper, but when actually using, will need to subselect this select.
SELECT *
INTO health_lab.linked_records FROM (

SELECT *,
	birth_score + mom_birth_score + zip_score + address_score + num_score +
		last_name_score + first_name_score + mom_first_name_score AS score,
	RANK() OVER( PARTITION BY accession_kit_number ORDER BY
		birth_score + mom_birth_score + zip_score + address_score + num_score +
			last_name_score + first_name_score + mom_first_name_score DESC ) AS rank
FROM (

SELECT cert_year_num, b.inf_hospnum, s.patient_id, s.accession_kit_number, b.plurality,
	s.birth_date, b.bth_date, s.mom_birth_date, b.mom_dob,
	s.first_name, b.name_fir, s.last_name, b.name_sur,
	s.mom_first_name, b.mom_fnam, s.mom_surname, b.mom_snam, s.mom_maiden_name, b.maiden_n,
	s.zip_code, b.mom_rzip, s.address, b.mom_address,
	'scoring cross join' AS match_method,
	CASE WHEN b.bth_date = s.birth_date    THEN 1.0
		WHEN b.bth_date BETWEEN DATEADD(day,-8,s.birth_date) AND DATEADD(day,8,s.birth_date) THEN 0.5
		ELSE 0.0 END AS birth_score,
	CASE WHEN b.mom_dob = s.mom_birth_date THEN 1.0
		WHEN (b.mom_dob_year = s.mom_birth_date_year AND b.mom_dob_month = s.mom_birth_date_month) THEN 0.5
		WHEN (b.mom_dob_day  = s.mom_birth_date_day  AND b.mom_dob_month = s.mom_birth_date_month) THEN 0.5
		WHEN (b.mom_dob_year = s.mom_birth_date_year AND b.mom_dob_day   = s.mom_birth_date_day)   THEN 0.5
--		WHEN (YEAR(b.mom_dob) = YEAR(s.mom_birth_date) AND MONTH(b.mom_dob) = MONTH(s.mom_birth_date)) THEN 0.5
--		WHEN (DAY(b.mom_dob) = DAY(s.mom_birth_date) AND MONTH(b.mom_dob) = MONTH(s.mom_birth_date)) THEN 0.5
--		WHEN (YEAR(b.mom_dob) = YEAR(s.mom_birth_date) AND DAY(b.mom_dob) = DAY(s.mom_birth_date)) THEN 0.5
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
	CASE WHEN b._mom_fnam = s._mom_first_name THEN 1.0   ELSE 0.0 END AS mom_first_name_score
FROM vital.births b CROSS JOIN health_lab.newborn_screenings s
--WHERE YEAR(b.bth_date) = 2015   AND MONTH(b.bth_date) >= 7
--	AND YEAR(s.birth_date) = 2015 AND MONTH(s.birth_date) >= 7
WHERE b.bth_date_year = 2015   AND b.bth_date_month >= 7
	AND s.birth_date_year = 2015 AND s.birth_date_month >= 7
	AND s.zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433',
		'89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452',
		'89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509',
		'89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523',
		'89533', '89555', '89557', '89570', '89595', '89599', '89704' )

) AS computing_scores
WHERE birth_score + mom_birth_score + zip_score + address_score + num_score +
	last_name_score + first_name_score + mom_first_name_score >= 4

) AS ranked
WHERE rank = 1

SELECT COUNT(DISTINCT cert_year_num) FROM health_lab.linked_records
SELECT COUNT(DISTINCT cert_year_num)/2790. FROM health_lab.linked_records

--> 2729 in 56 seconds! Fine tuning forthcoming.
--> 2735 in 2:09! (98.03%) (15896 rows)
--> Removing screening WHERE conditions should slightly increase count and substantially increase time.
--> Indeed 2729 -> 2747 and 0:56 to 8:31

--> More fine tuning.
--> Without the screening WHERE clause, 16061 records in 1:42:08. Yes, almost 2 hours!
--> 2756 matches! (98.78%)

--> More fine tuning. Split address. Split mom's dob.
--> With the screening WHERE clause, 15929 records in 13:01, 2741 matched, 98.24%
--> Without the screening WHERE clause, 16091 records in 2:14:12, 2761 matched, 98.96%

--> More tuning.
--> With the screening WHERE clause, 16502 records in 12:59, 2746 matched, 98.42%
--> Without the screening WHERE clause, NOT DOING IN TESTING AS TAKES TOO LONG. Adds ~0.75%

--> Added select by rank. This dropped the total count or records as there were ~1300 duplicates.
--> Will still have a couple twins to don't have distinguishing numbers or scores claim duplicate record.
--> Also noticed that some twins or triplets, all screening use one hospital number for all.
--> Like this, we just can't determine correct owner.
--> With the screening WHERE clause, 15271 records in 3:00, 2746 matched, 98.42%

--> WithOUT the screening WHERE clause, 15460 records in 26:52, 2770 matched, 99.28%
--> Added A BUNCH of indexes ...
--> WithOUT the screening WHERE clause, 15460 records in 26:32, 2770 matched, 99.28%
--> Surprised that the use of a couple more computed columns and all the indexes didn't take time off.
```

It should be noted that many obvious previous matches that now don't match are due to the screening zip code now being outside of Washoe County or even NULL.



