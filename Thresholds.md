## What we're trying to do 

We need to load the appropriate threshold information for the locations our pipeline is processing. To do that, we're going use several modules, stood up in the following order:

1. `[SHORT-NAME]_threshold_filter` - Pulls threshold files for our location into a repo for processing .
1. `[SHORT-NAME]_threshold_select` - Returns only thresholds we need for the locations we are processing (requires the `[SHORT-NAME]_locations` repo filter module to be stood up, see [this](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters) for more information)
1. `[SHORT-NAME]_threshold_regularized_group` - Regularizes and merges the selected threshold files into the same repo as our regularized, calibrated data. (also requires the `[SHORT-NAME]_regularized_data` module be stood up).

In short, the pipeline section listed above will set us up to perform QAQC on the data against the thresholds we load into our pipeline.

### Populating thresholds ###
The `threshold` repo is populated from the threshold manager on INT SOM. Chances are you'll need to edit the thresholds on INT for the products you're working with so that they can be used in the Pachyderm pipelines. This is because the current/old processing system uses L0 terms when applying QA/QC (e.g. soilPRTResistance), but in the Pachyderm processing system we use L0' terms (e.g. temp). 

This will typically involve having CI (probably Ross) create a new threshold on INT. In CI speak, 'threshold' corresponds to a L0 DP ID + term combination, and it means the whole table/spreadsheet of thresholds for that L0 DP ID and term. We don't use L0 IDs in the new system, but for now we are retrofitting the old system to work with the new system. Thus, you will ask CI to create a new threshold for the same L0 ID but new L0' term. Note that the L0' term you communicate to CI must match the L0' term in the data files being processed in the Pachyderm QA/QC module. 

Once your new threshold is created, you'll want to populate it. Log into the INT SOM portal and use the Threshold Manager interface to download the old threshold csv file. Change the old term name to the new L0' term name throughout the spreadsheet, save it, and upload it to the Threshold Manager. You may need to delete the soft range thresholds for this to work.

If your product uses context to differentiate products that are derived from the same source type, for example soil vs. aspirated-single prts, or incoming vs. outgoing par, you'll need to make sure those contexts are attached to the thresholds on INT (see the Wiki page on [Pipeline naming, contexts, and terms](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Pipeline-naming,-contexts,-and-terms). If you update the thresholds on INT _before_ the contexts are created by CI, no further work is needed. But if you update the thresholds _after_ the contexts have been created, make sure to ask Dawn to rerun the context mapping on INT so your thresholds will have the appropriate context. 

### [SHORT-NAME]_threshold_filter

Like [the other `_filter` modules](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters), this module produces a repo of only threshold files as it's output. 

#### Getting input files
If you're working in **pachd1**, the input repo for this module won't be populated with files for your sensor. 


#### Standing up the module

As with the other filter modules, you can use the following template to stand up a module for your data product. Note that in addition to replacing `[SHORT-NAME]`, you'll also need to replace the `[TERM]` and `[CONTEXT]` fields in the transform/cmd portion of the template. Discovering what term and context to use is covered [here](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Pipeline-naming,-contexts,-and-terms).


```
{
  "pipeline": {
    "name": "[SHORT-NAME]_threshold_filter"
  },
  "transform": {
    "cmd": ["Rscript","/flow.thsh.filt.R","DirIn=$threshold","DirOut=/pfs/out","Term=[TERM]","Ctxt=[CONTEXT]"],
    "image": "quay.io/battelleecology/neon-is-thsh-filt-r:v0.0.7",
    "image_pull_secrets":["battelleecology-quay-read-all-pull-secret"],
    "env": {
      "LOG_LEVEL": "INFO"
    }  
  },
  "input": {
    "pfs": {
      "repo": "threshold",
      "glob": "/"
    }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "13M",
    "cpu": 0.01
  }
}
```

Note that the `Term` and `Ctxt` inputs are optional, according to the [`flow.thsh.slct.R` documentation](https://github.com/NEONScience/NEON-IS-data-processing/blob/master/flow/flow.thsh.filt/flow.thsh.filt.R). If you are having trouble returning data you may need to omit one of these terms. You should also look at the [def.thsh.json.filt.R documentation](https://github.com/NEONScience/NEON-IS-data-processing/blob/master/pack/NEONprocIS.qaqc/R/def.thsh.json.filt.R) to understand how the `Term` and `Ctxt` inputs are used to extract the relevant thresholds.

### [SHORT-NAME]_threshold_select

Here again you should update the `[SHORT-NAME]` and `[SENOSR]` fields with the values used in your pipeline. You'll also need to update the `[#]` portion of the `TermCtxt[#]` text, with a number between 1 and 6. This number refers to what level of specificity to use in collecting thresholds: `1` means use thresholds for specific sensors and over specific timescales, `6` means use Observatory-level thresholds over larger time periods. See the [flow.thsh.slct.R documentation](https://github.com/NEONScience/NEON-IS-data-processing/blob/master/flow/flow.thsh.slct/flow.thsh.slct.R) for more info, but for most pipelines `1` will probably be the best choice.

```
{
  "pipeline": {
    "name": "[SHORT-NAME]_threshold_select"
  },
  "transform": {
    "cmd": ["Rscript","/flow.thsh.slct.R","DirIn=$REPO_LOCATIONS","DirOut=/pfs/out","FileThsh=$FILE_THRESHOLDS","TermCtxt[#]=[TERM]","DirSubCopy=location"],
    "image": "quay.io/battelleecology/neon-is-thsh-slct-r:v0.0.13",
    "image_pull_secrets":["battelleecology-quay-read-all-pull-secret"],
    "env": {
      "LOG_LEVEL": "INFO"
    }  
  },
  "input": {
    "cross": [
      {
        "pfs": {
          "name": "REPO_LOCATIONS",
          "repo": "[SHORT-NAME]_locations",
          "glob": "/[SENSOR]/*/*/*/"
        }
      },
      {
        "pfs": {
          "name": "FILE_THRESHOLDS",
          "repo": "[SHORT-NAME]_threshold_filter",
          "glob": "/thresholds.json"
        }
      }
    ]
  },
  "enable_stats": false,
  "standby": true,
  "parallelism_spec": {
    "constant": "2"
  },
  "resource_requests": {
    "memory": "200Mi",
    "cpu": 0
  }
}
```


