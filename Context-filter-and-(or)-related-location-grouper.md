# What are we doing

This step represents a switch in a pipeline's data from organizing the L0 data to generating the flagged, filtered, and aggregated L1 data. As part of this change, we will be moving away from using the sensor name (e.g. prt) to using a 'data product' name (e.g. tempSoil). We're also going to be using English descriptors for where these data are measured (e.g. 'soil' or 'tower').

Essentially, the `context_filter` lets us create multiple data products (e.g. soil temperature, single aspirated air temperature) from the same source type (e.g. PRT). ***If*** your sensor feeds only one data product, you may not need to stand up this pipeline. 

The `related_location_group` modules let us pull together multiple sensors, whether from the same source type or different source types, to create a data product. An example is the triple-aspirated air temperature, that requires data from 3 prts, a fan/tachometer, and a 2D sonic to create the product. 

You will only either use the `context_filter` module or the `related_location_group` module (or neither) for a product. So far there has never been a use case where both are needed.

## Prerequisites

`[SENSOR]_date_gap_filler_linker` feeds the `[SHORT-NAME]_context_filter` module or the 'related_location_group` modules, so make sure that is set up. `[SENSOR]_date_gap_filler_linker` comes after `[SENSOR]_date_gap_filler`, see [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/So,-You've-Made-it-to-%5BSENSOR%5D_date_gap_filler) to see how to set that up.

## The pipeline spec
Beginning with these modules, we'll switch away from the source type/sensor name in the pipeline modules, and move to referring to the data product being made. As with the source type, we need to use a controlled name for the data product going forward. See [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Pipeline-naming,-contexts,-and-terms) for information.

You'll need to make a new subdirectory in the NEON-IS-data-processing repo /pipe directory, named with the short name of your data product. 

### Context filter pipeline spec
In the directory you set up, you'll need to save the below script as `[SHORT-NAME]_context_filter.json` (where `[SHORT-NAME]` should be replaced with the data product short name). It's actually best to use a recent template from an existing product, to ensure that you have the latest and greatest format, but below is what the pipeline spec should generally look like:
```
{
  "pipeline": {
    "name": "[SHORT-NAME]_context_filter"
  },
  "transform": {
    "image_pull_secrets": [ "battelleecology-quay-read-all-pull-secret" ],
    "image": "quay.io/battelleecology/context_filter:25",
    "cmd": [ "/bin/bash" ],
    "stdin": [ "#!/bin/bash", "python3 -m context_filter.app" ],
    "env": {
      "OUT_PATH": "/pfs/out",
      "CONTEXT": "[CONTEXT]",
      "LOG_LEVEL": "INFO",
      "SOURCE_TYPE_INDEX": "3",
      "YEAR_INDEX": "4",
      "MONTH_INDEX": "5",
      "DAY_INDEX": "6",
      "SOURCE_ID_INDEX": "7",
      "DATA_TYPE_INDEX": "8"
    }
  },
  "input": {
      "pfs": {
        "name": "IN_PATH",
        "repo": "[SENSOR]_date_gap_filler_linker",
        "glob": "/[SENSOR]/*/*/*"
      }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "20M",
    "cpu": 0.05
  }
}

```

Once saved, you'll need to update the fields in the file:
1. `[SHORT-NAME]`: At the top of the file, in the name field, you need to replace `[SHORT-NAME]` with your product's short name
1. `[CONTEXT]`: This is the context (similar to measurement location) for the data product. See [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Pipeline-naming,-contexts,-and-terms) for information on how to discover what context to use. _If you find your context is empty, you may not need to run this module. Check with Cove._
1. `[SENSOR]`: As always, you'll need to update the inputs with your source type. 

Once updated, save your changes and stand up the pipeline as usual:

```
pachctl create pipeline -f /Path/To/NEON-IS-data-processing/pipe/[SHORT-NAME]/[SHORT-NAME]_context_filter.json
```

### Related location grouper pipeline specs
In most cases, the `related_location_group` module is actually a set of 2 or more modules. The exact number will depend on how many source types you are bringing together. There is a pre-grouper for each source type that sets up the output path for that source type. These are named `[SHORT-NAME]_[SENSOR]_location_group_path`. The pipeline specs look like this:

```

  "pipeline": {
    "name": "[SHORT-NAME]_[SENSOR]_group_path"
  },
  "transform": {
    "image_pull_secrets": [ "battelleecology-quay-read-all-pull-secret" ],
    "image": "quay.io/battelleecology/location_group_path:10",
    "cmd": [ "/bin/bash" ],
    "stdin": [ "#!/bin/bash", "python3 -m location_group_path.location_group_path_main" ],
    "env": {
      "GROUP": "[CONTEXT]-",
      "LOG_LEVEL": "INFO",
      "OUT_PATH": "/pfs/out",
      "SOURCE_TYPE_INDEX": "3",
      "YEAR_INDEX": "4",
      "MONTH_INDEX": "5",
      "DAY_INDEX": "6",
      "LOCATION_INDEX": "7",
      "DATA_TYPE_INDEX": "8"
    }
  },
  "input": {
    "pfs": {
      "name": "SOURCE_PATH",
      "repo": "[SENSOR]_date_gap_filler_linker",
      "glob": "/[SENSOR]/*/*/*"
    }
  },
  "enable_stats": false,
  "standby": true 
}
```

Once created, you'll need to update the fields in the file:
1. `[SHORT-NAME]`: At the top of the file, in the name field, you need to replace `[SHORT-NAME]` with your product's short name
1. `[CONTEXT]`: This is the context for the data product. The context groups will all have the same context, with a unique identifier for each group added to the end. See [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Pipeline-naming,-contexts,-and-terms) for information on how to discover what context to use. _If you find your context is empty, you may not need to run this module. Check with Cove._
1. `[SENSOR]`: As always, you'll need to update the inputs with your source type.  

Note that the input repo of the `[SHORT-NAME]_[SENSOR]_group_path` module may not be the output of the `date_gap_filler_linker`, but this is a logical point in the pipeline for each source type to join it together with other source types for further processing into a data product. At this point in the pipeline, any calibrations have been applied, the location is known, and any missing sensor data for the location has been filled in with an empty file. 

The output of this pre-grouper module will be re-organized so that the repository path structure is:
/YYYY/MM/DD/CONTEXT-GROUP-ID/SOURCE-TYPE/CFGLOC/

If you are bringing together sensors from a single source type, you're done! If you are bringing together multiple source types, you need to run the second stage of the related location grouper, so read on. 

Once you have the pre-grouper set up for each source type, you'll use the related location grouper to bring all these source types together. The module to do this is called `[SHORT-NAME]_related_location_group`. The pipeline spec look like this:

```
{
  "pipeline": {
    "name": "[SHORT-NAME]_related_location_group"
  },
  "transform": {
    "image_pull_secrets": [
      "battelleecology-quay-read-all-pull-secret"
    ],
    "image": "quay.io/battelleecology/related_location_group:11",
    "cmd": [
      "/bin/bash"
    ],
    "stdin": [
      "#!/bin/bash",
      "python3 -m related_location_group.related_location_group_main"
    ],
    "env": {
      "LOG_LEVEL": "DEBUG",
      "OUT_PATH": "/pfs/out",
      "SOURCE_TYPE_INDEX": "3",
      "YEAR_INDEX": "4",
      "MONTH_INDEX": "5",
      "DAY_INDEX": "6",
      "GROUP_INDEX": "7",
      "LOCATION_INDEX": "8",
      "DATA_TYPE_INDEX": "9"
    }
  },
  "input": {
    "union": [
      {
        "pfs": {
          "name": "DATA_PATH",
          "repo": "[SHORT-NAME]_[SENSOR1]_group_path",
          "glob": "/[SENSOR1]/*/*/*",
          "empty_files": true
        }
      },
      {
        "pfs": {
          "name": "DATA_PATH",
          "repo": "[SHORT-NAME]_[SENSOR2]_group_path",
          "glob": "/[SENSOR2]/*/*/*",
          "empty_files": true
        }
      },
      {
        "pfs": {
          "name": "DATA_PATH",
          "repo": "[SHORT-NAME]_[SENSOR3]_group_path",
          "glob": "/[SENSOR3]/*/*/*",
          "empty_files": true
        }
      }
    ]
  },
  "enable_stats": false,
  "standby": true
}
```

Once created, you'll need to update the fields in the file similarly to the `[SHORT-NAME]_[SENSOR]_location_group_path` modules. Note that the number of input repos will equal the number of source types you are bringing together, so adjust the `input` section of the pipeline spec accordingly.

