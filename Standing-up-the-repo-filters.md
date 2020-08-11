## What we're trying to do 

After the `context_filter` step (or the `date_gap_filler_linker` step, if you are able to skip the `context_filter` module), most DAGs have different data components being split out into their own repos, to be handled on their own. Up to this point, the pipeline is usually a straight line, with sub directories for location, uncertainty, flags, and data being carried along at each step. Here, those sub directories are broken out into their own repos:
```
                        +--> [SHORT-NAME]_flags ----> flags repo
                        |
                        +--> [SHORT-NAME]_location ----> location repo
                        |
context_filter repo ----+--> [SHORT-NAME]_calibrated_data ----> calibrated_data repo
                        |
                        +--> [SHORT-NAME]_uncertainty ----> uncertainty repo

```

Your pipeline may need a different set of output repos than are shown above; [consult your DAG](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas) to be sure.

## Standing up each module

Each of the [SHORT-NAME]_[DATA_TYPE] modules shown in the simplistic diagram above will need to be created and stood up. There are several different existing modules to use as templates:

1. [[SHORT-NAME]_calibrated_data](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_calibrated_datajson)
1. [[SHORT-NAME]_calibrated_flags](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_calibrated_flagsjson)
1. [[SHORT-NAME]_locations](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_locationsjson)
1. [[SHORT-NAME]_uncertainty_coefficients](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_uncertainty_coefficientsjson)
1. [[SHORT-NAME]_uncertainty_data](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_uncertainty_datajson)

If you develop another pipeline component for this step that isn't listed here, please add it to this page as a template for others.

## Templates

In the templates below, you'll need to replace [SHORT-NAME] with your camelCase data product short name, and replace [INPUT-REPO] with either `[SENSOR]_date_gap_filler_linker` or `[SENSOR]_context_filter`, depending on if you needed to use the `context_filter` in your pipeline.

> REMEMBER: Your pipeline may require modifications in the below module templates, or different modules. Make sure you understand what your pipeline needs and what each module does before standing them up. 

### [SHORT-NAME]_calibrated_data.json
```
{
  "pipeline": {
    "name": "[SHORT-NAME]_calibrated_data"
  },
  "transform": {
    "image_pull_secrets": [
      "battelleecology-quay-read-all-pull-secret"
    ],
    "image": "quay.io/battelleecology/directory_filter:21",
    "cmd": [
      "/bin/bash"
    ],
    "stdin": [
      "#!/bin/bash",
      "python3 -m directory_filter.app"
    ],
    "env": {
      "OUT_PATH": "/pfs/out",
      "FILTER_DIR": "data,location",
      "LOG_LEVEL": "INFO",
      "RELATIVE_PATH_INDEX": "3"
    }
  },
  "input": {
    "pfs": {
      "name": "IN_PATH",
      "repo": "[INPUT-REPO]",
      "glob": "/*/*/*",
      "empty_files": true
    }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "15M",
    "cpu": 0.03
  }
}
```

### [SHORT-NAME]_calibrated_flags.json
```
{
  "pipeline": {
    "name": "[SHORT-NAME]_calibrated_flags"
  },
  "transform": {
    "image_pull_secrets": [
      "battelleecology-quay-read-all-pull-secret"
    ],
    "image": "quay.io/battelleecology/directory_filter:21",
    "cmd": [
      "/bin/bash"
    ],
    "stdin": [
      "#!/bin/bash",
      "python3 -m directory_filter.app"
    ],
    "env": {
      "OUT_PATH": "/pfs/out",
      "FILTER_DIR": "flags,location",
      "LOG_LEVEL": "INFO",
      "RELATIVE_PATH_INDEX": "3"
    }
  },
  "input": {
    "pfs": {
      "name": "IN_PATH",
      "repo": "[INPUT-REPO]",
      "glob": "/*/*/*",
      "empty_files": true
    }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "15M",
    "cpu": 0.03
  }
}


```
### [SHORT-NAME]_locations.json
```
{
  "pipeline": {
    "name": "[SHORT-NAME]_locations"
  },
  "transform": {
    "image_pull_secrets": [
      "battelleecology-quay-read-all-pull-secret"
    ],
    "image": "quay.io/battelleecology/directory_filter:21",
    "cmd": [
      "/bin/bash"
    ],
    "stdin": [
      "#!/bin/bash",
      "python3 -m directory_filter.app"
    ],
    "env": {
      "OUT_PATH": "/pfs/out",
      "FILTER_DIR": "location",
      "LOG_LEVEL": "INFO",
      "RELATIVE_PATH_INDEX": "3"
    }
  },
  "input": {
    "pfs": {
      "name": "IN_PATH",
      "repo": "[INPUT-REPO]",
      "glob": "/*/*/*",
      "empty_files": true
    }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "32M",
    "cpu": 0.01
  }
}

```

### [SHORT-NAME]_uncertainty_coefficients.json
```
{
  "pipeline": {
    "name": "[SHORT-NAME]_uncertainty_coefficients"
  },
  "transform": {
    "image_pull_secrets": [
      "battelleecology-quay-read-all-pull-secret"
    ],
    "image": "quay.io/battelleecology/directory_filter:21",
    "cmd": [
      "/bin/bash"
    ],
    "stdin": [
      "#!/bin/bash",
      "python3 -m directory_filter.app"
    ],
    "env": {
      "OUT_PATH": "/pfs/out",
      "FILTER_DIR": "uncertainty_coef",
      "LOG_LEVEL": "INFO",
      "RELATIVE_PATH_INDEX": "3"
    }
  },
  "input": {
    "pfs": {
      "name": "IN_PATH",
      "repo": "[INPUT-REPO]",
      "glob": "/*/*/*",
      "empty_files": true
    }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "25M",
    "cpu": 0.01
  }
}
```

### [SHORT-NAME]_uncertainty_data.json
```
{
  "pipeline": {
    "name": "[SHORT-NAME]_uncertainty_data"
  },
  "transform": {
    "image_pull_secrets": [
      "battelleecology-quay-read-all-pull-secret"
    ],
    "image": "quay.io/battelleecology/directory_filter:21",
    "cmd": [
      "/bin/bash"
    ],
    "stdin": [
      "#!/bin/bash",
      "python3 -m directory_filter.app"
    ],
    "env": {
      "OUT_PATH": "/pfs/out",
      "FILTER_DIR": "uncertainty_data",
      "LOG_LEVEL": "INFO",
      "RELATIVE_PATH_INDEX": "3"
    }
  },
  "input": {
    "pfs": {
      "name": "IN_PATH",
      "repo": "[INPUT-REPO]",
      "glob": "/*/*/*",
      "empty_files": true
    }
  },
  "enable_stats": false,
  "standby": true,
  "resource_requests": {
    "memory": "25M",
    "cpu": 0.01
  }
}

```