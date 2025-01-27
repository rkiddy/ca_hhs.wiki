Welcome to the ca_hhs wiki!

There is a lot of stuff here and I need to start documenting it. For example:

The "sources" table.

The "file_name" column has a unique constraint on it because tables do need to have unique names in the database. Note that this may not always be true. For example, I could decide to split up the database into more than one. But then I would need to database name field in addition to the table_name column and the combination of the two columns would have a unique constraint.

There is a unique constraint on the set of columns: "ds_pk", "file_name", and "sheet_name".

A filename may be used by different datasets. For example, a lot of datasets have a ".csv" file and there is nothing wrong with that. But the filename within the dataset will be unique. Unless we are using it more than once, so that we have a different entry for each sheet, as we do for xlsx files.

But I now see:
```
mysql> select ds_pk, file_name, sheet_name from sources where ds_pk = 304 order by file_name;
+-------+-----------------------------------------------+------------+
| ds_pk | file_name                                     | sheet_name |
+-------+-----------------------------------------------+------------+
|   304 | .csv                                          | NULL       |
|   304 | .csv                                          | NULL       |
|   304 | arcgis-geoservice.arcgis-geoservices-rest-api | NULL       |
|   304 | arcgis-hub-dataset.html                       | NULL       |
|   304 | arcgis-hub-dataset0.html                      | NULL       |
|   304 | datapackage.json                              | NULL       |
|   304 | excel.xlsx                                    | NULL       |
|   304 | feature-collection.txt                        | NULL       |
|   304 | geopackage.gpkg                               | NULL       |
|   304 | sqlite-geodatabase.gdb                        | NULL       |
+-------+-----------------------------------------------+------------+
10 rows in set (0.00 sec)
```
This is possible because each "NULL" is different than any other "NULL". Yes, really.

If I change these "NULL" values to be surrounded by double-underbars, then the constraint will complain when there is a duplicate.

