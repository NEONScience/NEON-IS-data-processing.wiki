
### **STEP 0: Create your import_trigger file**

We want to test our pipelines on a subset of data.  To do this we need to create an import_trigger_[SENSOR] repo. 
1.  Open RStudio
2.  In the Files window navigate to `/scratch/pfs/`
3.  Select the _New Folder_ icon and create a new folder called `import_trigger_[SENSOR]` where [SENSOR] is your specific sensor, e.g., 'pqs1', 'li191r' etc.
4.  After creating the new folder, navigate to the existing prt import trigger repo: `/scratch/pfs/import_trigger_prt`
5.  You should see a subdirectory named [YEAR], i.e., _2019_.  Click the checkbox next to this subdirectory
6.  Click on the small gear icon labeled `more` in the same window and select `copy to` and select the path of your newly made repository (see 3 above).  Hit Save. 
7.  Move your `import_trigger_[SENSOR]` file from the Server to Pachyderm by entering the following:
    * `pachctl put file -r import_trigger_[SENSOR]@master:/ -f /scratch/pfs/import_trigger_[SENSOR]/`
       * EXAMPLE: `pachctl put file -r import_trigger_pqs1@master:/ -f /scratch/pfs/import_trigger_pqs1/`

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

### **STEP 5: Create Your Flagging Avro Schema File**

If your sensor outputs a single data product stream, e.g., the pqs1, you will not have to create a sensor-specific [SENSOR]_flags_calibration.avsc file and you can move onto making your calibration_group pipeline. If, however, your sensor outputs multiple streams, you will need to make a sensor-specific avro schema.  To do this, start by copying over a preexisting sensor-specific flags_calibration file.  At the time of this writing, one exists for the HMP155 (thanks Ed!). 

**Using RStudio**

1. Open the flags_calibration_hmp155.avsc file from the NEON-IS-avro-schemas/dp0p directory.  We’ll use this file as a template.  There are two things to notice in this file. First, there are multiple flag types listed within the individual “name” fields, e.g., Relative_humidityValidCalQF, temperatureValidCalQF.
2. Fill in your file with the applicable flags.  Make sure you include all applicable flag-types for each data stream coming out of the sensor.  These include, but are not limit to, ValidCalQF and SuspectCalQF flags.  Make sure that these flags are initialized in this exact order within your [SENSOR]_flags_calibration.avsc file.  If they are not in this order you may run into issues. See the details for “FileSchmQf=value” in NEON-IS-data_processing/flow/flow.cal.conv.R for more information. 
3. Save the file
4. Put the file onto the Pachyderm Server:
   * pachctl put file -o avro_schemas@master:/dp0p/[SENSOR]_flags_calibration.avsc -f ~/R/NEON-IS-avro-schemas/dp0p/[SENSOR]_flags_calibration.avsc 

By this point your Avro Schema files are created and put into the pachyderm environment.  Your next step is to create your Calibration Conversion Pipeline.

### **STEP 6: Create Your Calibration Conversion Pipeline:**

**Using RStudio**

1. Open an existing calibration_conversion pipeline, e.g., _NEON-IS-data-processing/pipe/prt/prt_calibration_conversion.json, in R Studio_.
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_calibration_conversion.json_
3. Make the following changes within the .json file:
   * Change the “name” field to `“[SENSOR]_calibration_conversion”`
   * Change the information in the “cmd” section to reflect information applicable to your sensor. The main thing(s) to change here are the “TermConv”, “TermQf”, “TermUcrt”, and “FuncUcrt” parameters.  _Below are examples for 3 different sensor-types, PRT, pqs1, and the HMP155:_

**PRT**

* `"TermConv=resistance"`
* `"TermQF=resistance"`
* `"TermUcrt=resistance(R)"`
* `"FuncUcrt=resistance:def.ucrt.meas.cnst"`

**PQS1**

* `"TermConv=voltage"`
* `"TermQF=voltage"`
* `"TermUcrt=voltage(V)"`
* `"FuncUcrt=voltage:def.ucrt.meas.cnst"`

**HMP155**

* `"TermConv=temperature|relative_humidity|dew_point"`
* `"TermQF=temperature|relative_humidity|dew_point"`
* `"TermUcrt=temperature|relative_humidity|dew_point"`
* `"FuncUcrt=temperature:def.ucrt.meas.cnst|relative_humidity:def.ucrt.meas.cnst|dew_point:def.ucrt.meas.cnst"`

4. In the first “pfs” section, change the “repo” field to: `“[SENSOR]_calibration_filter”`
5. In the second “pfs” field, change the “glob” field to: `“[SENSOR]_calibrated.avsc"`
6. If your sensor has multiple output streams, change the “glob” field in the third “pfs” field to: `“[SENSOR]_flags_calibration.avsc”`.  **If your sensor only outputs one stream, you do not need to change anything here.**
7. Similar to above, if your sensor contains any additional uncertainty components, please add these to the fourth “pfs” field.
8. Save the file

**Using MobaXTerm**

9. Create your calibration_conversion_pipeline:
   * `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/[SENSOR] /[SENSOR]_calibration_filter.json`
      * `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_calibration_connversion.json`


### **STEP 6.9 (if appropriate): Create Your Calibrated Location Group Path Pipeline: **
**Using RStudio**

1. Open the prt_calibrated_location_group_path.json file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_calibrated_location_group_path.json_
3. Change the denoted fields to match the following:
   * “name”:  `“[SENSOR]_calibrated_location_group_path”`
   * Make sure the glob pattern in the first “pfs” section contains: `"/[SENSOR]/*/*/*"`
   * The “repo” field under CALIBRATED_PATH Field should have: `“[SENSOR]_calibrated_location_group_path”`
   * The “glob” pattern of the “location_asset” should have: `“/[SENSOR]/(*)”`
4. Ensure the PATH_INDICES: follows the appropriate format. An example path is `/pfs/out/tchain/2019/01/10/37322/data/tchain_37322_2019-01-10.parquet `
 Note that if a pipeline is stood up, but the output does not include .parquet in file names, then you likely need to add one more path index.
e.g. instead of `PATH_INDICES: 3, 7, 4, 5, 6, 8`, it should be `PATH_INDICES: 3, 7, 4, 5, 6, 8, 9` for the above example.
5. Save the file

**Using MobaXTerm**

6. Create the pipeline in MobaXterm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_calibrated_location_group_path.json `
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/tchain/tchain_calibrated_location_group_path.json`
7. Check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty.
   * `pachctl list file [SENSOR]_calibrated_location_group_path@master:/**`
      * EXAMPLE: `pachctl list file tchain_calibrated_location_group_path@master:/tchain/**`

### **STEP 7: Create Your Calibrated Location Group Pipeline:**

Essentially, you’re going to repeat some of the steps from above, but with a new pipeline.

**Using RStudio**

1. Open the prt_calibrated_location_group.json file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_calibrated_location_group.json_
3. Change the denoted fields to match the following:
   * “name”:  `“[SENSOR]_calibrated_location_group”`
   * Make sure the glob pattern in the first “pfs” section contains: `"/[SENSOR]/*/*/*"`
   * The “repo” field under CALIBRATED_PATH Field should have: `“[SENSOR]_calibration_conversion”`
   * The “glob” pattern of the “location_asset” should have: `“/[SENSOR]/(*)”`
4. Save the file

**Using MobaXTerm**

5. Create the pipeline in MobaXterm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_calibrated_location_group.json `
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_calibrated_location_group.json`
6. Check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty.
   * `pachctl list file [SENSOR]_calibrated_location_group@master:/**`
      * EXAMPLE: `pachctl list file pqs1_calibrated_location_group@master:/pqs1/**`

### **STEP 8: Create Your Calibrated Location Filter Pipeline:**

**Using RStudio**

1. Open the _prt_location_filter.json_ file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_location_filter.json_
3. Change the following fields within the file:
   * “name”: `“[SENSOR]_location_filter”`
   * Set the “repo” field within the DIR_IN Section to: `“[SENSOR]_calibration_conversion”`
   * Make sure the glob pattern in the “pfs” field contain: `"/[SENSOR]/*/*/*"`
4. Save the file

**Using MobaXTerm** 

5. Create the pipeline in MobaXterm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_location_filter.json `
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_location_filter.json`
6. Wait about a minute and then check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty
   * `pachctl list file [SENSOR]_location_filter@master:/**`
      * EXAMPLE: `pachctl list file pqs1_location_filter@master:/pqs1/**`

### **STEP 9: Create Your Structure By Repo Pipeline:**

**Using RStudio**

1. Open the _prt_structure_repo_by_location.json_ file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_ structure_repo_by_location.json_
3. Change the following:
   * “name:” `“[SENSOR]_structure_repo_by_location”`
   * The “repo” field under DIR_IN Field should be: `“[SENSOR]_location_filter”`
   * The glob pattern in the “pfs” field should be: `"/[SENSOR]/*/*/*/"`
4. Save the file

**Using MobaXTerm**

5. Create the pipeline in MobaXterm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_structure_repo_by_location.json `
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_structure_repo_by_location.json`
6.  Wait about a minute and then check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty
   * `pachctl list file [SENSOR]_location_filter@master:/**`
      * EXAMPLE: `pachctl list file pqs1_structure_repo_by_location@master:/pqs1/**`

### **STEP 10: Create Your Merge Data By Location Pipeline:**

**Using RStudio**

1. Open the _prt_merge_data_by_location.json_ file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_ merge_data_by_location.json_
3. Make sure you have the following parameters set in the file:
   * The "name” field should be set to: `“[SENSOR]_merge_data_by_location”`
   * The “repo” field within the DIR_IN section should be: `“[SENSOR]_location_filter”`
   * Make sure the glob pattern in the “pfs” field contains: `"/[SENSOR]/*/*/*"`
4. Save the file

**Using MobaXTerm** 
5. Create the pipeline in MobaXterm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_merge_data_by_location.json `
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_merge_data_by_location.json`
6. Check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty.  Follow the same `list file` command shown in Step 9, but edit the command to include the merge_data_by_location file


### **STEP 11: Create Your Date Gap Filler Pipeline OR Your Science Module**
**Your next step will either be to create your date_gap_filler.json file OR to create a Science Module**. In most cases, it will be the former.

**Create your date gap filler pipeline**

If you're next step is to create the date_gap_filler, please follow the information provided: [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/So,-You've-Made-it-to-%5BSENSOR%5D_date_gap_filler).  Once completed, you'll need to create your *[SENSOR]_date_gap_filler.json* file in RStudio by following the steps outlined in STEP 10 above, i.e., starting with the _prt_date_gap_filler.json_ file as a template to build your sensor's file.  A simple find and replace within the file to replace the word _prt_ with your sensor's name, e.g., _pqs1_, is all that's needed here. Save the file, and then create the pipeline in MobaXterm:
* `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_date_gap_filler.json `
    * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_date_gap_filler.json `

**Create your Science Module (This may be needed at any point in the pipeline)**

**Using RStudio**

1. Make R script in NEON-IS-data-processing/flow. Flow.qaqc.temp.air.aspi.R is a good template to work off of.
2. Make docker file in NEON-IS-data-processing/flow.
* Copy a docker file from flow script and edit.
* File must be named “Dockerfile”.
3. Make renv.lock file in R.
* open flow.renv.init.rstr.R and change change working directory to be the parent directory of the module folder in NEON-IS-data-processing/flow
* source file and select “y” to restart R session
* renv.lock file will appear in the module folder
4. Build docker image in pachyderm and push to quay.io (see instructions in next section).
5. Make a json in NEON-IS-data-processing/pipe with pipeline inputs
* Reference new docker image tag
* May need to create new avro schema to reference if creating new fields. Make sure to copy over to pachyderm.
* EXAMPLE: 'pachctl put file -o avro_schemas@master:/dp0p/flags_troll_specific.avsc -f ~/R/NEON-IS-avro-schemas/dp0p/flags_troll_specific.avsc'

**Using MobaXTerm** 

6. Build docker image in pachyderm and push to quay.io. Example command workflow:
* docker build --no-cache -t neon-is-troll-flags-r ~/R/NEON-IS-data-processing/flow/flow.troll.flags
* docker tag neon-is-troll-flags-r quay.io/ncatolico/neon-is-troll-flags-r:v0.0.2
* docker push quay.io/ncatolico/neon-is-troll-flags-r:v0.0.2

### **STEP 12: Create Your Date Gap Filler _Linker_ Pipeline **

**Using RStudio**

1. Open the _prt_date_gap_filler_linker.json_ file from _~/R/NEON-IS-data-processing/pipe/prt_
2. Save the file to your sensor’s directory, e.g., _NEON-IS-data-processing/pipe/[SENSOR]/[SENSOR]_date_gap_filler_linker.json_
3. Do a 'find and replace' within the file to find 'prt' and replace with your sensor's name, e.g., 'pqs1'
4. Save the file

**Using MobaXTerm** 

5. Create the pipeline in MobaXterm:
   * `pachctl create pipeline -f [PATH-TO-GIT-REPO]/[SENSOR]_date_gap_filler_linker.json `
      * EXAMPLE: `pachctl create pipeline -f ~/R/NEON-IS-data-processing/pipe/pqs1/pqs1_date_gap_filler_linker.json`
6. Check to make sure data were outputted to the file. You should see data within the repository, i.e., the file size should not be empty.  Follow the same `list file` command shown in Step 9, but edit the command to include the date_gap_filler_linker file

### **STEP 13: Create Your Context Filter (or related location grouper)**

Please follow the directions outlined [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Context-filter-and-(or)-related-location-grouper) to create your context filter

TO BE CONTINUED...

### **STEP XX:** Plausibility QAQC
Ensure the following:
- Read ATBD and confirm which plausibility tests are to be applied
- If a non-standard set (e.g. tchain omits persistence), create a new flags_plausibility_[SENSOR].avsc in the [NEON-IS-avro-schemas/dp0p/ repo](https://github.com/NEONScience/NEON-IS-avro-schemas/tree/master/dp0p)
     * Ensure flags_plausibility_[SENSOR].avsc present in `avro_schemas@master:/dp0p/` repo.
     * To figure out what columns you need to include in the schema, omit the `FileSchmQf` parameter in the `[SENSOR]_qaqc_plausibility.yaml` pipeline spec. Run the module and take a look at one of the flags' output files. That will give you the column order taht you need to create in the schema except in the schema you’ll rename the columns to the term names you actually want instead of the defaults. You can also check out the instructions in flow.qaqc.plau.R.

