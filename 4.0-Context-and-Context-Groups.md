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
 
Can you populate the par-surfacewater context and par-met context group for the data products listed in the dp-context csv? Please let me know if you have any questions or would like to meet to discuss.
 
Context: par-surfacewater
* Source type: pqs1
* L0 DP ID: DP0.20042.001
* Locations: Any HOR.VER for this DP0 ID
 
Context group: par-met
* Source type: pqs1
* L0 DP ID: DP0.00024.001
* Locations: Each HOR.VER gets a context group (incoming and outgoing sensors are at the same HOR.VER, but different named locations)
 
Thanks,
Josh 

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

