Welcome to the NEON-IS-data-processing wiki!

# How to use this wiki

This wiki covers the standup of an IS data processing pipeline in Pachyderm. Throughout the wiki, `[SENSOR]` and `[SOURCE_TYPE]` are synonymous and are used as a placeholder for a sensor name in the bash/Python/R code. Before running a command or script replace `[SENSOR]` or `[SOURCE_TYPE]` with the name of your sensor/source type. 


## Pipeline structure & processing workflow
This <a href="https://www.dropbox.com/s/mug9bkycl5oh72s/Model%20Pipeline.png?dl=0" target="_blank" rel="noopener noreferrer">diagram</a> shows a model product DAG (directed acyclic graph) that depicts a typical processing workflow for a product in Pachyderm, with descriptions of the components. The naming convention for individual repositories and processing modules (pipelines) is shown in red text below the descriptions. The DAGs for many products will look very similar to this, but the exact components and workflow may vary according to the details of the product.

## Workflow for product creation
1. Review the ATBD for the product and create the DAG (processing workflow). 
1. [Generate L0 test data in Pachyderm](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.1-Generate-L0-test-data-in-Pachyderm)
1. Populate the calibration repo for your source types (if applicable) - make request to CI (Rob)
1. [Determine and create location properties (contexts, context groups, data rate, active dates)](https://github.com/NEONScience/NEON-IS-data-processing/wiki/4.1-Populating-properties-of-named-locations-in-Pachyderm)
1. Populate the location_asset and location_active_dates repo for your source types - make request to CI (Rob). 
1. Create pipeline specs and stand them up through the context filter or related location grouper module (see [model DAG](https://www.dropbox.com/s/mug9bkycl5oh72s/Model%20Pipeline.png?dl=0)). It's best to use the specs for a product with a similar DAG as templates. Be sure to adjust the inputs/parameters for the module according to specifics of your DAG and the details in the ATBD. See Wiki article on [Pipeline naming and terms](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-naming-and-terms) for details on pipeline naming and file schemas you will likely need to create during this step and beyond. For modules created by science (green coloring in the model DAG), there is extensive documentation in the header of the code for each module. The pipeline spec for the module indicates the name of the script that the module runs, which can be found in the /flow folder of this Git repo. There are also several pages in this Wiki that provide additional details for some of the more complex modules.
1. [Populate thresholds](https://github.com/NEONScience/NEON-IS-data-processing/wiki/7.0-Thresholds) for your product. 
1. Stand up the data-product-specific portion of your pipeline, all the way through to L1 data. Again, reference the ATBD and your DAG for the modules to deploy as well as inputs/parameters to specify in the associated pipeline specs (for which documentation is found in the code). 
1. Compare the L1 output from Pachyderm to portal data. *More on this topic coming soon.*



## Useful Links

- [DAGs](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas)
- [WebEx Meeting Recordings](https://neoninc.sharepoint.com/:f:/r/sites/isumbrellaipt/Shared%20Documents/IS_Pipeline_Pachyderm/Training_WebEx_Videos?csf=1&web=1&e=JAxbhA)
- [Pachyderm `pachctl` Reference](https://docs.pachyderm.com/latest/reference/pachctl/pachctl/)
