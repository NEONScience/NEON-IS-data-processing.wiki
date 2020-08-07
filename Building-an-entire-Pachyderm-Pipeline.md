# **BUILDING AN ENTIRE PACHYDERM PIPELINE**

### **STEP 1: Get Applicable Data Files**

Before you can start building a pipeline you need data! Below are the steps to ensure that all appropriate data files are copied to correct locations.

**Using MobaXTerm**

1. Make sure you’re on Pachd2 in the pachyderm config file:
   * `vi ~/.pachyderm/config.json`  #Allows you to edit the config.json file
   * Type `i`  #[insert]
   * Change the “active_context” field to `“pachd2”` #We will be grabbing data from pachd2 environment
   * Hit `ESC` Button #get out of editing mode
   * Type `:wq` #save and quit
2. Get the sensor-specific raw data from pachd2 and move it to SOM server:  
   * `pachctl get file -r data_source_[SENSOR]_linkmerge@master:/[SENSOR]/2019/ -o ~/pfs/data_source_[SENSOR]_linkmerge/`
      * EXAMPLE: `pachctl get file -r data_source_pqs1_linkmerge@master:/pqs1/2019/ -o ~/pfs/data_source_pqs1_linkmerge/`
3. Get the sensor-specific calibration data from pachd2 and move it to SOM server:
   * `pachctl get file -r calibration@master:/[SENSOR]/ -o ~/pfs/calibration/`
      * EXAMPLE:  `pachctl get file -r calibration@master:/pqs1/ -o ~/pfs/calibration/`
4. Switch back to pachd1:
   * `vi ~/.pachyderm/config.json`  #Allows you to edit the config.json file
   * Type `i`  #[insert]
   * Change the “active_context” field to `“pachd1”` #We will be working in pachd1 environment
   * Hit `ESC` Button #get out of editing mode
   * Type `:wq` #save and quit
5. Make your data_source_[SENSOR]_linkmerge repo:
   * pachctl create repo data_source_[SENSOR]_linkmerge
      * EXAMPLE: pachctl create repo data_source_pqs1_linkmerge
6. Move files from SOM server to Pachyderm:
   * `pachctl put file -r data_source_[SENSOR]_linkmerge@master:/[SENSOR]/2019/ -f ~/pfs/data_source_[SENSOR]_linkmerge/`
      * EXAMPLE: `pachctl put file -r data_source_pqs1_linkmerge@master:/pqs1/2019/ -f ~/pfs/data_source_pqs1_linkmerge/`
   * `pachctl put file -r calibration@master:/[SENSOR]/ -f ~/pfs/calibration/`
      * EXAMPLE: `pachctl put file -r calibration@master:/pqs1/ -f ~/pfs/calibration/`

### **STEP 2: Create Your First Pipeline File**
**Using R Studio**

The first repo in your pachyderm pipeline is the data calibration grouper.  To create this repo and implement it, complete the following: 
1. Open RStudio and create a new folder:
   *  _~/R/NEON-IS-data-processing/pipe/[SENSOR]/_
      * EXAMPLE: _~/R/NEON-IS-data-processing/pipe/pqs1/_
2. Open the existing _prt_data_calibration_group.json_ file from the ~/R/NEON-IS-data-processing/pipe/prt folder
3. Save the file to your sensor’s directory: 
   * Save as: _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_data_calibration_group.json _
      *EXAMPLE: _NEON-IS-data-processing/pipe/pqs1/pqs1_data_calibration_group.json_
4. Edit your [SENSOR]_data_calibration_group file:
   * Change the "name" field to: `[SENSOR]_data_calibration_group` 
   * Change your parallelism spec constant to `"4"`
   * If needed, change the glob pattern to: `"/[SENSOR]/*"`
   * Change the repo field under the DATA_PATH section to `"data_source_[SENSOR]_linkmerge"`
5. Save the file

**Using MobaXTerm**

Now that your pachyderm pipeline file is created we can deploy it to pachyderm.

6. Create the pipeline in pachyderm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_data_calibration_group.json `
7. Your pipeline should now be initiated and running in pachyderm. After a few moments you can check the status of your pipeline by running: 
   * `pachctl list pipeline` #this will show you all active pipelines
8. If you want more specifics about your individual pipeline, you can _inspect_ it 
   * `pachctl inspect pipeline [PIPELINE]`
      * EXAMPLE: `pachctl inspect pipeline pqs1_data_calibration_group`
9. Check to see if things ran successfully:
   *  `pachctl list file [SENSOR]_data_calibration_group@master`
      * EXAMPLE: `pachctl list file pqs1_data_calibration_group@master`

### **STEP 3: Create your Calibration Filter Pipeline**

Your second pipeline will most likely by the calibration_filter pipeline.  To create this file, we follow the same steps as above, but with a few minor changes:

**Using RStudio**

1. Open the _prt_calibration_filter.json_ file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, 
   * Save as: _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_ calibration_filter.json_
3. Next, edit the .json file:
   * Change the “name” field to: `“[SENSOR]_calibration_filter”`
   * Make sure the glob pattern contains: `"/[SENSOR]/*/*/*"`
   * Change the “repo” field under DATA_PATH Field to: `“[SENSOR]_data_calibration_group”`.  This is where we call the previous pipeline.

**Using MobaXTerm**

4. Create the pipeline:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_calibration_filter.json` 
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_calibration_filter.json`
5. Check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty: 
   * `pachctl list file [SENSOR]_calibration_filter@master:/**`
      * EXAMPLE: `pachctl list file pqs1_calibration_filter@master:/pqs1/**`

### **STEP 4: Create Your Calibrated Avro Schema File**

Your next pipeline is the _[sensor]_calibration_conversion_ pipeline.  However, before you create and run this pipeline, you must create a calibration avro schema file ([SENSOR]_calibrated.avsc). This file applies applicable column headers, i.e., calibrated units, to the data outputted by the _calibration_conversion pipeline.  The calibration_conversion pipeline takes in raw, uncalibrated data and outputs calibrated data. The avro schema file is necessary to ensure correct units are outputted by the pipeline. 
 
First, navigate to the NEON-Science-avro-schema repo (https://github.com/NEONScience/NEON-IS-avro-schemas).  After cloning the repo do the following: 

**Using RStudio**

1. Open the prt_calibrated.avsc file.  You can use this as a template.
2. Save this as a new file: _[SENSOR]_calibrated.avsc_, e.g., _pqs1_calibrated.avsc_
3. Next, complete the following:
   * Change the _first_ "name" field to: `“[SENSOR]_calibrated”`
   * Change the "doc" field to: `“Calibrated [Sensor].”`
   * Change the final "name", "doc", and "_neon_units" fields to conform to parameters applicable to your sensor. For example, the pqs1 PAR sensor needs the following parameters:
      * "name": `"voltage",`
      * "doc": `"Sensor voltage representing the photosynthetic photon flux density",`
      * "_neon_units": `"volt"`

**Notes:**
* The “name” field should be populated with the applicable information found in the SCHEMA FIELD NAME column of the L0 term Mappings sheet: https://docs.google.com/spreadsheets/d/1-31zPcjgBNjz3IUU1MtVTH4y_XbMTVhlmyl2_2E6OuE/edit#gid=1355761334 
* The “doc” field and “_neon_units” fields can be populated with the identical information from the applicable [SENSOR].avsc file located in the Engineering Avro Schema repo: https://github.battelleecology.org/Engineering/avro-schemas/blob/develop/schemas/pqs1/pqs1.avsc
* If applicable, add extra fields depending on how many L0 data streams are passing thru the calibration conversion pipeline.

4. next, save the file and push to the Master branch of the NEON-Science-avro_schema repo
5. Put the file onto the Server:
   * `pachctl put file -o avro_schemas@master:/dp0p/[SENSOR]_calibrated.avsc -f ~/R/NEON-IS-avro-schemas/dp0p/[SENSOR]_calibrated.avsc` 
      * `EXAMPLE: pachctl put file -o avro_schemas@master:/dp0p/pqs1_calibrated.avsc -f ~/R/NEON-IS-avro-schemas/dp0p/pqs1_calibrated.avsc` 