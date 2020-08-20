# What are we doing

This step represents a switch in a pipeline's data from organizing the L0 data to generating the flagged, filtered, and aggregated L1 data. As part of this change, we will be moving away from using the sensor name (e.g. prt) to using a 'data product' name (e.g. tempSoil). We're also going to be using English descriptors for where these data are measured (e.g. 'soil' or 'tower').

Essentially, this lets us create multiple data products (e.g. soil temperature, single aspirated air temperature) from the same source type (e.g. PRT). ***If*** your sensor feeds only one data product, you may not need to stand up this pipeline. 

## Prerequisites

`[SENSOR]_date_gap_filler_linker` feeds the `[SHORT-NAME]_context_filter` module, so make sure that is set up. `[SENSOR]_date_gap_filler_linker` comes after `[SENSOR]_date_gap_filler`, see [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/So,-You've-Made-it-to-%5BSENSOR%5D_date_gap_filler) to see how to set that up.

## The pipeline spec
Beginning with this module, we'll switch away from the source type/sensor name in the pipeline modules, and move to referring to the data product being made. As with the source type, we need to use a controlled name for the data product going forward. See [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Pipeline-naming,-contexts,-and-terms) for information.

You'll need to make a new subdirectory in the NEON-IS-data-processing repo /pipe directory, named with the short name of your data product. In that directory, you'll need to save the below script as `[SHORT-NAME]_context_filter.json` (where `[SHORT-NAME]` should be replaced with the data product short name):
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