# Provisional CHIRP Data Warehouse Structure and Dictionary


**Be advised that some of the tables / spreadsheets on this page are too wide for Github.**

**You can scroll sideways even though there is no scroll bar.**




**Constructive criticism is expected.**


##	Table of Contents

* [Structure](#structure)
* [Extraction](#extraction)
* [Content](#content)
	*	[Concept Value Counts](#2015-concept-value-counts)
* [WebIZ](#webiz)
	*	[Transformation Table](#webiz-transformation-table)
* [Immunization Interrogation](#immunization-interrogation)
	*	[DTaP](#dtap)
	*	[Hep B](#hep-b)
	*	[IPV](#ipv)
	*	[PCV-13](#pcv-13)
	*	[HIB](#hib)
	*	[Rotavirus](#rotavirus)
	*	[7 month counts](#7-month-counts)
	*	[7 month counts in single query](#7-month-counts-in-single-query)
* [Final Report](#final-report)
* [References](#references)




##	Structure


Due to the complex nature of merging disparate data sets from multiple sources, the structure of the CHIRP Data Warehouse was based on an existing product: the i2b2 Data Repository. This product was designed for just this.


In their words ...

---

The i2b2 data mart is a data warehouse modeled on the star schema structure first proposed by Ralph Kimball. The database schema looks like a star, with one central fact table surrounded by one or more dimension tables. The most important concept regarding the construction of a star schema is identifying what constitutes a fact.

In healthcare, a logical fact is an observation on a patient. It is important to note that an observation may not represent the onset or date of the condition or event being described, but instead is simply a recording or a notation of something. For example, the observation of 'diabetes' recorded in the database as a 'fact' at a particular time does not mean that the condition of diabetes began exactly at that time, only that a diagnosis was recorded at that time (there may be many diagnoses of diabetes for this patient over time).

The fact table contains the basic attributes about the observation, such as the patient and provider numbers, a concept code for the concept observed, a start and end date, and other parameters described in this document. In the i2b2, the fact table is called OBSERVATION_FACT.

---


We, however, are only using a small and modified piece of its structural design: the fact table which I called simple "observations". It is certainly possible and even probable that future versions of our warehouse will include additional tables, often called dimensions, containing patient, provider, visit or other logical data subsets that can be consistently grouped together to minimize the number of joins needed when querying.

The structure of our "observations" table can be obtained from the database itself with the following SQL command ...

```SQL
SELECT COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'observations'
```

... which yields ...

COLUMN_NAME | DATA_TYPE | CHARACTER_MAXIMUM_LENGTH
----------- | --------- | ------------------------
id | INT |
chirp_id | INT |
provider_id | INT |
concept | VARCHAR | 255
started_at | DATETIME |
ended_at | DATETIME |
value | VARCHAR | 255
units | VARCHAR | 20
raw | VARCHAR | 255
downloaded_at | DATETIME |
source_schema | VARCHAR | 50
source_table | VARCHAR | 50
source_id | INT |
imported_at | DATETIME |


DATA_TYPEs
*	INT - integer value from approximately -2 billion to +2 billion
*	VARCHAR - variable length character string, with a set maximum length
*	DATETIME - a date and time relative to UTC


COLUMN_NAMEs
*	id ( INT ) - Database assigned, auto incremented record identifier.
*	chirp_id ( INT ) - The child’s unique project identifier.
*	provider_id ( INT ) - The provided provider id for a given fact.
*	concept ( VARCHAR 255 ) - Description of the fact, usually the field name from the data source.
*	started_at ( DATETIME ) - Starting date and time of fact.
*	ended_at ( DATETIME ) - Ending date and time of fact.
*	value ( VARCHAR 255 ) - Value of the fact. Usually the measured value, eg. height, weight.
*	units ( VARCHAR 20 ) - Units of the measure fact.
*	raw ( VARCHAR 255 ) - The raw field value from the source.
*	downloaded_at ( DATETIME ) - When the data file was acquired.
*	source_schema ( VARCHAR 50 ) - The data source schema, eg. vital, lab, webiz
*	source_table ( VARCHAR 50 ) - The table of the fact data, eg. births, immunizations
*	source_id ( INT ) - The record identifier from the import raw data table.
*	imported_at ( DATETIME ) - When the data was imported into the observations table.



##	Extraction


Our data is imported into tables of the same structure as its source, whether it be birth, death, newborn screening, webiz, etc. SQL procedures are in development to match individuals for different data sets. Once a match is made to a birth record, the current core of the CHIRP data set, certain data points are imported into the observations table at one point per record.

In general, extracting data will require a JOIN for each additional desired data point.


For example, getting the number of CHIRP identifiers in entire the warehouse...

```SQL
SELECT COUNT(DISTINCT chirp_id) FROM dbo.observations

--	5670
```

... or just that for those born in 2015 ...

```SQL
SELECT COUNT(DISTINCT chirp_id) FROM dbo.observations o
WHERE o.concept = 'DEM:DOB' AND o.value BETWEEN '2015-01-01' AND '2015-12-31'

--	5432
```

Additionally, extracting birth counts by quarter can be done in a single query with a JOIN.

```SQL
SELECT 'Qtr ' + CAST(DATEPART(quarter,o1.value) AS VARCHAR) + ' ' +
		CAST(DATEPART(year,o1.value) AS VARCHAR) AS quarter,
	CASE WHEN (GROUPING(DATEPART(year,o1.value)) = 0 AND GROUPING(o2.value) = 1) THEN 'All Births'
		WHEN o2.value = 'Yes' THEN 'Live Births'
		WHEN o2.value = 'No' THEN 'Stillbirths'
		ELSE o2.value
	END AS inf_liv,
	COUNT(*) AS count
FROM dbo.observations o1
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB'
	AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'inf_liv'
GROUP BY DATEPART(quarter,o1.value), DATEPART(year,o1.value), o2.value WITH ROLLUP
HAVING DATEPART(quarter,o1.value) IS NOT NULL AND DATEPART(year,o1.value) IS NOT NULL
ORDER BY DATEPART(quarter,o1.value), DATEPART(year,o1.value), o2.value
```

And this will generate the following table.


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


































##	Content




The following SQL code will display the current concepts and value counts for those born in 2015.

```SQL
SELECT o2.source_schema, o2.source_table, o2.concept, d.label, o2.value, COUNT(1) AS count
FROM dbo.observations o1
LEFT JOIN dbo.observations o2
	ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.dictionary d
	ON o2.source_schema = d._schema
	AND o2.source_table = d._table
	AND o2.concept = d.field
WHERE
	o1.concept = 'DEM:DOB' AND o1.value BETWEEN '2015-01-01' AND '2015-12-31'
	AND d.codeset IS NOT NULL
GROUP BY o2.source_schema, o2.source_table, o2.concept, d.label, o2.value
ORDER BY o2.source_schema, o2.source_table, o2.concept, o2.value
```


As of this writing, October 24, 2016, the warehouse contains birth data for all of 2015 and part of January 2016, newborn screening data from the second half of 2015, and immunization data from January 1, 2010. The concept code counts for all matched and imported data for coded fields (not dates, counts or free text) for those born in Washoe County in 2015 are as follows.

I have just noticed that about 70 have a "birth county" not in Washoe County. It was my assumption that this data set was only for those born in Washoe County. This will require further investigation to clarify.


###	2015 Concept Value Counts

source_schema | source_table | concept | label | value | count
------------- | ------------ | ------- | ----- | ----- | -----
vital | births | ac_anemia | Anemia (Hct<39/Hgb<13) | No | 5420
vital | births | ac_anemia | Anemia (Hct<39/Hgb<13) | Yes | 12
vital | births | ac_antisepis | Antibiotics fro Neonatal Sepsis | No | 5377
vital | births | ac_antisepis | Antibiotics fro Neonatal Sepsis | Yes | 55
vital | births | ac_bthinjury | Birth Injury | No | 5429
vital | births | ac_bthinjury | Birth Injury | Yes | 3
vital | births | ac_fas | Fetal Alcohol Syndrome | No | 5432
vital | births | ac_hyaline | Hyaline Membrane Disease / Rds | No | 5301
vital | births | ac_hyaline | Hyaline Membrane Disease / Rds | Yes | 131
vital | births | ac_mecon | Meconium Aspiration Syndrome | No | 5424
vital | births | ac_mecon | Meconium Aspiration Syndrome | Yes | 8
vital | births | ac_nicu | NICU Admission | No | 5015
vital | births | ac_nicu | NICU Admission | Yes | 417
vital | births | ac_none | No Abnormal Conditions | No | 1947
vital | births | ac_none | No Abnormal Conditions | Yes | 3485
vital | births | ac_oth | Other Abnormal Conditions | No | 3561
vital | births | ac_oth | Other Abnormal Conditions | Yes | 1831
vital | births | ac_seizures | Seizures | No | 5432
vital | births | ac_surf | Surfactant Replacement Therapy | No | 5408
vital | births | ac_surf | Surfactant Replacement Therapy | Yes | 24
vital | births | ac_ventless | Assist Ventilation Immediately | No | 4968
vital | births | ac_ventless | Assist Ventilation Immediately | Yes | 464
vital | births | ac_ventmore | Assist Ventilation More than 6 Hrs | No | 5350
vital | births | ac_ventmore | Assist Ventilation More than 6 Hrs | Yes | 82
vital | births | acn_anencep | Anencephaly | No | 5432
vital | births | acn_cdit | Suspected Chromosomal Disorder-Karyotype | Confirmed | 1
vital | births | acn_cdit | Suspected Chromosomal Disorder-Karyotype | No | 5365
vital | births | acn_cdit | Suspected Chromosomal Disorder-Karyotype | Pending | 3
vital | births | acn_chromoth | Other Chromosomal Anomalies | No | 5430
vital | births | acn_chromoth | Other Chromosomal Anomalies | Yes | 2
vital | births | acn_circ | Other Circulatory / Respiratory Anomalies | No | 5378
vital | births | acn_circ | Other Circulatory / Respiratory Anomalies | Yes | 54
vital | births | acn_cleftlip | Cleft Lip With or Without Cleft Palate | No | 5428
vital | births | acn_cleftlip | Cleft Lip With or Without Cleft Palate | Yes | 4
vital | births | acn_cleftpalate | Cleft Palate Alone | No | 5432
vital | births | acn_clubft | Club Foot | No | 5427
vital | births | acn_clubft | Club Foot | Yes | 5
vital | births | acn_diaphhern | Congenital Diaphragmatic Hernia | No | 5432
vital | births | acn_downs | Down Syndrome-Karyotype | Confirmed | 3
vital | births | acn_downs | Down Syndrome-Karyotype | No | 5365
vital | births | acn_downs | Down Syndrome-Karyotype | Pending | 1
vital | births | acn_gastro | Other Gastrointestinal Anomalies | No | 5426
vital | births | acn_gastro | Other Gastrointestinal Anomalies | Yes | 6
vital | births | acn_gastrosch | Gastroschisis | No | 5431
vital | births | acn_gastrosch | Gastroschisis | Yes | 1
vital | births | acn_hrtdis | Cyanotic Congenital Heart Disease | No | 5422
vital | births | acn_hrtdis | Cyanotic Congenital Heart Disease | Yes | 10
vital | births | acn_hrtmal | Heart Malformations | No | 5426
vital | births | acn_hrtmal | Heart Malformations | Yes | 6
vital | births | acn_hypos | Hypospadias | No | 5432
vital | births | acn_limbred | Limb Reduction Defect | No | 5431
vital | births | acn_limbred | Limb Reduction Defect | Yes | 1
vital | births | acn_malgen | Malformed Genitalia | No | 5431
vital | births | acn_malgen | Malformed Genitalia | Yes | 1
vital | births | acn_micro | Microcephalus | No | 5432
vital | births | acn_muscle | Other Musculoskeletal / Integumental Anomalies | No | 5420
vital | births | acn_muscle | Other Musculoskeletal / Integumental Anomalies | Yes | 12
vital | births | acn_nervous | Other Central Nervous System Anomalies | No | 5425
vital | births | acn_nervous | Other Central Nervous System Anomalies | Yes | 7
vital | births | acn_none | No Anomalies | No | 123
vital | births | acn_none | No Anomalies | Yes | 5309
vital | births | acn_omphal | Omphalocele | No | 5431
vital | births | acn_omphal | Omphalocele | Yes | 1
vital | births | acn_oth | Other Anomalies | No | 5393
vital | births | acn_oth | Other Anomalies | Yes | 14
vital | births | acn_polydact | Polydactyly / Syndactyly / Adactyly | No | 5429
vital | births | acn_polydact | Polydactyly / Syndactyly / Adactyly | Yes | 3
vital | births | acn_rectal | Rectal Atresia / Stenosis | No | 5431
vital | births | acn_rectal | Rectal Atresia / Stenosis | Yes | 1
vital | births | acn_renal | Renal Agenesis | No | 5432
vital | births | acn_spina | Meningomyelocele / Spina Bifida | No | 5432
vital | births | acn_tracheo | Tracheo-Esophageal Fistula / Esophageal Atresia | No | 5431
vital | births | acn_tracheo | Tracheo-Esophageal Fistula / Esophageal Atresia | Yes | 1
vital | births | acn_urogen | Other Urogenital Anomalies | No | 5413
vital | births | acn_urogen | Other Urogenital Anomalies | Yes | 19
vital | births | alcohol | Alcohol Use | No | 5364
vital | births | alcohol | Alcohol Use | Refused/Not Applicable | 24
vital | births | alcohol | Alcohol Use | Unknown | 21
vital | births | alcohol | Alcohol Use | Yes | 23
vital | births | attendant | Attendant Type | CNM/CM | 455
vital | births | attendant | Attendant Type | DO | 31
vital | births | attendant | Attendant Type | MD | 4594
vital | births | attendant | Attendant Type | Other | 348
vital | births | attendant | Attendant Type | Other Midwife | 4
vital | births | birth_ci | Birth City | 0 | 2
vital | births | birth_ci | Birth City | Carson City | 56
vital | births | birth_ci | Birth City | Fallon | 2
vital | births | birth_ci | Birth City | Incline Village | 1
vital | births | birth_ci | Birth City | Las Vegas | 8
vital | births | birth_ci | Birth City | Other Washoe Towns | 1024
vital | births | birth_ci | Birth City | Other White Pine Towns | 1
vital | births | birth_ci | Birth City | Reno | 4320
vital | births | birth_ci | Birth City | Sparks | 17
vital | births | birth_ci | Birth City | Winnemucca | 1
vital | births | birth_co | Birth County | 0 | 1
vital | births | birth_co | Birth County | Carson City | 59
vital | births | birth_co | Birth County | Churchill | 2
vital | births | birth_co | Birth County | Clark | 8
vital | births | birth_co | Birth County | Humboldt | 1
vital | births | birth_co | Birth County | Washoe | 5361
vital | births | birth_st | Birth State | NV | 5432
vital | births | breastfeeding | Breastfeeding Planned / Is Infant Being Breastfed | No | 487
vital | births | breastfeeding | Breastfeeding Planned / Is Infant Being Breastfed | Unknown | 43
vital | births | breastfeeding | Breastfeeding Planned / Is Infant Being Breastfed | Yes | 4902
vital | births | bth_route | Final Birth Route | Cesarean | 1520
vital | births | bth_route | Final Birth Route | Vaginal/Forceps | 16
vital | births | bth_route | Final Birth Route | Vaginal/Spontaneous | 3749
vital | births | bth_route | Final Birth Route | Vaginal/Vacuum | 147
vital | births | bthwt_unit | Grams or Pounds | Grams | 3462
vital | births | bthwt_unit | Grams or Pounds | Pounds | 1970
vital | births | bwt_grp | Birth Weight Group | Low Birth Weight (>=1,500g, <2,500g) | 383
vital | births | bwt_grp | Birth Weight Group | Normal Birth Weight (>=2,500g, <=8,000g) | 4981
vital | births | bwt_grp | Birth Weight Group | Very Low Birth Weight (<1,500g) | 68
vital | births | certifier | Certifier Type | CNM/CM | 18
vital | births | certifier | Certifier Type | MD | 2
vital | births | certifier | Certifier Type | Other | 5410
vital | births | certifier | Certifier Type | Other Midwife | 2
vital | births | cld_abrplac | Abruption Placenta | No | 5369
vital | births | cld_abrplac | Abruption Placenta | Yes | 63
vital | births | cld_anesth | Anesthetic Complications | No | 5427
vital | births | cld_anesth | Anesthetic Complications | Yes | 5
vital | births | cld_antibiotic | Antibiotics During Labor | No | 4470
vital | births | cld_antibiotic | Antibiotics During Labor | Yes | 962
vital | births | cld_aug | Augmentation of Labor | No | 4662
vital | births | cld_aug | Augmentation of Labor | Yes | 770
vital | births | cld_bleed | Other Excessive Bleeding | No | 5340
vital | births | cld_bleed | Other Excessive Bleeding | Yes | 92
vital | births | cld_cephpelv | Cephalopelvic Disproportion | No | 5379
vital | births | cld_cephpelv | Cephalopelvic Disproportion | Yes | 53
vital | births | cld_chorio | Chorioamnionitis Diagnosed During Labor | No | 5352
vital | births | cld_chorio | Chorioamnionitis Diagnosed During Labor | Yes | 80
vital | births | cld_cordpro | Cord Prolapse | No | 5423
vital | births | cld_cordpro | Cord Prolapse | Yes | 9
vital | births | cld_dysfunc | Dysfunctional Labor | No | 5267
vital | births | cld_dysfunc | Dysfunctional Labor | Yes | 165
vital | births | cld_epi | Epidural or Spinal Anesthesia | No | 1527
vital | births | cld_epi | Epidural or Spinal Anesthesia | Yes | 3905
vital | births | cld_febrile | Febrile (>100F or >38C) | No | 5306
vital | births | cld_febrile | Febrile (>100F or >38C) | Yes | 126
vital | births | cld_fetalintol | Fetal intolerance | No | 4810
vital | births | cld_fetalintol | Fetal intolerance | Yes | 622
vital | births | cld_induc | Induction of Labor | No | 4152
vital | births | cld_induc | Induction of Labor | Yes | 1280
vital | births | cld_mecon | Meconium Staining of the Amniotic Fluid | No | 4733
vital | births | cld_mecon | Meconium Staining of the Amniotic Fluid | Yes | 699
vital | births | cld_none | No Complications of Labor | No | 5063
vital | births | cld_none | No Complications of Labor | Yes | 369
vital | births | cld_nonvert | Non-vertex Presentation | No | 5257
vital | births | cld_nonvert | Non-vertex Presentation | Yes | 175
vital | births | cld_oth | Other Complications of Labor | No | 2238
vital | births | cld_oth | Other Complications of Labor | Yes | 3186
vital | births | cld_placprev | Placenta Previa | No | 5397
vital | births | cld_placprev | Placenta Previa | Yes | 35
vital | births | cld_seizures | Seizures During Labor | No | 5430
vital | births | cld_seizures | Seizures During Labor | Yes | 2
vital | births | cld_steroid | Steroids for Lung Maturity Prior to Delivery | No | 5306
vital | births | cld_steroid | Steroids for Lung Maturity Prior to Delivery | Yes | 126
vital | births | drug_use | Drug Use | No | 4375
vital | births | drug_use | Drug Use | Refused/Not Applicable | 26
vital | births | drug_use | Drug Use | Unknown | 20
vital | births | drug_use | Drug Use | Yes | 1011
vital | births | fa_age1 | Father's Age Group | 15-17 | 28
vital | births | fa_age1 | Father's Age Group | 18-19 | 124
vital | births | fa_age1 | Father's Age Group | 20-24 | 760
vital | births | fa_age1 | Father's Age Group | 25-29 | 1250
vital | births | fa_age1 | Father's Age Group | 30-34 | 1392
vital | births | fa_age1 | Father's Age Group | 35-39 | 831
vital | births | fa_age1 | Father's Age Group | 40-44 | 338
vital | births | fa_age1 | Father's Age Group | 45+ | 195
vital | births | fa_age1 | Father's Age Group | Unknown | 514
vital | births | fa_amind | Father is American Indian | No | 5284
vital | births | fa_amind | Father is American Indian | Yes | 119
vital | births | fa_asian | Father is Asian | No | 5353
vital | births | fa_asian | Father is Asian | Yes | 47
vital | births | fa_asianoth | Father is Other Asian | No | 5380
vital | births | fa_asianoth | Father is Other Asian | Yes | 22
vital | births | fa_black | Father is Black | No | 5134
vital | births | fa_black | Father is Black | Yes | 269
vital | births | fa_bst | Father's Birth State | AK | 17
vital | births | fa_bst | Father's Birth State | AL | 5
vital | births | fa_bst | Father's Birth State | AR | 8
vital | births | fa_bst | Father's Birth State | AZ | 45
vital | births | fa_bst | Father's Birth State | CA | 1422
vital | births | fa_bst | Father's Birth State | Canada | 9
vital | births | fa_bst | Father's Birth State | CO | 48
vital | births | fa_bst | Father's Birth State | CT | 8
vital | births | fa_bst | Father's Birth State | DC | 3
vital | births | fa_bst | Father's Birth State | DE | 1
vital | births | fa_bst | Father's Birth State | FL | 27
vital | births | fa_bst | Father's Birth State | GA | 10
vital | births | fa_bst | Father's Birth State | GU | 6
vital | births | fa_bst | Father's Birth State | HI | 25
vital | births | fa_bst | Father's Birth State | IA | 14
vital | births | fa_bst | Father's Birth State | ID | 30
vital | births | fa_bst | Father's Birth State | IL | 42
vital | births | fa_bst | Father's Birth State | IN | 17
vital | births | fa_bst | Father's Birth State | KS | 8
vital | births | fa_bst | Father's Birth State | KY | 4
vital | births | fa_bst | Father's Birth State | LA | 14
vital | births | fa_bst | Father's Birth State | MA | 14
vital | births | fa_bst | Father's Birth State | MD | 9
vital | births | fa_bst | Father's Birth State | ME | 5
vital | births | fa_bst | Father's Birth State | Mexico | 772
vital | births | fa_bst | Father's Birth State | MI | 29
vital | births | fa_bst | Father's Birth State | MN | 14
vital | births | fa_bst | Father's Birth State | MO | 16
vital | births | fa_bst | Father's Birth State | MS | 6
vital | births | fa_bst | Father's Birth State | MT | 19
vital | births | fa_bst | Father's Birth State | NC | 6
vital | births | fa_bst | Father's Birth State | ND | 9
vital | births | fa_bst | Father's Birth State | NE | 14
vital | births | fa_bst | Father's Birth State | NH | 6
vital | births | fa_bst | Father's Birth State | NJ | 15
vital | births | fa_bst | Father's Birth State | NM | 11
vital | births | fa_bst | Father's Birth State | NV | 1314
vital | births | fa_bst | Father's Birth State | NY | 45
vital | births | fa_bst | Father's Birth State | OH | 26
vital | births | fa_bst | Father's Birth State | OK | 12
vital | births | fa_bst | Father's Birth State | OR | 73
vital | births | fa_bst | Father's Birth State | PA | 27
vital | births | fa_bst | Father's Birth State | PR | 1
vital | births | fa_bst | Father's Birth State | Remainder of the World | 437
vital | births | fa_bst | Father's Birth State | RI | 4
vital | births | fa_bst | Father's Birth State | SC | 4
vital | births | fa_bst | Father's Birth State | SD | 7
vital | births | fa_bst | Father's Birth State | TN | 12
vital | births | fa_bst | Father's Birth State | TX | 70
vital | births | fa_bst | Father's Birth State | United States | 5
vital | births | fa_bst | Father's Birth State | Unknown | 518
vital | births | fa_bst | Father's Birth State | UT | 42
vital | births | fa_bst | Father's Birth State | VA | 19
vital | births | fa_bst | Father's Birth State | VI | 1
vital | births | fa_bst | Father's Birth State | VT | 3
vital | births | fa_bst | Father's Birth State | WA | 71
vital | births | fa_bst | Father's Birth State | WI | 18
vital | births | fa_bst | Father's Birth State | WV | 3
vital | births | fa_bst | Father's Birth State | WY | 12
vital | births | fa_bus | Father's Industry | 48 | 4
vital | births | fa_bus | Father's Industry | Accounting, auditing, and bookkeeping services | 7
vital | births | fa_bus | Father's Industry | Agricultural production, livestock | 17
vital | births | fa_bus | Father's Industry | Automotive repair and related services | 76
vital | births | fa_bus | Father's Industry | Banking | 24
vital | births | fa_bus | Father's Industry | Barber shops | 4
vital | births | fa_bus | Father's Industry | College and universities | 71
vital | births | fa_bus | Father's Industry | Computer and data processing services | 1
vital | births | fa_bus | Father's Industry | Construction | 527
vital | births | fa_bus | Father's Industry | Electric light and power | 21
vital | births | fa_bus | Father's Industry | Elementary and secondary schools | 124
vital | births | fa_bus | Father's Industry | Hospitals | 172
vital | births | fa_bus | Father's Industry | Hotels and motels | 63
vital | births | fa_bus | Father's Industry | Insurance | 20
vital | births | fa_bus | Father's Industry | Justice, public order, and safety | 87
vital | births | fa_bus | Father's Industry | Legal services | 41
vital | births | fa_bus | Father's Industry | Manufacturing, Meat products | 2
vital | births | fa_bus | Father's Industry | Manufacturing, Newspaper publishing and allied industries | 20
vital | births | fa_bus | Father's Industry | Manufacturing, Newspaper publishing and printing | 4
vital | births | fa_bus | Father's Industry | Manufacturing, Not specified Manufacturing, industries | 87
vital | births | fa_bus | Father's Industry | Misc. entertainment and recreation services | 126
vital | births | fa_bus | Father's Industry | None | 323
vital | births | fa_bus | Father's Industry | Other/Unknown | 3196
vital | births | fa_bus | Father's Industry | Railroads | 6
vital | births | fa_bus | Father's Industry | Real estate, including real estate-insurance offices | 39
vital | births | fa_bus | Father's Industry | Religious organizations, n.e.c. | 5
vital | births | fa_bus | Father's Industry | Retail trade, Department stores | 3
vital | births | fa_bus | Father's Industry | Retail trade, Drug stores | 7
vital | births | fa_bus | Father's Industry | Retail trade, Eating and drinking places | 196
vital | births | fa_bus | Father's Industry | Retail trade, Furniture and home furnishings stores | 5
vital | births | fa_bus | Father's Industry | Retail trade, Gasoline service stations | 2
vital | births | fa_bus | Father's Industry | Retail trade, Grocery stores | 39
vital | births | fa_bus | Father's Industry | Retail trade, Lumber and building material retailing | 2
vital | births | fa_bus | Father's Industry | Retail trade, Motor vehicle dealers | 38
vital | births | fa_bus | Father's Industry | Telephone communications | 2
vital | births | fa_bus | Father's Industry | Trucking service | 49
vital | births | fa_bus | Father's Industry | U.S. postal services | 22
vital | births | fa_busines1 | Father's General Industry | Agriculture, Forestry and Fisheries | 17
vital | births | fa_busines1 | Father's General Industry | Business and Repair Services | 77
vital | births | fa_busines1 | Father's General Industry | Construction | 527
vital | births | fa_busines1 | Father's General Industry | Entertainment and Recreation Services | 126
vital | births | fa_busines1 | Father's General Industry | Finance, Insurance and Real Estate | 83
vital | births | fa_busines1 | Father's General Industry | Manufacturing | 113
vital | births | fa_busines1 | Father's General Industry | Mining | 4
vital | births | fa_busines1 | Father's General Industry | None | 323
vital | births | fa_busines1 | Father's General Industry | Personal Services'  | 67
vital | births | fa_busines1 | Father's General Industry | Professional and Related Services | 420
vital | births | fa_busines1 | Father's General Industry | Public Administration | 87
vital | births | fa_busines1 | Father's General Industry | Retail Trade | 292
vital | births | fa_busines1 | Father's General Industry | Transportation, Communications and Other Public Utilities | 100
vital | births | fa_busines1 | Father's General Industry | Unknown | 3196
vital | births | fa_chinese | Father is Chinese | No | 5361
vital | births | fa_chinese | Father is Chinese | Yes | 39
vital | births | fa_cu | Father is Cuban | No | 4839
vital | births | fa_cu | Father is Cuban | Yes | 11
vital | births | fa_edu | Father's Highest Education Level | 8th Grade or Less | 200
vital | births | fa_edu | Father's Highest Education Level | 9th through 12th Grade, no Diploma | 481
vital | births | fa_edu | Father's Highest Education Level | Associate Degree | 306
vital | births | fa_edu | Father's Highest Education Level | Bachelors Degree | 701
vital | births | fa_edu | Father's Highest Education Level | Doctorate Degree | 122
vital | births | fa_edu | Father's Highest Education Level | High School Graduate or GED | 1892
vital | births | fa_edu | Father's Highest Education Level | Masters Degree | 240
vital | births | fa_edu | Father's Highest Education Level | Some College, but no Degree | 854
vital | births | fa_edu | Father's Highest Education Level | Unknown | 636
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Central South American | 178
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Cuban | 9
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Dominican | 4
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Latin American | 3
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Mexican | 1346
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Non-Hispanic | 3225
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Other Spanish/Hispanic | 55
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Puerto Rican | 18
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Spaniard | 11
vital | births | fa_ethnic_nchs | Father's grouped hispanic origin list NCHS | Unknown | 583
vital | births | fa_ethoth | Father's Ethnic Other | No | 4583
vital | births | fa_ethoth | Father's Ethnic Other | Yes | 267
vital | births | fa_filipino | Father is Filipino | No | 5283
vital | births | fa_filipino | Father is Filipino | Yes | 119
vital | births | fa_guam | Father is Guamanian | No | 5393
vital | births | fa_guam | Father is Guamanian | Yes | 7
vital | births | fa_hawaiian | Father is Hawaiian | No | 5386
vital | births | fa_hawaiian | Father is Hawaiian | Yes | 14
vital | births | fa_his | Father is Hispanic | No | 3226
vital | births | fa_his | Father is Hispanic | Yes | 1624
vital | births | fa_husb | Is Father the husband? | No | 43
vital | births | fa_husb | Is Father the husband? | Unknown | 15
vital | births | fa_husb | Is Father the husband? | Yes | 3036
vital | births | fa_japanese | Father is Japanese | No | 5385
vital | births | fa_japanese | Father is Japanese | Yes | 15
vital | births | fa_korean | Father is Korean | No | 5385
vital | births | fa_korean | Father is Korean | Yes | 15
vital | births | fa_mex | Father is Mexican | No | 3491
vital | births | fa_mex | Father is Mexican | Yes | 1359
vital | births | fa_occ | Father's Occupation | 721 | 4
vital | births | fa_occ | Father's Occupation | 722 | 1
vital | births | fa_occ | Father's Occupation | 975 | 1
vital | births | fa_occ | Father's Occupation | Accountants and auditors | 25
vital | births | fa_occ | Father's Occupation | Administrators, education and related fields | 1
vital | births | fa_occ | Father's Occupation | Automobile body and related repairers | 5
vital | births | fa_occ | Father's Occupation | Automobile mechanics | 48
vital | births | fa_occ | Father's Occupation | Barbers | 5
vital | births | fa_occ | Father's Occupation | Bus, truck, and stationary engine mechanics | 1
vital | births | fa_occ | Father's Occupation | Butchers and meat cutters | 6
vital | births | fa_occ | Father's Occupation | Carpenters | 79
vital | births | fa_occ | Father's Occupation | Civil, Engineers | 8
vital | births | fa_occ | Father's Occupation | Clergy | 1
vital | births | fa_occ | Father's Occupation | Computer programmers | 1
vital | births | fa_occ | Father's Occupation | Construction laborers | 168
vital | births | fa_occ | Father's Occupation | Cooks, private household | 79
vital | births | fa_occ | Father's Occupation | Correctional institution officers | 14
vital | births | fa_occ | Father's Occupation | Dentists | 6
vital | births | fa_occ | Father's Occupation | Electricians | 39
vital | births | fa_occ | Father's Occupation | Farm workers | 3
vital | births | fa_occ | Father's Occupation | Farmers, exc. Horticultural | 4
vital | births | fa_occ | Father's Occupation | Financial managers | 6
vital | births | fa_occ | Father's Occupation | Firefighting occupations | 26
vital | births | fa_occ | Father's Occupation | Insurance sales occupations | 9
vital | births | fa_occ | Father's Occupation | Janitors and cleaners | 7
vital | births | fa_occ | Father's Occupation | Lawyers | 30
vital | births | fa_occ | Father's Occupation | Mail carries, postal srvc. | 15
vital | births | fa_occ | Father's Occupation | Managers and administrators, n.e.c. | 8
vital | births | fa_occ | Father's Occupation | Managers, food serving and lodging establishments | 15
vital | births | fa_occ | Father's Occupation | None | 314
vital | births | fa_occ | Father's Occupation | Other/Unknown | 4158
vital | births | fa_occ | Father's Occupation | Physicians | 27
vital | births | fa_occ | Father's Occupation | Plumbers, pipefitters, and steamfitters | 16
vital | births | fa_occ | Father's Occupation | Police and detectives, public service | 28
vital | births | fa_occ | Father's Occupation | Postal clerk, exc. Mail carriers | 3
vital | births | fa_occ | Father's Occupation | Postsecondary teachers, subject not specified | 6
vital | births | fa_occ | Father's Occupation | Railroad conductors and yardmasters | 1
vital | births | fa_occ | Father's Occupation | Real estate sales occupations | 23
vital | births | fa_occ | Father's Occupation | Sales workers, motor vehicles and boats | 5
vital | births | fa_occ | Father's Occupation | Sheriffs, bailiffs, and other law enforcement | 13
vital | births | fa_occ | Father's Occupation | Street and door-to door sales workers | 1
vital | births | fa_occ | Father's Occupation | Student | 82
vital | births | fa_occ | Father's Occupation | Supervisors and proprietors, sales occupations | 7
vital | births | fa_occ | Father's Occupation | Teachers, elementary school | 42
vital | births | fa_occ | Father's Occupation | Teachers, secondary school | 2
vital | births | fa_occ | Father's Occupation | Truck drivers | 49
vital | births | fa_occ | Father's Occupation | Veterinarians | 3
vital | births | fa_occ | Father's Occupation | Waiters and waitresses | 22
vital | births | fa_occ | Father's Occupation | Welders and cutters | 15
vital | births | fa_occup1 | Father's General Occupation | Administrative Support | 18
vital | births | fa_occup1 | Father's General Occupation | Executive, Administrative, and Managerial | 55
vital | births | fa_occup1 | Father's General Occupation | Farming, Forestry and Fishing | 7
vital | births | fa_occup1 | Father's General Occupation | Handers, Equipment Cleaners, Helpers and Laborers | 168
vital | births | fa_occup1 | Father's General Occupation | Machine Operators, Assemblers and Inspectors | 20
vital | births | fa_occup1 | Father's General Occupation | None | 314
vital | births | fa_occup1 | Father's General Occupation | Precision Production, Craft and Repair | 194
vital | births | fa_occup1 | Father's General Occupation | Professional Specialty | 125
vital | births | fa_occup1 | Father's General Occupation | Sales | 45
vital | births | fa_occup1 | Father's General Occupation | Service, Protective Service | 81
vital | births | fa_occup1 | Father's General Occupation | Service, Rather than Private Hsehold & Protective Service | 113
vital | births | fa_occup1 | Father's General Occupation | Student | 82
vital | births | fa_occup1 | Father's General Occupation | Technicians and Related Support | 1
vital | births | fa_occup1 | Father's General Occupation | Transportation and Material Moving | 50
vital | births | fa_occup1 | Father's General Occupation | Unknown | 4158
vital | births | fa_pacisl | Father is Pacific Islander | No | 5360
vital | births | fa_pacisl | Father is Pacific Islander | Yes | 42
vital | births | fa_pr | Father is Puerto Rican | No | 4828
vital | births | fa_pr | Father is Puerto Rican | Yes | 22
vital | births | fa_race1 | CDC Race Code | American Indian or Alaskan Native (300-399,A01-R99) | 10
vital | births | fa_race1 | CDC Race Code | Arab | 1
vital | births | fa_race1 | CDC Race Code | Armenian | 1
vital | births | fa_race1 | CDC Race Code | Asian | 2
vital | births | fa_race1 | CDC Race Code | Asian Indian (Asian 400-499) | 47
vital | births | fa_race1 | CDC Race Code | Bangladeshi | 1
vital | births | fa_race1 | CDC Race Code | Black or African American (200-299) | 220
vital | births | fa_race1 | CDC Race Code | Cambodian | 4
vital | births | fa_race1 | CDC Race Code | Chinese (Asian 400-499) | 33
vital | births | fa_race1 | CDC Race Code | EUROPEAN | 2
vital | births | fa_race1 | CDC Race Code | Fijian | 1
vital | births | fa_race1 | CDC Race Code | Filipino (Asian 400-499) | 99
vital | births | fa_race1 | CDC Race Code | First Pass Reject | 603
vital | births | fa_race1 | CDC Race Code | Iranian | 2
vital | births | fa_race1 | CDC Race Code | Italian | 1
vital | births | fa_race1 | CDC Race Code | Japanese (Asian 400-499) | 6
vital | births | fa_race1 | CDC Race Code | Korean (Asian 400-499) | 11
vital | births | fa_race1 | CDC Race Code | Latin American | 2
vital | births | fa_race1 | CDC Race Code | Marshallese | 7
vital | births | fa_race1 | CDC Race Code | Micronesian | 16
vital | births | fa_race1 | CDC Race Code | Micronesian (500-599) | 5
vital | births | fa_race1 | CDC Race Code | Mixed | 1
vital | births | fa_race1 | CDC Race Code | Native Hawaiian or Other Pacific Islander (500-599) | 26
vital | births | fa_race1 | CDC Race Code | Nepalese | 1
vital | births | fa_race1 | CDC Race Code | Other Asian (Asian 400-499) | 2
vital | births | fa_race1 | CDC Race Code | OTHER RACE, N.E.C. | 1
vital | births | fa_race1 | CDC Race Code | Pakistani | 3
vital | births | fa_race1 | CDC Race Code | Polish | 1
vital | births | fa_race1 | CDC Race Code | Sri Lankan | 1
vital | births | fa_race1 | CDC Race Code | Taiwanese | 1
vital | births | fa_race1 | CDC Race Code | Thai | 1
vital | births | fa_race1 | CDC Race Code | Tongan | 20
vital | births | fa_race1 | CDC Race Code | Vietnamese (Asian 400-499) | 11
vital | births | fa_race1 | CDC Race Code | White (100-199) | 4217
vital | births | fa_race16 | CDC Race Code | 6 | 1
vital | births | fa_race16 | CDC Race Code | 9 | 25
vital | births | fa_race18 | CDC Race Code | 1 | 1
vital | births | fa_race18 | CDC Race Code | 4 | 19
vital | births | fa_race18 | CDC Race Code | 6 | 1
vital | births | fa_race18 | CDC Race Code | 9 | 1
vital | births | fa_race2 | CDC Race Code | 2 | 49
vital | births | fa_race2 | CDC Race Code | 3 | 13
vital | births | fa_race2 | CDC Race Code | 4 | 50
vital | births | fa_race2 | CDC Race Code | 5 | 9
vital | births | fa_race2 | CDC Race Code | 6 | 3
vital | births | fa_race20 | CDC Race Code | 4 | 1
vital | births | fa_race20 | CDC Race Code | 5 | 41
vital | births | fa_race22 | CDC Race Code | 1 | 7
vital | births | fa_race22 | CDC Race Code | 4 | 2
vital | births | fa_race22 | CDC Race Code | 5 | 5
vital | births | fa_race22 | CDC Race Code | 6 | 6
vital | births | fa_race3 | CDC Race Code | 3 | 2
vital | births | fa_race3 | CDC Race Code | 4 | 3
vital | births | fa_race3 | CDC Race Code | 5 | 3
vital | births | fa_race3 | CDC Race Code | 6 | 1
vital | births | fa_raceoth | Father Other Race | No | 5379
vital | births | fa_raceoth | Father Other Race | Yes | 23
vital | births | fa_raceref | Father Race Refused | No | 5380
vital | births | fa_raceref | Father Race Refused | Yes | 16
vital | births | fa_raceunk | Father's Race Unknown | No | 4851
vital | births | fa_raceunk | Father's Race Unknown | Yes | 581
vital | births | fa_samoan | Father is Samoan | No | 5381
vital | births | fa_samoan | Father is Samoan | Yes | 19
vital | births | fa_signpat | Did Father sign paternity? | No | 293
vital | births | fa_signpat | Did Father sign paternity? | Not Applicable | 3037
vital | births | fa_signpat | Did Father sign paternity? | Refused | 210
vital | births | fa_signpat | Did Father sign paternity? | Unknown | 6
vital | births | fa_signpat | Did Father sign paternity? | Yes | 1886
vital | births | fa_vietnamese | Father is Vietnamese | No | 5384
vital | births | fa_vietnamese | Father is Vietnamese | Yes | 16
vital | births | fa_white | Father is White | No | 1203
vital | births | fa_white | Father is White | Yes | 4225
vital | births | facility | Facility of Birth | Banner Churchill Community Hospital | 2
vital | births | facility | Facility of Birth | Carson Tahoe Regional Medical Center | 56
vital | births | facility | Facility of Birth | Centennial Hills Hospital Medical Center | 1
vital | births | facility | Facility of Birth | Home | 67
vital | births | facility | Facility of Birth | Humboldt General Hospital | 1
vital | births | facility | Facility of Birth | Other | 3
vital | births | facility | Facility of Birth | Renown Regional Medical Center | 3432
vital | births | facility | Facility of Birth | St. Mary's Regional Medical Center | 1863
vital | births | facility | Facility of Birth | Summerlin Hospital Medical Center | 1
vital | births | facility | Facility of Birth | Sunrise Hospital Medical Center | 5
vital | births | facility | Facility of Birth | University Medical Center | 1
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Argentinean | 3
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Bolivian | 1
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Columbian | 3
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Costa Rican | 1
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Cuban Checkbox | 9
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Dominican | 4
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Ecuadorian | 4
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Guatemalan | 63
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Hispanic | 7
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Honduran | 10
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Latin American | 3
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Mexican | 1
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Mexican Checkbox | 1345
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Nicaraguan | 5
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Non-Hispanic Checkbox | 3225
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Other Spanish Checkbox | 17
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Panamanian | 2
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Paraguayan | 2
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Peruvian | 6
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Puerto Rican Checkbox | 18
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Salvadoran | 77
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | South American | 1
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Spaniard | 6
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Spanish | 31
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Spanish Basque | 5
vital | births | fahisp_nchs | Father's hispanic origin code list NCHS | Unknown | 583
vital | births | farace_ethnchs | Father's race & ethnic NCHS | Asian | 301
vital | births | farace_ethnchs | Father's race & ethnic NCHS | Black | 232
vital | births | farace_ethnchs | Father's race & ethnic NCHS | Hispanic | 1624
vital | births | farace_ethnchs | Father's race & ethnic NCHS | Native American | 80
vital | births | farace_ethnchs | Father's race & ethnic NCHS | Other | 1
vital | births | farace_ethnchs | Father's race & ethnic NCHS | Unknown | 599
vital | births | farace_ethnchs | Father's race & ethnic NCHS | White | 2595
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 1 | 4106
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 2 | 209
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 3 | 83
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 4 | 46
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 5 | 28
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 6 | 98
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 7 | 6
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 8 | 11
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | 9 | 11
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Bridged American Indian/Alaskan Native | 15
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Bridged Asian or Pacific Islander | 18
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Bridged Black | 35
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Bridged White | 64
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Guamanian | 5
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Native Hawaiian | 7
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Other | 3
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Other Asian | 21
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Other Pacific Islander | 45
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Samoan | 18
vital | births | farace_nchsbrg | Father's single race & bridged race code NCHS | Unknown | 603
vital | births | gest_grp | Gestation Duration Group | Preterm (20 to 36 weeks) | 551
vital | births | gest_grp | Gestation Duration Group | Term (37+ weeks) | 4877
vital | births | gest_grp | Gestation Duration Group | Unknown | 4
vital | births | incity | Is address in city? | No | 282
vital | births | incity | Is address in city? | Unknown | 2
vital | births | incity | Is address in city? | Yes | 5147
vital | births | inf_chlam | Infant exposed to Chlamydia | No | 5290
vital | births | inf_chlam | Infant exposed to Chlamydia | Yes | 142
vital | births | inf_cmv | Infant exposed to CytoMegalVirus | No | 5432
vital | births | inf_genherpes | Infant exposed to Genital Herpes | No | 5300
vital | births | inf_genherpes | Infant exposed to Genital Herpes | Yes | 132
vital | births | inf_gonor | Infant exposed to Gonorrhea | No | 5414
vital | births | inf_gonor | Infant exposed to Gonorrhea | Yes | 18
vital | births | inf_hepb | Infant explosed to Hepatitis B | No | 5420
vital | births | inf_hepb | Infant explosed to Hepatitis B | Yes | 12
vital | births | inf_hepc | Infant exposed to Hepatitis C | No | 5411
vital | births | inf_hepc | Infant exposed to Hepatitis C | Yes | 21
vital | births | inf_hivaids | Infant exposed to HIV/AIDS | No | 5430
vital | births | inf_hivaids | Infant exposed to HIV/AIDS | Yes | 2
vital | births | inf_hpv | Infant exposed to Human Papilloma Virus | No | 5167
vital | births | inf_hpv | Infant exposed to Human Papilloma Virus | Yes | 265
vital | births | inf_liv | Is Infant Living at Time of Report? | No | 17
vital | births | inf_liv | Is Infant Living at Time of Report? | Unknown | 1
vital | births | inf_liv | Is Infant Living at Time of Report? | Yes | 5414
vital | births | inf_none | Infant exposed to No Infection | No | 1018
vital | births | inf_none | Infant exposed to No Infection | Yes | 4414
vital | births | inf_oth | Infant exposed to Other Infection | No | 4813
vital | births | inf_oth | Infant exposed to Other Infection | Yes | 578
vital | births | inf_rubella | Infant exposed to Rubella | No | 5432
vital | births | inf_syph | Infant exposed to Syphillis | No | 5419
vital | births | inf_syph | Infant exposed to Syphillis | Yes | 13
vital | births | inf_toxo | Infant exposed to Toxoplasmosis | No | 5432
vital | births | inf_trans | Was Infant Transferred within 24 Hours of Delivery | No | 5431
vital | births | inf_trans | Was Infant Transferred within 24 Hours of Delivery | Yes | 1
vital | births | inf_tuber | Infant exposed to Tuberculosis | No | 5429
vital | births | inf_tuber | Infant exposed to Tuberculosis | Yes | 3
vital | births | married_betw | Was Mom married between conception and time of birth? | No | 2336
vital | births | married_betw | Was Mom married between conception and time of birth? | Unknown | 10
vital | births | married_betw | Was Mom married between conception and time of birth? | Yes | 3086
vital | births | md_forcepsattpt | Forceps Attempt-Unsuccessful | No | 5426
vital | births | md_forcepsattpt | Forceps Attempt-Unsuccessful | Yes | 6
vital | births | md_vaccumattpt | Vacuum Attempt-Unsuccessful | No | 5420
vital | births | md_vaccumattpt | Vacuum Attempt-Unsuccessful | Yes | 12
vital | births | mm_hyster | Unplanned Hysterectomy | No | 5429
vital | births | mm_hyster | Unplanned Hysterectomy | Yes | 3
vital | births | mm_icu | Admitted to Intensive Care | No | 5422
vital | births | mm_icu | Admitted to Intensive Care | Yes | 10
vital | births | mm_none | No Complications | No | 128
vital | births | mm_none | No Complications | Yes | 5304
vital | births | mm_perilac | Third or Fourth Degree Perineal Laceration | No | 5365
vital | births | mm_perilac | Third or Fourth Degree Perineal Laceration | Yes | 67
vital | births | mm_ruputerus | Ruptured Uterus | No | 5432
vital | births | mm_trnsfusion | Maternal Transfusion | No | 5417
vital | births | mm_trnsfusion | Maternal Transfusion | Yes | 15
vital | births | mm_unk | Maternal Complication Unknown | No | 5429
vital | births | mm_unploper | Unplanned Operation Procedure Following Delivery | No | 5374
vital | births | mm_unploper | Unplanned Operation Procedure Following Delivery | Yes | 47
vital | births | mom_age1 | Mother's Age Group | 10-14 | 2
vital | births | mom_age1 | Mother's Age Group | 15-17 | 99
vital | births | mom_age1 | Mother's Age Group | 18-19 | 273
vital | births | mom_age1 | Mother's Age Group | 20-24 | 1167
vital | births | mom_age1 | Mother's Age Group | 25-29 | 1627
vital | births | mom_age1 | Mother's Age Group | 30-34 | 1429
vital | births | mom_age1 | Mother's Age Group | 35-39 | 679
vital | births | mom_age1 | Mother's Age Group | 40-44 | 134
vital | births | mom_age1 | Mother's Age Group | 45+ | 21
vital | births | mom_age1 | Mother's Age Group | Unknown | 1
vital | births | mom_amind | Mother is American Indian | No | 5275
vital | births | mom_amind | Mother is American Indian | Yes | 157
vital | births | mom_asian | Mother is Asian | No | 5376
vital | births | mom_asian | Mother is Asian | Yes | 56
vital | births | mom_asianoth | Mother is Other Asian | No | 5402
vital | births | mom_asianoth | Mother is Other Asian | Yes | 30
vital | births | mom_black | Mother is Black | No | 5206
vital | births | mom_black | Mother is Black | Yes | 226
vital | births | mom_bst | Mother's Birth State | 0 | 525
vital | births | mom_bst | Mother's Birth State | AK | 22
vital | births | mom_bst | Mother's Birth State | AL | 9
vital | births | mom_bst | Mother's Birth State | AR | 7
vital | births | mom_bst | Mother's Birth State | AZ | 64
vital | births | mom_bst | Mother's Birth State | CA | 1533
vital | births | mom_bst | Mother's Birth State | Canada | 7
vital | births | mom_bst | Mother's Birth State | CO | 40
vital | births | mom_bst | Mother's Birth State | CT | 5
vital | births | mom_bst | Mother's Birth State | Cuba | 2
vital | births | mom_bst | Mother's Birth State | DC | 5
vital | births | mom_bst | Mother's Birth State | DE | 1
vital | births | mom_bst | Mother's Birth State | FL | 21
vital | births | mom_bst | Mother's Birth State | GA | 8
vital | births | mom_bst | Mother's Birth State | GU | 6
vital | births | mom_bst | Mother's Birth State | HI | 32
vital | births | mom_bst | Mother's Birth State | IA | 12
vital | births | mom_bst | Mother's Birth State | ID | 33
vital | births | mom_bst | Mother's Birth State | IL | 30
vital | births | mom_bst | Mother's Birth State | IN | 14
vital | births | mom_bst | Mother's Birth State | KS | 7
vital | births | mom_bst | Mother's Birth State | KY | 4
vital | births | mom_bst | Mother's Birth State | LA | 8
vital | births | mom_bst | Mother's Birth State | MA | 10
vital | births | mom_bst | Mother's Birth State | MD | 5
vital | births | mom_bst | Mother's Birth State | ME | 3
vital | births | mom_bst | Mother's Birth State | Mexico | 719
vital | births | mom_bst | Mother's Birth State | MI | 21
vital | births | mom_bst | Mother's Birth State | MN | 23
vital | births | mom_bst | Mother's Birth State | MO | 12
vital | births | mom_bst | Mother's Birth State | MS | 4
vital | births | mom_bst | Mother's Birth State | MT | 19
vital | births | mom_bst | Mother's Birth State | NC | 8
vital | births | mom_bst | Mother's Birth State | ND | 12
vital | births | mom_bst | Mother's Birth State | NE | 5
vital | births | mom_bst | Mother's Birth State | NH | 2
vital | births | mom_bst | Mother's Birth State | NJ | 24
vital | births | mom_bst | Mother's Birth State | NM | 22
vital | births | mom_bst | Mother's Birth State | NV | 1696
vital | births | mom_bst | Mother's Birth State | NY | 25
vital | births | mom_bst | Mother's Birth State | OH | 25
vital | births | mom_bst | Mother's Birth State | OK | 14
vital | births | mom_bst | Mother's Birth State | OR | 72
vital | births | mom_bst | Mother's Birth State | PA | 18
vital | births | mom_bst | Mother's Birth State | PR | 5
vital | births | mom_bst | Mother's Birth State | RI | 1
vital | births | mom_bst | Mother's Birth State | SC | 2
vital | births | mom_bst | Mother's Birth State | SD | 13
vital | births | mom_bst | Mother's Birth State | TN | 4
vital | births | mom_bst | Mother's Birth State | TX | 81
vital | births | mom_bst | Mother's Birth State | United States | 6
vital | births | mom_bst | Mother's Birth State | Unknown | 4
vital | births | mom_bst | Mother's Birth State | UT | 65
vital | births | mom_bst | Mother's Birth State | VA | 12
vital | births | mom_bst | Mother's Birth State | VT | 2
vital | births | mom_bst | Mother's Birth State | WA | 72
vital | births | mom_bst | Mother's Birth State | WI | 14
vital | births | mom_bst | Mother's Birth State | WV | 2
vital | births | mom_bst | Mother's Birth State | WY | 15
vital | births | mom_bus | Mother's Industry | 48 | 1
vital | births | mom_bus | Mother's Industry | Accounting, auditing, and bookkeeping services | 12
vital | births | mom_bus | Mother's Industry | Agricultural production, livestock | 2
vital | births | mom_bus | Mother's Industry | Banking | 50
vital | births | mom_bus | Mother's Industry | Beauty shops | 80
vital | births | mom_bus | Mother's Industry | Child day care services | 25
vital | births | mom_bus | Mother's Industry | College and universities | 99
vital | births | mom_bus | Mother's Industry | Construction | 21
vital | births | mom_bus | Mother's Industry | Electric light and power | 2
vital | births | mom_bus | Mother's Industry | Elementary and secondary schools | 384
vital | births | mom_bus | Mother's Industry | Family child care homes | 7
vital | births | mom_bus | Mother's Industry | Hospitals | 490
vital | births | mom_bus | Mother's Industry | Hotels and motels | 69
vital | births | mom_bus | Mother's Industry | Insurance | 28
vital | births | mom_bus | Mother's Industry | Justice, public order, and safety | 11
vital | births | mom_bus | Mother's Industry | Laundry, cleaning and garment services | 3
vital | births | mom_bus | Mother's Industry | Legal services | 36
vital | births | mom_bus | Mother's Industry | Manufacturing, Newspaper publishing and allied industries | 5
vital | births | mom_bus | Mother's Industry | Manufacturing, Newspaper publishing and printing | 5
vital | births | mom_bus | Mother's Industry | Manufacturing, Not specified Manufacturing, industries | 20
vital | births | mom_bus | Mother's Industry | Misc. entertainment and recreation services | 75
vital | births | mom_bus | Mother's Industry | None | 2191
vital | births | mom_bus | Mother's Industry | Nursing and personal care facilities | 8
vital | births | mom_bus | Mother's Industry | Offices and clinics od physicians | 3
vital | births | mom_bus | Mother's Industry | Other/Unknown | 1498
vital | births | mom_bus | Mother's Industry | Real estate, including real estate-insurance offices | 37
vital | births | mom_bus | Mother's Industry | Religious organizations, n.e.c. | 1
vital | births | mom_bus | Mother's Industry | Retail trade, Apparel and accessory stores, except shoe | 14
vital | births | mom_bus | Mother's Industry | Retail trade, Department stores | 12
vital | births | mom_bus | Mother's Industry | Retail trade, Drug stores | 13
vital | births | mom_bus | Mother's Industry | Retail trade, Eating and drinking places | 167
vital | births | mom_bus | Mother's Industry | Retail trade, Furniture and home furnishings stores | 2
vital | births | mom_bus | Mother's Industry | Retail trade, Grocery stores | 42
vital | births | mom_bus | Mother's Industry | Retail trade, Motor vehicle dealers | 6
vital | births | mom_bus | Mother's Industry | Telephone communications | 5
vital | births | mom_bus | Mother's Industry | Trucking service | 3
vital | births | mom_bus | Mother's Industry | U.S. postal services | 5
vital | births | mom_busines1 | Mother's General Industry | Agriculture, Forestry and Fisheries | 2
vital | births | mom_busines1 | Mother's General Industry | Construction | 21
vital | births | mom_busines1 | Mother's General Industry | Entertainment and Recreation Services | 75
vital | births | mom_busines1 | Mother's General Industry | Finance, Insurance and Real Estate | 115
vital | births | mom_busines1 | Mother's General Industry | Manufacturing | 30
vital | births | mom_busines1 | Mother's General Industry | Mining | 1
vital | births | mom_busines1 | Mother's General Industry | None | 2191
vital | births | mom_busines1 | Mother's General Industry | Personal Services'  | 152
vital | births | mom_busines1 | Mother's General Industry | Professional and Related Services | 1065
vital | births | mom_busines1 | Mother's General Industry | Public Administration | 11
vital | births | mom_busines1 | Mother's General Industry | Retail Trade | 256
vital | births | mom_busines1 | Mother's General Industry | Transportation, Communications and Other Public Utilities | 15
vital | births | mom_busines1 | Mother's General Industry | Unknown | 1498
vital | births | mom_chinese | Mother is Chinese | No | 5370
vital | births | mom_chinese | Mother is Chinese | Yes | 62
vital | births | mom_cu | Mother is Cuban | No | 5408
vital | births | mom_cu | Mother is Cuban | Yes | 9
vital | births | mom_edu | Mother's Highest Education Level | 8th Grade or Less | 160
vital | births | mom_edu | Mother's Highest Education Level | 9th through 12th Grade, no Diploma | 595
vital | births | mom_edu | Mother's Highest Education Level | Associate Degree | 446
vital | births | mom_edu | Mother's Highest Education Level | Bachelors Degree | 879
vital | births | mom_edu | Mother's Highest Education Level | Doctorate Degree | 84
vital | births | mom_edu | Mother's Highest Education Level | High School Graduate or GED | 1902
vital | births | mom_edu | Mother's Highest Education Level | Masters Degree | 356
vital | births | mom_edu | Mother's Highest Education Level | Some College, but no Degree | 954
vital | births | mom_edu | Mother's Highest Education Level | Unknown | 56
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Central South American | 200
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Cuban | 6
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Dominican | 3
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Latin American | 1
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Mexican | 1532
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Non-Hispanic | 3579
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Other Spanish/Hispanic | 55
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Puerto Rican | 32
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Spaniard | 9
vital | births | mom_ethnic_nchs | Mother's grouped hispanic origin list NCHS | Unknown | 15
vital | births | mom_ethoth | Mother's Ethnic Other | No | 5135
vital | births | mom_ethoth | Mother's Ethnic Other | Yes | 282
vital | births | mom_everm | Was Mom ever married? | No | 2190
vital | births | mom_everm | Was Mom ever married? | Unknown | 9
vital | births | mom_everm | Was Mom ever married? | Yes | 3233
vital | births | mom_filipino | Mother is Filipino | No | 5254
vital | births | mom_filipino | Mother is Filipino | Yes | 178
vital | births | mom_guam | Mother is Guamanian | No | 5422
vital | births | mom_guam | Mother is Guamanian | Yes | 10
vital | births | mom_hawaiian | Mother is Hawaiian | No | 5407
vital | births | mom_hawaiian | Mother is Hawaiian | Yes | 25
vital | births | mom_his | Mother is Hispanic | No | 3579
vital | births | mom_his | Mother is Hispanic | Yes | 1838
vital | births | mom_japanese | Mother is Japanese | No | 5396
vital | births | mom_japanese | Mother is Japanese | Yes | 36
vital | births | mom_korean | Mother is Korean | No | 5410
vital | births | mom_korean | Mother is Korean | Yes | 22
vital | births | mom_mex | Mother is Mexican | No | 3871
vital | births | mom_mex | Mother is Mexican | Yes | 1546
vital | births | mom_occ | Mother's Occupation | 516 | 25
vital | births | mom_occ | Mother's Occupation | 778 | 16
vital | births | mom_occ | Mother's Occupation | Accountants and auditors | 30
vital | births | mom_occ | Mother's Occupation | Cashiers | 115
vital | births | mom_occ | Mother's Occupation | Child care workers, n.e.c. | 10
vital | births | mom_occ | Mother's Occupation | Cooks, private household | 20
vital | births | mom_occ | Mother's Occupation | Dietitians | 4
vital | births | mom_occ | Mother's Occupation | Family child care providers | 7
vital | births | mom_occ | Mother's Occupation | General office clerks | 16
vital | births | mom_occ | Mother's Occupation | Hairdressers and cosmetologists | 41
vital | births | mom_occ | Mother's Occupation | Health aides, except nursing | 1
vital | births | mom_occ | Mother's Occupation | Homemaker | 2041
vital | births | mom_occ | Mother's Occupation | Insurance sales occupations | 9
vital | births | mom_occ | Mother's Occupation | Janitors and cleaners | 8
vital | births | mom_occ | Mother's Occupation | Laundering and dry cleaning machine operators | 3
vital | births | mom_occ | Mother's Occupation | Lawyers | 20
vital | births | mom_occ | Mother's Occupation | Librarians | 2
vital | births | mom_occ | Mother's Occupation | Licensed practical nurses | 3
vital | births | mom_occ | Mother's Occupation | Mail carries, postal srvc. | 3
vital | births | mom_occ | Mother's Occupation | Managers, food serving and lodging establishments | 16
vital | births | mom_occ | Mother's Occupation | None | 137
vital | births | mom_occ | Mother's Occupation | Nursing aides, orderlies, and attendants | 23
vital | births | mom_occ | Mother's Occupation | Other/Unknown | 2272
vital | births | mom_occ | Mother's Occupation | Physicians | 11
vital | births | mom_occ | Mother's Occupation | Postal clerk, exc. Mail carriers | 1
vital | births | mom_occ | Mother's Occupation | Real estate sales occupations | 16
vital | births | mom_occ | Mother's Occupation | Receptionists | 32
vital | births | mom_occ | Mother's Occupation | Registered nurses | 113
vital | births | mom_occ | Mother's Occupation | Secretaries | 9
vital | births | mom_occ | Mother's Occupation | Student | 218
vital | births | mom_occ | Mother's Occupation | Supervisors and proprietors, sales occupations | 8
vital | births | mom_occ | Mother's Occupation | Supervisors, food preparation, service occupations | 1
vital | births | mom_occ | Mother's Occupation | Teacher's aides | 10
vital | births | mom_occ | Mother's Occupation | Teachers, elementary school | 148
vital | births | mom_occ | Mother's Occupation | Teachers, secondary school | 2
vital | births | mom_occ | Mother's Occupation | Traffic, shipping, and receiving clerks | 2
vital | births | mom_occ | Mother's Occupation | Veterinarians | 1
vital | births | mom_occ | Mother's Occupation | Waiters and waitresses | 38
vital | births | mom_occup1 | Mother's General Occupation | Administrative Support | 73
vital | births | mom_occup1 | Mother's General Occupation | Executive, Administrative, and Managerial | 46
vital | births | mom_occup1 | Mother's General Occupation | Homemaker | 2041
vital | births | mom_occup1 | Mother's General Occupation | Machine Operators, Assemblers and Inspectors | 19
vital | births | mom_occup1 | Mother's General Occupation | None | 137
vital | births | mom_occup1 | Mother's General Occupation | Precision Production, Craft and Repair | 25
vital | births | mom_occup1 | Mother's General Occupation | Professional Specialty | 301
vital | births | mom_occup1 | Mother's General Occupation | Sales | 148
vital | births | mom_occup1 | Mother's General Occupation | Service, Rather than Private Hsehold & Protective Service | 149
vital | births | mom_occup1 | Mother's General Occupation | Student | 218
vital | births | mom_occup1 | Mother's General Occupation | Technicians and Related Support | 3
vital | births | mom_occup1 | Mother's General Occupation | Unknown | 2272
vital | births | mom_pacisl | Mother is Pacific Islander | No | 5377
vital | births | mom_pacisl | Mother is Pacific Islander | Yes | 55
vital | births | mom_pr | Mother is Puerto Rican | No | 5377
vital | births | mom_pr | Mother is Puerto Rican | Yes | 40
vital | births | mom_race1 | CDC Race Code | American Indian or Alaskan Native (300-399,A01-R99) | 16
vital | births | mom_race1 | CDC Race Code | Asian | 2
vital | births | mom_race1 | CDC Race Code | Asian Indian (Asian 400-499) | 54
vital | births | mom_race1 | CDC Race Code | Bangladeshi | 1
vital | births | mom_race1 | CDC Race Code | Black or African American (200-299) | 167
vital | births | mom_race1 | CDC Race Code | Brazilian | 2
vital | births | mom_race1 | CDC Race Code | Cambodian | 3
vital | births | mom_race1 | CDC Race Code | Chinese (Asian 400-499) | 51
vital | births | mom_race1 | CDC Race Code | Dominican Republic | 1
vital | births | mom_race1 | CDC Race Code | EUROPEAN | 1
vital | births | mom_race1 | CDC Race Code | Filipino (Asian 400-499) | 149
vital | births | mom_race1 | CDC Race Code | First Pass Reject | 23
vital | births | mom_race1 | CDC Race Code | Hawaiian | 2
vital | births | mom_race1 | CDC Race Code | Hispanic | 3
vital | births | mom_race1 | CDC Race Code | Hmong | 1
vital | births | mom_race1 | CDC Race Code | Indian | 3
vital | births | mom_race1 | CDC Race Code | Indonesian | 2
vital | births | mom_race1 | CDC Race Code | Iranian | 1
vital | births | mom_race1 | CDC Race Code | Italian | 2
vital | births | mom_race1 | CDC Race Code | Japanese (Asian 400-499) | 18
vital | births | mom_race1 | CDC Race Code | Korean (Asian 400-499) | 14
vital | births | mom_race1 | CDC Race Code | Laotian | 1
vital | births | mom_race1 | CDC Race Code | Latin American | 2
vital | births | mom_race1 | CDC Race Code | Marshallese | 8
vital | births | mom_race1 | CDC Race Code | Mexican | 1
vital | births | mom_race1 | CDC Race Code | Micronesian | 19
vital | births | mom_race1 | CDC Race Code | Micronesian (500-599) | 3
vital | births | mom_race1 | CDC Race Code | Middle East | 2
vital | births | mom_race1 | CDC Race Code | MIEN | 1
vital | births | mom_race1 | CDC Race Code | Mixed | 1
vital | births | mom_race1 | CDC Race Code | Mongolian | 1
vital | births | mom_race1 | CDC Race Code | Native Hawaiian or Other Pacific Islander (500-599) | 26
vital | births | mom_race1 | CDC Race Code | Nepalese | 1
vital | births | mom_race1 | CDC Race Code | Other Asian (Asian 400-499) | 2
vital | births | mom_race1 | CDC Race Code | Pacific Islander | 1
vital | births | mom_race1 | CDC Race Code | Pakistani | 3
vital | births | mom_race1 | CDC Race Code | PORTUGUESE | 2
vital | births | mom_race1 | CDC Race Code | Sri Lankan | 1
vital | births | mom_race1 | CDC Race Code | Taiwanese | 1
vital | births | mom_race1 | CDC Race Code | Thai | 3
vital | births | mom_race1 | CDC Race Code | Tongan | 19
vital | births | mom_race1 | CDC Race Code | Vietnamese (Asian 400-499) | 16
vital | births | mom_race1 | CDC Race Code | White | 2
vital | births | mom_race1 | CDC Race Code | White (100-199) | 4702
vital | births | mom_race16 | CDC Race Code | Indian | 3
vital | births | mom_race16 | CDC Race Code | Uncodable | 18
vital | births | mom_race16 | CDC Race Code | UNKNOWN | 9
vital | births | mom_race18 | CDC Race Code | 1 | 3
vital | births | mom_race18 | CDC Race Code | 4 | 23
vital | births | mom_race18 | CDC Race Code | 6 | 1
vital | births | mom_race18 | CDC Race Code | 9 | 3
vital | births | mom_race2 | CDC Race Code | American Indian or Alaskan Native (300-399,A01-R99) | 11
vital | births | mom_race2 | CDC Race Code | Asian Indian (Asian 400-499) | 2
vital | births | mom_race2 | CDC Race Code | Black or African American (200-299) | 59
vital | births | mom_race2 | CDC Race Code | Cambodian | 1
vital | births | mom_race2 | CDC Race Code | Chinese (Asian 400-499) | 10
vital | births | mom_race2 | CDC Race Code | Filipino (Asian 400-499) | 27
vital | births | mom_race2 | CDC Race Code | Hawaiian | 1
vital | births | mom_race2 | CDC Race Code | Japanese (Asian 400-499) | 16
vital | births | mom_race2 | CDC Race Code | Korean (Asian 400-499) | 7
vital | births | mom_race2 | CDC Race Code | Latin American | 1
vital | births | mom_race2 | CDC Race Code | Micronesian (500-599) | 7
vital | births | mom_race2 | CDC Race Code | Moroccan | 1
vital | births | mom_race2 | CDC Race Code | Native Hawaiian or Other Pacific Islander (500-599) | 14
vital | births | mom_race2 | CDC Race Code | Okinawan | 2
vital | births | mom_race2 | CDC Race Code | Other Asian (Asian 400-499) | 3
vital | births | mom_race2 | CDC Race Code | Pakistani | 1
vital | births | mom_race2 | CDC Race Code | Some Other Race (600-999) | 1
vital | births | mom_race2 | CDC Race Code | Tahitian | 1
vital | births | mom_race2 | CDC Race Code | Thai | 1
vital | births | mom_race2 | CDC Race Code | Tongan | 2
vital | births | mom_race2 | CDC Race Code | Vietnamese | 1
vital | births | mom_race2 | CDC Race Code | Vietnamese (Asian 400-499) | 3
vital | births | mom_race20 | CDC Race Code | 4 | 2
vital | births | mom_race20 | CDC Race Code | 5 | 49
vital | births | mom_race20 | CDC Race Code | 9 | 4
vital | births | mom_race22 | CDC Race Code | Asian | 1
vital | births | mom_race22 | CDC Race Code | Brazilian | 2
vital | births | mom_race22 | CDC Race Code | Dominican Republic | 1
vital | births | mom_race22 | CDC Race Code | EUROPEAN | 1
vital | births | mom_race22 | CDC Race Code | Hispanic | 3
vital | births | mom_race22 | CDC Race Code | Italian | 2
vital | births | mom_race22 | CDC Race Code | JEWISH | 1
vital | births | mom_race22 | CDC Race Code | Latin American | 3
vital | births | mom_race22 | CDC Race Code | Marshallese | 1
vital | births | mom_race22 | CDC Race Code | Mexican | 1
vital | births | mom_race22 | CDC Race Code | Middle East | 1
vital | births | mom_race22 | CDC Race Code | Mixed | 1
vital | births | mom_race22 | CDC Race Code | Moroccan | 1
vital | births | mom_race22 | CDC Race Code | Okinawan | 1
vital | births | mom_race22 | CDC Race Code | Pacific Islander | 1
vital | births | mom_race22 | CDC Race Code | PORTUGUESE | 2
vital | births | mom_race22 | CDC Race Code | Tongan | 2
vital | births | mom_race22 | CDC Race Code | Uncodable | 1
vital | births | mom_race22 | CDC Race Code | White | 1
vital | births | mom_race3 | CDC Race Code | 4 | 8
vital | births | mom_race3 | CDC Race Code | 5 | 6
vital | births | mom_race3 | CDC Race Code | 6 | 1
vital | births | mom_race4 | CDC Race Code | 4 | 1
vital | births | mom_race4 | CDC Race Code | 5 | 2
vital | births | mom_race4 | CDC Race Code | 6 | 1
vital | births | mom_race5 | CDC Race Code | 5 | 1
vital | births | mom_raceoth | Mother Other Race | No | 5404
vital | births | mom_raceoth | Mother Other Race | Yes | 28
vital | births | mom_raceref | Mother Race Refused | No | 5412
vital | births | mom_raceref | Mother Race Refused | Yes | 14
vital | births | mom_raceunk | Mother's Race Unknown | No | 5423
vital | births | mom_raceunk | Mother's Race Unknown | Yes | 9
vital | births | mom_rci | Mother's Resident City | 0 | 1
vital | births | mom_rci | Mother's Resident City | Carson City | 4
vital | births | mom_rci | Mother's Resident City | Incline Village | 66
vital | births | mom_rci | Mother's Resident City | Nixon | 9
vital | births | mom_rci | Mother's Resident City | Other Carson City Towns | 2
vital | births | mom_rci | Mother's Resident City | Other Washoe Towns | 1040
vital | births | mom_rci | Mother's Resident City | Other White Pine Towns | 24
vital | births | mom_rci | Mother's Resident City | Reno | 2810
vital | births | mom_rci | Mother's Resident City | Sparks | 1476
vital | births | mom_rco | Mother's Resident County | Washoe | 5432
vital | births | mom_rst | Mother's Resident State | NV | 5432
vital | births | mom_samoan | Mother is Samoan | No | 5414
vital | births | mom_samoan | Mother is Samoan | Yes | 18
vital | births | mom_trans | Was Mother Transferred For Delivery | No | 5427
vital | births | mom_trans | Was Mother Transferred For Delivery | Yes | 5
vital | births | mom_vietnamese | Mother is Vietnamese | No | 5413
vital | births | mom_vietnamese | Mother is Vietnamese | Yes | 19
vital | births | mom_white | Mother is White | No | 727
vital | births | mom_white | Mother is White | Yes | 4705
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Argentinean | 5
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Bolivian | 3
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Chilean | 5
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Columbian | 6
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Costa Rican | 3
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Cuban Checkbox | 6
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Dominican | 3
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Ecuadorian | 3
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Guatemalan | 67
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Hispanic | 13
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Honduran | 10
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Latin American | 1
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Mexican American Indian | 1
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Mexican Checkbox | 1531
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Nicaraguan | 10
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Non-Hispanic Checkbox | 3579
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Other Spanish Checkbox | 20
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Panamanian | 1
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Peruvian | 3
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Puerto Rican Checkbox | 32
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Salvadoran | 82
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Spaniard | 8
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Spanish | 22
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Spanish Basque | 1
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Unknown | 15
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Uruguayan | 1
vital | births | momhisp_nchs | Mother's hispanic origin code list NCHS | Venezuelan | 1
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | Asian | 411
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | Black | 186
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | Hispanic | 1838
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | Native American | 95
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | Other | 3
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | Unknown | 20
vital | births | momrace_ethnchs | Mother's race & ethnic NCHS | White | 2879
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 1 | 4541
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 2 | 160
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 3 | 116
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 4 | 52
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 5 | 47
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 6 | 145
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 7 | 15
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 8 | 14
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | 9 | 16
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Bridged American Indian/Alaskan Native | 3
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Bridged Asian or Pacific Islander | 41
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Bridged Black | 49
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Bridged White | 94
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Guamanian | 3
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Native Hawaiian | 9
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Other | 10
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Other Asian | 28
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Other Pacific Islander | 50
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Samoan | 16
vital | births | momrace_nchsbrg | Mother's single race & bridged race code NCHS | Unknown | 23
vital | births | mrf_anemia | Anemia (Hct<30/Hgb<10) | No | 5111
vital | births | mrf_anemia | Anemia (Hct<30/Hgb<10) | Yes | 321
vital | births | mrf_assistrep | Assisted Reproductive Technology (IVF, GIFT) | No | 5375
vital | births | mrf_assistrep | Assisted Reproductive Technology (IVF, GIFT) | Yes | 57
vital | births | mrf_cardiac | Cardiac Disease | No | 5384
vital | births | mrf_cardiac | Cardiac Disease | Yes | 48
vital | births | mrf_eclampsia | Eclampsia | No | 5428
vital | births | mrf_eclampsia | Eclampsia | Yes | 1
vital | births | mrf_gestdiab | Gestational Diabetes | No | 5087
vital | births | mrf_gestdiab | Gestational Diabetes | Yes | 345
vital | births | mrf_hemoglob | Hemoglobinopathy | No | 5432
vital | births | mrf_hydra | Hydraminios / Oligohydramnios | No | 5192
vital | births | mrf_hydra | Hydraminios / Oligohydramnios | Yes | 240
vital | births | mrf_hypergest | Gestational Hypertension | No | 5134
vital | births | mrf_hypergest | Gestational Hypertension | Yes | 298
vital | births | mrf_hypert | Hypertension | No | 4990
vital | births | mrf_hypert | Hypertension | Yes | 442
vital | births | mrf_hypertchr | Chronic Hypertension | No | 5290
vital | births | mrf_hypertchr | Chronic Hypertension | Yes | 142
vital | births | mrf_incompcerv | Incompetent Cervix | No | 5410
vital | births | mrf_incompcerv | Incompetent Cervix | Yes | 22
vital | births | mrf_infdrugs | Fertility Enhancing Drugs, Artificial/Intrauterine Insemination | No | 5345
vital | births | mrf_infdrugs | Fertility Enhancing Drugs, Artificial/Intrauterine Insemination | Yes | 87
vital | births | mrf_inftreat | Pregnancy Resulted From Infertility Treatment | No | 5301
vital | births | mrf_inftreat | Pregnancy Resulted From Infertility Treatment | Yes | 131
vital | births | mrf_lungdis | Acute or Chronic Lung Disease | No | 5106
vital | births | mrf_lungdis | Acute or Chronic Lung Disease | Yes | 326
vital | births | mrf_none | No Medical Risk Factors | No | 4096
vital | births | mrf_none | No Medical Risk Factors | Yes | 1333
vital | births | mrf_oth | Other Medical Risk Factors | No | 2064
vital | births | mrf_oth | Other Medical Risk Factors | Yes | 3335
vital | births | mrf_poorout | Other Previous Poor Pregnancy Outcome | No | 5322
vital | births | mrf_poorout | Other Previous Poor Pregnancy Outcome | Yes | 110
vital | births | mrf_prediab | Prepregnancy Diabetes | No | 5399
vital | births | mrf_prediab | Prepregnancy Diabetes | Yes | 33
vital | births | mrf_prev4000 | Previous Infant 4000+ Gram | No | 5255
vital | births | mrf_prev4000 | Previous Infant 4000+ Gram | Yes | 177
vital | births | mrf_prevces | Previous Cesarean Delivery | No | 4630
vital | births | mrf_prevces | Previous Cesarean Delivery | Yes | 802
vital | births | mrf_prevpreterm | Previous Preterm Birth | No | 5209
vital | births | mrf_prevpreterm | Previous Preterm Birth | Yes | 223
vital | births | mrf_renaldis | Renal Disease | No | 5413
vital | births | mrf_renaldis | Renal Disease | Yes | 19
vital | births | mrf_rhsensit | Rh Sensitization | No | 5173
vital | births | mrf_rhsensit | Rh Sensitization | Yes | 259
vital | births | mrf_utbleed | Uterine Bleeding | No | 5398
vital | births | mrf_utbleed | Uterine Bleeding | Yes | 34
vital | births | ob_amnio | Amniocentesis | No | 5404
vital | births | ob_amnio | Amniocentesis | Yes | 28
vital | births | ob_cephfail | External Cephalic-Failed | No | 5413
vital | births | ob_cephfail | External Cephalic-Failed | Yes | 18
vital | births | ob_cephsucess | External Cephalic-Success | No | 5419
vital | births | ob_cephsucess | External Cephalic-Success | Yes | 13
vital | births | ob_cercl | Cervical Cerclage | No | 5412
vital | births | ob_cercl | Cervical Cerclage | Yes | 20
vital | births | ob_fetalmon | Electronic Fetal Monitoring | No | 112
vital | births | ob_fetalmon | Electronic Fetal Monitoring | Yes | 5320
vital | births | ob_none | No Obstetric Procedures | No | 5394
vital | births | ob_none | No Obstetric Procedures | Yes | 38
vital | births | ob_oth | Other Obstetric Procedures | No | 4291
vital | births | ob_oth | Other Obstetric Procedures | Yes | 1124
vital | births | ob_toco | Tocolysis | No | 5356
vital | births | ob_toco | Tocolysis | Yes | 76
vital | births | ob_ultrasnd | Ultrasound | No | 107
vital | births | ob_ultrasnd | Ultrasound | Yes | 5325
vital | births | ol_none | No Onset of Labor Issues | No | 835
vital | births | ol_none | No Onset of Labor Issues | Yes | 4597
vital | births | ol_preciplbr | Precipitous labor | No | 5202
vital | births | ol_preciplbr | Precipitous labor | Yes | 230
vital | births | ol_prerom | Premature Rupture of Membranes | No | 4935
vital | births | ol_prerom | Premature Rupture of Membranes | Yes | 497
vital | births | ol_prolonglbr | Prolonged Labor | No | 5213
vital | births | ol_prolonglbr | Prolonged Labor | Yes | 194
vital | births | pat_complete | Is paternity complete? | No | 3595
vital | births | pat_complete | Is paternity complete? | Yes | 1837
vital | births | place | Place of Birth | Home (Intended) | 52
vital | births | place | Place of Birth | Home (Not Intended) | 15
vital | births | place | Place of Birth | Hospital | 5359
vital | births | place | Place of Birth | Other | 5
vital | births | place | Place of Birth | Unknown | 1
vital | births | prenatal | Did mother have prenatal care? | No | 62
vital | births | prenatal | Did mother have prenatal care? | Unknown | 3
vital | births | prenatal | Did mother have prenatal care? | Yes | 5367
vital | births | sex | Child's Sex | Female | 2665
vital | births | sex | Child's Sex | Male | 2767
vital | births | source_pay | Principal Source of Payment for this Delivery | Campus/Tricare | 96
vital | births | source_pay | Principal Source of Payment for this Delivery | Indian Health Service | 4
vital | births | source_pay | Principal Source of Payment for this Delivery | Medicaid | 1618
vital | births | source_pay | Principal Source of Payment for this Delivery | Other | 24
vital | births | source_pay | Principal Source of Payment for this Delivery | Other Government (Federal, State, Local) | 49
vital | births | source_pay | Principal Source of Payment for this Delivery | Private Insurance | 2814
vital | births | source_pay | Principal Source of Payment for this Delivery | Self-Pay | 824
vital | births | source_pay | Principal Source of Payment for this Delivery | Unknown | 3
vital | births | ssn_request | Social Security Number Requested | No | 153
vital | births | ssn_request | Social Security Number Requested | Yes | 5279
vital | births | tobacco | Tobacco Use? | No | 4986
vital | births | tobacco | Tobacco Use? | Unknown | 18
vital | births | tobacco | Tobacco Use? | Yes | 400
vital | births | trial_lbr | If Cesarean, was Trial of Labor Attempted | No | 1073
vital | births | trial_lbr | If Cesarean, was Trial of Labor Attempted | Yes | 447
vital | births | wic | WIC Food Received During Pregnancy | No | 3444
vital | births | wic | WIC Food Received During Pregnancy | Unknown | 35
vital | births | wic | WIC Food Received During Pregnancy | Yes | 1953
webiz | immunizations | vaccination_desc | Vaccination | DTaP | 14097
webiz | immunizations | vaccination_desc | Vaccination | Flu | 3632
webiz | immunizations | vaccination_desc | Vaccination | Hep A | 3036
webiz | immunizations | vaccination_desc | Vaccination | Hep B | 15315
webiz | immunizations | vaccination_desc | Vaccination | Hep B IgG | 13
webiz | immunizations | vaccination_desc | Vaccination | Hep Unknown | 2
webiz | immunizations | vaccination_desc | Vaccination | HIB | 13359
webiz | immunizations | vaccination_desc | Vaccination | IPV | 12818
webiz | immunizations | vaccination_desc | Vaccination | Measles | 2644
webiz | immunizations | vaccination_desc | Vaccination | Meningococcal | 5
webiz | immunizations | vaccination_desc | Vaccination | Mumps | 2644
webiz | immunizations | vaccination_desc | Vaccination | PCV 13 | 15058
webiz | immunizations | vaccination_desc | Vaccination | PCV UF | 2
webiz | immunizations | vaccination_desc | Vaccination | Pneumococcal | 7
webiz | immunizations | vaccination_desc | Vaccination | Rotavirus | 10055
webiz | immunizations | vaccination_desc | Vaccination | RSV IgG | 239
webiz | immunizations | vaccination_desc | Vaccination | Rubella | 2644
webiz | immunizations | vaccination_desc | Vaccination | Tuberculin | 3
webiz | immunizations | vaccination_desc | Vaccination | Varicella | 2576
webiz | immunizations | vaccination_desc | Vaccination | Yellow Fever | 1



##	WebIZ


The following code extracts a few aggregated values from the raw WebIZ data.

```SQL
SELECT MIN(dob), MAX(dob), MIN(vaccination_date), MAX(vaccination_date)
FROM webiz.immunizations
```

MIN( dob ) | MAX( dob ) | MIN( vac date ) | MAX( vac date )
---------- | ---------- | --------------- | ---------------
2010-01-01 | 2016-09-26 | 2005-05-15 | 2016-10-02

Note the date discrepancy. This data set contains persons born on or after January 1, 2010, yet it also contains a vaccination from May 15, 2005. Is the vaccination date or the individual's birth date wrong?

The following code extracts ALL of raw vaccination_desc values as provided by WebIZ.


```SQL
SELECT c.code, c.value, COUNT(1) AS count
FROM webiz.immunizations i
LEFT JOIN dbo.dictionary d
	ON  d._schema = 'webiz'
	AND d._table = 'immunizations'
	AND d.field = 'vaccination_desc'
LEFT JOIN dbo.codes c
	ON  c._schema = 'webiz'
	AND c._table = 'immunizations'
	AND d.codeset = c.codeset
	AND c.code = vaccination_desc
GROUP BY c.code, c.value
ORDER BY c.code
```




The normalized value(s) for each WebIZ immunization are used as the observation fact value for the observation concept of "vaccination_desc". Those codes provided via WebIZ are often misspelled or cut short. Those vaccinations that represent multiple "core" immunizations are split into multiple observation facts and the units for the given fact are set to "combination" as opposed to "individual" for a single vaccination.


Some of these values may need to be modified.

###	WebIZ Transformation Table

code | value | count
---- | ----- | -----
Bacillus Calmette-Guerin vaccine | BCG | 48
cholera vaccine | Cholera | 1
diphtheria and tetanus toxoids adsorbed for pedia | DTaP | 16
diphtheria antitoxin | Diphtheria | 1
diphtheria tetanus toxiods and acellular pertusis | DTaP | 1881
diphtheria tetanus toxoids & acellular pertussis | DTaP | 32938
diphtheria tetanus toxoids and pertussis vaccine | DTaP | 377
DTaP hepatitis B and poliovirus vaccine | DTaP | 62630
DTaP hepatitis B and poliovirus vaccine | Hep B | 62630
DTaP hepatitis B and poliovirus vaccine | IPV | 62630
DTaP-Haemophilus influenzae type b conjugate vacci | DTaP | 90
DTaP-Haemophilus influenzae type b conjugate vacci | HIB | 90
DTaP-IPV | DTaP | 9111
DTaP-IPV | IPV | 9111
DTaP-IPV and Haemophilus influenzae type b conjug | DTaP | 28010
DTaP-IPV and Haemophilus influenzae type b conjug | HIB | 28010
DTaP-IPV and Haemophilus influenzae type b conjug | IPV | 28010
DTaP-IPV-Hib-HepB historical | DTaP | 15
DTaP-IPV-Hib-HepB historical | Hep B | 15
DTaP-IPV-Hib-HepB historical | HIB | 15
DTaP-IPV-Hib-HepB historical | IPV | 15
DTaP/DTP-Haemophilusinfluenzaetypebconjugate HepB | DTaP | 102
DTaP/DTP-Haemophilusinfluenzaetypebconjugate HepB | Hep B | 102
DTaP/DTP-Haemophilusinfluenzaetypebconjugate HepB | HIB | 102
DTP-Haemophilus influenzae type b conjugate vaccin | DTaP | 4
DTP-Haemophilus influenzae type b conjugate vaccin | HIB | 4
Haemophilus influenzae type b conjugate and Hepati | Hep Unknown | 49
Haemophilus influenzae type b conjugate and Hepati | HIB | 49
Haemophilus influenzae type b vaccine conjugate U | HIB | 3090
Haemophilus influenzae type b vaccine HbOC conjug | HIB | 149
Haemophilus influenzae type b vaccine PRP-D conju | HIB | 498
Haemophilus influenzae type b vaccine PRP-OMP con | HIB | 28767
Haemophilus influenzae type b vaccine PRP-T conju | HIB | 54761
hepatitis A and hepatitis B vaccine | Hep A | 1
hepatitis A and hepatitis B vaccine | Hep B | 1
Hepatitis A Immune Globulin | Hep A | 1
Hepatitis A vaccine adult dosage | Hep A | 103
hepatitis A vaccine pediatric dosage Unspecified | Hep A | 306
hepatitis A vaccine pediatric/adolescent dosage | Hep A | 50894
Hepatitis A vaccine Unspecified Formulation | Hep A | 175
hepatitis B immune globulin | Hep B IgG | 97
hepatitis B vaccine adult dosage | Hep B | 108
hepatitis B vaccine pediatric or pediatric/adoles | Hep B | 60018
hepatitis B vaccine Unspecified Formulation | Hep B | 454
human papilloma virus vaccine | HPV | 4
immune globulin intravenous | IGIV | 1
Influenza High Dose Seasonal Preservative-Free | Flu | 2
Influenza injectable Madin Darby Canine Kidney | Flu | 18
Influenza Injectable Quadrivalent Contains Pres | Flu | 560
Influenza Injectable Quadrivalent Pfree | Flu | 15436
Influenza Injectable Quadrivalent Preservative Fre | Flu | 8208
Influenza Intradermal Quadrivalent P-free | Flu | 1
Influenza Live Attenuated For Intranasal | Flu | 1542
Influenza Live Intranasal Quadrivalent | Flu | 7943
Influenza Nasal UF | Flu | 29
Influenza Recombinant Injectable Preservative Fre | Flu | 1
Influenza Seasonal Injectable | Flu | 9199
Influenza Seasonal Injectable P-Free | Flu | 15621
Influenza Seasonal Intradermal Preservative-Free | Flu | 3
influenza Unspecified Formulation | Flu | 1452
influenza virus vaccine split virus (incl. purifi | Flu | 360
Japanese Encephalitis for IM Administration | Encephalitis | 6
Japanese Encephalitis Unspecified Formulation | Encephalitis | 3
Japanese encephalitis vaccine | Encephalitis | 3
MCV4 unspecified formulation (groups A C Y and | Meningococcal | 14
measles and rubella virus vaccine | Measles | 4
measles and rubella virus vaccine | Rubella | 4
measles mumps and rubella virus vaccine | Measles | 26985
measles mumps and rubella virus vaccine | Mumps | 26985
measles mumps and rubella virus vaccine | Rubella | 26985
measles mumps rubella and varicella virus vacci | Measles | 13322
measles mumps rubella and varicella virus vacci | Mumps | 13322
measles mumps rubella and varicella virus vacci | Rubella | 13322
measles mumps rubella and varicella virus vacci | Varicella | 13322
measles virus vaccine | Measles | 52
meningococal acwy Unspecified Formulation | Meningococcal | 48
Meningococcal B fully Recombinant 3 Dose IM use | Meningococcal | 1
Meningococcal B Unspecified Formulation | Meningococcal | 1
Meningococcal B Vaccine Recombinant OMV Adjuvan | Meningococcal | 2
meningococcal C conjugate vaccine | Meningococcal | 6
meningococcal conjugate MCV4p (MENACTRA) | Meningococcal | 23
Meningococcal Groups C and Y and Haemophilus b Tet | Meningococcal | 7
Meningococcal oligosaccharide (groups ACY and W- | Meningococcal | 20
mumps virus vaccine | Mumps | 5
Novel Influenza-H1N1-09 All Formulations | H1N1 | 13
Novel Influenza-H1N1-09 Injectable | H1N1 | 4
Novel Influenza-H1N1-09 Preservative-Free Injecta | H1N1 | 7
PCV UF | PCV UF | 334
pertussis vaccine | Pertussis | 1
Pneumococcal Conjugate Vaccine 13 valent | PCV 13 | 118985
pneumococcal conjugate vaccine 7 valent | Pneumococcal | 1702
pneumococcal polysaccharide vaccine | Pneumococcal | 34
Pneumococcal Unspecified Formulation | Pneumococcal | 1580
polio Unspecified Formulation | IPV | 819
poliovirus vaccine inactivated | IPV | 11248
poliovirus vaccine live oral | IPV | 506
rabies immune globulin | Rabies | 4
rabies vaccine for intramuscular injection | Rabies | 26
respiratory syncytial virus immune globulin intra | RSV IgG | 1675
respiratory syncytial virus monoclonal antibody | RSV | 40
rotavirus live monovalent vaccine | Rotavirus | 28957
rotavirus live pentavalent vaccine | Rotavirus | 40497
Rotavirus Unspecified Formulation | Rotavirus | 2262
rubella virus vaccine | Rubella | 6
tetanus and diphtheria toxoids adsorbed for adult | Diphtheria | 3
tetanus and diphtheria toxoids adsorbed for adult | Tetanus | 3
tetanus diphtheria toxoids and acellular pertussis | TDaP | 31
tetanus immune globulin | Tetanus | 2
tetanus toxoid | Tetanus | 1
tuberculin skin test Unspecified Formulation | Tuberculin | 3
tuberculin skin test; purified protein derivative | Tuberculin | 117
typhoid vaccine parenteral other than acetone-ki | Typhoid | 6
typhoid vaccine Unspecified Formulation | Typhoid | 1
typhoid Vi capsular polysaccharide vaccine | Typhoid | 17
varicella virus vaccine | Varicella | 26549
yellow fever vaccine | Yellow Fever | 14
Zoster Vaccine Live (Shingles) | Shingles | 17







##	Immunization Interrogation


All children in warehouse born in 2015

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015

--	5432
```


All children in warehouse born in Washoe County in 2015.

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'

--	5361
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database.

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.concept = 'vaccination_desc'

--	4707
```


All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 1 DTaP vaccination.

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.concept = 'vaccination_desc' AND o3.value = 'DTaP'

--	4398
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 2 DTaP vaccinations.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'DTaP'
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	4242
```

###	DTaP


All children in warehouse born in Washoe County between January 1, 2015 and June 30, 2015 that have been matched to WebIZ database and had at least 2 DTaP vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'DTaP'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	4060
```


All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 DTaP vaccinations.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'DTaP'
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	4005
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 DTaP vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'DTaP'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	2992
```

---

###	Hep B

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 2 Hep B vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'Hep B'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	4278
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 Hep B vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'Hep B'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	3488
```





---

###	PCV-13

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 2 PCV-13 vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'PCV 13'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	4030
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 PCV-13 vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'PCV 13'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	2933
```











---

###	IPV

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 2 IPV vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'IPV'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	4043
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 IPV vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'IPV'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	2947
```











---

###	HIB

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 2 HIB vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'HIB'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	4041
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 HIB vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'HIB'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	1983
```












---

###	Rotavirus

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 2 Rotavirus vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'Rotavirus'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 2
) aliasname

--	3874
```

All children in warehouse born in Washoe County in 2015 that have been matched to WebIZ database and had at least 3 Rotavirus vaccinations within 7 months of their date of birth.

```SQL
SELECT COUNT(1) FROM (
	SELECT o1.chirp_id
	FROM dbo.observations o1
	LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
	LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
	WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
		AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
		AND o3.concept = 'vaccination_desc' AND o3.value = 'Rotavirus'
			AND o3.started_at < DATEADD(month, 7, o1.value)
	GROUP BY o1.chirp_id
	HAVING COUNT(1) >= 3
) aliasname

--	1599
```

The Rotavirus vaccinations were unified and not split on Monovalent or Pentavalent for this rendition.

Future versions will be, however, this will exclude the unspecified formulation.

Regarding the question counting number of doses, can they be mixed? What is the desired dose count if 1 RV1 and 1 RV5 is given?



###	7 month counts

For 2015 ...

  vac  | # in DW | # in WC | # in WebIZ | # w / 2 by 7 mos | # w / 3 by 7 mos
------ | ------- | ------- | ---------- | ---------------- | ----------------
DTaP   |   5432  |   5361  |     4707   |      4060        |     2992
Hep B  |   5432  |   5361  |     4707   |      4278        |     3488
PCV 13 |   5432  |   5361  |     4707   |      4030        |     2933
IPV    |   5432  |   5361  |     4707   |      4043        |     2947
HIB    |   5432  |   5361  |     4707   |      4041        |     1983
RV     |   5432  |   5361  |     4707   |      3874        |     1599



###	7 month counts in single query

We could always get all of this info in a single query like so ...

```SQL
SELECT  value AS vaccination,
	[1] AS [1 dose],[2] AS [2 doses],[3] AS [3 doses],
	[4] AS [4 doses],[5] AS [5 doses],[6] AS [6 doses],
	[7] AS [7 doses],[8] AS [8 doses] FROM (
	SELECT value, count, COUNT(1) AS count_count FROM (
		SELECT o1.chirp_id, o3.value, COUNT(1) AS count
		FROM dbo.observations o1
		LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
		LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
		WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
			AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
			AND o3.concept = 'vaccination_desc'
				AND o3.value IN ('DTaP','Hep B','IPV','PCV 13','HIB','Rotavirus','Flu')
			AND o3.started_at < DATEADD(month, 7, o1.value)
		GROUP BY o1.chirp_id, o3.value
	) aliasname
	GROUP BY value, count
) unpivoted
PIVOT ( SUM(count_count) FOR
	count IN ( [1],[2],[3],[4],[5],[6],[7],[8]) ) as pvt
```

... which produces ...

vaccination | 1 dose | 2 doses | 3 doses | 4 doses | 5 doses | 6 doses | 7 doses | 8 doses
----------- | ------ | ------- | ------- | ------- | ------- | ------- | ------- | -------
DTaP | 289 | 1068 | 2977 | 9 | 4 | 2 |  | 
Flu | 1043 | 11 | 1 |  |  |  |  | 
Hep B | 394 | 790 | 2011 | 1408 | 63 | 2 | 3 | 1
HIB | 298 | 2058 | 1969 | 9 | 4 | 1 |  | 
IPV | 288 | 1096 | 2930 | 10 | 4 | 3 |  | 
PCV 13 | 303 | 1097 | 2918 | 10 | 3 | 2 |  | 
Rotavirus | 245 | 2275 | 1588 | 7 | 3 | 1 |  | 

Some of this data is suggesting too many doses, or perhaps too many recorded doses. I have found some data that suggests that the same information has been entered multiple times which would artificially inflate these numbers. I need to determine a way to only count those with distinctly unique dates.

This should do the trick ...

```SQL
SELECT  value AS vaccination,
	[1] AS [1 dose],[2] AS [2 doses],[3] AS [3 doses],
	[4] AS [4 doses],[5] AS [5 doses],[6] AS [6 doses] FROM (
	SELECT value, count, COUNT(1) AS count_count FROM (
		SELECT chirp_id, value, COUNT(1) AS count FROM (
			SELECT o1.chirp_id, o3.value, o3.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'vaccination_desc'
					AND o3.value IN ('DTaP','Hep B','IPV','PCV 13','HIB','Rotavirus','Flu')
				AND o3.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o3.value, o3.started_at
		)	aliasname1
		GROUP BY chirp_id, value
	) aliasname2
	GROUP BY value, count
) unpivoted
PIVOT ( SUM(count_count) FOR
	count IN ( [1],[2],[3],[4],[5],[6] ) ) as pvt
```

... and seems to pull the numbers back to the left like so ...

vaccination | 1 dose | 2 doses | 3 doses | 4 doses | 5 doses | 6 doses
----------- | ------ | ------- | ------- | ------- | ------- | -------
DTaP | 290 | 1073 | 2983 | 2 | 1 | 
Flu | 1045 | 10 |  |  |  | 
Hep B | 394 | 805 | 2058 | 1407 | 7 | 1
HIB | 299 | 2065 | 1973 | 1 | 1 | 
IPV | 289 | 1100 | 2938 | 3 | 1 | 
PCV 13 | 304 | 1101 | 2925 | 2 | 1 | 
Rotavirus | 246 | 2279 | 1591 | 2 | 1 | 







##	Final Report

Selection showing how recent we have immunization data for linked children born in Washoe County in 2015.

```SQL
SELECT YEAR(o3.started_at), MONTH(o3.started_at), COUNT(1) AS count
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.source_schema = 'WebIZ' AND o3.concept = 'vaccination_desc'
GROUP BY YEAR(o3.started_at), MONTH(o3.started_at)
ORDER BY YEAR(o3.started_at), MONTH(o3.started_at)
```

birth year | birth month | vaccination record count
-----------|-------------|--------------------------
2015 | 1 | 394
2015 | 2 | 329
2015 | 3 | 2143
2015 | 4 | 2264
2015 | 5 | 3576
2015 | 6 | 4049
2015 | 7 | 5278
2015 | 8 | 5753
2015 | 9 | 5974
2015 | 10 | 6263
2015 | 11 | 6444
2015 | 12 | 7184
2016 | 1 | 6983
2016 | 2 | 7275
2016 | 3 | 6313
2016 | 4 | 5387
2016 | 5 | 4010
2016 | 6 | 3849
2016 | 7 | 2417
2016 | 8 | 2493
2016 | 9 | 2682



All children in warehouse born in 2015

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015

--	5432
```


All children in warehouse born in Washoe County in 2015.

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'

--	5361
```


All children in warehouse born in Washoe County in 2015 with residence in Washoe County.

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'

--	5361 (Yes, SAME VALUE)
```


All children in warehouse born in Washoe County in 2015 with residence in Washoe County that have been matched to WebIZ database.

```SQL
SELECT COUNT( DISTINCT o1.chirp_id )
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
	AND o4.concept = 'vaccination_desc'

--	4709
```


```SQL
SELECT value AS vaccination,
	[1] AS [1 dose],[2] AS [2 doses],[3] AS [3 doses],
	[4] AS [4 doses],[5] AS [5 doses],[6] AS [6 doses] FROM (
	SELECT value, count, COUNT(1) AS count_count FROM (
		SELECT chirp_id, value, COUNT(1) AS count FROM (
			SELECT o1.chirp_id, o4.value, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.value, o4.started_at
		)	aliasname1
		GROUP BY chirp_id, value
	) aliasname2
	GROUP BY value, count
) unpivoted
PIVOT ( SUM(count_count) FOR
	count IN ( [1],[2],[3],[4],[5],[6] ) ) as pvt
```


vaccination | 1 dose | 2 doses | 3 doses | 4 doses | 5 doses | 6 doses
----------- | ------ | ------- | ------- | ------- | ------- | -------
DTaP | 290 | 1074 | 2984 | 2 | 1 | 
Flu | 1046 | 10 |  |  |  | 
Hep A | 2 |  |  |  |  | 
Hep B | 394 | 805 | 2060 | 1407 | 7 | 1
Hep B IgG | 13 |  |  |  |  | 
HIB | 358 | 791 | 1802 | 1 |  | 
HIB (2 dose) | 217 | 1341 | 39 |  |  | 
IPV | 289 | 1102 | 2938 | 3 | 1 | 
Meningococcal | 1 |  |  |  |  | 
MMR | 1 |  |  |  |  | 
PCV 13 | 304 | 1102 | 2926 | 2 | 1 | 
PCV UF | 2 |  |  |  |  | 
Pneumococcal | 5 | 1 |  |  |  | 
Rotavirus (2 dose) | 265 | 1710 | 15 |  |  | 
Rotavirus (3 dose) | 217 | 616 | 1468 | 1 | 1 | 
RSV IgG | 6 | 11 | 10 | 7 | 8 | 
Varicella | 1 |  |  |  |  | 




Counts ...
```BASH
SELECT chirp_id, dob,
		dtap_count, hepb_count, hib2_count, hib3_count, pcv_count, ipv_count, r2_count, r3_count FROM (
	SELECT ISNULL(ISNULL(ISNULL(ISNULL(ISNULL(ISNULL(ISNULL(v1.chirp_id,v2.chirp_id),
				v3.chirp_id),v4.chirp_id),v5.chirp_id),v6.chirp_id),v7.chirp_id),v8.chirp_id) AS chirp_id,
			ISNULL(ISNULL(v1.dob,v2.dob),v8.dob) AS dob,
			dtap_count, hepb_count, hib2_count, hib3_count, pcv_count, ipv_count, r2_count, r3_count FROM (
		SELECT chirp_id, dob, COUNT(1) AS dtap_count FROM (
			SELECT o1.chirp_id, o1.value AS dob, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'DTaP'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o1.value, o4.started_at
		)	a1
		GROUP BY chirp_id, dob
	) v1
	FULL OUTER JOIN (
		SELECT chirp_id, dob, COUNT(1) AS hepb_count FROM (
			SELECT o1.chirp_id, o1.value AS dob, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'Hep B'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o1.value, o4.started_at
		) a1
		GROUP BY chirp_id, dob
	) v2 ON v1.chirp_id = v2.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS hib3_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'HIB'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v3 ON v1.chirp_id = v3.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS hib2_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'HIB (2 dose)'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v4 ON v1.chirp_id = v4.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS pcv_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'PCV 13'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v5 ON v1.chirp_id = v5.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS ipv_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'IPV'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v6 ON v1.chirp_id = v6.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS r2_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'Rotavirus (2 dose)'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v7 ON v1.chirp_id = v7.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, dob, COUNT(1) AS r3_count FROM (
			SELECT o1.chirp_id, o1.value AS dob, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'Rotavirus (3 dose)'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o1.value, o4.started_at
		) a1
		GROUP BY chirp_id, dob
	) v8 ON v1.chirp_id = v8.chirp_id
) alljoined
ORDER BY dob

```

Sample output ...

chirp_id | dtap_count | hib2_count | hib3_count | pcv_count | ipv_count | r2_count | r3_count
-------- | ---------- | ---------- | ---------- | --------- | --------- | -------- | --------
1 | 1 | 1 | NULL | 1 | 1 | 1 | NULL
2 | 3 | 3 | NULL | 3 | 3 | 2 | NULL
3 | 2 | NULL | 1 | 2 | 2 | NULL | 2
4 | 2 | 2 | NULL | 2 | 2 | NULL | 2
...





Only 4698 rows. Expected 4709.

find all vaccinations from those with chirp_ids not in the list.

```SQL
SELECT chirp_id
INTO #chirp_ids
FROM (
	SELECT ISNULL(ISNULL(ISNULL(ISNULL(ISNULL(ISNULL(ISNULL(v1.chirp_id,v2.chirp_id),
				v3.chirp_id),v4.chirp_id),v5.chirp_id),v6.chirp_id),v7.chirp_id),v8.chirp_id) AS chirp_id,
			ISNULL(ISNULL(v1.dob,v2.dob),v8.dob) AS dob,
			dtap_count, hepb_count, hib2_count, hib3_count, pcv_count, ipv_count, r2_count, r3_count FROM (
		SELECT chirp_id, dob, COUNT(1) AS dtap_count FROM (
			SELECT o1.chirp_id, o1.value AS dob, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'DTaP'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o1.value, o4.started_at
		)	a1
		GROUP BY chirp_id, dob
	) v1
	FULL OUTER JOIN (
		SELECT chirp_id, dob, COUNT(1) AS hepb_count FROM (
			SELECT o1.chirp_id, o1.value AS dob, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'Hep B'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o1.value, o4.started_at
		) a1
		GROUP BY chirp_id, dob
	) v2 ON v1.chirp_id = v2.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS hib3_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'HIB'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v3 ON v1.chirp_id = v3.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS hib2_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'HIB (2 dose)'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v4 ON v1.chirp_id = v4.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS pcv_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'PCV 13'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v5 ON v1.chirp_id = v5.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS ipv_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'IPV'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v6 ON v1.chirp_id = v6.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, COUNT(1) AS r2_count FROM (
			SELECT o1.chirp_id, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'Rotavirus (2 dose)'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o4.started_at
		) a1
		GROUP BY chirp_id
	) v7 ON v1.chirp_id = v7.chirp_id
	FULL OUTER JOIN (
		SELECT chirp_id, dob, COUNT(1) AS r3_count FROM (
			SELECT o1.chirp_id, o1.value AS dob, o4.started_at
			FROM dbo.observations o1
			LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
			LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
			LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
			WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
				AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
				AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
				AND o4.concept = 'vaccination_desc' AND o4.value = 'Rotavirus (3 dose)'
				AND o4.started_at < DATEADD(month, 7, o1.value)
			GROUP BY o1.chirp_id, o1.value, o4.started_at
		) a1
		GROUP BY chirp_id, dob
	) v8 ON v1.chirp_id = v8.chirp_id
) alljoined

SELECT o1.chirp_id, o1.value, o4.started_at, o4.value
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
	AND o4.concept = 'vaccination_desc'
	AND o1.chirp_id NOT IN ( SELECT chirp_id FROM #chirp_ids )

SELECT DISTINCT o1.chirp_id
FROM dbo.observations o1
LEFT JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
LEFT JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
LEFT JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
WHERE o1.concept = 'DEM:DOB' AND DATEPART(year,o1.value) = 2015
	AND o2.concept = 'birth_co' AND o2.value = 'Washoe'
	AND o3.concept = 'mom_rco' AND o3.value = 'Washoe'
	AND o4.concept = 'vaccination_desc'
	AND o1.chirp_id NOT IN ( SELECT chirp_id FROM #chirp_ids )
```





##	References

https://www.i2b2.org/software/files/PDF/current/CRC_Architecture.pdf

https://www.i2b2.org/software/files/PDF/current/CRC_Design.pdf



