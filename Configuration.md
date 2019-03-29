## Base options 

The base config consists of values for 
* output_path - path to cbm-cfs3 project database created by this application
* archive_index_db_path - path to a cbm-cfs3 archive index database used for drawing default CBM parameters during import.  This is optional, and if it is not specified a default value will be used.
* mapping_config - [configuration](https://github.com/cat-cfs/StandardImportToolPlugin/wiki/Mapping-Configuration) describing the relationship between SIT input and default CBM-CFS3 parameters

And also one of the two following items:
* data - used for importing CBM3 object directly through config - [example](https://github.com/cat-cfs/StandardImportToolPlugin/blob/master/Examples/dataConfig.json)

```json 
{
    "output_path": "...",
    "archive_index_db_path": "...",
    "mapping_config": {},
    "data": {}    
}
```

**OR**

* import_config - used for parsing SIT formatted data 
  * from sit-text-format - [example](https://github.com/cat-cfs/StandardImportToolPlugin/blob/master/Examples/tutorial2.json)
  * excel (xls, or xlsx) - [example](https://github.com/cat-cfs/StandardImportToolPlugin/blob/master/Examples/tutorial6.json)
  * ms access database (mdb, or accdb) 

```json 
{
    "output_path": "...",
    "archive_index_db_path": "...",
    "mapping_config": {},
    "import_config": {}    
}
```