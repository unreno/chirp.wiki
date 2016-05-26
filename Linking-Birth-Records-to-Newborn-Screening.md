### Linking Birth Records to Newborn Screening

First off, it should be noted that my newborn screening data set does not include any data.
It is simply kit and accession numbers, potentially a patient id, child and mother birth dates, several name fields, and contact info.
I presume that the actual data sets will include test results.


#### Birth Record Birth Date Range

```SQL
SELECT YEAR(bth_date) AS birth_year, MONTH(bth_date) AS birth_month, COUNT(1) AS count
FROM vital.births
GROUP BY YEAR(bth_date),MONTH(bth_date)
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
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433', '89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452', '89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509', '89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523', '89533', '89555', '89557', '89570', '89595', '89599', '89704' )
GROUP BY YEAR(birth_date),MONTH(birth_date)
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


```SQL
SELECT COUNT(1) FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433', '89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452', '89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509', '89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523', '89533', '89555', '89557', '89570', '89595', '89599', '89704' )
AND YEAR(birth_date) = 2015 and MONTH(birth_date) >= 7

--> 15507
```


```SQL
SELECT COUNT(DISTINCT kit_number) FROM health_lab.newborn_screenings
WHERE zip_code IN ( '89402', '89405', '89412', '89424', '89431', '89432', '89433', '89434', '89435', '89436', '89439', '89441', '89442', '89450', '89451', '89452', '89501', '89502', '89503', '89504', '89505', '89506', '89507', '89508', '89509', '89510', '89511', '89512', '89513', '89515', '89519', '89520', '89521', '89523', '89533', '89555', '89557', '89570', '89595', '89599', '89704' )
AND YEAR(birth_date) = 2015 and MONTH(birth_date) >= 7

--> 5165
```

So we've got nearly twice as many kits as birth records.
I believe that this is to be expected as each child is supposed to be screened twice.
Once at birth from the hospital and then once more at the parent's discretion.

#### Linking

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
JOIN health_lab.newborn_screenings s ON s.patient_id LIKE '%' + b.inf_hospnum + '%'
WHERE YEAR(b.bth_date) = 2015 and MONTH(b.bth_date) >= 7
	AND b.bth_date = s.birth_date
	AND s.patient_id IS NOT NULL
	AND b.inf_hospnum IS NOT NULL

--> 2577
```

Wow! That's 92%.




