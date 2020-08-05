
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

## Copying files 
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

These are the files we want to copy. Make note of the CFGLOCs (save them in a text file for your future reference)

Start by making a directory for your sensor in the `/scratch/pfs/location_active_dates/` on the som server:
```
mkdir /scratch/pfs/location_active_dates/[SENSOR]
```

Next, move over to pachd2:  
1. `vim ~/.pachyderm/config.json`
1. `I` to enter insert mode, and make sure `pachd2` is the active context  
1. `esc` and `:wq` to write changes and close vim  





