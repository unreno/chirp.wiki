### Future Testing

The immediate future will be spent getting a better understanding of the available techniques for acquiring, importing and manipulating data. The most notable resource for this purpose is SQL Server Integration Services ( SSIS ). The import of complex CSV files where the fields contain commas, double-quoted double-quotes or the designated "Text Delimiter" seems very complicated, which is odd as Excel seems to have no problem. Of course, we may not ever actually have this problem.

SSIS also seems to have some limitations when the Server running SSIS is not the Server running SQL Server. For example, a simple CHECK DB will fail.


* test import from hl7 (v2)  (xml import is simple)
  * to MS SQL Server
    * with HermeTech UltraPort HL7
    * http://www.hermetechnz.com/EasyHL7/prod\_sql.asp
* test import from EPIC
* test import of birth certificate data
* test import of birth data (same as birth certificate data?)
* test import of newborn screening
* test import of hearing screening
* test import from Renown
* test import from St Mary’s
* test import from Health Dept
* test import from WebIZ / Immunize Nevada  (HL7 feed or query?)
* test import from Medicaid
* test REDCap data entry - http://project-redcap.org/


### Other Random Thoughts

Imported data sets should include a full flat record with all data like contact info that can then be used to maintain a historical version of it.

What do we need from each source? Valid and consistent.
* Single CSV?
* Their identifier in each record to be used to link all records once a link has been established.
* DOB, Address, Phone, etc. to be used to make links with other sources.
* Whatever data that will be studied.
* Multiple CSVs?
  * would need the foreign keys to make their links
  * at least one table with identifier
* How do we know which patients "belong" to which doctors?
  * "Their patients only"  This will be very difficult as is not well-defined.
  * Where is the primary care physician recorded
  * Is it accurate? Is it a field in the EMR discharge?
* Create Data Definitions table ? ( similar to i2b2 code lookup table )
  * table (may be blank but have just in case clarification needed)
  * column ( Language, Race, Income, Vital Status, … )
  * value ( black, white, dead, poor, … )
  * definition (some will be more obvious than others)



Create some random data to demonstrate the identifiers record and chirp\_id generation.

```SQL
DELETE FROM dbo.identifiers;
DELETE FROM dbo.birth_certificates;
DECLARE @i INT;
SELECT @i = 0;
WHILE @i < 100000
BEGIN
    SELECT @i = @i + 1;
    -- this could fail if not unique
    INSERT INTO dbo.birth_certificates ( number ) 
        VALUES ( CAST(RAND()*1e18 AS BIGINT) );
END  -- 100,000 takes about 40 minutes!
--update dbo.identifiers set chirp_id = id; -- WILL FAIL
SELECT * FROM dbo.identifiers;
SELECT * FROM dbo.birth_certificates;
```


### SQL Indexes

SQL Server doesn’t allow setting "uncapped length" columns as unique. It only allows finite length fields.

```SQL
ALTER TABLE identifiers
  ADD CONSTRAINT uq_birth_certificate
  UNIQUE (birth_certificate)
 
CREATE UNIQUE INDEX uix_birth_certificate ON identifiers(birth_certificate)
```

For example, attempting to do this on a VARCHAR(MAX) column yielded ...

```
Column 'birth_certificate' in table 'identifiers' is of a type that is invalid for use as a key column in an index.
```

Seems to require something less than MAX. VARCHAR(255) worked.

With MariaDB/MySQL, Unique Indexes will only allow 1 NULL, while Unique Constraints allow multiple NULLs and only enforce the uniqueness on non-NULL values.

SQL Server will only allow one NULL either way, however, will allow multiple NULLs by creating a conditionally unique index.

```SQL
CREATE UNIQUE INDEX unique_births_birthid ON births(birthid)
    WHERE birthid IS NOT NULL;
```

### SQL Server Notes

RAND() generates a pseudo-random float between 0 and 1, exclusively. Never 0. Never 1. I observed that the output float has 15 significant figures.

Unsigned data types do not appear to be supported by SQL Server. Therefore the maximum INT (32-bit integer minus 1 bit for the sign minus 1 as 0 is 'positive') is approximately 2.1e9 (or exactly 2,147,483,647) and the maximum BIGINT is approximately 9e18 (or exactly 9,223,372,036,854,775,807). The exact maximum INT can be calculated with POWER(2.,31)-1. Adding the decimal point after the 2 forces SQL to treat it as a FLOAT. A FLOAT is a larger data type than an INT so can hold the larger number. The exact BIGINT cannot be calculated like this as it is the largest data type. Exceeding the maximum will result in an arithmetic overflow error for the given data type.



