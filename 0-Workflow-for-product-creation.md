# Workflow for product creation
1. Review the ATBD for the product and create the [DAG](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-&-repo-structure,-pipeline-naming,-terms) (processing workflow). 
1. [Generate L0 test data in Pachyderm](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.1-Generate-L0-data-in-Pachyderm)
1. Populate the calibration repo(s) for your source type (s) - make a story in the [CI Jira](https://battelleecology.atlassian.net/secure/RapidBoard.jspa?rapidView=26) under the epic for the data product to create the cloud function in GCP that loads data from the CVAL bucket (source of truth for calibrations) into a repository for the source type in Pachyderm. Cove can help you make the story in Jira. 
1. [Determine and create location properties (groups, contexts, data rate, active periods)](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.3-Populating-properties-of-named-locations-in-Pachyderm)
1. Create the pipeline specifications for the source type and stand them up through the regularization step (often combined with the date gap filler) (see [model DAG](https://www.dropbox.com/s/mug9bkycl5oh72s/Model%20Pipeline.png?dl=0)). The best approach to accomplishing this is to use the pipeline specs from a similar source type as a template. Be sure to adjust the inputs/parameters for the module according to specifics of your DAG and the details in the ATBD. See Wiki article on [Pipeline naming and terms](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-naming-and-terms) for details on pipeline naming and file schemas you will likely need to create during this step and beyond. For modules created by science (green coloring in the model DAG), there is extensive documentation in the header of the code for each module. The pipeline spec for the module indicates the name of the script that the module runs, which can be found in the /flow folder of this Git repo. There are also several pages in this Wiki that provide additional details for some of the more complex modules.
1. [Populate thresholds](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.4-Populating-Thresholds) for your product. 
1. Stand up the data-product-specific portion of your pipeline, all the way through to L1 data. Again, reference the ATBD and your DAG for the modules to deploy as well as inputs/parameters to specify in the associated pipeline specs (for which documentation is found in the code). Use the pipeline specs of another data product as template and adjust inputs and processing parameters as appropriate.
1. [Compare the L1 output from Pachyderm to portal data.](https://github.com/NEONScience/NEON-IS-data-processing/wiki/4.0-Validating-L1-output)

# Useful Links

- [Product DAGs](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas)
- [Engineering/avro-schemas](https://github.battelleecology.org/Engineering/avro-schemas/tree/develop/schemas) Git repo
> Holds avro schemas for L0 data 
- [NEON-IS-avro-schemas git repo](https://github.com/NEONScience/NEON-IS-avro-schemas) 
> Holds avro schemas for L0' and higher data files as well as empty file templates for use in the pipelines
- [SOM Data Product Manager](http://prod-as-web-1.ci.neoninternal.org:8080/web/somportal/data-product-manager)
> If the link does not deliver you to the Data Product Manager, you'll need access. Put in a serviceNow ticket requesting access.
- [Terms Database](https://den-prodshiny-1.ci.neoninternal.org/workbook-checker-app/)
- [Pachyderm `pachctl` Reference](https://docs.pachyderm.com/latest/reference/pachctl/pachctl/)
