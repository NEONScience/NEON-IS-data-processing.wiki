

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

We need to figure out what specific active location files we want to pull into pachd1 from pachd2. In pachd1, list the files in your [SENSOR]_merge_data_by_location repo:

```
# List the CFGLOCs for 2019-01-01
pachctl list file [SENSOR]_merge_data_by_location@master:/[SENSOR]/2019/01/01
```
A list of directories, named as configured location IDs, will be shown (if your pipeline has been running correctly). Here, the CFGLOCs for the li191r are shown. **Your sensor will have different CFGLOCs, do not use these IDs**.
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

These are the files we want to copy. Below are the commands executed for ptb330a to copy: 
  
```
 # Switch to pachd2 by the command
pachctl config set active-context pachd2 
```
```
 # Verify location_active_dates/ptb330a.  If you do not see your schema, ptb330a in this example, contact CI dev
    pachctl list file location_active_dates@master:/
```
```
 # Copy from pachd2 to SOM
    pachctl get file -r  location_active_dates@master:/ptb330a/2020/ -o /scratch/pfs/location_active_dates/ptb330a/2020/
```
```
 # After copying the files to SOM, keep some in 2020/01/ and remove the rest with rm -rf command
   Switch back to pachd1 by the command
    pachctl config set active-context pachd1
```
```
 # Copy from SOM to pachd1
    pachctl put file -r location_active_dates@master:/ptb330a/2020/ -f /scratch/pfs/location_active_dates/ptb330a/2020/
```

Moving specific files can be scripted in R (see below).

First, you want to get the functions listed [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Useful-R-functions-to-work-in-Pachyderm) into your R environment.

Next, use the script below, modified to your sensor. The script is for the li191r; simply find/replacing on 'li191r' may be enough to get your script running.

```
#### Example script, for moving specific CFGLOC files for the li191r in the location_active_dates step of pipeline dev
# Author: Robert Lee, 2020-08-05
# I love pipes. Lets use them.
library(magrittr)

# (Edit GL) In the case that you don't have write access to the som directory, you'll need to save the .json files into your own user directory:
# somDirectory <- "/scratch/pfs/location_active_dates/"
somDirectory <- "/home/NEON/[USER_NAME_HERE]/pfs/location_active_dates/"
if(!dir.exists(somDirectory)){
  dir.create(somDirectory)
}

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
getPachFiles(repo = "location_active_dates", pachFiles = neededFiles, somDirectory = somDirectory)

# Switch back to pachd1
setActiveContext("pachd1")

# put the SOM server files in the repo
putPachFiles(repo = "location_active_dates", somDirectory = somDirectory)

# OPTIONAL - Check out if it went OK
listPachFiles(repo = "location_active_dates", subDir = "/**")

```

### empty_files
empty_files are templates for the pipeline to use when there is no data. They are _empty files_ (who knew?) with the columns you need in your output data. When data are missing, the pipeline will use the file to generate a table of all NAs that is in the correct format for future pipeline components to use. 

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
      |   +[SENSOR]_location_year-month-day_flagsCal.parquet
      | 
      +- /uncertainty_data/
      |   |
      |   +[SENSOR]_location_year-month-day_uncertaintyData.parquet
      |
      +- /uncertainty_coef/
          |
          +[SENSOR]_location_year-month-day_uncertaintyCoef.json

```

There should be a file for the data, flags, uncertainty data (if applicable), and uncertainty coef (if applicable), each containing one template `.parquet` or `.json` file. Note the file names--the year-month-day in the filename are populated with real dates as needed in the output of the pipeline.

To see what files you need in your empty_files/[SENSOR]/ directory, do:
```
pachctl list file [SENSOR]_merge_data_by_location@master:/[SENSOR]/2019/01/01/*
```

Which will display the subdirectories needed in your empty_files/SENSOR/ directory. 

Go ahead and make a file for your sensor on the som:
 `mkdir -p /scratch/pfs/empty_files/[SENSOR]` 
where the -p allows parent directories to be created.

Note - if you cannot write to `/scratch/pfs/`, try your user directory e.g.
 `mkdir -p /home/NEON/[USER_NAME]/pfs/empty_files/[SENSOR]/`

The 'easiest' way to make your files is to go and grab a data file from pachd1 for data, flags, calibration_coef, etc..., move it to the som, remove all data, write the empty files to the som, then move it to the empty_files repo, and repeat for all files. Obviously, this is no fun, so follow this script (again, you'll need to use the functions from [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Useful-R-functions-to-work-in-Pachyderm)):
```
#### Example script, for moving specific CFGLOC files for the li191r in the location_active_dates step of pipeline dev
# Author: Robert Lee, 2020-08-05
# I love pipes. Lets use them.
library(magrittr)

# pfsDir <- "/scratch/pfs"
pfsDir <- "/home/NEON/[INSERT USER NAME HERE]/pfs"#location_active_dates/"


# Go to pachd1
setActiveContext("pachd1")

# List all data files from the last pipeline step
latestPipelineFiles=listPachFiles(repo = "li191r_merge_data_by_location", subDir = "li191r/2019/01/01/*/*")

# Lets parse the directories in our pachd1 data, since we need on file per directory here
dirsNeeded= latestPipelineFiles %>%
  stringr::str_extract(pattern = "/CFGLOC[0-9]{6}/[a-z_]{1,}/") %>%
  gsub(pattern = "CFGLOC[0-9]{6}|/", replacement = "") %>%
  unique()

# make a list of data files, one per directoory type. 
# We'll copy them to the som and use these files to make our empty files, 
filesNeeded=c()
for(dir in dirsNeeded){
  files = latestPipelineFiles %>%
    stringr::str_extract(pattern = paste0("[aA-zZ_0-9-/]{1,}/", dir, "/[aA-zZ_0-9-]{1,}.[a-z]{1,}$")) %>%
    unlist() %>%
    na.omit() %>%
    as.character()
  
  if(length(files)>0){
    filesNeeded=c(filesNeeded, files[1])
  }
}

# copy our data files over to the som
getPachFiles(repo = "li191r_merge_data_by_location", pachFiles = filesNeeded, somDirectory = paste0(pfsDir,"/empty_files/"))


# Loop thru the files we pulled down to som
for(file in dir(paste0(pfsDir,"/empty_files/li191r/"), recursive=T, full.names=T)){
  
  # We need to make a new directory for our empty files, what is the name?
  newDir=file %>%
    stringr::str_extract(pattern = "/CFGLOC[0-9]{6}/[a-z_]{1,}/") %>%
    gsub(pattern = "CFGLOC[0-9]{6}|/", replacement = "")
  
  # some empty files need special stuff on the end. decide here
  if(newDir=="flags"){
    appendName="_flagsCal"
  }else if(newDir=="uncertainty_data"){
    appendName="_uncertaintyData"
  }else if(newDir=="uncertainty_coef"){
    appendName="_uncertaintyCoef"
  }else{
    appendName=""
  }
  
  # Where will our new empty file live? Build directory path
  emptyDir=paste0(pfsDir,"/empty_files/li191r/", newDir)
  
  # Make the directory, if needed
  if(!dir.exists(paths = emptyDir)){
    dir.create(paste0(pfsDir,"/empty_files/li191r/", newDir))
  }
  
  # handle file types differently. Parquet: read in the file, save only columns. JSON: save '{}' out, apparently.
  if(grepl(pattern = "parquet", x = file)){
    actualData = NEONprocIS.base::def.read.parq(file)
    emptyData=actualData[-c(1:nrow(actualData)),]
    
    NEONprocIS.base::def.wrte.parq(data = emptyData, NameFile = paste0(emptyDir, "/li191r_location_year-month-day", appendName, ".parquet"))
  }else if(grepl(pattern = "json", x = file)){
    writeLines(text="{}", con =  paste0(emptyDir, "/li191r_location_year-month-day", appendName, ".json"))
  }
}

# clean out our bad file structures, before moving
system(paste0("rm -R ",pfsDir,"/empty_files/li191r/2019/"))

# move our new files over. Currently this moves all of the stuff in
putPachFiles(repo="empty_files", pachDir = "li191r", somDirectory = paste0(pfsDir,"/empty_files/li191r"))

# OPTIONAL - Check out if it went OK
listPachFiles(repo = "empty_files", subDir = "/**")

```
**REMEMBER**, this script is for the li191r. Use your own sensor.

### Stand up the last pipeline piece.
Do it.