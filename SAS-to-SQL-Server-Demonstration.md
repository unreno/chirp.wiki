### Database Preparation

A CHIRP TESTING data set is currently stored in a SQL Server database behind the School of Medicine's security walls. It is my current understanding that researchers running SAS on their local machines, and have the SAS ODBC module installed, will NOT be able to access it without having a special account setup in the School of Medicine.

For the moment, I have an account there which allows me to use the Citrix Receiver to connect to https://citrix.medicine.nevada.edu and access "Surgery 2040 - SAS PD". From here, I have access to SQL Server Management Studio to manage and modify a database called "NewbornResearch" that is running on the TSTLIBRA server. I also have access to a fully featured version of SAS. (This server and database were made available for testing purposes and no longer exist.)

The "Hospital Compare" database was downloaded from ...

https://data.medicare.gov/data/hospital-compare

... and imported into our database and will be used for the rest of this demo. Its contents are irrelevant, albeit somewhat related, and its purpose is simply to assist in demonstrating functionality. To isolate its contents, the tables of interest were placed in the "hospitalcompare" schema.

This database contains a number of tables including "HQI\_HOSP" which contains some basic contact information and another "HQI\_HOSP\_HCAHPS" which contains some survey data. I chose to import the entire MDB Access database file, but could have just imported the 2 associated CSV files.

### Check SAS' Ability to Use ODBC Connection

Open SAS and run the following to check whether you will be able to use this new ODBC connection.

```SAS
PROC SETINIT NOALIAS;
RUN;
```

The output should include the line ...

```
---SAS/ACCESS Interface to ODBC
```

If it does not, you will not be able to continue.

### Prepare an ODBC Database Connection

Access to the database from SAS is best done using an ODBC connection so let's create one.

Click "Start" and then "Control Panel" to open the "Control Panel" window. Type "ODBC" in the search box. Only one option should appear, "Administrative Tools > Set up data sources (ODBC)". Click it to open the "ODBC Data Source Administrator" window.

On the "User DSN" tab, click "Add ...", select "SQL Server" from the list, click "Finish" to return to the "Control Panel". 

Give this new source a name, description and type "TSTLIBRA" in the server box. It will not be listed. The name that you choose will be used in your SAS code so I recommend short and simple. I used "myodbc" so I will be using that throughout the rest of this demo. 

Click "Next" a couple times accepting the defaults. 

Check the checkbox next to "Change the default database to:" "NewbornResearch". 

Click "Next" until "Finish" is an option and then click "Finish". 

Click "Test Data Source ..." to do just that. It should then suggest that the tests were successful. Not sure what to do if they weren't. 

Click "OK" and then "OK" again if they were. 

You should be back at the beginning and see your shiny new ODBC connection on the list. It is editable if you want to review it. 

We're done here, so you can click either "OK" or "Cancel" to close the window and then close the "Control Panel" window.


### Database Connection

One simple line will give you access to the data in the CHIRP database.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
```

That's it. "mydb" is your reference to all of the available tables and views from within the "hospitalcompare" schema. Of course, you could call it something else, but I will be using "mydb" throughout the rest of this memo. SQL Server also allows its databases to contain multiple "schemas" which can be thought of as simply a grouping of tables. Much of the raw data will be grouped into separate schemas for internal clarity. These schemas would need to be used in all of the SQL commands as well adding a layer of complexity. As the data that is intended to be outward facing will be in the default schema "dbo", we will not need to provide a schema there. There are other options that can be added here, but I have yet to find one that is necessary.


### Reading a Table Into SAS

The following query will provide the contact information for each of the 4803 hospitals contained in the table. Your number may differ depending on whether this demo or database have been updated concurrently. The query was quite quick for me. Under 0.25 seconds. Displaying of this data added about 10 seconds, however.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA hospitals_data;
    SET mydb.HQI_HOSP;
RUN;
PROC PRINT DATA=hospitals_data;
RUN;
```

The following query will list only the 36 hospitals in Nevada. Again, your number may differ.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA hospitals_data;
    SET mydb.HQI_HOSP (WHERE=(State="NV"));
RUN;
PROC PRINT DATA=hospitals_data;
RUN;
```

This same data can be obtained in a PROC SQL statement as well.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
PROC SQL;
    CREATE TABLE hospitals_sql AS
        SELECT * FROM mydb.HQI_HOSP WHERE State="NV";
QUIT;
PROC PRINT DATA=hospitals_sql;
RUN;
```

And of course we can compare them just to confirm that this is true.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA hospitals_data;
    SET mydb.HQI_HOSP (WHERE=(State="NV"));
RUN;
PROC SQL;
    CREATE TABLE hospitals_sql AS
    SELECT * FROM mydb.HQI_HOSP WHERE State="NV";
QUIT;
PROC COMPARE base=hospitals_data
          compare=hospitals_sql;
RUN;
```

And there is yet another way to access this data. It is referred to as an "explicit", as opposed to "implicit", call as it allows the user to speak directly to the connection rather than allow SAS to do this. Some complex queries that include multiple joins may benefit from this, but as our outward facing data will be somewhat limited, I believe that preparing a VIEW from within SQL Server would be a more wise option. Nevertheless, for those so inclined, the following "explicit" query works just the same as those above. Feel free to compare query time or data set content should that be of interest to you.

```SAS
PROC SQL;
    CONNECT TO ODBC(DATASRC=myodbc);
    CREATE TABLE hospitals_explicit AS
        SELECT * FROM CONNECTION TO ODBC (
            SELECT * FROM hositalcompare.HQI_HOSP WHERE State='NV';
        );
    DISCONNECT FROM ODBC;
QUIT;
PROC PRINT DATA=hospitals_explicit;
RUN;
```

In addition to this basic contact information table, there also exists a table containing over 250,000 rows of survey data. We can see the 1870 rows associated with hospitals in Nevada.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA surveys_data;
    SET mydb.HQI_HOSP_HCAHPS (WHERE=(State="NV"));
RUN;
PROC PRINT DATA=surveys_data;
RUN;
```

### Combining Data From Multiple Tables

As is common in a relational database, this table does not provide the contact information. That would be redundant, and not "DRY" (Don't Repeat Yourself) or "normalized". Should we wish our dataset to include this data, we need to perform a what is referred to as a "JOIN". Both of these tables contain a duplicate piece of uniquely identifiable information called a key and by using this key we can join these 2 tables together. Again, there are at least 3 different ways of doing this in SAS. 

Firstly, a simple MERGE in SAS will do the trick. This will be the slowest option. Over 11 seconds for me. It should also be noted, that the database columns are "Provider ID" and "Zip Code" and contain spaces. SAS kindly replaces those with underscores. 

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA surveys_with_contact_data;
    MERGE mydb.HQI_HOSP_HCAHPS (in=a) mydb.HQI_HOSP (in=b);
    BY Provider_ID;
    IF a and b and Zip_Code="89502";
RUN;
PROC PRINT DATA=surveys_with_contact_data;
RUN;
```

This same query can be done in a more "SQL" way with the following.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
PROC SQL;
    CREATE TABLE surveys_with_contact_sql AS
        SELECT *
        FROM mydb.HQI_HOSP_HCAHPS a
        INNER JOIN mydb.HQI_HOSP b
        ON a.Provider_ID = b.Provider_ID
        WHERE b.ZIP_Code='89502';
QUIT;
PROC PRINT DATA=surveys_with_contact_sql;
RUN;
```

And, again, we can compare the results.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA surveys_with_contact_data;
    MERGE mydb.HQI_HOSP_HCAHPS (in=a) mydb.HQI_HOSP (in=b);
    BY Provider_ID;
    IF a and b and Zip_Code="89502";
RUN;
PROC SQL;
    CREATE TABLE surveys_with_contact_sql AS
        SELECT *
        FROM mydb.HQI_HOSP_HCAHPS a
        INNER JOIN mydb.HQI_HOSP b
        ON a.Provider_ID = b.Provider_ID
        WHERE b.ZIP_Code='89502';
QUIT;
PROC COMPARE base=surveys_with_contact_data
          compare=surveys_with_contact_sql;
RUN;
```

Thirdly, we can use an explicit query to do the same. As this is an explicit call, SAS' feature of allowing underscores for spaces does not apply. Here we need to wrap the field names in square brackets. This query will be fast. Again, less than 0.2 seconds for me.

```SAS
PROC SQL;
    CONNECT TO ODBC(DATASRC=myodbc);
    CREATE TABLE surveys_with_contact_explicit AS
        SELECT * FROM CONNECTION TO ODBC (
            SELECT *
            FROM hospitalcompare.HQI_HOSP_HCAHPS a
            INNER JOIN HQI_HOSP b
            ON a.[Provider ID] = b.[Provider ID]
            WHERE [ZIP Code]='89502'
        );
    DISCONNECT FROM ODBC;
QUIT;
PROC PRINT DATA=surveys_with_contact_explicit;
RUN;
```

In this example, the explicit call was nearly 100 times faster than using SAS' MERGE function. Of course, we're still only talking about a difference of about 10 seconds.

```SAS
PROC SQL;
    CONNECT TO ODBC(DATASRC=myodbc);
    CREATE TABLE surveys_with_contact_explicit AS
        SELECT * FROM CONNECTION TO ODBC (
            SELECT *
            FROM hospitalcompare.HQI_HOSP_HCAHPS a
            INNER JOIN hospitalcompare.HQI_HOSP b
            ON a.[Provider ID] = b.[Provider ID]
            WHERE [ZIP Code]='89502'
        );
    DISCONNECT FROM ODBC;
QUIT;
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA surveys_with_contact_data;
    MERGE mydb.HQI_HOSP_HCAHPS (in=a) mydb.HQI_HOSP (in=b);
    BY Provider_ID;
    IF a and b and Zip_Code="89502";
RUN;
PROC COMPARE base=surveys_with_contact_data
          compare=surveys_with_contact_explicit;
RUN;
```


### The VIEW

It is my personal opinion that these joins can more easily be done from within the database by creating what is called a VIEW. From a SAS user's point of view, it is queried the same as any other table. With a few clicks in SQL Server, I can create a VIEW called SurveysWithContactInfo that is defined very similar to the previously used joins. VIEWs can be created across multiple schema, but NOT, so far as I can tell, span multiple databases.

SQL Server creates a VIEW by predefining the query that would otherwise be written in SAS. In this case, it is messy, predominantly due to the fact that 3 of the columns are not included from one of the tables. Otherwise asterisks would be used rather than listing every field in both tables. I do not believe that this has any impact on performance and is just aesthetically displeasing.

```SQL
SELECT hospitalcompare.HQI_HOSP.[Provider ID],
      hospitalcompare.HQI_HOSP.[Hospital Name],
      hospitalcompare.HQI_HOSP.Address,
      hospitalcompare.HQI_HOSP.City,
      hospitalcompare.HQI_HOSP.State,
      hospitalcompare.HQI_HOSP.[ZIP Code],
      hospitalcompare.HQI_HOSP.[County Name],
      hospitalcompare.HQI_HOSP.[Phone Number],
      hospitalcompare.HQI_HOSP.[Hospital Type],
      hospitalcompare.HQI_HOSP.[Hospital Ownership],
      hospitalcompare.HQI_HOSP.[Emergency Services],
      hospitalcompare.HQI_HOSP_HCAHPS.[Measure End Date],
      hospitalcompare.HQI_HOSP_HCAHPS.[Measure Start Date],
      hospitalcompare.HQI_HOSP_HCAHPS.[Survey Response Rate Percent Footnote],
      hospitalcompare.HQI_HOSP_HCAHPS.[Survey Response Rate Percent],
      hospitalcompare.HQI_HOSP_HCAHPS.[Number of Completed Surveys Footnote],
      hospitalcompare.HQI_HOSP_HCAHPS.[Number of Completed Surveys],
      hospitalcompare.HQI_HOSP_HCAHPS.[HCAHPS Linear Mean Value],
      hospitalcompare.HQI_HOSP_HCAHPS.[HCAHPS Answer Percent Footnote],
      hospitalcompare.HQI_HOSP_HCAHPS.[HCAHPS Answer Percent],
      hospitalcompare.HQI_HOSP_HCAHPS.[Patient Survey Star Rating Footnote],
      hospitalcompare.HQI_HOSP_HCAHPS.[Patient Survey Star Rating],
      hospitalcompare.HQI_HOSP_HCAHPS.[HCAHPS Answer Description],
      hospitalcompare.HQI_HOSP_HCAHPS.[HCAHPS Question],
      hospitalcompare.HQI_HOSP_HCAHPS.[HCAHPS Measure ID]
FROM hospitalcompare.HQI_HOSP INNER JOIN hospitalcompare.HQI_HOSP_HCAHPS
ON hospitalcompare.HQI_HOSP.[Provider ID] = hospitalcompare.HQI_HOSP_HCAHPS.[Provider ID]
```

We can select data from this VIEW using a DATA or PROC SQL call just as before. 

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA surveys_with_contact_view_data;
    SET mydb.SurveysWithContactInfo (WHERE=(Zip_Code="89502"));
RUN;
PROC PRINT DATA=surveys_with_contact_view_data;
RUN;
```


```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
PROC SQL;
    CREATE TABLE surveys_with_contact_view_sql AS
      SELECT * FROM mydb.SurveysWithContactInfo WHERE State="NV";
QUIT;
PROC PRINT DATA=surveys_with_contact_view_sql;
RUN;
```

And we can compare the results of the VIEW query to those from a SAS / SQL JOIN query.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA surveys_with_contact_view_data;
    SET mydb.SurveysWithContactInfo (WHERE=(Zip_Code="89502"));
RUN;
PROC SQL;
    CREATE TABLE surveys_with_contact_sql AS
        SELECT *
        FROM mydb.HQI_HOSP_HCAHPS a
        INNER JOIN mydb.HQI_HOSP b
        ON a.Provider_ID = b.Provider_ID
        WHERE b.ZIP_Code='89502';
QUIT;
PROC COMPARE base=surveys_with_contact_view_data
          compare=surveys_with_contact_sql;
RUN;
```

It should also be noted that in the above examples, the columns "Provider ID", "Hospital Name" and "State" are in both tables and the joining process removes this duplication either by overwriting the duplicate fields or simply by ignoring them. If they were thought to have contained differing data, this could be resolved by creating an alias to one of the duplicated columns in the VIEW creation process.
Creating and Copying Tables from SAS
While it will not likely be used in this project, we can also easily create and/or copy database tables from within SAS.

```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA mydb.test_table;
    DO i = 1 to 10;
        output;
    END;
RUN;
```


```SAS
PROC SQL;
  DROP TABLE mydb.test_person;
QUIT;
DATA mydb.test_person;
   INFILE DATALINES delimiter=',';
   INPUT name : $12. dept $ num;
   DATALINES;
John Smith,Sales,123456
Mary  ,  Acctng,   7890
;
RUN;
```



```SAS
LIBNAME mydb ODBC DATASRC=myodbc SCHEMA=hospitalcompare;
DATA mydb.test_table;
    DO i = 1 to 10;
        output;
    END;
RUN;
PROC SQL;
    CREATE TABLE mydb.copied_test_table AA
        SELECT * FROM mydb.test_table;
QUIT;
```


