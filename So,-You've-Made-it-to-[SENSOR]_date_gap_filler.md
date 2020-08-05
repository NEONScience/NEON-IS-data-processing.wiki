
The `[SENSOR]_date_gap_filter` pipeline is fed by three repos:

```
location_active_dates ------------+
                                  |
                                  V
[SENSOR]_merge_data_by_location -----> [SENSOR]_date_gap_filter
                                  ^
                                  |
empty_files ----------------------+
```
Note that `[SENSOR]_merge_data_by_location` should be stood up before we get to the `[SENSOR]_date_gap_filter`, but you'll _also_ need to set up the `location_active_dates` and `empty_files` repos.

For pachd1 work **do not** try to standup the pipelines that would create those repos. Instead, we're going to copy files over from pachd2 to pachd1. 

## Copying location_active_dates files 
_There are a ton of files in the `location_active_dates` repo on pachd2_. We do not want to copy all of these over. 

We need to figure out what active location files we want to pull into pachd1 from pachd2. In pachd1, list the files in your [SENSOR]_merge_data_by_location repo:

```
# List the CFGLOCs for 2019-01-01
pachctl list file [SENSOR]_merge_data_by_location@master:/[SENSOR]/2019/01/01
```
A list of files, named as configured location IDs, will be shown (if your pipeline has been running correctly). Here, the CFGLOCs for the li191r are shown. **Your sensor will have different CFGLOCs, do not use these IDs**.
```
NAME                            TYPE SIZE     
/li191r/2019/01/01/CFGLOC100218 dir  2.291MiB 
/li191r/2019/01/01/CFGLOC100219 dir  2.313MiB 
/li191r/2019/01/01/CFGLOC100222 dir  2.332MiB 
/li191r/2019/01/01/CFGLOC100445 dir  575.8KiB 
/li191r/2019/01/01/CFGLOC100446 dir  632.9KiB 
/li191r/2019/01/01/CFGLOC100449 dir  552.6KiB 
/li191r/2019/01/01/CFGLOC100614 dir  2.39MiB  
/li191r/2019/01/01/CFGLOC100615 dir  2.357MiB 
/li191r/2019/01/01/CFGLOC100618 dir  2.38MiB  
/li191r/2019/01/01/CFGLOC113530 dir  1.63MiB  
/li191r/2019/01/01/CFGLOC113554 dir  1.941MiB 
/li191r/2019/01/01/CFGLOC113584 dir  1.537MiB 
```

These are the files we want to copy. Frankly, doing this via the terminal is a pain. Moving specific files can be scripted in R (see below).

First, you want to get the functions listed [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Useful-R-functions-to-work-in-Pachyderm) into your R environment.

Next, use the script below, modified to your sensor. The script is for the li191r; simply find/replacing on 'li191r' may be enough to get your script running.

```
#### Example script, for moving specific CFGLOC files for the li191r in the location_active_dates step of pipeline dev
# Author: Robert Lee, 2020-08-05
# I love pipes. Lets use them.
library(magrittr)

# Go to pachd1
setActiveContext("pachd1")

# Extract the CFGLOCs found in the li191r_merge_data_by_location repo, for 2019-01
neededCFGs=listPachFiles(repo = "li191r_merge_data_by_location", subDir = "/li191r/2019/01/**") %>%
  stringr::str_extract(pattern = "CFGLOC[0-9]{6}") %>%
  unlist() %>%
  unique()

# Switch to pachd2
setActiveContext("pachd2")

# List the files in location_active_dates for my sensor, 2019-01, THEN subset to only files that match neededCFGLOCs
neededFiles=listPachFiles(repo = "location_active_dates", subDir = "/li191r/2019/01/**") %>%
  .[grepl(pattern = paste0(neededCFGs, collapse = "|"), x=.)] #This bit subsets

# copy those files over to /scratch/pfs/location_active_dates/ on the som
getPachFiles(repo = "location_active_dates", pachFiles = neededFiles, somDirectory = "/scratch/pfs/location_active_dates/")

# Switch back to pachd1
setActiveContext("pachd1")

#system('pachctl create repo location_active_dates')

# put the SOM server files in the repo
putPachFiles(repo = "location_active_dates", somDirectory = "/scratch/pfs/location_active_dates/")

# OPTIONAL - Check out if it went OK
listPachFiles(repo = "location_active_dates", subDir = "/**")

```

### empty_files
empty_files are templates for the pipeline to use when there is no data. They are _empty files_ (who knew?) with the columns you need in your output data. The pipeline will use the file to generate a table of all NAs that is in the correct format for future pipeline components to use. 

Within the empty files repo, the structure is very simple (Hierarchical view):
```
/empty_files
  |
  +- /[SENSOR]
      |
      +- /data/
      |   |
      |   +[SENSOR]_location_year-month-day.parquet
      |
      +- /flags/
      |   |
      |   +[SENSOR]_location_year-month-day.parquet
      | 
      +- /uncertainty_data/
      |   |
      |   +[SENSOR]_location_year-month-day.parquet
      |
      +- /uncertainty_coef/
          |
          +[SENSOR]_location_year-month-day.parquet

```

There should be a file for the data, flags, uncertainty data (if applicable), and uncertainty coef (if applicable), each containing one template `.parquet` file. Note the file names--the year/month/day in the filename are populated with real dates as needed in the output of the pipeline.

To see what files you need in your empty_files/[SENSOR]/ directory, do:
```
pachctl list files [SENSOR]_merge_data_by_location@master:/[SENSOR]/2019/01/01/*
```

Which will display the subdirectories needed in your empty_files/SENSOR/ directory. 

Go ahead and make a file for your sensor on the som: `mkdir /scratch/pfs/empty_files/[SENSOR]`


`dataEmpty = NEONprocIS.base::def.read.parq(/scratch/pfs/empty_files/)`

