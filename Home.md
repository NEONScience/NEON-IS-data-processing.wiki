Welcome to the NEON-IS-data-processing wiki!

# How to use this wiki

This wiki covers the concepts and implementation instructions for creating NEON instrumented systems data product in the new IS data processing pipeline in Pachyderm. Throughout the wiki, `[SENSOR]` and `[SOURCE_TYPE]` are synonymous and are used as a placeholder for a sensor name in the bash/Python/R code. (Note, we use `SOURCE_TYPE` because data can be sent from non-sensors, like heaters, so `SOURCE_TYPE` is more generic. Before running a command or script replace `[SENSOR]` or `[SOURCE_TYPE]` with the name of your sensor/source type. 


The numbers at the beginning of each Wiki section are organized as follows:
* 0 - Github repository organization & best practices
* 1 - General concepts for processing pipelines
* 2 - Details and how-to info for particular modules or series of modules in the pipeline
* 3 - Module development
* 4 - Validating L1 output
* 9 - Technical tips

# Terminology
* **source type**: The type of device or sensor from which the data derives, typically matching the schema of the data it collects. The name of each source type is controlled by the Engineering team, and is typically a short version of the sensor model.
* **schema**: A document describing the format of a data file, including column names, units, and other metadata about the data. These are in avro format.
* **source ID**: The unique identifier for a specific sensor or source type. This is typically the asset UID in NEON's asset management system (Maximo). The source ID is attached to the raw L0 data sent from the field site.
* **named location**: The virtual location in NEON's database that corresponds to a physical location at a field site. The named location hierarchy is an abstracted representation of a NEON field site. When a sensors are installed physically in the field, they must also be installed virtually at a named location in order to send, receive, and process the data. Many properties are attached to each named location that aid data processing, such as the sensor's geolocation and orientation, expected data rate and date range of operation. You can view and edit properties of named locations in the Named Location Manager on NEON's internal SOM portal. 
* **module**: A processing step in Pachyderm. A module is essentially a docker image with the code required to perform an action on the data, such as applying calibration coefficients to transform the data from L0 (raw units) to L0' (calibrated, engineering units) and produce associated uncertainty data and quality flags. 
* **DAG**: Directed acyclic graph. This is the diagram that shows how modules are connected together to process data for a data product. 
* **pipeline specification**: The set of instructions for deploying a module in Pachyderm, including the inputs, outputs, and processing parameters for the module.
* **pipeline**: In Pachyderm terminology, a pipeline is a single deployed module. We tend to use this term interchangeably to mean a single deployed module as well as the full product DAG. 
* **repo**: Short for repository. In Pachyderm a repo is a standalone directory structure with files in it. Think of this as a mini hard drive. Repos are typically the inputs and outputs of a pipeline. A pipeline does not have to have an input repo, but every pipeline has an output repo with the same name as the pipeline. 
* **term**: The name of a column or variable in a data file. The terms database is currently the source of truth for all terms used in L1 data product outputs, but interim terms are uncontrolled. 




# Workflow for product creation
1. Review the ATBD for the product and create the [DAG](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-&-repo-structure,-pipeline-naming,-terms) (processing workflow). 
1. [Generate L0 test data in Pachyderm](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.1-Generate-L0-data-in-Pachyderm)
1. Populate the calibration repo(s) for your source type (s) - make a story in the [CI Jira](https://battelleecology.atlassian.net/secure/RapidBoard.jspa?rapidView=26) under the epic for the data product to create the cloud function in GCP that loads data from the CVAL bucket (source of truth for calibrations) into a repository for the source type in Pachyderm. Cove can help you make the story in Jira. 
1. [Determine and create location properties (groups, contexts, data rate, active periods)](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.3-Populating-properties-of-named-locations-in-Pachyderm)
1. Create the pipeline specifications for the source type and stand them up through the regularization step (often combined with the date gap filler) (see [model DAG](https://www.dropbox.com/s/mug9bkycl5oh72s/Model%20Pipeline.png?dl=0)). The best approach to accomplishing this is to use the pipeline specs from a similar source type as a template. Be sure to adjust the inputs/parameters for the module according to specifics of your DAG and the details in the ATBD. See Wiki article on [Pipeline naming and terms](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-naming-and-terms) for details on pipeline naming and file schemas you will likely need to create during this step and beyond. For modules created by science (green coloring in the model DAG), there is extensive documentation in the header of the code for each module. The pipeline spec for the module indicates the name of the script that the module runs, which can be found in the /flow folder of this Git repo. There are also several pages in this Wiki that provide additional details for some of the more complex modules.
1. [Populate thresholds](https://github.com/NEONScience/NEON-IS-data-processing/wiki/2.6-Thresholds) for your product. 
1. Stand up the data-product-specific portion of your pipeline, all the way through to L1 data. Again, reference the ATBD and your DAG for the modules to deploy as well as inputs/parameters to specify in the associated pipeline specs (for which documentation is found in the code). Use the pipeline specs of another data product as template and adjust inputs and processing parameters as appropriate.
1. [Compare the L1 output from Pachyderm to portal data.](https://github.com/NEONScience/NEON-IS-data-processing/wiki/4.0-Validating-L1-output)

# Useful Links

- [Product DAGs](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas)
- [NEON-IS-avro-schemas git repo]() > holds avro schemas for L0' and higher data files as well as empty file templates for use in the pipelines
- [SOM Data Product Manager](http://prod-as-web-1.ci.neoninternal.org:8080/web/somportal/data-product-manager)
> If the link does not deliver you to the Data Product Manager, you'll need access. Put in a serviceNow ticket requesting access.
- [Terms Database](https://den-prodshiny-1.ci.neoninternal.org/workbook-checker-app/)
- [Pachyderm `pachctl` Reference](https://docs.pachyderm.com/latest/reference/pachctl/pachctl/)
