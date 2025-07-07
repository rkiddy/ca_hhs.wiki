The "sources" table does a lot. It links the datasets to the files they get data from and to the tables therefrom. There are operational flags as well that guide the updating of datasets and the display in the HCAI web app.

The "file_name" column has a unique constraint on it because tables do need to have unique names in the database. Note that this may not always be true. For example, I could decide to split up the database into more than one. But then I would need to database name field in addition to the table_name column and the combination of the two columns would have a unique constraint. The value is just the leaf name of the file, not any directory that it is in.

There is a unique constraint on the set of columns: "ds_pk", "file_name", and "sheet_name".

The "auto_run" column tells the update_one.sh script whether there is any table data in this source file. If the file is an ".xlsx" file or a ".csv" file, then the "update_one.sh" script will pick up this files using the csv_import/helper and excel_import/helper scripts, which can run on many of the data files.

I cannot yet deal with a few file types, even though some of them might have significant data. There are ".xls" files which the library I am using does not handle. Also, I am not doing anything with PDF files at this point. A few datasets seem to use "docx" files for something significant, though often these files just contain random explanations and/or whining from the filers.

I have set the "auto_run" column so that its default value is 0. A ".xlsx" or ".csv" file will have an auto_run value of 1 but data dictionary files and files that I cannot yet read will have the auto_run value set to 0.

When I read a file, I generate a digest of its contents and put it into a "file_digest" column in the sources table. I use this, if the dataset shows changes, to see if an individual file needs to be re-processed because the contents of that file has changed.

