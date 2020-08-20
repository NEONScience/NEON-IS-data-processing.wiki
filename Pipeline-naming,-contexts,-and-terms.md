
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

Contexts and context groups are properties of named locations, and can be found in the location JSON file for a sensor, as produced by the [SENSOR]_calibrated_location_group module and found in the associated output repository of the same name. Or, it can be found in the location JSON file for a particular named location, as produced by the `[SENSOR]_date_gap_filler_linker` module and found in the associated output repository of the same name. These files will list a context and context group (if applicable) for the associated named location, with an entry that looks something like:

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
1. Determine the contexts needed and indicate them in the [dp-context.csv](https://github.battelleecology.org/BattelleEcology/omnibus-tools/blob/master/pdr/dp-context.csv) file. 
2. Figure out how to map the contexts and/or context groups to existing locations. For example, the "soil" context will correspond to prts at HOR indices _001_ through _005_ and VER indices _501_ through _509_. While you're at it, figure out a similar mapping between L0 data rate and location indices for a source type. You'll eventually need that populated in the database too.
3. Send an email to Dawn in CI asking her to please populate the contexts and/or context groups you want and indicate how to map them to existing locations. Let her know you edited dp-context.csv. An example of how you might organize this request:
```
Hi Dawn,
 
Can you populate the troll-groundwater context and troll-surfacewater context group for the data products listed in the dp-context csv? 
I pushed an updated csv just now. Please let me know if you have any questions or would like to meet to discuss.
 
Context: troll-groundwater
* Source type: aquatroll200
* Locations: HOR 301 through 308
 
Context group: troll-surfacewater
* Source types: aquatroll200 and leveltroll200
* There will only be one sensor per context group, but it is either a aquatroll200 or a leveltroll500
* Locations: All HOR values other than 300’s 
 
Thanks,
Nora 

```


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

At various stages of pipeline construction, you'll want to specify the term in a module or your own code. In nearly all cases, terms found in data files are controlled by schemas. Schemas specify the column (term) naming for the data in a data file and also contain documentation and units for each term. 

L0 schemas are created by Engineering for each source type (a.k.a. sensor type, e.g. prt). They are located in the [Engineering/NEON-IS-avro-schemas](https://github.battelleecology.org/Engineering/avro-schemas/tree/develop/schemas) Git repo. 

**The L0 schema for the prt source type (prt.avsc)**:
```
{
    "type": "record",
    "name": "prt",
    "namespace": "org.neonscience.schema.device",
    "doc": "100 Ohm Platinum Resistance Thermometer",
    "__version": "1.0",
    "__neon_parts": [
        "CA00110002",
        "AB03950006",
        "AB03960000",
        "CF00610000",
        "CF00620000",
        "AB03950012",
        "AB03950075",
        "CD03220010",
        "CD03220000"
    ],
    "fields": [
        {
            "name": "source_id",
            "type": "string",
            "doc": "Source serial number or MAC address"
        },
        {
            "name": "site_id",
            "type": "string",
            "doc": "NEON site identifier"
        },
        {
            "name": "readout_time",
            "type": {
                "type": "long",
                "logicalType": "timestamp-millis"
            },
            "doc": "Timestamp of readout expressed in milliseconds since epoch",
            "__neon_units": "millisecond"
        },
        {
            "name": "resistance",
            "type": "float",
            "doc": "Measured resistance of the platinum resistance thermometer",
            "__neon_units": "ohm",
            "__neon_stream_id": "0"
        }
    ]
}
```

In the calibration module, L0 terms that undergo calibration will change to L0' terms. For example, `resistance` changes to `temp` in the prt pipeline. To change the terms from input to output, you will create a schema that specifies the new terms and send this as an input into the module (note that some terms may not change). L0' and higher schemas are created by Science and housed in the [NEONScience/NEON-IS-avro-schemas](https://github.com/NEONScience/NEON-IS-avro-schemas) Git repo.  

**The L0' schema for the prt source type (prt_calibrated.avsc)**:
```
{
  "type": "record",
  "name": "prt_calibrated",
  "namespace": "org.neonscience.schema.dp0p",
  "doc": "Calibrated Platinum Resistance Thermometer.",
  "fields": [
    {
      "name": "source_id",
      "type": "string",
      "doc": "Source serial number or mac address"
    },
    {
      "name": "site_id",
      "type": [
          "null",
          {
            "type": "fixed",
            "size": 4,
            "name": "utf8"
          }
      ],
      "doc": "NEON site identifier"
    },
    {
      "name": "readout_time",
      "type": {
        "type": "long",
        "logicalType": "timestamp-millis"
      },
      "doc": "Timestamp of readout expressed in milliseconds since epoch",
      "__neon_units": "millisecond"
    },
    {
      "name": "temp",
      "type": [
        "null",
        "float"
        ],
      "default": null,
      "doc": "The temperature measured by the PRT as determined by applying the calibration polynomial coefficients to the measured resistance.",
      "__neon_units": "celcius"
    }
    ]
}
```

Christine Laney's [Workbook Checker App](http://den-raven-1.ci.neoninternal.org/workbook-checker-app/) or the pub workbook is an excellent tool to look up the terms used in your data product. One thing to keep in mind when using that tool is what kind of data your module is working on. For example, prior to aggregation of data up to 1, 2, 5 or 30 minute data, your terms will not have 'Mean' in them (e.g. `linePAR`), while after the aggregation step the terms will have 'Mean" appended to them (e.g. `linePARMean`). 

Another important thing to keep in mind is that the L0 terms (and L0' terms) used in your data product will likely change in the new processing system! This is because data products that use data from the same source type will have a common portion of the pipeline that applies calibration, so all products that use that source type must use the same L0 term name. This is not the case in the existing processing system. For example, the soil temperature and single-aspirated air temperature data products both use prt data. The existing L0 term for soil temperature is the terms database is `soilPRTResistance`, whereas the existing L0 term for single-aspirated air temperature is `PRTResistance`. In the new system, the L0 term for prts across all product pipelines is `resistance`, and the L0' term for prts across all product pipelines is `temp`. 

If you're unsure what term to invoke in your module, it's usually helpful to look at the upstream repo to see if there are terms listed in those files. For example, the [[SHORT-NAME]_threshold_filter](﻿﻿﻿﻿https://github.com/NEONScience/NEON-IS-data-processing/wiki/Thresholds) module pulls data in from the /threshold/ repo, which contains a file called 'thresholds.json'. You can pull that file into the SOM from pachd1/pachd2, open it up, and look for a term related to your data product.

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

**IMPORTANT**: In the QA/QC module, the term(s) listed in the thresholds.json must match the terms in the data file. _These may not automatically match!_  The existing processing system uses L0 terms for assignment of thresholds. In the new processing system, the L0' terms are used. You will need to work with CI to change the terms assigned to thresholds on INT to the new L0' terms for the source type. For example, the thresholds for soil temperature and single-aspirated air temperature in the current processing system are associated with the L0 terms `soilPRTResistance` and `PRTResistance`, respectively. In the new system, we changed the threshold terms on INT for both products to `temp`, which is the new L0' term for prt sensors. But then how do we differentiate between thresholds for soil temperature vs. air temperature? Context! The 'soil' context is used in the threshold filter for soil temperature, and the 'single-aspirated' context is used in the threshold filter for single-aspirated air temperature.  