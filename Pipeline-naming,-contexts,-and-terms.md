
## Pipelines

Pipelines are named with either the _source type_ (corresponds to the L0 sensor schema defined by engineering, usually a short version of the sensor model) or the data product's short name, as camelCase. The data product short name can be found in the data product manager.

The rule of thumb is that pipeline modules **_before_** the `context_filter` or `related_location_grouper` stage use the source name (e.g. `prt_`), while modules **_after_** this step use the data product short name (e.g. `soilTemp_`).

**Finding the source name to use:** The source name is an Engineering-defined term. The [avro-schemas](https://github.battelleecology.org/Engineering/avro-schemas/tree/develop/schemas) repo uses source names in the file names, and inside the schema files themselves. The schema files also list the full name of the sensor, so if you're unsure about which source name to use verify the sensor name is what you need.

**Finding the data product short name:** The data product short name is a controlled term, and viewable thru the [SOM Data Product Manager](http://prod-as-web-1.ci.neoninternal.org:8080/web/somportal/data-product-manager). Use the search feature to find the L1 version of your product. Under your product listing, there will be a filed called 'short name'. Use this value in your pipeline name, modified away from dash-case to camelCase (e.g. `temp-air-single` should become `tempAirSingle` in your pipeline).

> If the link above does not deliver you to the Data Product Manager, you'll need access. Put in a serviceNow ticket requesting access.

## Contexts

This is a free-from string, describing where the measurement was taken ('tower', 'soil') or the assembly ('single-aspirated').  Context information can 
be found either in the:
1. Context column in the Omnibus dp-context.csv file [here](https://github.battelleecology.org/BattelleEcology/omnibus-tools/blob/master/pdr/dp-context.csv), or 
2. Location JSON file(s) produced by the [SENSOR]_date_gap_filler_linker module (and stored in the [SENSOR]_date_gap_filler_linker repo).  This file will list a context for the associated CFGLOC, with an entry that looks like:

```
   ...
   "site": "SCBI",
   "context": "soil",
   "active_periods": [
     {
       ...
```

If your sensor only exists at one context, then there may not be a named context in the location JSON. _If this is the case, check with Cove_. You may not need to run `context_filter` portion of the pipeline. 

### _Optional: Use R to get your location files_
First: source the functions listed [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Useful-R-functions-to-work-in-Pachyderm). Once that's done, run the following to move some location files to the som (replacing [SENSOR] with your sensor):

```
library(magrittr)

# Go to pachd1
setActiveContext("pachd1")

# List files, the filter to location files
locationFiles=listPachFiles("[SENSOR]date_gap_filler_linker", subDir = "/[SENSOR]/**") %>% 
  .[grep(pattern = "location/CFGLOC[0-9]{6}.json", x = .)] %>%
  unique()

# move files to the som for your use. The files will end up in /scratch/pfs/[SENSOR]/ by default, but you can change this.
getPachFiles(repo = "[SENSOR]_date_gap_filler_linker", pachFiles = locationFiles, somDirectory = "/scratch/pfs/")


```

## Terms

At various stages of pipeline construction, you'll want to specify the term in a module or your own code. Christine Laney's [Workbook Checker App](http://den-raven-1.ci.neoninternal.org/workbook-checker-app/) is an excellent tool to look up the terms used in your data product. One thing to keep in mind when using that tool is what kind of data your module is working on. For example, prior to aggregation of data up to 1, 2, 5 or 30 minute data, your terms will not have 'Mean' in them (e.g. `linePAR`), while after the aggregation step the terms will have 'Mean" appended to them (e.g. `linePARMean`).

If you're unsure what term to invoke in your module, it's usually helpful to look at the upstream repo to see if there are terms listed in those files. For example, the [[SHORT-NAME]_threshold_filter](﻿﻿﻿﻿https://github.com/NEONScience/NEON-IS-data-processing/wiki/Thresholds) module pulls data in from the /threshold/ repo, which contains a file called 'thesholds.json'. You can pull that file into the SOM from pachd1/pachd2, open it up, and look for a term related to your data product.

**Move the file**:
```
#This will place thresholds.json in hour home directory
pachctl get file -r threshold@master:thresholds.json ~/
```

**Optional: download the file to your computer**:
Use WinSCP or the `Export` button under `More` in the RStudio file browser pane. 


**Open up the file and look for your term**:
```
# example snippet of the thresholds.json file
        {
            "threshold_name": "Range Threshold Hard Min",
            "term_name": "linePAR",                    <-- THE TERM!
            "location_name": "BARR",
            "context": [],
            "start_date": "2000-01-01T00:00:00Z",
            "end_date": null,
            "is_date_constrained": "N",
            "start_day_of_year": null,
            "end_day_of_year": null,
            "number_value": -10,
            "string_value": null
        }
```
