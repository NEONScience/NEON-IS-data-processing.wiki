## What we're trying to do 

We need to load the appropriate threshold information for the locations our pipeline is processing. To do that, we're going use several modules, stood up in the following order:

1. `[SHORT-NAME]_threshold_filter` - Pulls threshold files for our location into a repo for processing .
1. `[SHORT-NAME]_threshold_select` - Returns only thresholds we need for the locations we are processing (requires the `[SHORT-NAME]_locations` repo filter module to be stood up, see [this](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters) for more information)
1. `[SHORT-NAME]_threshold_regularized_group` - Regularizes and merges the selected threshold files into the same repo as our regularized, calibrated data. (also requires the `[SHORT-NAME]_regularized_data` module be stood up).

In short, the pipeline section listed above will set us up to perform QAQC on the data against the thresholds we load into our pipeline.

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


