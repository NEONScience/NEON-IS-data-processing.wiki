# Workflow for product creation
*A note before beginning: The best approach to standing up a new product is to use the DAG and pipeline specifications for a similar source type and product as templates. Many products closely follow the [Model DAG](https://battelleecology.atlassian.net/wiki/spaces/ci/pages/9800222/Model+Pipeline). Be sure to adjust the inputs/parameters for the modules according to specifics of your DAG and the details in the ATBD. See Wiki article on [Pipeline naming and terms](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-naming-and-terms) for details on pipeline naming and file schemas needed in many modules. The pages in Section 2 of this Wiki give specifics on some of the more complex modules. Finally, refer to the code itself (found in the pack/, flow/ and modules/ directories of this git repo) for documentation on module inputs and outputs.*

1. Review the ATBD for the product and draft the [DAG](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-&-repo-structure,-pipeline-naming,-terms) (processing workflow). 
1. [Generate L0 test data in Pachyderm](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.1-Generate-L0-data-in-Pachyderm)
1. [Determine and create location properties (groups, data rate, active periods,context)](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.4-Populating-properties-of-named-locations-in-Pachyderm)
1. Create the pipeline specifications for the source type and stand them up through the regularization step (often combined with the date gap filler). 
1. Create [Groups](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.3-Groups-and-Context) that bring together the sensors needed for each instance of data product. 
1. [Populate thresholds](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.5-Populating-Thresholds) for your product. 
1. Stand up the data-product-specific portion of your pipeline, all the way through to L1 data. Again, reference the ATBD and your DAG for the modules to deploy as well as inputs/parameters to specify in the associated pipeline specs (for which documentation is found in the code). Use the pipeline specs of another data product as template and adjust inputs and processing parameters as appropriate.
1. [Compare the L1 output from Pachyderm to Airflow transitions](https://github.com/NEONScience/NEON-IS-data-processing/wiki/4.1-Validating-L1-output)
1. Follow the [Release and deployment process](https://github.com/NEONScience/NEON-IS-data-processing/wiki/4.0-Release-and-deployment-process) in order to publish to the NEON Data Portal

# Useful Links (some are internal-only)

- [Product DAGs](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas)
- [Engineering/avro-schemas](https://github.com/battelleecology/neon-avro-schemas/) Git repo
> Holds avro schemas for L0 data 
- [NEON-IS-avro-schemas git repo](https://github.com/NEONScience/NEON-IS-avro-schemas) 
> Holds avro schemas for L0' and higher data files as well as empty file templates for use in the pipelines
- [SOM Data Product Manager](http://prod-as-web-1.ci.neoninternal.org:8080/web/somportal/data-product-manager)
> If the link does not deliver you to the Data Product Manager, you'll need access. Put in a serviceNow ticket requesting access.
- [Terms Database](https://den-prodshiny-1.ci.neoninternal.org/workbook-checker-app/)
- [Pachyderm `pachctl` Reference](https://docs.pachyderm.com/latest/reference/pachctl/pachctl/)
