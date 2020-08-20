
## Pipelines

Pipelines are named with either the _source type_ (usually a short version of the sensor model) or the data product's short name, as camelCase. 

The rule of thumb is that pipeline modules **_before_** the `context_filter` or `related_location_grouper` stage use the source name (e.g. `prt_`), while modules **_after_** this step use the data product short name (e.g. `tempSoil_`).

**Finding the source name to use:** The source name is an Engineering-defined term. The [avro-schemas](https://github.battelleecology.org/Engineering/avro-schemas/tree/develop/schemas) repo uses source names in the file names, and inside the schema files themselves. The schema files also list the full name of the sensor, so if you're unsure about which source name to use verify the sensor name is what you need.

**Finding the data product short name:** The data product short name is a controlled term, and viewable thru the [SOM Data Product Manager](http://prod-as-web-1.ci.neoninternal.org:8080/web/somportal/data-product-manager). Use the search feature to find the L1 version of your product. Under your product listing, there will be a filed called 'short name'. Use this value in your pipeline name, modified away from dash-case to camelCase (e.g. `temp-air-single` should become `tempAirSingle` in your pipeline).

> If the link above does not deliver you to the Data Product Manager, you'll need access. Put in a serviceNow ticket requesting access.

## Contexts and Context Groups

Context is a free-from string, describing where the measurement was taken ('tower', 'soil') or the assembly ('single-aspirated').  Context is needed to differentiate sensors of the same source type (e.g. prt) that feed into different data products. For example, the context 'soil' identifies prts that are part of the soil temperature data product. The context 'surfacewater' identifies prts that feed into the surface water temperature product. 


If your sensor type (source type) only feeds into one data product, and that data product is generated from the measurements of a single sensor, you probably don't need context at all will probably not run the context filter module in your pipeline. _Check with Cove to be sure_. 

A context group is similar to context, but includes a unique number at the end that is used to identify a set of sensors (same or different source types) that belong to a specific instance of a data product. For example, aspirated-single-123 is the context group that identifies the prt, dualfan, windobserverii, and heater that are used to process the single aspirated air temperature product at e.g. tower level 2 at NIWO. 

Contexts and context groups are properties of named locations, and can be found in the location JSON file for a sensor, as produced by the [SENSOR]_calibrated_location_group module and found in the associated output repository of the same name. Or, it can be found in the location JSON file for a particular named location, as produced by the [SENSOR]_date_gap_filler_linker module and found in the associated output repository of the same name. These files will list a context and context group (if applicable) for the associated named location, with an entry that looks something like:

```
   ...
   "site": "SCBI",
   "context":[
              "aspirated-single-114",
              "aspirated-single"
                ],
   "active_periods": [
     {
       ...
``` 

Context information must be populated in the database before it can be used in data product pipelines. Steps to creating contexts are:
1. Determine the contexts needed and indicate them in the dp-context.csv file [here](https://github.battelleecology.org/BattelleEcology/omnibus-tools/blob/master/pdr/dp-context.csv). 
2. Figure out how to map the contexts and/or context groups to existing locations. For example, the "soil" context will correspond to prts at HOR indices _001_ through _005_ and VER indices _501_ through _509_. 
3. Send an email to Dawn in CI asking her to please populate the contexts and/or context groups you want and indicate how to map them to existing locations. Let her know you edited dp-context.csv.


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
