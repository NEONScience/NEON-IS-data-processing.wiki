Welcome to the NEON-IS-data-processing wiki!

# How to use this wiki

This wiki covers the standup of an IS data processing pipeline in Pachyderm. Throughout the wiki, `[SENSOR]` is used as a placeholder for a sensor name in the bash/Python/R code, synonymous with `source type` used throughout this Wiki. Before running a command or script replace `[SENSOR]` with the name of your sensor/source type. 


## Pipeline structure
This <a href="https://www.dropbox.com/s/mug9bkycl5oh72s/Model%20Pipeline.png?dl=0" target="_blank" rel="noopener noreferrer">diagram</a> shows a model product pipeline (DAG), with descriptions of the components and workflow, including naming convention for individual repositories and modules. 

## Pre-requisities
To streamline product creation, you should set a few things up at the start...


## Useful Links

- [DAGs](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas)
- [WebEx Meeting Recordings](https://neoninc.sharepoint.com/:f:/r/sites/isumbrellaipt/Shared%20Documents/IS_Pipeline_Pachyderm/Training_WebEx_Videos?csf=1&web=1&e=JAxbhA)
- [Pachyderm `pachctl` Reference](https://docs.pachyderm.com/latest/reference/pachctl/pachctl/)
