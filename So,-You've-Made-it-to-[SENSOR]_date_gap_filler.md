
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

