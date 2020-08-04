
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
Note that `[SENSOR]_merge_data_by_location` should be stood up before we get to the `[SENSOR]_date_gap_filter`, but you _may_ need to set up the `location_active_dates` pipeline component. That pipeline is fed by the `location_loader` pipeline, so do:
```
pachctl create pipeline -f ~/GitHub/NEON-IS-data-processing/pipe/location_loader/location_loader.json
pachctl create pipeline -f ~/GitHub/NEON-IS-data-processing/pipe/location_loader/location_active_dates.json
```

`location loader` is fed by a cron process, so nothing may happen until that cron tab runs?


