The following suggestions are not meant as an exhaustive list of all known efficiency techniques, but as a sampling of proven methods that can provide some measure of efficiency. Optimization is refining your SAS programs to run in a way to use fewer resources and to ensure it takes as little time to run as possible.

Please follow following Performance tuning techniques suggestions for the following resource areas:
•	CPU time,
•	data storage,
•	I/O, memory
•	programming time.

**CPU time**
1) Use KEEP= or DROP= data set options to retain desired variables. 
2) Use WHERE statements, WHERE= data set option, or WHERE clauses to subset SAS datasets.
3) Create and access SAS datasets rather than ASCII or EBCDIC raw data files
4) Use IF-THEN / ELSE or SELECT-WHEN / OTHERWISE in the DATA step, or a Case expression in PROC SQL to conditionally process data. 
5) Use the DATASETS procedure COPY statement to copy datasets with indexes.
6) Use procedures such as PROC SQL when appropriate to consolidate the number of process steps.
7) Turn off the Macro facility when not needed. 
8) Avoid unnecessary sorting - plan its use. 
9) Use procedures that support the CLASS statement to take advantage of group processing without sorting. 
10) CPU time and elapsed time can be reduced with the SASFILE statement. 
11) Use DATA step hash programming techniques to merge (or join) SAS datasets.
Data Storage 1) Use KEEP= or DROP= data set options to retain desired variables. 
2) Process only the variables you need which removes unwanted variables from the program data vector (PDV).
3) Use LENGTH statements to reduce the size of a variable.
4) Use data compression strategies to reduce the amount of storage used to store datasets. 
5) Create character variables for data that won't be used for analytical purposes. 
6) Shorten data by using informats and formats. 
7) Use a DATA NULL when writing to external files.
8) When the default physical BLKSIZE of 6KB is used more DASD space is often needed to hold a specified amount of data.
9) When insufficient disk space is unavailable to perform a sort process, consider using the SORT procedure's TAGSORT option. 
10) Remove unwanted SAS datasets with PROC DATASETS. 

**I/O **
1) Read only data that is needed from external data files.
2) Minimize the number of times a large dataset is read by subsetting in a single DATA step. 
3) Use KEEP= or DROP= data set options to retain only desired variables. 
4) Use WHERE statements to subset data. 
5) Use data compression for large datasets. 
6) Use the DATASETS procedure COPY statement to copy datasets with indexes
. 7) Use the SQL procedure to consolidate steps.
8) Store data in SAS datasets, not external files to avoid excessive read processing.
9) Perform data subsets early to reduce the number of reads. 
10) Use indexed datasets to improve access to data subsets. < and two more for good measure > 
11) Use the OUT= option with PROC SORT to reduce I/O operations. 
12) Experiment with different values for the BUFNO= option to adjust the number of open page buffers when processing SAS datasets. 

**Memory **
1) Read only data that is needed. 
2) Process only the variables you need which removes unwanted variables from the program data vector (PDV).
3) Use WHERE statements, WHERE data set options, or WHERE clauses to subset datasets when possible. 
4) Avoid storing SAS catalogs in memory because they consume large quantities of memory.
5) If using arrays, create them as TEMPORARY to reduce memory requirements. 
6) Increase the REGION size when the amount of available memory is insufficient. 
7) Use the SORTSIZE= system option to limit the amount of memory that is available to sorting. 
8) Use the SUMSIZE= system option to limit the amount of memory that is available to summarization procedures. 
9) Use the MEMSIZE= system option to control memory usage with the SUMMARY procedure. 
10) Use the MVARSIZE= system option to specify the maximum size of in-memory macro variable values. 

**Programming Time **
1) Use the SQL procedure for code simplification. 
2) Use procedures whenever possible. 
3) Document programs and routines with comments. 
4) Utilize macros for redundant code. 
5) Code for unknown data values.
6) Assign descriptive and meaningful variable names. 
7) Store formats and labels with the SAS data sets that use them. 
8) Use the DATASETS procedure COPY statement to copy data sets with indexes. 
9) Test program code using "complete" test data. 
10) Assign redundant steps to function keys, particularly during debugging and tuning operations.
For more information please refer to SAS Web Sites:
http://ftp.sas.com/samples/A56150
http://support.sas.com/resources/papers/proceedings11/242-2011.pdf
http://support.sas.com/resources/papers/proceedings12/257-2012.pdf
https://support.sas.com/resources/papers/sgf09/336-2009.pdf
 
