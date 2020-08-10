# What are we doing

This step represents a switch in a pipeline's data from organizing the L0 data to generating the flagged, filtered, and aggregated L1 data. As part of this change, we will be moving away from using the sensor name (e.g. prt) to using a 'data product' name (e.g. tempSoil). We're also going to be using English descriptors for where these data are measured (e.g. 'soil' or 'tower').

Essentially, this lets us create multiple data products (e.g. soil temperature, single aspirated air temperature) from the same source type (e.g. PRT). 

## Prerequisites

`[SENSOR]_date_gap_filler_linker` feeds the `[SENSOR]_active_context` module, so make sure that is set up. `[SENSOR]_date_gap_filler_linker` comes after `[SENSOR]_date_gap_filler`, see [this page](https://github.com/NEONScience/NEON-IS-data-processing/wiki/So,-You've-Made-it-to-%5BSENSOR%5D_date_gap_filler) to see how to set that up.


```
{
  "pipeline": {
    "name": "[NAME]_context_filter"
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