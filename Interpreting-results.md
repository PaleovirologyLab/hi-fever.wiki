For a quick interpretation of the results, we recommend focussing on the `reciprocal-*-matches.dmnd.tsv` files for full EVE annotations. Examples of how to differentiate between EVEs and false positives is described in our publication (paper).

We recommend parsing these tables into an SQL database for quick querying of the results. We have provided two SQL schema scripts `hi-fever-db-PostgreSQL-schema.sql` and `merge_tables.sql` to automatically import and process these files into searchable tables.

Steps to run:

1. Install PostgreSQL.
2. Create a local server (e.g., name = hi-fever-server, host = localhost, user = postgres).
3. Create a new database within the server (e.g., hi-fever-db).
4. Ensure hi-fever output data tables (by default found in output/sql) are located in a server accessible location on your system (& edit the import section of the script to specify this).
5. Open the SQL query interpreter for the hi-fever-db database (e.g., by right clicking the db name and selecting "Query tool"), then paste in the hi-fever-db-PostgreSQL-schema.sql script and run it. This will generate the table schema and its constraints, and import the data tables.
6. Paste the merge_tables.sql script into the query interpreter and run it. This will create a new table with all EVE metadata in one place and only display the top reciprocal hit for each EVE. This table is recommended as a starting point for interpreting results.

Alternatively, if you do not want to use SQL the files can be parsed in many other ways including:
 - grep searches of the reciprocal-*-matches.dmnd.tsv files to identify EVEs matching viral families of interest
```
grep Bornaviridae reciprocal-nr-matches.dmnd.tsv
grep nucleoprotein reciprocal-nr-matches.dmnd.tsv
```

- importing the tables in R

- opening the files in Excel or a similar spreadsheet manager (not recommended for large output files) and filtering using inbuilt functions

