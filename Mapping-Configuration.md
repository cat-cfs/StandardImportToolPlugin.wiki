
# Standard Import tool Plugin mapping configuration description

This describes the "mapping_config" section of the json format configuration file used by the StandardImportToolPlugin command line tool.  An example of this is the [tutorial6.json](https://github.com/cat-cfs/StandardImportToolPlugin/blob/master/Examples/tutorial6.json#L13) config.

## Automapping Option
If the classifier names specified in your inventory data exactly match the ecological, administrative, species, disturbance type names specified in your archive index then use the 

`"initialize_mapping": true` 

setting.  Mapping dictionaries can then be completely omitted from your configuration. However, the mapping_mode, admin_classifier, eco_classifier, and species_classifier names must still be defined. In this case the mapping will require the presence of 3 classifiers at a minimum. 

For the example below they are "admin", "eco", "species", but these need to reflect the corresponding classifier names in your inventory data.

**For this to work**
1. The named values in the "admin" column must exactly match names in the archive index table tblAdminBoundaryDefault (applies to inventory
1. The named values in the "eco" column must exactly match names in the archive index table tblEcoBoundaryDefault
1. The combinations of values in "admin" and "eco" columns must be present in the archive index table tblSPUDefault when SeperateAdminEcoClassifiers mode is used 
1. The named values in the "species" column must exactly match names in the archive index table tblSpeciesTypeDefault
1. The disturbance types found in SIT formatted transitions and SIT formatted disturbance events must exactly match disturbance type names found in tblDisturbanceTypeDefault
1. When a non-forest classifier defined non-forest classifier values must exactly match the names defined in the archive index table "tblAfforestationPreTypeDefault" or the special classifier "Forest Only"

### Example:
```json
  "mapping_config": {
    "initialize_mapping": true,
    "spatial_units": {
      "mapping_mode": "SeperateAdminEcoClassifiers",
      "admin_classifier": "admin",
      "eco_classifier": "eco"
    },
    "disturbance_types": null,
    "species": {
      "species_classifier": "species",
    },
    "nonforest": null
  }
```
    
### Example sit inventory compatible with the above spatial unit configuration

admin |  eco |  species |  using_age_class |  age |  area |  delay |  landclass
 ---  |  --- |  ---     |  ---             | ---  | ---   | ---    | ---
British Columbia | Pacific Maritime | Spruce | -1 | 30 | 150 | 0 | 0
British Columbia | Pacific Maritime | Spruce | -1 | 1 | 400 | 0 | 0
British Columbia | Montane Cordillera | Spruce | -1 | 1 | 400 | 0 | 0


## Spatial Unit Mapping

### JoinedAdminEcoClassifier mode

Assigns a classifier as mappable to Administrative boundary/Ecological boundary combinations. Each classifier value that appears in your data for the mapped classifier must appear as a "user_spatial_unit" in the specified "spu_mapping" section. The values that appear in each "default_spatial_unit" must correspond to values in the archive index database being used for project import.  Trouble can occur if the combination of admin_boundary/eco_boundary does not exist in the archive index database.

```json
"spatial_units": {
    "mapping_mode": "JoinedAdminEcoClassifier",
    "spu_classifier": "classifier1",
    "spu_mapping": [
        {
            "user_spatial_unit": "classifier1_value1", 
            "default_spatial_unit": {
                "admin_boundary": "British Columbia",
                "eco_boundary": "Pacific Maritime" 
            }
        }
    ]
}
```

**example sit inventory compatible with the above spatial unit configuration**


classifier_1 |  species |  using_age_class |  age |  area |  delay |  landclass
 ---         |  ---     |  ---             | ---  | ---   | ---    | ---
classifier1_value1 | spruce | -1 | 30 | 150 | 0 | 0
classifier1_value1 | spruce | -1 | 1 | 400 | 0 | 0
    
### SeperateAdminEcoClassifiers mode


Assigns 1 classifier as mappable to default Administrative boundaries, and 1 classifier as mappable to default Ecological Boundaries.

```json
"spatial_units": {
    "mapping_mode": "SeperateAdminEcoClassifiers",
    "admin_classifier": "classifier1",
    "eco_classifier": "classifier2",
    "admin_mapping": [
        {
            "user_admin_boundary": "classifier1_value1", 
            "default_admin_boundary": "British Columbia"
        }
    ],
    "eco_mapping": [
        {
            "user_eco_boundary": "classifier2_value1",
            "default_eco_boundary": "Pacific Maritime"
        }
    ]
}
```
    
**example sit inventory compatible with the above spatial unit configuration**

| classifier_1 | classifier2 | species | using_age_class | age | area | delay | landclass |
| --- | --- | --- | --- | --- | --- | --- | --- | 
| classifier1_value1 | classifier2_value1 | spruce | -1 | 100 | 50 | 0 | 0 |
| classifier1_value1 | classifier2_value1 | spruce | -1 | 10 | 40 | 0 | 0 |


### SingleDefaultSpatialUnit mode

Maps all inventory data to a single default spatial unit regardless of classifiers.  All "Spatial Unit" associated default parameters from the archive index database will be linked to specified "default_spuid" value.

```json
"spatial_units": {
  "mapping_mode": "SingleDefaultSpatialUnit",
  "default_spuid": 42
}
```

**example sit inventory compatible with the above spatial unit configuration.**

In this case every inventory record will use parameters associated with default_spuid=42

species |  using_age_class |  age |  area |  delay |  landclass
 ---    |  ---             | ---  | ---   | ---    | ---
spruce | -1 | 100 | 50 | 0 | 0
spruce | -1 | 10 | 40 | 0 | 0
