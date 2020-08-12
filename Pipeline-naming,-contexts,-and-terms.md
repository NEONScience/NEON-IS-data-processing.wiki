## Contexts

This is a free-from string, describing where the measurement was taken ('tower', 'soil') or the assembly ('single-aspirated'). The location JSON files produced by the [SENSOR]_date_gap_filler_linker module (and stored in the [SENSOR]_date_gap_filler_linker repo) will list a context for the associated CFGLOC, with an entry that looks like:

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

## Pipelines

Pipelines are named with either the _source name_ (usually a short version of the sensor name) or the data product's short name, as camelCase.

The rule of thumb is that pipeline modules **_before_** the `context_filter` or `related_location_grouper` stage use the source name (e.g. `prt_`), while modules **_after_** this step use the data product short name (e.g. `soilTemp_`).

**Finding the source name to use:** The source name is an Engineering-defined term. The [avro-schemas](https://github.battelleecology.org/Engineering/avro-schemas/tree/develop/schemas) repo uses source names in the file names, and inside the schema files themselves. The schema files also list the full name of the sensor, so if you're unsure about which source name to use verify the sensor name is what you need.

**Finding the data product short name:** The data product short name is a controlled term, and viewable thru the [SOM Data Product Manager](http://prod-as-web-1.ci.neoninternal.org:8080/web/somportal/data-product-manager). Use the search feature to find the L1 version of your product. Under your product listing, there will be a filed called 'short name'. Use this value in your pipeline name, modified away from dash-case to camelCase (e.g. `temp-air-single` should become `tempAirSingle` in your pipeline).

> If the link above does not deliver you to the Data Product Manager, you'll need access. Put in a serviceNow ticket requesting access.

##