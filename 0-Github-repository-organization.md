## Github repo organization

* / (root). Reserved for the repository readme, license, and .gitignore. Please do not place any other individual files in the root directory.

* /flow. Contains the contents for each science processing module. These are processing modules that perform science operations such as calibration, data regularization, quality control, statistics, etc. One folder per module. Each folder contains:
    * The workflow script and or wrapper function(s) specifically for the module (common functions are included in packages within the /pack folder). Place as much of the module code as possible within a wrapper function so that unit tests can be written for it.
    * Unit tests for the module.
    * Dockerfile for the module, used to build a Docker image with the code and all its dependencies in it.
    * Dependency documentation. For R modules, this is a renv lockfile (renv.lock) which lists all the packages and their versions required for the code. The Dockerfile reads the lockfile and automatically installs the packages in the Docker image.

* /modules. Contains the contents for each cyber-infrastucture processing module. These are processing modules that perform database and repository structuring operations operations common to all pipelines, such as data and metadata loading, repo grouping and filtering, etc. The folder structure is very similar to /flow (and perhaps will be combined with /flow in the future).

* /pack. Contains packages that provide common functionality across modules. One folder per package. Each folder contains:
    * Functions in the package.     
    * Package metadata, including version, license information, and any other documentation specific to the package (e.g. NAMESPACE & DESCRIPTION files for R packages, internal data, manual pages for functions, dependency documentation etc.)
    * Unit tests for the package functions.
    * Dockerfile for the package, used to build a Docker image with the package and all its dependencies installed.

* /pipe. Contains specifications for deploying data product pipelines (i.e. the sequence of processing modules that creates each data product) in Pachyderm. One folder per continuous DAG section, named for either the source type or data product (see Wiki section on [1.0 Pipeline & repo structure, pipeline naming, terms](https://github.com/NEONScience/NEON-IS-data-processing/wiki/1.0-Pipeline-&-repo-structure,-pipeline-naming,-terms). Each folder contains all the pipeline specifications that make up the DAG section.

* /utilities. Handy utilities to support data product creation in Pachyderm, such as standing up whole DAG sections, copying data to/from Pachyderm, etc. Loosely organized by functionality.





## Naming conventions

Scripts
Docker images
