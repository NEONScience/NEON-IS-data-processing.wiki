# Notes taken as SCI gets up to speed on pachyderm. 
_Stuff may be wrong, if it is correct it!_

## STARTING A DATA PIPELINE IN PACHYDERM:
The first pipeline will usually be the data_calibration_group pipeline.  Below are the steps to ensure that all appropriate data files are copied to correct locations and how to set up your `[SENSOR]_data_calibration_group pipeline`.

### Make sure you’re on Pachd2 in the pachyderm config file:  
Option 1: Manually edit the config file:
1. In the terminal: `vi ~/.pachyderm/config.json`  
1. Type `i`  
1. Change the **active_context** field to **pachd2**   
1. Hit ESC  
1. Type `:wq`  

Option 2: Enter the following command in the terminal
1. `pachctl config set active-context pachd2`

### Get calibration raw data and applicable calibration data from pachd2 and move it over to SOM Server
This needs to be distinct to your applicable sensor-type, e.g., HMP155, PQS1, etc. here we use `pqs1` in the examples.  
1. **RAW DATA** (This may take a few minutes to pull all the data over!)  
    `pachctl get file -r data_source_[SENSOR]_linkmerge@master:/[SENSOR]/2019/ -o ~/pfs/data_source_[SENSOR]_linkmerge/`  
     > Example: `pachctl get file -r data_source_pqs1_linkmerge@master:/pqs1/2019/ -o ~/pfs/data_source_pqs1_linkmerge/`
1. **CALIBRATION DATA** (This may take a few minutes to pull all the data over!)  
    i. `pachctl get file -r calibration@master:/[SENSOR]/ -o ~/pfs/calibration/`  
     > Example: `pachctl get file -r calibration@master:/pqs1/ -o ~/pfs/calibration/`  

### Switch back to pachd1 in the pachyderm config file:
1. In the terminal: `vi ~/.pachyderm/config.json`
1. Type `i`
1. Change the **active_context** field to **pachd1** 
1. Hit ESC
1. Type `:wq` 

### Make the data_source_[SENSOR]_linkmerge repo: 
1. In the terminal: `pachctl create repo data_source_[SENSOR]_linkmerge`  
> Example: `pachctl create repo data_source_pqs1_linkmerge`  

### Move files from the SOM server to the pachyderm pachd1 environment
1. **RAW DATA** (Data are grouped by Sensor, year, month, day)  
    `pachctl put file -r data_source_[SENSOR] _linkmerge@master:/[SENSOR]/2019/ -f ~/pfs/data_source_[SENSOR]_linkmerge/`
    >Example: `pachctl put file -r data_source_pqs1_linkmerge@master:/pqs1/2019/ -f ~/pfs/data_source_pqs1_linkmerge/`
1. **CALIBRATION DATA** (remember, calibrations are grouped by sensor)  
    `pachctl put file -r calibration@master:/[SENSOR]/ -f ~/pfs/calibration/`
    >Example: `pachctl put file -r calibration@master:/pqs1/ -f ~/pfs/calibration/`

