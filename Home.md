Welcome to the NEON-IS-data-processing wiki!

# How to use this wiki

This wiki covers the initial standup of an IS data processing pipeline in Pachyderm. Throughout the wiki, `[SENSOR]` is used as a placeholder for a sensor name in the bash/Python/R code, synonymous with 'source type' used throughout this Wiki. Before running a command or script replace `[SENSOR]` with the name of your sensor/source type. 


## Pipeline structure
This [diagram](https://www.dropbox.com/s/mug9bkycl5oh72s/Model%20Pipeline.png?dl=0) shows a model product pipeline (DAG), with descriptions of the components and workflow. 

Every product pipeline starts with the processing of a source type (e.g. prt) to perform things like calibration of the sensor, which occurs regardless of the data products that use the data from that source type. At some point the processing will become specific to a data product and the pipeline for a source type will split off into individual data products (e.g. soil temperature and single-aspirated air temperature). This example is shown in the diagram linked above. 

Pipelines are made of the following components, called in order:

1. `import_trigger`
1. `data_source_[SENSOR]_site`
1. `data_source_[SENSOR]_linkmerge`
1. `[SENSOR]_data_calibration_group_path` 
1. `[SENSOR]_data_calibration_group` (fed by `[SENSOR]_data_calibration_group_path` and `calibration`)
1. `[SENSOR]_data_calibration_linker` (fed by `[SENSOR]_data_calibration_group_path` and `[SENSOR]_data_calibration_group`)
1. `[SENSOR]_calibration_filter `
1. `[SENSOR]_calibration_conversion`
1. `[SENSOR]_calibrated_location_group_path`
1. `[SENSOR]_calibrated_location_group`
1. `[SENSOR]_location_filter`
1. `[SENSOR]_structure_repo_by_location`
1. `[SENSOR]_merge_data_by_location`
1. `[SENSOR]_date_gap_filler`
1. `[SENSOR]_date_gap_filler_linker`
1. `[SENSOR]_named_location_filter`
1. `[SENSOR]_context_filter` (if the same sensor makes multiple data products)
1. Repo filter modules   
  i. [SHORT-NAME]_calibrated_data  
  ii. [SHORT-NAME]_calibrated_flags  
  iii. [SHORT-NAME]_locations  
  iv. [SHORT-NAME]_uncertainty_coefficients  
  v. [SHORT-NAME]_uncertainty_data  




# Useful Links

- [DAGs](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas)
- [WebEx Meeting Recordings](https://neoninc.sharepoint.com/:f:/r/sites/isumbrellaipt/Shared%20Documents/IS_Pipeline_Pachyderm/Training_WebEx_Videos?csf=1&web=1&e=JAxbhA)
- [Pachyderm `pachctl` Reference](https://docs.pachyderm.com/latest/reference/pachctl/pachctl/)
